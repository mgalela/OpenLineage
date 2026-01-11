# OpenLineage Golang Replatform Manual

> **Document Version:** 1.0
> **Date:** 2026-01-11
> **Target Audience:** Developers migrating OpenLineage to Golang
> **Prerequisite:** Strong knowledge of Go, familiarity with existing OpenLineage architecture

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Why Golang?](#why-golang)
3. [Migration Strategy](#migration-strategy)
4. [Architecture Mapping](#architecture-mapping)
5. [Go Project Structure](#go-project-structure)
6. [Core Implementation Guide](#core-implementation-guide)
7. [Pattern Translation Guide](#pattern-translation-guide)
8. [Testing Strategy](#testing-strategy)
9. [Performance Considerations](#performance-considerations)
10. [Deployment & Distribution](#deployment--distribution)
11. [Migration Roadmap](#migration-roadmap)
12. [Risk Assessment](#risk-assessment)

---

## Executive Summary

This manual provides comprehensive guidance for re-implementing OpenLineage in Go. The migration aims to:

**Goals:**
- ✅ **Performance:** Achieve 10x throughput improvement over Python, match/exceed Java
- ✅ **Binary Distribution:** Single static binary deployment (no JVM/Python runtime)
- ✅ **Memory Efficiency:** Lower memory footprint (~50MB vs 200MB+ for JVM)
- ✅ **Concurrency:** Native goroutine support for high-throughput scenarios
- ✅ **Cloud-Native:** First-class Kubernetes, serverless, and container support

**Anti-Goals:**
- ❌ **Not a rewrite of integrations:** Spark/Flink integrations remain on JVM
- ❌ **Not abandoning existing clients:** Java/Python clients continue to be supported
- ❌ **Not changing specification:** Full compatibility with OpenLineage spec

**Deliverables:**
1. Go client library (`openlineage-go`)
2. Go server/proxy implementation
3. CLI tools written in Go
4. Migration documentation
5. Performance benchmarks

---

## Why Golang?

### Advantages for OpenLineage

| Feature | Java | Python | **Go** | Notes |
|---------|------|--------|--------|-------|
| **Performance** | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | Go: compiled, no GC pauses |
| **Concurrency** | ⭐⭐⭐ | ⭐ | ⭐⭐⭐⭐⭐ | Goroutines > threads |
| **Binary Size** | ⭐ (JVM) | ⭐⭐ | ⭐⭐⭐⭐⭐ | ~10MB static binary |
| **Startup Time** | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Instant (no JVM warmup) |
| **Memory** | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Low baseline (~10MB) |
| **Deployment** | ⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | No runtime dependencies |
| **Ecosystem** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | Growing cloud-native |

### Use Cases Ideal for Go

1. **High-Throughput Event Collection**
   - Handling 10,000+ events/second
   - Low-latency requirements (< 10ms p99)
   - Batch processing pipelines

2. **Serverless/Edge Deployments**
   - AWS Lambda, Google Cloud Functions
   - Kubernetes sidecar containers
   - Edge computing scenarios

3. **CLI Tools**
   - `openlineage` CLI for event inspection
   - Configuration validators
   - Migration utilities

4. **Proxy/Gateway Services**
   - Event buffering and batching
   - Protocol translation
   - Routing to multiple backends

---

## Migration Strategy

### Phased Approach

#### Phase 1: Core Client Library (Months 1-3)

**Deliverables:**
- [ ] Event model types (generated from spec)
- [ ] HTTP transport
- [ ] Configuration management
- [ ] Basic error handling
- [ ] Unit tests (80% coverage)

**Success Criteria:**
- Can emit RunEvent, DatasetEvent, JobEvent to HTTP backend
- Passes OpenLineage spec validation
- 10MB binary size
- < 5ms emit latency

#### Phase 2: Advanced Transports (Months 3-4)

**Deliverables:**
- [ ] Kafka transport
- [ ] S3/GCS transports
- [ ] Kinesis transport
- [ ] Composite transport
- [ ] Circuit breaker implementation

**Success Criteria:**
- Feature parity with Java client transports
- Concurrent transport support
- Resilience patterns implemented

#### Phase 3: Integration & Tooling (Months 4-6)

**Deliverables:**
- [ ] CLI tool (`openlineage` command)
- [ ] Proxy server implementation
- [ ] Metrics/observability (Prometheus)
- [ ] Integration tests with Marquez
- [ ] Performance benchmarks

**Success Criteria:**
- CLI can validate events, inspect backends
- Proxy handles 10K events/sec
- Full observability stack
- Documentation complete

#### Phase 4: Production Hardening (Months 6-8)

**Deliverables:**
- [ ] Security audit
- [ ] Load testing (100K events/sec)
- [ ] Production deployment guide
- [ ] Migration from Java/Python guide
- [ ] 1.0 release

**Success Criteria:**
- Production-ready
- Used in at least 3 organizations
- Performance benchmarks published
- Zero critical security issues

### Strangler Fig Pattern

**Do NOT do a big-bang rewrite.** Use the Strangler Fig pattern:

```
┌────────────────────────────────────────┐
│  Existing System (Java/Python)         │
│  ┌──────────────────────────────────┐  │
│  │                                  │  │
│  │  Gradually replace components   │  │
│  │  with Go implementations         │  │
│  │                                  │  │
│  │  ┌────────────────────────────┐ │  │
│  │  │  Go Implementation         │ │  │
│  │  │  - Faster                  │ │  │
│  │  │  - Smaller                 │ │  │
│  │  │  - More reliable           │ │  │
│  │  └────────────────────────────┘ │  │
│  │                                  │  │
│  └──────────────────────────────────┘  │
└────────────────────────────────────────┘
```

**Example: HTTP Transport Migration**

1. Implement Go HTTP transport
2. Add feature flag: `OPENLINEAGE_GO_TRANSPORT=true`
3. Run side-by-side with Java transport (dual-write)
4. Compare results, measure performance
5. Gradually increase traffic to Go (10% → 50% → 100%)
6. Deprecate Java transport

---

## Architecture Mapping

### Java/Python → Go Equivalents

| Java/Python | Go Equivalent | Notes |
|-------------|---------------|-------|
| `class OpenLineageClient` | `type Client struct` | Struct + methods |
| `interface Transport` | `type Transport interface` | Same concept |
| `@Builder` (Lombok) | Functional options pattern | `WithTimeout(5)` |
| `Optional<T>` | `*T` (pointer) | `nil` = absent |
| `List<T>` | `[]T` | Slices |
| `Map<K,V>` | `map[K]V` | Built-in |
| `Stream.map()` | `for range` + append | No streams |
| `try-catch` | `if err != nil` | Explicit errors |
| `@Value` (immutable) | No built-in | Convention |
| `Jackson` (JSON) | `encoding/json` | Built-in |
| `slf4j` (logging) | `slog` (Go 1.21+) | Structured logging |
| `Micrometer` (metrics) | `prometheus/client_golang` | Standard |
| Threads | Goroutines | Lightweight |
| `synchronized` | `sync.Mutex` | Explicit locks |
| `CompletableFuture` | Goroutines + channels | Different paradigm |

### Design Pattern Translations

#### 1. Builder Pattern → Functional Options

**Java:**
```java
OpenLineageClient client = OpenLineageClient.builder()
    .transport(httpTransport)
    .timeout(Duration.ofSeconds(5))
    .circuitBreaker(circuitBreaker)
    .build();
```

**Go:**
```go
client := openlineage.NewClient(
    openlineage.WithTransport(httpTransport),
    openlineage.WithTimeout(5 * time.Second),
    openlineage.WithCircuitBreaker(circuitBreaker),
)

// Implementation
type ClientOption func(*Client)

func WithTransport(t Transport) ClientOption {
    return func(c *Client) {
        c.transport = t
    }
}

func WithTimeout(d time.Duration) ClientOption {
    return func(c *Client) {
        c.timeout = d
    }
}

func NewClient(opts ...ClientOption) *Client {
    c := &Client{
        timeout: 5 * time.Second, // default
    }
    for _, opt := range opts {
        opt(c)
    }
    return c
}
```

#### 2. Strategy Pattern → Interfaces

**Java:**
```java
interface Transport {
    void emit(RunEvent event);
}

class HttpTransport implements Transport {
    public void emit(RunEvent event) { ... }
}
```

**Go:**
```go
type Transport interface {
    Emit(ctx context.Context, event Event) error
}

type HTTPTransport struct {
    client *http.Client
    url    string
}

func (t *HTTPTransport) Emit(ctx context.Context, event Event) error {
    // Implementation
    return nil
}
```

#### 3. Factory Pattern → Constructor Functions

**Java:**
```java
public class TransportFactory {
    public static Transport create(Config config) {
        switch (config.getType()) {
            case "http": return new HttpTransport(config);
            case "kafka": return new KafkaTransport(config);
            default: throw new IllegalArgumentException();
        }
    }
}
```

**Go:**
```go
func NewTransport(config Config) (Transport, error) {
    switch config.Type {
    case "http":
        return NewHTTPTransport(config.HTTP)
    case "kafka":
        return NewKafkaTransport(config.Kafka)
    default:
        return nil, fmt.Errorf("unknown transport type: %s", config.Type)
    }
}

// Or with a registry pattern
var transportRegistry = map[string]TransportFactory{
    "http":  NewHTTPTransport,
    "kafka": NewKafkaTransport,
}

func NewTransport(config Config) (Transport, error) {
    factory, ok := transportRegistry[config.Type]
    if !ok {
        return nil, fmt.Errorf("unknown transport type: %s", config.Type)
    }
    return factory(config)
}
```

#### 4. Circuit Breaker → Go Implementation

**Go (using sony/gobreaker):**
```go
import "github.com/sony/gobreaker"

type CircuitBreakerTransport struct {
    delegate Transport
    cb       *gobreaker.CircuitBreaker
}

func NewCircuitBreakerTransport(delegate Transport, settings gobreaker.Settings) *CircuitBreakerTransport {
    return &CircuitBreakerTransport{
        delegate: delegate,
        cb:       gobreaker.NewCircuitBreaker(settings),
    }
}

func (t *CircuitBreakerTransport) Emit(ctx context.Context, event Event) error {
    _, err := t.cb.Execute(func() (interface{}, error) {
        return nil, t.delegate.Emit(ctx, event)
    })
    return err
}
```

---

## Go Project Structure

### Recommended Layout

```
openlineage-go/
├── cmd/
│   ├── openlineage/           # CLI tool
│   │   └── main.go
│   └── openlineage-proxy/     # Proxy server
│       └── main.go
│
├── pkg/
│   └── openlineage/
│       ├── client.go          # Main client
│       ├── client_test.go
│       ├── config.go          # Configuration
│       ├── config_test.go
│       │
│       ├── event/             # Event types
│       │   ├── run.go
│       │   ├── dataset.go
│       │   ├── job.go
│       │   └── facets/
│       │       ├── run.go
│       │       ├── dataset.go
│       │       └── job.go
│       │
│       ├── transport/         # Transports
│       │   ├── transport.go   # Interface
│       │   ├── http.go
│       │   ├── http_test.go
│       │   ├── kafka.go
│       │   ├── composite.go
│       │   ├── console.go
│       │   └── noop.go
│       │
│       ├── circuitbreaker/    # Circuit breakers
│       │   ├── circuitbreaker.go
│       │   └── timeout.go
│       │
│       ├── metrics/           # Observability
│       │   └── prometheus.go
│       │
│       └── internal/          # Internal utilities
│           ├── merge/
│           │   └── merge.go   # Deep merge
│           └── validator/
│               └── validator.go
│
├── spec/                      # Generated from OpenLineage spec
│   ├── generate.go            # go:generate directive
│   └── schema.json            # OpenLineage.json copy
│
├── examples/                  # Usage examples
│   ├── basic/
│   │   └── main.go
│   ├── http_transport/
│   │   └── main.go
│   └── custom_facets/
│       └── main.go
│
├── test/                      # Integration tests
│   ├── integration/
│   │   └── client_test.go
│   └── e2e/
│       └── marquez_test.go
│
├── docs/                      # Documentation
│   ├── getting-started.md
│   ├── configuration.md
│   └── api.md
│
├── go.mod
├── go.sum
├── Makefile
├── README.md
├── LICENSE
└── .github/
    └── workflows/
        └── ci.yml
```

### Module Structure

**go.mod:**
```go
module github.com/OpenLineage/openlineage-go

go 1.22

require (
    github.com/sony/gobreaker v0.5.0
    github.com/prometheus/client_golang v1.19.0
    github.com/segmentio/kafka-go v0.4.47
    gopkg.in/yaml.v3 v3.0.1
)
```

---

## Core Implementation Guide

### 1. Event Types (Generated from Spec)

**Step 1: Code Generation Setup**

```bash
# Install quicktype for Go code generation
npm install -g quicktype

# Generate Go types from OpenLineage.json
quicktype spec/OpenLineage.json \
    --lang go \
    --package event \
    --src-lang schema \
    --out pkg/openlineage/event/types.go
```

**Generated types.go:**
```go
// Code generated by quicktype. DO NOT EDIT.

package event

import "time"

type RunEvent struct {
    EventTime  time.Time         `json:"eventTime"`
    EventType  RunState          `json:"eventType"`
    Job        Job               `json:"job"`
    Producer   string            `json:"producer"`
    Run        Run               `json:"run"`
    SchemaURL  string            `json:"schemaURL"`
    Inputs     []InputDataset    `json:"inputs,omitempty"`
    Outputs    []OutputDataset   `json:"outputs,omitempty"`
}

type Run struct {
    RunID  string                 `json:"runId"`
    Facets map[string]interface{} `json:"facets,omitempty"`
}

type Job struct {
    Namespace string                 `json:"namespace"`
    Name      string                 `json:"name"`
    Facets    map[string]interface{} `json:"facets,omitempty"`
}

type InputDataset struct {
    Namespace    string                 `json:"namespace"`
    Name         string                 `json:"name"`
    Facets       map[string]interface{} `json:"facets,omitempty"`
    InputFacets  map[string]interface{} `json:"inputFacets,omitempty"`
}

type OutputDataset struct {
    Namespace    string                 `json:"namespace"`
    Name         string                 `json:"name"`
    Facets       map[string]interface{} `json:"facets,omitempty"`
    OutputFacets map[string]interface{} `json:"outputFacets,omitempty"`
}

type RunState string

const (
    RunStateStart    RunState = "START"
    RunStateRunning  RunState = "RUNNING"
    RunStateComplete RunState = "COMPLETE"
    RunStateAbort    RunState = "ABORT"
    RunStateFail     RunState = "FAIL"
    RunStateOther    RunState = "OTHER"
)
```

**Manual facet types:**
```go
// pkg/openlineage/event/facets/run.go

package facets

type EnvironmentVariablesRunFacet struct {
    Producer             string                 `json:"_producer"`
    SchemaURL            string                 `json:"_schemaURL"`
    EnvironmentVariables []EnvironmentVariable  `json:"environmentVariables"`
}

type EnvironmentVariable struct {
    Name  string `json:"name"`
    Value string `json:"value"`
}

type NominalTimeRunFacet struct {
    Producer        string `json:"_producer"`
    SchemaURL       string `json:"_schemaURL"`
    NominalStartTime string `json:"nominalStartTime"`
    NominalEndTime   string `json:"nominalEndTime,omitempty"`
}
```

### 2. Main Client Implementation

**pkg/openlineage/client.go:**

```go
package openlineage

import (
    "context"
    "fmt"
    "log/slog"
    "time"

    "github.com/OpenLineage/openlineage-go/pkg/openlineage/event"
    "github.com/OpenLineage/openlineage-go/pkg/openlineage/transport"
)

// Client is the main OpenLineage client for emitting lineage events.
type Client struct {
    transport      transport.Transport
    config         *Config
    logger         *slog.Logger
    circuitBreaker CircuitBreaker
    metrics        MetricsCollector
}

// ClientOption configures the Client.
type ClientOption func(*Client)

// WithTransport sets the transport.
func WithTransport(t transport.Transport) ClientOption {
    return func(c *Client) {
        c.transport = t
    }
}

// WithConfig sets the configuration.
func WithConfig(cfg *Config) ClientOption {
    return func(c *Client) {
        c.config = cfg
    }
}

// WithLogger sets the logger.
func WithLogger(logger *slog.Logger) ClientOption {
    return func(c *Client) {
        c.logger = logger
    }
}

// WithCircuitBreaker sets the circuit breaker.
func WithCircuitBreaker(cb CircuitBreaker) ClientOption {
    return func(c *Client) {
        c.circuitBreaker = cb
    }
}

// NewClient creates a new OpenLineage client.
func NewClient(opts ...ClientOption) (*Client, error) {
    client := &Client{
        logger: slog.Default(),
    }

    // Apply options
    for _, opt := range opts {
        opt(client)
    }

    // Load config if not provided
    if client.config == nil {
        cfg, err := LoadConfig()
        if err != nil {
            return nil, fmt.Errorf("failed to load config: %w", err)
        }
        client.config = cfg
    }

    // Create transport if not provided
    if client.transport == nil {
        t, err := transport.NewTransport(client.config.Transport)
        if err != nil {
            return nil, fmt.Errorf("failed to create transport: %w", err)
        }
        client.transport = t
    }

    return client, nil
}

// Emit sends a RunEvent to the configured backend.
func (c *Client) Emit(ctx context.Context, event *event.RunEvent) error {
    // Check circuit breaker
    if c.circuitBreaker != nil && c.circuitBreaker.IsOpen() {
        c.logger.Warn("circuit breaker open, dropping event")
        return ErrCircuitBreakerOpen
    }

    // Add default facets
    c.addDefaultFacets(event)

    // Emit via transport
    start := time.Now()
    err := c.transport.Emit(ctx, event)
    duration := time.Since(start)

    // Record metrics
    if c.metrics != nil {
        c.metrics.RecordEmit(duration, err == nil)
    }

    if err != nil {
        c.logger.Error("failed to emit event",
            slog.String("error", err.Error()),
            slog.Duration("duration", duration),
        )
        return fmt.Errorf("failed to emit event: %w", err)
    }

    c.logger.Debug("event emitted successfully",
        slog.String("run_id", event.Run.RunID),
        slog.Duration("duration", duration),
    )

    return nil
}

// EmitDatasetEvent sends a DatasetEvent.
func (c *Client) EmitDatasetEvent(ctx context.Context, event *event.DatasetEvent) error {
    // Similar implementation
    return c.transport.EmitDataset(ctx, event)
}

// EmitJobEvent sends a JobEvent.
func (c *Client) EmitJobEvent(ctx context.Context, event *event.JobEvent) error {
    // Similar implementation
    return c.transport.EmitJob(ctx, event)
}

// Close gracefully shuts down the client.
func (c *Client) Close(ctx context.Context) error {
    if closer, ok := c.transport.(interface{ Close(context.Context) error }); ok {
        return closer.Close(ctx)
    }
    return nil
}

func (c *Client) addDefaultFacets(event *event.RunEvent) {
    if event.Run.Facets == nil {
        event.Run.Facets = make(map[string]interface{})
    }

    // Add environment variables if configured
    if len(c.config.Facets.EnvironmentVariables) > 0 {
        envVars := collectEnvVars(c.config.Facets.EnvironmentVariables)
        event.Run.Facets["environmentVariables"] = envVars
    }
}
```

### 3. Transport Interface

**pkg/openlineage/transport/transport.go:**

```go
package transport

import (
    "context"

    "github.com/OpenLineage/openlineage-go/pkg/openlineage/event"
)

// Transport is the interface for sending OpenLineage events.
type Transport interface {
    Emit(ctx context.Context, event *event.RunEvent) error
    EmitDataset(ctx context.Context, event *event.DatasetEvent) error
    EmitJob(ctx context.Context, event *event.JobEvent) error
}

// Closeable is an optional interface for transports that need cleanup.
type Closeable interface {
    Close(ctx context.Context) error
}
```

### 4. HTTP Transport Implementation

**pkg/openlineage/transport/http.go:**

```go
package transport

import (
    "bytes"
    "context"
    "encoding/json"
    "fmt"
    "net/http"
    "time"

    "github.com/OpenLineage/openlineage-go/pkg/openlineage/event"
)

// HTTPTransport sends events via HTTP.
type HTTPTransport struct {
    client   *http.Client
    url      string
    endpoint string
    headers  map[string]string
}

// HTTPConfig configures the HTTP transport.
type HTTPConfig struct {
    URL      string            `yaml:"url"`
    Endpoint string            `yaml:"endpoint"`
    Timeout  time.Duration     `yaml:"timeout"`
    Headers  map[string]string `yaml:"headers"`
    Auth     *AuthConfig       `yaml:"auth"`
}

// AuthConfig configures authentication.
type AuthConfig struct {
    Type      string `yaml:"type"`
    APIKey    string `yaml:"apiKey,omitempty"`
    Username  string `yaml:"username,omitempty"`
    Password  string `yaml:"password,omitempty"`
}

// NewHTTPTransport creates a new HTTP transport.
func NewHTTPTransport(config HTTPConfig) (*HTTPTransport, error) {
    if config.URL == "" {
        return nil, fmt.Errorf("URL is required")
    }

    if config.Endpoint == "" {
        config.Endpoint = "/api/v1/lineage"
    }

    if config.Timeout == 0 {
        config.Timeout = 5 * time.Second
    }

    client := &http.Client{
        Timeout: config.Timeout,
    }

    t := &HTTPTransport{
        client:   client,
        url:      config.URL + config.Endpoint,
        endpoint: config.Endpoint,
        headers:  config.Headers,
    }

    // Setup authentication
    if config.Auth != nil {
        t.headers = t.setupAuth(config.Auth)
    }

    return t, nil
}

// Emit sends a RunEvent via HTTP POST.
func (t *HTTPTransport) Emit(ctx context.Context, event *event.RunEvent) error {
    return t.send(ctx, event)
}

// EmitDataset sends a DatasetEvent.
func (t *HTTPTransport) EmitDataset(ctx context.Context, event *event.DatasetEvent) error {
    return t.send(ctx, event)
}

// EmitJob sends a JobEvent.
func (t *HTTPTransport) EmitJob(ctx context.Context, event *event.JobEvent) error {
    return t.send(ctx, event)
}

func (t *HTTPTransport) send(ctx context.Context, payload interface{}) error {
    // Serialize to JSON
    body, err := json.Marshal(payload)
    if err != nil {
        return fmt.Errorf("failed to marshal event: %w", err)
    }

    // Create request
    req, err := http.NewRequestWithContext(ctx, "POST", t.url, bytes.NewReader(body))
    if err != nil {
        return fmt.Errorf("failed to create request: %w", err)
    }

    // Set headers
    req.Header.Set("Content-Type", "application/json")
    for key, value := range t.headers {
        req.Header.Set(key, value)
    }

    // Send request
    resp, err := t.client.Do(req)
    if err != nil {
        return fmt.Errorf("failed to send request: %w", err)
    }
    defer resp.Body.Close()

    // Check status
    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        return fmt.Errorf("unexpected status code: %d", resp.StatusCode)
    }

    return nil
}

func (t *HTTPTransport) setupAuth(auth *AuthConfig) map[string]string {
    headers := make(map[string]string)
    for k, v := range t.headers {
        headers[k] = v
    }

    switch auth.Type {
    case "api_key":
        headers["Authorization"] = "Bearer " + auth.APIKey
    case "basic":
        // Basic auth handled by http.Client
    }

    return headers
}

// Close is a no-op for HTTP transport.
func (t *HTTPTransport) Close(ctx context.Context) error {
    return nil
}
```

### 5. Configuration Management

**pkg/openlineage/config.go:**

```go
package openlineage

import (
    "fmt"
    "os"
    "path/filepath"

    "gopkg.in/yaml.v3"
)

// Config holds the OpenLineage configuration.
type Config struct {
    Transport TransportConfig `yaml:"transport"`
    Facets    FacetsConfig    `yaml:"facets"`
    Tags      TagsConfig      `yaml:"tags"`
}

// TransportConfig configures the transport.
type TransportConfig struct {
    Type       string                 `yaml:"type"`
    URL        string                 `yaml:"url,omitempty"`
    Endpoint   string                 `yaml:"endpoint,omitempty"`
    Timeout    string                 `yaml:"timeout,omitempty"`
    Properties map[string]interface{} `yaml:",inline"`
}

// FacetsConfig configures facets.
type FacetsConfig struct {
    EnvironmentVariables []string `yaml:"environment_variables"`
}

// TagsConfig configures tags.
type TagsConfig struct {
    Job map[string]string `yaml:"job"`
    Run map[string]string `yaml:"run"`
}

// LoadConfig loads configuration from multiple sources.
func LoadConfig() (*Config, error) {
    config := &Config{}

    // 1. Load from YAML file
    yamlPath := findConfigFile()
    if yamlPath != "" {
        if err := loadYAML(yamlPath, config); err != nil {
            return nil, fmt.Errorf("failed to load YAML: %w", err)
        }
    }

    // 2. Override with environment variables
    if err := loadEnvVars(config); err != nil {
        return nil, fmt.Errorf("failed to load env vars: %w", err)
    }

    // 3. Set defaults
    setDefaults(config)

    return config, nil
}

func findConfigFile() string {
    // Check OPENLINEAGE_CONFIG env var
    if path := os.Getenv("OPENLINEAGE_CONFIG"); path != "" {
        if _, err := os.Stat(path); err == nil {
            return path
        }
    }

    // Check current directory
    if _, err := os.Stat("openlineage.yml"); err == nil {
        return "openlineage.yml"
    }

    // Check $HOME/.openlineage/
    home, err := os.UserHomeDir()
    if err == nil {
        path := filepath.Join(home, ".openlineage", "openlineage.yml")
        if _, err := os.Stat(path); err == nil {
            return path
        }
    }

    return ""
}

func loadYAML(path string, config *Config) error {
    data, err := os.ReadFile(path)
    if err != nil {
        return err
    }

    return yaml.Unmarshal(data, config)
}

func loadEnvVars(config *Config) error {
    // OPENLINEAGE_URL
    if url := os.Getenv("OPENLINEAGE_URL"); url != "" {
        config.Transport.Type = "http"
        config.Transport.URL = url
    }

    // OPENLINEAGE_API_KEY
    if apiKey := os.Getenv("OPENLINEAGE_API_KEY"); apiKey != "" {
        if config.Transport.Properties == nil {
            config.Transport.Properties = make(map[string]interface{})
        }
        config.Transport.Properties["auth"] = map[string]string{
            "type":   "api_key",
            "apiKey": apiKey,
        }
    }

    return nil
}

func setDefaults(config *Config) {
    if config.Transport.Type == "" {
        config.Transport.Type = "console"
    }

    if config.Transport.Endpoint == "" {
        config.Transport.Endpoint = "/api/v1/lineage"
    }
}
```

### 6. Kafka Transport

**pkg/openlineage/transport/kafka.go:**

```go
package transport

import (
    "context"
    "encoding/json"
    "fmt"

    "github.com/OpenLineage/openlineage-go/pkg/openlineage/event"
    "github.com/segmentio/kafka-go"
)

// KafkaTransport sends events to Kafka.
type KafkaTransport struct {
    writer *kafka.Writer
    topic  string
}

// KafkaConfig configures the Kafka transport.
type KafkaConfig struct {
    BootstrapServers []string `yaml:"bootstrap_servers"`
    Topic            string   `yaml:"topic"`
    Compression      string   `yaml:"compression"`
}

// NewKafkaTransport creates a new Kafka transport.
func NewKafkaTransport(config KafkaConfig) (*KafkaTransport, error) {
    if len(config.BootstrapServers) == 0 {
        return nil, fmt.Errorf("bootstrap servers required")
    }

    if config.Topic == "" {
        config.Topic = "openlineage.events"
    }

    writer := &kafka.Writer{
        Addr:     kafka.TCP(config.BootstrapServers...),
        Topic:    config.Topic,
        Balancer: &kafka.LeastBytes{},
    }

    // Set compression
    switch config.Compression {
    case "gzip":
        writer.Compression = kafka.Gzip
    case "snappy":
        writer.Compression = kafka.Snappy
    case "lz4":
        writer.Compression = kafka.Lz4
    }

    return &KafkaTransport{
        writer: writer,
        topic:  config.Topic,
    }, nil
}

// Emit sends a RunEvent to Kafka.
func (t *KafkaTransport) Emit(ctx context.Context, event *event.RunEvent) error {
    value, err := json.Marshal(event)
    if err != nil {
        return fmt.Errorf("failed to marshal event: %w", err)
    }

    msg := kafka.Message{
        Key:   []byte(event.Run.RunID),
        Value: value,
    }

    return t.writer.WriteMessages(ctx, msg)
}

// EmitDataset sends a DatasetEvent to Kafka.
func (t *KafkaTransport) EmitDataset(ctx context.Context, event *event.DatasetEvent) error {
    value, err := json.Marshal(event)
    if err != nil {
        return err
    }

    return t.writer.WriteMessages(ctx, kafka.Message{Value: value})
}

// EmitJob sends a JobEvent to Kafka.
func (t *KafkaTransport) EmitJob(ctx context.Context, event *event.JobEvent) error {
    value, err := json.Marshal(event)
    if err != nil {
        return err
    }

    return t.writer.WriteMessages(ctx, kafka.Message{Value: value})
}

// Close closes the Kafka writer.
func (t *KafkaTransport) Close(ctx context.Context) error {
    return t.writer.Close()
}
```

---

## Pattern Translation Guide

### Error Handling

**Java:**
```java
try {
    transport.emit(event);
} catch (IOException e) {
    log.error("Failed to emit", e);
    throw new TransportException("Emit failed", e);
}
```

**Go:**
```go
if err := transport.Emit(ctx, event); err != nil {
    slog.Error("failed to emit", slog.String("error", err.Error()))
    return fmt.Errorf("emit failed: %w", err)
}
```

### Concurrency

**Java (CompletableFuture):**
```java
List<CompletableFuture<Void>> futures = events.stream()
    .map(event -> CompletableFuture.runAsync(() -> transport.emit(event)))
    .collect(Collectors.toList());

CompletableFuture.allOf(futures.toArray(new CompletableFuture[0])).join();
```

**Go (Goroutines + WaitGroup):**
```go
var wg sync.WaitGroup
for _, event := range events {
    wg.Add(1)
    go func(e *event.RunEvent) {
        defer wg.Done()
        if err := transport.Emit(ctx, e); err != nil {
            slog.Error("emit failed", slog.String("error", err.Error()))
        }
    }(event)
}
wg.Wait()
```

**Go (Goroutines + Channels):**
```go
results := make(chan error, len(events))

for _, event := range events {
    go func(e *event.RunEvent) {
        results <- transport.Emit(ctx, e)
    }(event)
}

for i := 0; i < len(events); i++ {
    if err := <-results; err != nil {
        slog.Error("emit failed", slog.String("error", err.Error()))
    }
}
```

### Resource Management

**Java (try-with-resources):**
```java
try (OpenLineageClient client = new OpenLineageClient(config)) {
    client.emit(event);
}
```

**Go (defer):**
```go
client, err := openlineage.NewClient()
if err != nil {
    return err
}
defer client.Close(context.Background())

return client.Emit(ctx, event)
```

### Testing

**Java (Mockito):**
```java
@Test
void testEmit() {
    Transport transport = mock(Transport.class);
    OpenLineageClient client = new OpenLineageClient(transport);

    RunEvent event = new RunEvent(...);
    client.emit(event);

    verify(transport, times(1)).emit(event);
}
```

**Go (testify/mock):**
```go
func TestEmit(t *testing.T) {
    mockTransport := new(MockTransport)
    client := &Client{transport: mockTransport}

    event := &event.RunEvent{...}
    mockTransport.On("Emit", mock.Anything, event).Return(nil)

    err := client.Emit(context.Background(), event)

    assert.NoError(t, err)
    mockTransport.AssertExpectations(t)
}
```

---

## Testing Strategy

### Unit Tests

**Example: Testing HTTP Transport**

```go
// pkg/openlineage/transport/http_test.go

package transport_test

import (
    "context"
    "net/http"
    "net/http/httptest"
    "testing"

    "github.com/OpenLineage/openlineage-go/pkg/openlineage/event"
    "github.com/OpenLineage/openlineage-go/pkg/openlineage/transport"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestHTTPTransport_Emit(t *testing.T) {
    // Setup mock server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        assert.Equal(t, "POST", r.Method)
        assert.Equal(t, "/api/v1/lineage", r.URL.Path)
        assert.Equal(t, "application/json", r.Header.Get("Content-Type"))
        w.WriteHeader(http.StatusOK)
    }))
    defer server.Close()

    // Create transport
    config := transport.HTTPConfig{
        URL:      server.URL,
        Endpoint: "/api/v1/lineage",
    }
    httpTransport, err := transport.NewHTTPTransport(config)
    require.NoError(t, err)

    // Create event
    event := &event.RunEvent{
        EventType: event.RunStateStart,
        Run:       event.Run{RunID: "test-run-id"},
        Job:       event.Job{Namespace: "test", Name: "job"},
    }

    // Emit
    err = httpTransport.Emit(context.Background(), event)
    assert.NoError(t, err)
}

func TestHTTPTransport_EmitWithAuth(t *testing.T) {
    // Setup mock server
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        auth := r.Header.Get("Authorization")
        assert.Equal(t, "Bearer secret-key", auth)
        w.WriteHeader(http.StatusOK)
    }))
    defer server.Close()

    // Create transport with auth
    config := transport.HTTPConfig{
        URL: server.URL,
        Auth: &transport.AuthConfig{
            Type:   "api_key",
            APIKey: "secret-key",
        },
    }
    httpTransport, err := transport.NewHTTPTransport(config)
    require.NoError(t, err)

    // Emit
    event := &event.RunEvent{...}
    err = httpTransport.Emit(context.Background(), event)
    assert.NoError(t, err)
}
```

### Benchmark Tests

```go
// pkg/openlineage/client_test.go

func BenchmarkClient_Emit(b *testing.B) {
    client, _ := openlineage.NewClient(
        openlineage.WithTransport(&transport.NoopTransport{}),
    )

    event := &event.RunEvent{
        EventType: event.RunStateStart,
        Run:       event.Run{RunID: "bench-run"},
        Job:       event.Job{Namespace: "bench", Name: "job"},
    }

    ctx := context.Background()

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = client.Emit(ctx, event)
    }
}

func BenchmarkHTTPTransport_Emit(b *testing.B) {
    server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
    }))
    defer server.Close()

    httpTransport, _ := transport.NewHTTPTransport(transport.HTTPConfig{
        URL: server.URL,
    })

    event := &event.RunEvent{...}
    ctx := context.Background()

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = httpTransport.Emit(ctx, event)
    }
}
```

### Integration Tests

```go
// test/integration/marquez_test.go

//go:build integration

package integration

import (
    "context"
    "testing"

    "github.com/OpenLineage/openlineage-go/pkg/openlineage"
    "github.com/OpenLineage/openlineage-go/pkg/openlineage/event"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
    "github.com/testcontainers/testcontainers-go"
)

func TestMarquezIntegration(t *testing.T) {
    ctx := context.Background()

    // Start Marquez container
    marquezC, err := testcontainers.GenericContainer(ctx, testcontainers.GenericContainerRequest{
        ContainerRequest: testcontainers.ContainerRequest{
            Image:        "marquezproject/marquez:latest",
            ExposedPorts: []string{"5000/tcp"},
            WaitingFor:   wait.ForHTTP("/api/v1/health").WithPort("5000/tcp"),
        },
        Started: true,
    })
    require.NoError(t, err)
    defer marquezC.Terminate(ctx)

    // Get Marquez URL
    host, _ := marquezC.Host(ctx)
    port, _ := marquezC.MappedPort(ctx, "5000")
    marquezURL := fmt.Sprintf("http://%s:%s", host, port.Port())

    // Create client
    client, err := openlineage.NewClient(
        openlineage.WithConfig(&openlineage.Config{
            Transport: openlineage.TransportConfig{
                Type: "http",
                URL:  marquezURL,
            },
        }),
    )
    require.NoError(t, err)
    defer client.Close(ctx)

    // Emit START event
    startEvent := &event.RunEvent{
        EventType: event.RunStateStart,
        Run:       event.Run{RunID: "integration-test-run"},
        Job:       event.Job{Namespace: "integration", Name: "test-job"},
    }
    err = client.Emit(ctx, startEvent)
    assert.NoError(t, err)

    // Emit COMPLETE event
    completeEvent := &event.RunEvent{
        EventType: event.RunStateComplete,
        Run:       event.Run{RunID: "integration-test-run"},
        Job:       event.Job{Namespace: "integration", Name: "test-job"},
    }
    err = client.Emit(ctx, completeEvent)
    assert.NoError(t, err)

    // Verify in Marquez (query API)
    // ... verification code ...
}
```

---

## Performance Considerations

### Optimization Techniques

#### 1. Connection Pooling

```go
// Use custom http.Transport with connection pooling
transport := &http.Transport{
    MaxIdleConns:        100,
    MaxIdleConnsPerHost: 10,
    IdleConnTimeout:     90 * time.Second,
}

client := &http.Client{
    Transport: transport,
    Timeout:   5 * time.Second,
}
```

#### 2. JSON Serialization Optimization

**Use jsoniter (faster than encoding/json):**

```go
import jsoniter "github.com/json-iterator/go"

var json = jsoniter.ConfigCompatibleWithStandardLibrary

func (t *HTTPTransport) send(payload interface{}) error {
    body, err := json.Marshal(payload)  // 2-3x faster
    // ...
}
```

#### 3. Batch Processing

```go
type BatchTransport struct {
    delegate  Transport
    batchSize int
    buffer    []*event.RunEvent
    mu        sync.Mutex
    ticker    *time.Ticker
}

func (t *BatchTransport) Emit(ctx context.Context, event *event.RunEvent) error {
    t.mu.Lock()
    t.buffer = append(t.buffer, event)
    shouldFlush := len(t.buffer) >= t.batchSize
    t.mu.Unlock()

    if shouldFlush {
        return t.flush(ctx)
    }
    return nil
}

func (t *BatchTransport) flush(ctx context.Context) error {
    t.mu.Lock()
    events := t.buffer
    t.buffer = nil
    t.mu.Unlock()

    if len(events) == 0 {
        return nil
    }

    // Send batch to delegate (assuming it supports batching)
    return t.delegate.EmitBatch(ctx, events)
}
```

#### 4. Worker Pool

```go
type WorkerPoolTransport struct {
    delegate Transport
    workers  int
    queue    chan *event.RunEvent
}

func NewWorkerPoolTransport(delegate Transport, workers int) *WorkerPoolTransport {
    t := &WorkerPoolTransport{
        delegate: delegate,
        workers:  workers,
        queue:    make(chan *event.RunEvent, 1000),
    }

    // Start workers
    for i := 0; i < workers; i++ {
        go t.worker()
    }

    return t
}

func (t *WorkerPoolTransport) worker() {
    for event := range t.queue {
        if err := t.delegate.Emit(context.Background(), event); err != nil {
            slog.Error("worker failed to emit", slog.String("error", err.Error()))
        }
    }
}

func (t *WorkerPoolTransport) Emit(ctx context.Context, event *event.RunEvent) error {
    select {
    case t.queue <- event:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}
```

### Benchmarking

**Target Performance:**

| Metric | Target | Current (Java) | Current (Python) |
|--------|--------|----------------|------------------|
| **Throughput** | 50K events/sec | 10K events/sec | 1K events/sec |
| **Latency (p50)** | < 1ms | ~5ms | ~10ms |
| **Latency (p99)** | < 10ms | ~50ms | ~100ms |
| **Memory (idle)** | ~10MB | ~200MB | ~50MB |
| **Binary size** | ~10MB | N/A (JVM) | N/A (interpreter) |

**Benchmark script:**

```bash
# Run benchmarks
go test -bench=. -benchmem -benchtime=10s ./...

# Profile CPU
go test -bench=BenchmarkClient_Emit -cpuprofile=cpu.prof
go tool pprof cpu.prof

# Profile memory
go test -bench=BenchmarkClient_Emit -memprofile=mem.prof
go tool pprof mem.prof
```

---

## Deployment & Distribution

### Building Binaries

**Makefile:**

```makefile
.PHONY: build test lint clean

VERSION := $(shell git describe --tags --always --dirty)
LDFLAGS := -ldflags "-X main.version=$(VERSION)"

build:
	go build $(LDFLAGS) -o bin/openlineage ./cmd/openlineage
	go build $(LDFLAGS) -o bin/openlineage-proxy ./cmd/openlineage-proxy

build-all:
	GOOS=linux GOARCH=amd64 go build $(LDFLAGS) -o bin/openlineage-linux-amd64 ./cmd/openlineage
	GOOS=linux GOARCH=arm64 go build $(LDFLAGS) -o bin/openlineage-linux-arm64 ./cmd/openlineage
	GOOS=darwin GOARCH=amd64 go build $(LDFLAGS) -o bin/openlineage-darwin-amd64 ./cmd/openlineage
	GOOS=darwin GOARCH=arm64 go build $(LDFLAGS) -o bin/openlineage-darwin-arm64 ./cmd/openlineage
	GOOS=windows GOARCH=amd64 go build $(LDFLAGS) -o bin/openlineage-windows-amd64.exe ./cmd/openlineage

test:
	go test -v -race -cover ./...

lint:
	golangci-lint run

clean:
	rm -rf bin/
```

### Docker Image

**Dockerfile:**

```dockerfile
# Multi-stage build
FROM golang:1.22-alpine AS builder

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o openlineage ./cmd/openlineage

# Final image
FROM alpine:latest
RUN apk --no-cache add ca-certificates

WORKDIR /root/
COPY --from=builder /app/openlineage .

ENTRYPOINT ["./openlineage"]
```

**Build and push:**

```bash
docker build -t openlineage/openlineage-go:latest .
docker push openlineage/openlineage-go:latest
```

### Kubernetes Deployment

**deployment.yaml:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openlineage-proxy
spec:
  replicas: 3
  selector:
    matchLabels:
      app: openlineage-proxy
  template:
    metadata:
      labels:
        app: openlineage-proxy
    spec:
      containers:
      - name: proxy
        image: openlineage/openlineage-go:latest
        ports:
        - containerPort: 8080
        env:
        - name: OPENLINEAGE_BACKEND_URL
          value: "http://marquez:5000"
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
          requests:
            memory: "64Mi"
            cpu: "250m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
```

---

## Migration Roadmap

### Timeline

```
Month 1-2: Foundation
├── Event types (code generation)
├── HTTP transport
├── Configuration
└── Basic tests

Month 3-4: Transports
├── Kafka transport
├── S3/GCS transports
├── Composite transport
└── Circuit breaker

Month 5-6: Tooling
├── CLI tool
├── Proxy server
├── Metrics/observability
└── Integration tests

Month 7-8: Production
├── Security audit
├── Load testing
├── Documentation
└── 1.0 release
```

### Success Metrics

- [ ] 10x performance improvement over Python
- [ ] < 10MB binary size
- [ ] < 50MB memory footprint
- [ ] 95% test coverage
- [ ] 10+ production users
- [ ] Zero critical bugs in first 6 months

---

## Risk Assessment

### Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| **Performance not meeting targets** | Low | High | Early benchmarking, continuous profiling |
| **Feature parity delays** | Medium | Medium | Prioritize core features, defer nice-to-haves |
| **Community adoption slow** | Medium | Medium | Clear migration guide, showcase performance |
| **Breaking spec compatibility** | Low | Critical | Automated spec validation, integration tests |
| **Go expertise gap** | Medium | Low | Training, pair programming, code reviews |
| **Maintenance burden (3 languages)** | High | Medium | Shared spec, code generation, clear ownership |

---

## Conclusion

Migrating OpenLineage to Go offers significant performance, deployment, and operational benefits. The phased approach minimizes risk while delivering incremental value. Focus on:

1. **Specification compatibility** - Non-negotiable
2. **Performance benchmarks** - Validate value proposition
3. **Production hardening** - Real-world usage
4. **Community engagement** - Drive adoption

**Next Steps:**
1. Review and approve this plan
2. Set up Go repository and CI/CD
3. Begin Phase 1 implementation
4. Publish performance benchmarks

---

**Document Version:** 1.0
**Last Updated:** 2026-01-11
**Authors:** OpenLineage Technical Team
