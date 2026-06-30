# LB-Admin Go 项目规格说明书 (v2 — 精确版)

> **给 AI 的指令**：按照此规格说明从头生成完整项目。严格遵循下面给出的 struct 定义（含所有 tag）、函数签名、代码组织顺序。不要自由发挥命名或添加未列出的函数。

## 1. 项目元信息

- **Module**: `lb-admin-go`
- **Go 版本**: 1.22+
- **核心依赖**: gin, gorm(mysql), viper, zap, golang-jwt/jwt/v5, x/sync/errgroup, swaggo/gin-swagger + swaggo/files

## 2. 目录结构

```
lb-admin-go/
├── cmd/server/main.go
├── configs/config.yaml
├── docs/                          (swag init 生成，不需要手写)
├── internal/
│   ├── apisix/client.go
│   ├── config/config.go
│   ├── handler/{certificate,upstream,route,migration}.go
│   ├── middleware/{logger,auth,audit}.go
│   ├── model/{certificate,upstream,route,migration,audit}.go
│   ├── service/{certificate,upstream,route,migration,plugin}.go
│   └── store/{certificate,upstream,route,migration}.go
└── pkg/response/response.go
```

## 3. configs/config.yaml

```yaml
server:
  port: 8080
database:
  host: 127.0.0.1
  port: 3306
  user: root
  password: root
  dbname: lb_admin
  charset: utf8mb4
redis:
  addr: 127.0.0.1:6379
  password: ""
  db: 0
apisix:
  admin_url: http://127.0.0.1:9180
  admin_key: "edd1c9f034335f136f87ad84b625c8f1"
jwt:
  secret: "lb-admin-jwt-secret-change-in-production"
```

## 4. internal/config/config.go

```go
package config

import "github.com/spf13/viper"

type Config struct {
	Server   ServerConfig   `mapstructure:"server"`
	Database DatabaseConfig `mapstructure:"database"`
	Redis    RedisConfig    `mapstructure:"redis"`
	APISIX   APISIXConfig   `mapstructure:"apisix"`
	JWT      JWTConfig      `mapstructure:"jwt"`
}
type ServerConfig struct{ Port int `mapstructure:"port"` }
type DatabaseConfig struct {
	Host     string `mapstructure:"host"`
	Port     int    `mapstructure:"port"`
	User     string `mapstructure:"user"`
	Password string `mapstructure:"password"`
	DBName   string `mapstructure:"dbname"`
	Charset  string `mapstructure:"charset"`
}
type RedisConfig struct {
	Addr     string `mapstructure:"addr"`
	Password string `mapstructure:"password"`
	DB       int    `mapstructure:"db"`
}
type APISIXConfig struct {
	AdminURL string `mapstructure:"admin_url"`
	AdminKey string `mapstructure:"admin_key"`
}
type JWTConfig struct{ Secret string `mapstructure:"secret"` }

var Global *Config

func Load(path string) (*Config, error)  // viper.SetConfigFile → ReadInConfig → Unmarshal → Global = &cfg
```

<!-- SPLIT_MARKER_1 -->

## 5. pkg/response/response.go

```go
package response

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

type Response struct {
	Code string      `json:"code"`
	Msg  []string    `json:"msg"`
	Info interface{} `json:"info"`
}

type ListData struct {
	Result interface{} `json:"result"`
	Count  int64       `json:"count"`
}

func Success(c *gin.Context, info interface{})  // JSON 200, Code="0", Msg=[], Info=info
func SuccessList(c *gin.Context, result interface{}, count int64)  // Info=ListData{Result, Count}
func Error(c *gin.Context, msgs ...string)  // Code="1", Msg=msgs (默认 "操作失败"), Info=nil
```

## 6. internal/model （所有 model 文件）

### 6.1 model/certificate.go

```go
package model

import "time"

type Certificate struct {
	ID             int64      `json:"id" gorm:"primaryKey;autoIncrement"`
	CertName       string     `json:"cert_name" gorm:"type:varchar(255);not null"`
	CertPem        string     `json:"cert_pem" gorm:"type:text;not null"`
	CertKey        string     `json:"cert_key" gorm:"type:text;not null"`
	CertSNI        string     `json:"cert_sni" gorm:"type:varchar(512)"`
	CertStatus     int8       `json:"cert_status" gorm:"default:1"`
	CertExpireTime *time.Time `json:"cert_expire_time"`
	CreatorName    string     `json:"creator_name" gorm:"type:varchar(100)"`
	InsertTime     time.Time  `json:"insert_time" gorm:"autoCreateTime"`
	LastUpdateTime time.Time  `json:"last_update_time" gorm:"autoUpdateTime"`
}

func (Certificate) TableName() string { return "certificates" }
```

### 6.2 model/upstream.go

```go
package model

import "time"

type Upstream struct {
	ID                int64     `json:"id" gorm:"primaryKey;autoIncrement"`
	Name              string    `json:"upstream_name" gorm:"column:upstream_name;type:varchar(255);not null"`
	Desc              string    `json:"upstream_descr" gorm:"column:upstream_descr;type:varchar(512)"`
	LBGroupID         int64     `json:"lb_group_id" gorm:"not null;index"`
	Status            int8      `json:"upstream_status" gorm:"column:upstream_status;default:1"`
	VersionID         int       `json:"version_id" gorm:"default:1"`
	Type              string    `json:"type" gorm:"type:varchar(20);default:roundrobin"`
	HashOn            string    `json:"hash_on,omitempty" gorm:"type:varchar(30)"`
	Key               string    `json:"key,omitempty" gorm:"type:varchar(100)"`
	DiscoveryType     string    `json:"discovery_type" gorm:"type:varchar(20);default:nodes"`
	ServiceName       string    `json:"service_name,omitempty" gorm:"type:varchar(255)"`
	Scheme            string    `json:"scheme" gorm:"type:varchar(10);default:http"`
	Retries           int       `json:"retries" gorm:"default:0"`
	RetryTimeout      float64   `json:"retry_timeout" gorm:"default:0"`
	ConnectTimeout    float64   `json:"connect_timeout" gorm:"default:180"`
	SendTimeout       float64   `json:"send_timeout" gorm:"default:180"`
	ReadTimeout       float64   `json:"read_timeout" gorm:"default:180"`
	KeepalivePoolSize int       `json:"keepalive_pool_size" gorm:"default:320"`
	KeepalivePoolIdle int       `json:"keepalive_pool_idle_timeout" gorm:"default:180"`
	KeepalivePoolReqs int       `json:"keepalive_pool_requests" gorm:"default:1000"`
	TLSEnabled        bool      `json:"tls_enabled" gorm:"default:false"`
	TLSClientCert     string    `json:"tls_client_cert,omitempty" gorm:"type:text"`
	TLSClientKey      string    `json:"tls_client_key,omitempty" gorm:"type:text"`
	HealthCheckJSON   string    `json:"-" gorm:"column:health_check_config;type:text"`
	CreatorName       string    `json:"creator_name" gorm:"type:varchar(100)"`
	InsertTime        time.Time `json:"insert_time" gorm:"autoCreateTime"`
	LastUpdateTime    time.Time `json:"last_update_time" gorm:"autoUpdateTime"`

	Nodes []UpstreamNode `json:"nodes" gorm:"-"` // 非数据库字段，API 返回时附带
}

func (Upstream) TableName() string { return "upstreams" }

type UpstreamNode struct {
	ID         int64  `json:"id" gorm:"primaryKey;autoIncrement"`
	UpstreamID int64  `json:"upstream_id" gorm:"not null;index"`
	Host       string `json:"host" gorm:"type:varchar(255);not null"`
	Port       int    `json:"port" gorm:"not null"`
	Weight     int    `json:"weight" gorm:"default:100"`
}

func (UpstreamNode) TableName() string { return "upstream_nodes" }

const (
	UpstreamStatusNormal     = 1
	UpstreamStatusPendingAdd = 2
	UpstreamStatusPendingDel = 3
	UpstreamStatusPendingUpd = 4
	UpstreamStatusPublishing = 5
	UpstreamStatusFailed     = 6
)
```

<!-- SPLIT_MARKER_2 -->

### 6.3 model/route.go

```go
package model

import "time"

type Route struct {
	ID             int64     `json:"id" gorm:"primaryKey;autoIncrement"`
	Name           string    `json:"name" gorm:"type:varchar(255);not null"`
	Desc           string    `json:"desc" gorm:"type:varchar(512)"`
	LBGroupID      int64     `json:"lb_group_id" gorm:"not null;index"`
	UpstreamID     int64     `json:"upstream_id" gorm:"default:0"`
	Status         int8      `json:"route_status" gorm:"column:route_status;default:1"`
	IsOnline       bool      `json:"is_online" gorm:"default:false"`
	VersionID      int       `json:"version_id" gorm:"default:1"`
	Priority       int       `json:"priority" gorm:"default:0"`
	URIs           string    `json:"uris" gorm:"type:text"`
	Hosts          string    `json:"hosts" gorm:"type:text"`
	Methods        string    `json:"methods" gorm:"type:varchar(255)"`
	Vars           string    `json:"vars" gorm:"type:text"`
	PluginsJSON    string    `json:"-" gorm:"column:plugins;type:text"`
	CreatorName    string    `json:"creator_name" gorm:"type:varchar(100)"`
	InsertTime     time.Time `json:"insert_time" gorm:"autoCreateTime"`
	LastUpdateTime time.Time `json:"last_update_time" gorm:"autoUpdateTime"`
}

func (Route) TableName() string { return "routes" }

type RouteVersion struct {
	ID         int64     `json:"id" gorm:"primaryKey;autoIncrement"`
	RouteID    int64     `json:"route_id" gorm:"not null;index"`
	VersionID  int       `json:"version_id" gorm:"not null"`
	Snapshot   string    `json:"snapshot" gorm:"type:text;not null"`
	Operator   string    `json:"operator" gorm:"type:varchar(100)"`
	InsertTime time.Time `json:"insert_time" gorm:"autoCreateTime"`
}

func (RouteVersion) TableName() string { return "route_versions" }

const (
	RouteStatusNormal     = 1
	RouteStatusPendingAdd = 2
	RouteStatusPendingDel = 3
	RouteStatusPendingUpd = 4
	RouteStatusPublishing = 5
	RouteStatusFailed     = 6
)
```

### 6.4 model/migration.go

```go
package model

import "time"

type MigrationTask struct {
	ID             int64     `json:"id" gorm:"primaryKey;autoIncrement"`
	Name           string    `json:"name" gorm:"type:varchar(255);not null"`
	LBGroupID      int64     `json:"lb_group_id" gorm:"not null;index"`
	SourceCluster  string    `json:"source_cluster" gorm:"type:varchar(255);not null"`
	TargetCluster  string    `json:"target_cluster" gorm:"type:varchar(255);not null"`
	RouteIDs       string    `json:"route_ids" gorm:"type:text"`
	Status         int8      `json:"status" gorm:"default:1"`
	CreatorName    string    `json:"creator_name" gorm:"type:varchar(100)"`
	InsertTime     time.Time `json:"insert_time" gorm:"autoCreateTime"`
	LastUpdateTime time.Time `json:"last_update_time" gorm:"autoUpdateTime"`
}

func (MigrationTask) TableName() string { return "migration_tasks" }

type MigrationOperation struct {
	ID         int64     `json:"id" gorm:"primaryKey;autoIncrement"`
	TaskID     int64     `json:"task_id" gorm:"not null;index"`
	Action     string    `json:"action" gorm:"type:varchar(50);not null"`
	Status     string    `json:"status" gorm:"type:varchar(20);not null"`
	Detail     string    `json:"detail" gorm:"type:text"`
	Operator   string    `json:"operator" gorm:"type:varchar(100)"`
	InsertTime time.Time `json:"insert_time" gorm:"autoCreateTime"`
}

func (MigrationOperation) TableName() string { return "migration_operations" }

const (
	MigrationStatusPending    int8 = 1
	MigrationStatusMigrating  int8 = 2
	MigrationStatusSwitched   int8 = 3
	MigrationStatusCleared    int8 = 4
	MigrationStatusRolledBack int8 = 5
	MigrationStatusFailed     int8 = 6
)
```

### 6.5 model/audit.go

```go
package model

import "time"

type AuditLog struct {
	ID         int64     `json:"id" gorm:"primaryKey;autoIncrement"`
	Username   string    `json:"username" gorm:"type:varchar(100);index"`
	Method     string    `json:"method" gorm:"type:varchar(10);not null"`
	Path       string    `json:"path" gorm:"type:varchar(512);not null"`
	IP         string    `json:"ip" gorm:"type:varchar(50)"`
	InsertTime time.Time `json:"insert_time" gorm:"autoCreateTime"`
}

func (AuditLog) TableName() string { return "audit_logs" }
```

<!-- SPLIT_MARKER_3 -->

## 7. internal/apisix/client.go

```go
package apisix

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"time"
)

type Client struct {
	baseURL    string
	adminKey   string
	httpClient *http.Client
}

func NewClient(baseURL, adminKey string) *Client  // httpClient Timeout=10s

// --- Upstream Structs ---

type UpstreamNode struct {
	Host   string `json:"host"`
	Port   int    `json:"port"`
	Weight int    `json:"weight"`
}

type HealthCheck struct {
	Active  *ActiveHealthCheck  `json:"active,omitempty"`
	Passive *PassiveHealthCheck `json:"passive,omitempty"`
}

type ActiveHealthCheck struct {
	Type        string          `json:"type"`
	Timeout     float64         `json:"timeout"`
	Concurrency int             `json:"concurrency"`
	Host        string          `json:"host,omitempty"`
	Port        int             `json:"port,omitempty"`
	HTTPPath    string          `json:"http_path,omitempty"`
	Healthy     HealthyConfig   `json:"healthy"`
	Unhealthy   UnhealthyConfig `json:"unhealthy"`
}

type PassiveHealthCheck struct {
	Type      string          `json:"type"`
	Healthy   HealthyConfig   `json:"healthy"`
	Unhealthy UnhealthyConfig `json:"unhealthy"`
}

type HealthyConfig struct {
	Interval     int   `json:"interval"`
	Successes    int   `json:"successes"`
	HTTPStatuses []int `json:"http_statuses"`
}

type UnhealthyConfig struct {
	Interval     int   `json:"interval"`
	Timeouts     int   `json:"timeouts"`
	HTTPFailures int   `json:"http_failures"`
	TCPFailures  int   `json:"tcp_failures"`
	HTTPStatuses []int `json:"http_statuses"`
}

type UpstreamConfig struct {
	Name          string         `json:"name"`
	Type          string         `json:"type"`
	Nodes         map[string]int `json:"nodes,omitempty"`
	Scheme        string         `json:"scheme"`
	Retries       int            `json:"retries,omitempty"`
	Timeout       *TimeoutConfig `json:"timeout,omitempty"`
	Checks        *HealthCheck   `json:"checks,omitempty"`
	HashOn        string         `json:"hash_on,omitempty"`
	Key           string         `json:"key,omitempty"`
	DiscoveryType string         `json:"discovery_type,omitempty"`
	ServiceName   string         `json:"service_name,omitempty"`
}

type TimeoutConfig struct {
	Connect float64 `json:"connect"`
	Send    float64 `json:"send"`
	Read    float64 `json:"read"`
}

// --- Route Structs ---

type RouteConfig struct {
	Name       string      `json:"name"`
	URI        string      `json:"uri,omitempty"`
	URIs       []string    `json:"uris,omitempty"`
	Hosts      []string    `json:"hosts,omitempty"`
	Methods    []string    `json:"methods,omitempty"`
	UpstreamID string      `json:"upstream_id,omitempty"`
	Priority   int         `json:"priority"`
	Status     int         `json:"status"`
	Plugins    interface{} `json:"plugins,omitempty"`
}

// --- SSL Structs ---

type SSLConfig struct {
	Cert string   `json:"cert"`
	Key  string   `json:"key"`
	SNIs []string `json:"snis"`
}

// --- Public Methods ---
func (c *Client) CreateOrUpdateUpstream(id string, cfg *UpstreamConfig) error  // PUT /apisix/admin/upstreams/{id}
func (c *Client) DeleteUpstream(id string) error                               // DELETE /apisix/admin/upstreams/{id}
func (c *Client) CreateOrUpdateRoute(id string, cfg *RouteConfig) error        // PUT /apisix/admin/routes/{id}
func (c *Client) DeleteRoute(id string) error                                  // DELETE /apisix/admin/routes/{id}
func (c *Client) CreateOrUpdateSSL(id string, cfg *SSLConfig) error            // PUT /apisix/admin/ssls/{id}
func (c *Client) DeleteSSL(id string) error                                    // DELETE /apisix/admin/ssls/{id}

// --- Private helpers ---
func (c *Client) put(path string, body interface{}) error    // json.Marshal → http.NewRequest PUT → X-API-KEY header → Do → check status >= 300
func (c *Client) delete(path string) error                   // http.NewRequest DELETE → X-API-KEY header → Do → check status >= 300
```

<!-- SPLIT_MARKER_4 -->

## 8. internal/store （所有 store 文件）

> **通用模式**：每个 store 是 `struct{ db *gorm.DB }` + `NewXxxStore(db *gorm.DB) *XxxStore` 构造函数。List 方法返回 `([]model.Xxx, int64, error)`，分页公式 `offset = (page-1)*pageSize`，排序 `Order("id DESC")`。

### 8.1 store/certificate.go

```go
package store

import (
	"lb-admin-go/internal/model"
	"gorm.io/gorm"
)

type CertificateStore struct{ db *gorm.DB }
func NewCertificateStore(db *gorm.DB) *CertificateStore

func (s *CertificateStore) List(page, pageSize int, name string) ([]model.Certificate, int64, error)
// name != "" 时: Where("cert_name LIKE ?", "%"+name+"%")

func (s *CertificateStore) GetByID(id int64) (*model.Certificate, error)  // db.First(&cert, id)
func (s *CertificateStore) Create(cert *model.Certificate) error          // db.Create(cert)
func (s *CertificateStore) Update(cert *model.Certificate) error          // db.Save(cert)
func (s *CertificateStore) Delete(id int64) error                         // db.Delete(&model.Certificate{}, id)
```

### 8.2 store/upstream.go

```go
package store

import (
	"lb-admin-go/internal/model"
	"gorm.io/gorm"
)

type UpstreamStore struct{ db *gorm.DB }
func NewUpstreamStore(db *gorm.DB) *UpstreamStore

func (s *UpstreamStore) List(page, pageSize int, lbGroupID int64) ([]model.Upstream, int64, error)
// lbGroupID > 0 时加 Where; 查完后 for 循环加载每个 upstream 的 Nodes

func (s *UpstreamStore) GetByID(id int64) (*model.Upstream, error)
// db.First + 加载 Nodes: db.Where("upstream_id = ?", ups.ID).Find(&ups.Nodes)

// Create 事务：创建 upstream → 设置 nodes[i].UpstreamID → 批量创建 nodes → ups.Nodes = nodes
func (s *UpstreamStore) Create(ups *model.Upstream, nodes []model.UpstreamNode) error

// Update 事务：Save(ups) → Delete 旧 nodes → 重置 nodes[i].ID=0 → 批量创建 nodes → ups.Nodes = nodes
func (s *UpstreamStore) Update(ups *model.Upstream, nodes []model.UpstreamNode) error

// Delete 事务：先删 nodes → 再删 upstream
func (s *UpstreamStore) Delete(id int64) error
```

### 8.3 store/route.go

```go
package store

import (
	"encoding/json"
	"lb-admin-go/internal/model"
	"gorm.io/gorm"
)

type RouteStore struct{ db *gorm.DB }
func NewRouteStore(db *gorm.DB) *RouteStore

func (s *RouteStore) List(page, pageSize int, lbGroupID int64) ([]model.Route, int64, error)
// lbGroupID > 0 时加 Where

func (s *RouteStore) GetByID(id int64) (*model.Route, error)  // db.First

// Create 事务：Create(route) → saveVersion(tx, route, route.CreatorName)
func (s *RouteStore) Create(route *model.Route) error

// Update 事务：Save(route) → saveVersion(tx, route, operator)
func (s *RouteStore) Update(route *model.Route, operator string) error

func (s *RouteStore) Delete(id int64) error  // db.Delete

func (s *RouteStore) ListVersions(routeID int64) ([]model.RouteVersion, error)
// Where("route_id = ?").Order("version_id DESC").Find

func (s *RouteStore) GetVersion(routeID int64, versionID int) (*model.RouteVersion, error)
// Where("route_id = ? AND version_id = ?").First

// saveVersion 私有方法 — json.Marshal(route) → 创建 RouteVersion{RouteID, VersionID, Snapshot, Operator}
func (s *RouteStore) saveVersion(tx *gorm.DB, route *model.Route, operator string) error
```

### 8.4 store/migration.go

```go
package store

import (
	"lb-admin-go/internal/model"
	"gorm.io/gorm"
)

type MigrationStore struct{ db *gorm.DB }
func NewMigrationStore(db *gorm.DB) *MigrationStore

func (s *MigrationStore) Create(task *model.MigrationTask) error
func (s *MigrationStore) GetByID(id int64) (*model.MigrationTask, error)
func (s *MigrationStore) UpdateStatus(id int64, status int8) error  // .Update("status", status)
func (s *MigrationStore) List(page, pageSize int, lbGroupID int64) ([]model.MigrationTask, int64, error)
func (s *MigrationStore) AddOperation(op *model.MigrationOperation) error
func (s *MigrationStore) ListOperations(taskID int64) ([]model.MigrationOperation, error)  // Order("id ASC")
```

<!-- SPLIT_MARKER_5 -->

## 9. internal/service （所有 service 文件）

### 9.1 service/certificate.go

```go
package service

import (
	"crypto/x509"
	"encoding/pem"
	"errors"
	"lb-admin-go/internal/model"
	"lb-admin-go/internal/store"
	"strings"
	"time"
)

type CertificateService struct{ store *store.CertificateStore }
func NewCertificateService(s *store.CertificateStore) *CertificateService

func (s *CertificateService) List(page, pageSize int, name string) ([]model.Certificate, int64, error)
func (s *CertificateService) GetByID(id int64) (*model.Certificate, error)

// Create: parsePEM → 构造 Certificate → store.Create
func (s *CertificateService) Create(certName, certPem, certKey, creator string) (*model.Certificate, error)

// Update: GetByID → 覆盖字段 → 若 certPem != "" 则 parsePEM → store.Update
func (s *CertificateService) Update(id int64, certName, certPem, certKey string) (*model.Certificate, error)

func (s *CertificateService) Delete(id int64) error

// parsePEM 解析 PEM: pem.Decode → x509.ParseCertificate → 提取 DNSNames (逗号拼接) 或 CommonName → 返回 (sni, &NotAfter, nil)
func parsePEM(certPem string) (string, *time.Time, error)
```

### 9.2 service/upstream.go

```go
package service

import (
	"errors"
	"fmt"
	"lb-admin-go/internal/apisix"
	"lb-admin-go/internal/model"
	"lb-admin-go/internal/store"
)

type UpstreamService struct {
	store        *store.UpstreamStore
	apisixClient *apisix.Client
}
func NewUpstreamService(s *store.UpstreamStore, ac *apisix.Client) *UpstreamService

type CreateUpstreamReq struct {
	Name           string               `json:"name" binding:"required"`
	Desc           string               `json:"desc"`
	LBGroupID      int64                `json:"lb_group_id" binding:"required"`
	Type           string               `json:"type" binding:"required"`
	HashOn         string               `json:"hash_on"`
	Key            string               `json:"key"`
	DiscoveryType  string               `json:"discovery_type"`
	ServiceName    string               `json:"service_name"`
	Scheme         string               `json:"scheme"`
	Retries        int                  `json:"retries"`
	RetryTimeout   float64              `json:"retry_timeout"`
	ConnectTimeout float64              `json:"connect_timeout"`
	SendTimeout    float64              `json:"send_timeout"`
	ReadTimeout    float64              `json:"read_timeout"`
	TLSEnabled     bool                 `json:"tls_enabled"`
	TLSClientCert  string               `json:"tls_client_cert"`
	TLSClientKey   string               `json:"tls_client_key"`
	Nodes          []model.UpstreamNode `json:"nodes"`
}

func (s *UpstreamService) List(page, pageSize int, lbGroupID int64) ([]model.Upstream, int64, error)
func (s *UpstreamService) GetByID(id int64) (*model.Upstream, error)

// Create: 校验LB算法(isValidLBType) → chash需hash_on/key → nodes模式需≥1节点 → 权重1-100 → 构造Upstream(Status=PendingAdd) → store.Create
func (s *UpstreamService) Create(req *CreateUpstreamReq, creator string) (*model.Upstream, error)

// Update: GetByID → 校验 → 覆盖字段 → Status=PendingUpd → VersionID++ → store.Update
func (s *UpstreamService) Update(id int64, req *CreateUpstreamReq) (*model.Upstream, error)

func (s *UpstreamService) Delete(id int64) error

// Publish: GetByID → 构造nodes map["host:port"]=weight → 组装UpstreamConfig(含Timeout) → apisixClient.CreateOrUpdateUpstream(fmt.Sprintf("%d", id))
func (s *UpstreamService) Publish(id int64) error

// 私有辅助
func isValidLBType(t string) bool        // "roundrobin","chash","ewma","least_conn"
func defaultFloat(v, d float64) float64  // v <= 0 返回 d
```

<!-- SPLIT_MARKER_6 -->

### 9.3 service/route.go

```go
package service

import (
	"encoding/json"
	"errors"
	"fmt"
	"strings"
	"lb-admin-go/internal/apisix"
	"lb-admin-go/internal/model"
	"lb-admin-go/internal/store"
)

type RouteService struct {
	store        *store.RouteStore
	apisixClient *apisix.Client
}
func NewRouteService(s *store.RouteStore, ac *apisix.Client) *RouteService

type CreateRouteReq struct {
	Name       string                            `json:"name" binding:"required"`
	Desc       string                            `json:"desc"`
	LBGroupID  int64                             `json:"lb_group_id" binding:"required"`
	UpstreamID int64                             `json:"upstream_id"`
	Priority   int                               `json:"priority"`
	URIs       []string                          `json:"uris" binding:"required"`
	Hosts      []string                          `json:"hosts"`
	Methods    []string                          `json:"methods"`
	Vars       [][]interface{}                   `json:"vars"`
	Plugins    map[string]map[string]interface{} `json:"plugins"`
}

func (s *RouteService) List(page, pageSize int, lbGroupID int64) ([]model.Route, int64, error)
func (s *RouteService) GetByID(id int64) (*model.Route, error)

// Create: 校验 URIs非空 → validateAndBuildPlugins → 构造Route(Status=PendingAdd, VersionID=1, Methods=strings.Join(",")) → store.Create
func (s *RouteService) Create(req *CreateRouteReq, creator string) (*model.Route, error)

// Update: GetByID → 校验 → 覆盖字段 → Status=PendingUpd, VersionID++ → store.Update(route, operator)
func (s *RouteService) Update(id int64, req *CreateRouteReq, operator string) (*model.Route, error)

func (s *RouteService) Delete(id int64) error

// Publish: GetByID → json.Unmarshal(PluginsJSON→plugins, URIs→uris, Hosts→hosts) → Methods用strings.Split(",") → 组装RouteConfig(Status=1) → apisixClient.CreateOrUpdateRoute
func (s *RouteService) Publish(id int64) error

func (s *RouteService) ListVersions(routeID int64) ([]model.RouteVersion, error)
func (s *RouteService) GetVersion(routeID int64, versionID int) (*model.RouteVersion, error)

// validateAndBuildPlugins: 遍历plugins → PluginRegistry查找 → plugin.Validate → plugin.BuildConfig → json.Marshal result
func (s *RouteService) validateAndBuildPlugins(plugins map[string]map[string]interface{}) (string, error)

// toJSON: json.Marshal → "null" 替换为 ""
func toJSON(v interface{}) string
```

### 9.4 service/migration.go

```go
package service

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"strings"
	"lb-admin-go/internal/apisix"
	"lb-admin-go/internal/model"
	"lb-admin-go/internal/store"
	"golang.org/x/sync/errgroup"
)

type MigrationService struct {
	store      *store.MigrationStore
	routeStore *store.RouteStore
}
func NewMigrationService(s *store.MigrationStore, rs *store.RouteStore) *MigrationService

type CreateMigrationReq struct {
	Name          string  `json:"name" binding:"required"`
	LBGroupID     int64   `json:"lb_group_id" binding:"required"`
	SourceCluster string  `json:"source_cluster" binding:"required"`
	TargetCluster string  `json:"target_cluster" binding:"required"`
	RouteIDs      []int64 `json:"route_ids" binding:"required"`
}

type ClusterConfig struct {
	AdminURL string `json:"admin_url" binding:"required"`
	AdminKey string `json:"admin_key" binding:"required"`
}

type ExecuteMigrationReq struct {
	TargetConfig ClusterConfig `json:"target_config" binding:"required"`
}

func (s *MigrationService) List(page, pageSize int, lbGroupID int64) ([]model.MigrationTask, int64, error)
func (s *MigrationService) GetByID(id int64) (*model.MigrationTask, error)

// Create: 校验route_ids非空 + source≠target → json.Marshal(RouteIDs) → 构造Task(Status=Pending) → store.Create
func (s *MigrationService) Create(req *CreateMigrationReq, creator string) (*model.MigrationTask, error)

// Migrate: 状态必须=Pending → 解析routeIDs → NewClient(target) → errgroup并发pushRouteToCluster
//   成功: UpdateStatus(Migrating) + addOperation("migrate","success")
//   失败: UpdateStatus(Failed) + addOperation("migrate","failed")
func (s *MigrationService) Migrate(taskID int64, targetCfg ClusterConfig, operator string) error

// Switch: 状态必须=Migrating → NewClient(source) → errgroup并发DeleteRoute
//   成功: UpdateStatus(Switched) + addOperation("switch","success")
//   失败: UpdateStatus(Failed) + addOperation("switch","failed")
func (s *MigrationService) Switch(taskID int64, sourceCfg ClusterConfig, operator string) error

// Rollback: 状态必须=Migrating或Switched → NewClient(source) → errgroup并发pushRouteToCluster
//   成功: UpdateStatus(RolledBack) + addOperation("rollback","success")
//   失败: 不改Status(允许重试) + addOperation("rollback","failed")
func (s *MigrationService) Rollback(taskID int64, sourceCfg ClusterConfig, operator string) error

func (s *MigrationService) ListOperations(taskID int64) ([]model.MigrationOperation, error)

// pushRouteToCluster: routeStore.GetByID → 解析PluginsJSON/URIs/Hosts/Methods → 组装RouteConfig → client.CreateOrUpdateRoute
func (s *MigrationService) pushRouteToCluster(client *apisix.Client, routeID int64) error

// addOperation: store.AddOperation(&MigrationOperation{TaskID, Action, Status, Detail, Operator})
func (s *MigrationService) addOperation(taskID int64, action, status, detail, operator string)
```

**errgroup 使用模式**（Migrate/Switch/Rollback 共用）：
```go
g, ctx := errgroup.WithContext(context.Background())
for _, rid := range routeIDs {
    rid := rid // capture
    g.Go(func() error {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
        }
        return /* 具体操作 */
    })
}
if err := g.Wait(); err != nil { /* 失败处理 */ }
```

<!-- SPLIT_MARKER_7 -->

### 9.5 service/plugin.go

```go
package service

import "fmt"

// Plugin 接口 — 策略模式
type Plugin interface {
	Name() string
	Validate(cfg map[string]interface{}) error
	BuildConfig(cfg map[string]interface{}) interface{}
}

// --- CORSPlugin ---
type CORSPlugin struct{}
func (p *CORSPlugin) Name() string { return "cors" }
func (p *CORSPlugin) Validate(cfg map[string]interface{}) error { return nil }
func (p *CORSPlugin) BuildConfig(cfg map[string]interface{}) interface{}
// 默认 allow_origins:"*", allow_methods:"**", allow_headers:"*", max_age:3600 → 再用 cfg 覆盖

// --- LimitCountPlugin ---
type LimitCountPlugin struct{}
func (p *LimitCountPlugin) Name() string { return "limit-count" }
func (p *LimitCountPlugin) Validate(cfg map[string]interface{}) error
// 必须有 count(>0) 和 time_window(>0)
func (p *LimitCountPlugin) BuildConfig(cfg map[string]interface{}) interface{} { return cfg }

// --- IPRestrictionPlugin ---
type IPRestrictionPlugin struct{}
func (p *IPRestrictionPlugin) Name() string { return "ip-restriction" }
func (p *IPRestrictionPlugin) Validate(cfg map[string]interface{}) error
// whitelist 或 blacklist 至少填一个
func (p *IPRestrictionPlugin) BuildConfig(cfg map[string]interface{}) interface{} { return cfg }

// --- ProxyRewritePlugin ---
type ProxyRewritePlugin struct{}
func (p *ProxyRewritePlugin) Name() string { return "proxy-rewrite" }
func (p *ProxyRewritePlugin) Validate(cfg map[string]interface{}) error { return nil }
func (p *ProxyRewritePlugin) BuildConfig(cfg map[string]interface{}) interface{} { return cfg }

// PluginRegistry 注册表
var PluginRegistry = map[string]Plugin{
	"cors":           &CORSPlugin{},
	"limit-count":    &LimitCountPlugin{},
	"ip-restriction": &IPRestrictionPlugin{},
	"proxy-rewrite":  &ProxyRewritePlugin{},
}

func errPluginField(plugin, msg string) error  // fmt.Errorf("插件 %s 配置错误: %s", plugin, msg)

// toInt: switch v.(type) { case float64, int, int64 → int; default → 0 }
func toInt(v interface{}) int
```

## 10. internal/handler （所有 handler 文件）

> **通用模式**：每个 handler 是 `struct{ svc *service.XxxService }` + `NewXxxHandler` + `RegisterRoutes(*gin.RouterGroup)` 注册子路由组。解析 ID 用 `strconv.ParseInt(c.Param("id"), 10, 64)`，分页参数用 `c.DefaultQuery("page", "1")`。成功调 `response.Success/SuccessList`，失败调 `response.Error`。

### 10.1 handler/certificate.go

```go
package handler

import (
	"lb-admin-go/internal/middleware"
	"lb-admin-go/internal/service"
	"lb-admin-go/pkg/response"
	"strconv"
	"github.com/gin-gonic/gin"
)

type CertificateHandler struct{ svc *service.CertificateService }
func NewCertificateHandler(svc *service.CertificateService) *CertificateHandler

func (h *CertificateHandler) RegisterRoutes(r *gin.RouterGroup)
// r.Group("/certificates"): GET "" | GET "/:id" | POST "" | PATCH "/:id" | DELETE "/:id"

// 请求体（私有 struct 定义在 handler 内）
type createCertReq struct {
	CertName string `json:"cert_name" binding:"required"`
	CertPem  string `json:"cert_pem" binding:"required"`
	CertKey  string `json:"cert_key" binding:"required"`
}
type updateCertReq struct {
	CertName string `json:"cert_name"`
	CertPem  string `json:"cert_pem"`
	CertKey  string `json:"cert_key"`
}

func (h *CertificateHandler) List(c *gin.Context)    // query: page, page_size, name
func (h *CertificateHandler) GetByID(c *gin.Context)
func (h *CertificateHandler) Create(c *gin.Context)  // svc.Create(req.CertName, req.CertPem, req.CertKey, middleware.CurrentUser(c))
func (h *CertificateHandler) Update(c *gin.Context)  // svc.Update(id, req.CertName, req.CertPem, req.CertKey)
func (h *CertificateHandler) Delete(c *gin.Context)
```

### 10.2 handler/upstream.go

```go
type UpstreamHandler struct{ svc *service.UpstreamService }
func NewUpstreamHandler(svc *service.UpstreamService) *UpstreamHandler

func (h *UpstreamHandler) RegisterRoutes(r *gin.RouterGroup)
// r.Group("/upstreams"): GET "" | GET "/:id" | POST "" | PUT "/:id" | DELETE "/:id" | POST "/:id/publish"

func (h *UpstreamHandler) List(c *gin.Context)     // query: page, page_size, lb_group_id
func (h *UpstreamHandler) GetByID(c *gin.Context)
func (h *UpstreamHandler) Create(c *gin.Context)   // 绑定 service.CreateUpstreamReq, 传 middleware.CurrentUser(c)
func (h *UpstreamHandler) Update(c *gin.Context)   // 绑定 service.CreateUpstreamReq (复用)
func (h *UpstreamHandler) Delete(c *gin.Context)
func (h *UpstreamHandler) Publish(c *gin.Context)  // svc.Publish(id)
```

### 10.3 handler/route.go

```go
type RouteHandler struct{ svc *service.RouteService }
func NewRouteHandler(svc *service.RouteService) *RouteHandler

func (h *RouteHandler) RegisterRoutes(r *gin.RouterGroup)
// r.Group("/routes"): GET "" | GET "/:id" | POST "" | PUT "/:id" | DELETE "/:id" | POST "/:id/publish" | GET "/:id/versions" | GET "/:id/versions/:vid"

func (h *RouteHandler) List(c *gin.Context)         // query: page, page_size, lb_group_id
func (h *RouteHandler) GetByID(c *gin.Context)
func (h *RouteHandler) Create(c *gin.Context)       // 绑定 service.CreateRouteReq, 传 middleware.CurrentUser(c)
func (h *RouteHandler) Update(c *gin.Context)       // 绑定 service.CreateRouteReq (复用), 传 middleware.CurrentUser(c)
func (h *RouteHandler) Delete(c *gin.Context)
func (h *RouteHandler) Publish(c *gin.Context)
func (h *RouteHandler) ListVersions(c *gin.Context)
func (h *RouteHandler) GetVersion(c *gin.Context)   // c.Param("vid") → strconv.Atoi
```

### 10.4 handler/migration.go

```go
type MigrationHandler struct{ svc *service.MigrationService }
func NewMigrationHandler(svc *service.MigrationService) *MigrationHandler

func (h *MigrationHandler) RegisterRoutes(r *gin.RouterGroup)
// r.Group("/migrations"): GET "" | GET "/:id" | POST "" | POST "/:id/migrate" | POST "/:id/switch" | POST "/:id/rollback" | GET "/:id/operations"

func (h *MigrationHandler) List(c *gin.Context)
func (h *MigrationHandler) GetByID(c *gin.Context)
func (h *MigrationHandler) Create(c *gin.Context)         // 绑定 service.CreateMigrationReq
func (h *MigrationHandler) Migrate(c *gin.Context)        // 绑定 service.ExecuteMigrationReq → svc.Migrate(id, req.TargetConfig, user)
func (h *MigrationHandler) Switch(c *gin.Context)         // 绑定匿名 struct{SourceConfig ClusterConfig} → svc.Switch(id, req.SourceConfig, user)
func (h *MigrationHandler) Rollback(c *gin.Context)       // 同 Switch 格式
func (h *MigrationHandler) ListOperations(c *gin.Context)
```

<!-- SPLIT_MARKER_8 -->

## 11. internal/middleware

### 11.1 middleware/logger.go

```go
package middleware

import (
	"time"
	"github.com/gin-gonic/gin"
	"go.uber.org/zap"
)

// Logger 请求日志中间件
func Logger(logger *zap.Logger) gin.HandlerFunc
// 记录: method, path, status, latency(Duration), ip

// Recovery panic 恢复中间件
func Recovery(logger *zap.Logger) gin.HandlerFunc
// gin.CustomRecovery → logger.Error("panic recovered") → AbortWithStatusJSON 500 {code:"500", msg:["服务器内部错误"], info:nil}
```

### 11.2 middleware/auth.go

```go
package middleware

import (
	"net/http"
	"strings"
	"github.com/gin-gonic/gin"
	"github.com/golang-jwt/jwt/v5"
)

// Auth JWT 认证中间件
func Auth(secret string) gin.HandlerFunc
// 1. 获取 Authorization header → 缺失则 AbortWithStatusJSON 401
// 2. SplitN(" ", 2) → 验证 parts[0]=="Bearer"
// 3. jwt.Parse(parts[1], keyFunc) — keyFunc 检查 t.Method.(*jwt.SigningMethodHMAC)，返回 []byte(secret)
// 4. 验证 token.Valid → 提取 MapClaims["username"] → c.Set("username", username) → c.Next()
// 失败响应格式: {code:"401", msg:[错误信息], info:nil}

// CurrentUser 从 gin.Context 获取当前用户名
func CurrentUser(c *gin.Context) string  // c.GetString("username")
```

### 11.3 middleware/audit.go

```go
package middleware

import (
	"lb-admin-go/internal/model"
	"github.com/gin-gonic/gin"
	"gorm.io/gorm"
)

// Audit 操作审计中间件 — c.Next() 后异步记录写操作
func Audit(db *gorm.DB) gin.HandlerFunc
// c.Next() → 跳过 GET/HEAD/OPTIONS → 构造 AuditLog{Username, Method, Path, IP} → go db.Create(log)
```

## 12. cmd/server/main.go

```go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"lb-admin-go/internal/apisix"
	"lb-admin-go/internal/config"
	"lb-admin-go/internal/handler"
	"lb-admin-go/internal/middleware"
	"lb-admin-go/internal/model"
	"lb-admin-go/internal/service"
	"lb-admin-go/internal/store"

	_ "lb-admin-go/docs"

	"github.com/gin-gonic/gin"
	swaggerFiles "github.com/swaggo/files"
	ginSwagger "github.com/swaggo/gin-swagger"
	"go.uber.org/zap"
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
)
```

**启动流程（按顺序）**：

1. `config.Load("configs/config.yaml")`
2. `zap.NewProduction()`
3. `gorm.Open(mysql.Open(dsn))` — dsn 格式: `user:pass@tcp(host:port)/dbname?charset=xxx&parseTime=True&loc=Local`
4. `db.AutoMigrate` — 所有 8 个 model struct
5. `apisix.NewClient(cfg.APISIX.AdminURL, cfg.APISIX.AdminKey)`
6. 初始化 4 条链：cert(Store→Service→Handler)，upstream(Store→Service→Handler)，route(Store→Service→Handler)，migration(Store+routeStore→Service→Handler)
7. `gin.SetMode(gin.ReleaseMode)` + `gin.New()`
8. 全局中间件: `middleware.Logger(logger)`, `middleware.Recovery(logger)`
9. `GET /health` → 200 `{"status":"ok"}`
10. `GET /swagger/*any` → ginSwagger.WrapHandler
11. `api := r.Group("/api/v1")` + `api.Use(middleware.Auth, middleware.Audit)`
12. 4 个 handler.RegisterRoutes(api)
13. `http.Server{Addr, Handler: r}` → goroutine `srv.ListenAndServe()`
14. `signal.Notify(quit, SIGINT, SIGTERM)` → `<-quit` → `srv.Shutdown(10s ctx)`

**Swagger 注解**（写在 main 函数上方）：
```
// @title LB-Admin API
// @version 1.0
// @description APISIX 负载均衡管理平台后端 API
// @host localhost:8080
// @BasePath /api/v1
// @securityDefinitions.apikey BearerAuth
// @in header
// @name Authorization
```

## 13. 全局约定 & 代码风格规则

| 约定 | 描述 |
|------|------|
| 包导入顺序 | stdlib → 项目内部包 → 第三方包（gorm, gin, zap 等） |
| 错误返回 | 中文错误消息，如 "证书不存在"、"无效的 ID"、"参数错误: " |
| ID 参数 | 统一 `strconv.ParseInt(c.Param("id"), 10, 64)` |
| 分页默认值 | page=1, page_size=10 |
| 列表排序 | 所有 List 查询 `Order("id DESC")` |
| JSON tag | 与前端字段名一致；GORM column 覆盖仅用于 upstream 的 3 个字段和 route 的 Status/Plugins |
| HTTP method | Certificate 用 PATCH 更新；Upstream/Route 用 PUT 更新 |
| 发布接口 | POST `/:id/publish`（upstream 和 route 都有） |
| 版本管理 | 仅 route 有 versions 子路由 |
| 迁移 action 路由 | POST `/:id/migrate` / `/:id/switch` / `/:id/rollback` |

## 14. 不要生成的内容

- 不需要单元测试文件
- 不需要 Dockerfile / docker-compose
- 不需要 CI/CD 配置
- 不需要 RBAC / 登录注册接口（JWT token 由外部颁发）
- 不需要 Redis 实际使用代码（config 中保留配置即可）
- `docs/` 目录由 `swag init` 生成，只需确保 main.go 有正确的 swagger 注解
