# OpenLineage Developer Refactoring Manual

> **Document Version:** 1.0
> **Date:** 2026-01-11
> **Target Audience:** Developers performing codebase refactoring
> **Prerequisite:** Familiarity with Java, Python, Scala, and Rust

---

## Table of Contents

1. [Introduction](#introduction)
2. [Development Environment Setup](#development-environment-setup)
3. [Codebase Structure Deep Dive](#codebase-structure-deep-dive)
4. [Refactoring Patterns & Best Practices](#refactoring-patterns--best-practices)
5. [Module-Specific Refactoring Guides](#module-specific-refactoring-guides)
6. [Testing Strategy](#testing-strategy)
7. [Code Quality & Standards](#code-quality--standards)
8. [Common Refactoring Scenarios](#common-refactoring-scenarios)
9. [Performance Optimization](#performance-optimization)
10. [Troubleshooting Guide](#troubleshooting-guide)

---

## Introduction

### Purpose of This Manual

This manual provides comprehensive guidance for developers refactoring the OpenLineage codebase. It covers:

- Understanding the existing architecture
- Safe refactoring patterns
- Testing strategies
- Code quality standards
- Common pitfalls and how to avoid them

### Refactoring Philosophy

**Core Principles:**

1. **Maintain Backward Compatibility** - OpenLineage is a library used by many projects
2. **Specification First** - All changes must align with `/spec/OpenLineage.json`
3. **Test-Driven Refactoring** - Write tests before refactoring
4. **Incremental Changes** - Small, reviewable pull requests
5. **Multi-Language Consistency** - Java and Python clients must remain in sync

### When to Refactor vs. Rewrite

**Refactor when:**
- Improving code readability
- Reducing duplication (DRY)
- Enhancing testability
- Optimizing performance
- Fixing technical debt

**Rewrite when:**
- Fundamental architectural issues
- Technology stack changes (see Replatform Manual)
- Security vulnerabilities requiring redesign

---

## Development Environment Setup

### Prerequisites

#### Required Tools

| Tool | Version | Purpose |
|------|---------|---------|
| **Java JDK** | 17+ | Java client development |
| **Gradle** | 8.x | Java build system |
| **Python** | 3.9 - 3.13 | Python client development |
| **UV** | Latest | Python package manager |
| **Rust** | Stable | SQL parser development |
| **Git** | 2.x+ | Version control |
| **Docker** | 20.x+ | Integration testing |
| **Make** | 4.x+ | Automation |

#### IDE Recommendations

**For Java:**
- IntelliJ IDEA (Ultimate or Community)
- Eclipse with Gradle plugin
- VS Code with Java extensions

**For Python:**
- PyCharm (Professional or Community)
- VS Code with Python + Pylance
- Vim/Neovim with LSP

**For Scala (Spark integration):**
- IntelliJ IDEA with Scala plugin
- VS Code with Metals

### Initial Setup

#### 1. Clone Repository

```bash
git clone https://github.com/OpenLineage/OpenLineage.git
cd OpenLineage
```

#### 2. Java Client Setup

```bash
cd client/java

# Build entire project
./gradlew build

# Run tests
./gradlew test

# Generate code from spec
./gradlew :generator:run

# Install to local Maven
./gradlew publishToMavenLocal
```

#### 3. Python Client Setup

```bash
cd client/python

# Install uv (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment
uv venv

# Activate virtual environment
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# Install dependencies
uv pip install -e ".[dev,test]"

# Run tests
pytest tests/

# Type checking
mypy src/
```

#### 4. Spark Integration Setup

```bash
cd integration/spark

# Build all Spark versions
./gradlew build

# Build specific version
./gradlew :app:build  # Spark 3.2+

# Run tests
./gradlew test
```

#### 5. SQL Parser Setup

```bash
cd integration/sql/impl

# Build Rust core
cargo build

# Run Rust tests
cargo test

# Build Python interface
cd ../iface-py
maturin develop

# Build Java interface
cd ../iface-java
./gradlew build
```

### Pre-commit Hooks

```bash
# Install pre-commit
pip install pre-commit

# Setup hooks (run from repo root)
pre-commit install

# Run manually
pre-commit run --all-files
```

**Configured hooks:**
- Java: Spotless formatting
- Python: Ruff linting and formatting
- Python: MyPy type checking
- Trailing whitespace removal
- YAML validation

---

## Codebase Structure Deep Dive

### Repository Layout

```
OpenLineage/
├── client/                      # Client libraries
│   ├── java/                    # Java implementation
│   │   ├── src/
│   │   │   ├── main/java/io/openlineage/client/
│   │   │   │   ├── OpenLineageClient.java
│   │   │   │   ├── OpenLineageConfig.java
│   │   │   │   ├── transports/
│   │   │   │   ├── circuitBreaker/
│   │   │   │   ├── dataset/
│   │   │   │   ├── metrics/
│   │   │   │   └── utils/
│   │   │   └── test/
│   │   ├── build.gradle
│   │   └── gradle/
│   └── python/                  # Python implementation
│       ├── src/openlineage/client/
│       │   ├── client.py
│       │   ├── transport/
│       │   ├── facet_v2/
│       │   ├── generated/
│       │   ├── serde.py
│       │   └── utils.py
│       ├── tests/
│       ├── pyproject.toml
│       └── README.md
│
├── integration/                 # Platform integrations
│   ├── spark/
│   │   ├── app/                 # Main listener
│   │   ├── shared/              # Common code
│   │   ├── spark2/              # Spark 2.4
│   │   ├── spark3/              # Spark 3.0-3.1
│   │   ├── spark31-40/          # Spark 3.2-4.0
│   │   └── vendor/
│   ├── flink/
│   ├── dbt/
│   ├── sql/                     # SQL parser
│   │   ├── impl/                # Rust core
│   │   ├── iface-py/            # Python FFI
│   │   └── iface-java/          # Java FFI
│   └── common/
│
├── spec/                        # OpenLineage specification
│   ├── OpenLineage.json         # JSON Schema
│   ├── OpenLineage.yml          # OpenAPI
│   ├── facets/                  # Facet definitions
│   └── registry/
│
├── website/                     # Documentation (Docusaurus)
├── proxy/                       # Proxy implementations
├── dev/                         # Development tools
├── Makefile                     # Convenience commands
└── README.md
```

### Critical Files for Refactoring

#### Java Client

| File | Purpose | Refactoring Impact |
|------|---------|-------------------|
| `OpenLineageClient.java` | Main facade | **HIGH** - Any change affects all users |
| `Transport.java` | Transport interface | **HIGH** - Interface changes break implementations |
| `OpenLineageConfig.java` | Configuration model | **MEDIUM** - Backward compatibility critical |
| `CircuitBreaker.java` | Resilience interface | **MEDIUM** - Multiple implementations |
| `*Transport.java` | Specific transports | **LOW** - Isolated changes |

#### Python Client

| File | Purpose | Refactoring Impact |
|------|---------|-------------------|
| `client.py` | Main client class | **HIGH** - Core API |
| `transport/transport.py` | Transport base | **HIGH** - All transports inherit |
| `serde.py` | Serialization | **HIGH** - Touches all events |
| `facet_v2/*.py` | Facet definitions | **MEDIUM** - Generated from spec |
| `utils.py` | Utilities | **LOW** - Internal helpers |

#### Spark Integration

| File | Purpose | Refactoring Impact |
|------|---------|-------------------|
| `OpenLineageSparkListener.scala` | Core listener | **HIGH** - Entire integration depends on this |
| `EventEmitter.scala` | Event emission | **HIGH** - All events flow through |
| `ExecutionContext.scala` | Context management | **MEDIUM** - Lifecycle tracking |
| `ColumnLineageBuilder.scala` | Column lineage | **MEDIUM** - Complex logic |

### Dependency Graph

#### Java Client Dependencies

```
OpenLineageClient
    ├── Transport (interface)
    │   ├── HttpTransport
    │   │   └── Apache HttpClient 5.x
    │   ├── KafkaTransport
    │   │   └── Kafka Client
    │   └── CompositeTransport
    ├── CircuitBreaker (interface)
    │   ├── TimeoutCircuitBreaker
    │   └── MemoryCircuitBreaker
    ├── MeterRegistry (Micrometer)
    └── OpenLineageConfig
        └── Jackson (JSON)
```

**Key Insight:** Changes to `Transport` or `CircuitBreaker` interfaces require updating ALL implementations.

#### Python Client Dependencies

```
OpenLineageClient
    ├── Transport (abstract)
    │   ├── HttpTransport
    │   │   ├── requests (sync)
    │   │   └── httpx (async)
    │   └── KafkaTransport
    │       └── confluent-kafka
    ├── Serde
    │   └── attrs
    ├── Config
    │   └── pyyaml
    └── Filter
```

**Key Insight:** Python uses duck typing, so interface changes are less rigid but require careful testing.

---

## Refactoring Patterns & Best Practices

### Pattern 1: Extract Method

**Before:**
```java
// OpenLineageClient.java
public void emit(RunEvent event) {
    // Validate event
    if (event == null) throw new IllegalArgumentException("Event cannot be null");
    if (event.getRun() == null) throw new IllegalArgumentException("Run cannot be null");
    if (event.getJob() == null) throw new IllegalArgumentException("Job cannot be null");

    // Transform event
    event = eventTransformer.transform(event);

    // Add environment facets
    if (config.getFacets().getEnvironmentVariables() != null) {
        Map<String, String> envVars = new HashMap<>();
        for (String var : config.getFacets().getEnvironmentVariables()) {
            String value = System.getenv(var);
            if (value != null) {
                envVars.put(var, value);
            }
        }
        event.getRun().getFacets().put("environmentVariables",
            new EnvironmentVariablesRunFacet(envVars));
    }

    // Check circuit breaker
    if (circuitBreaker.isOpen()) {
        log.warn("Circuit breaker open, dropping event");
        return;
    }

    // Emit
    transport.emit(event);
}
```

**After:**
```java
public void emit(RunEvent event) {
    validateEvent(event);
    event = transformEvent(event);
    event = addEnvironmentFacets(event);

    if (isCircuitBreakerOpen()) {
        log.warn("Circuit breaker open, dropping event");
        return;
    }

    transport.emit(event);
}

private void validateEvent(RunEvent event) {
    if (event == null) {
        throw new IllegalArgumentException("Event cannot be null");
    }
    if (event.getRun() == null) {
        throw new IllegalArgumentException("Run cannot be null");
    }
    if (event.getJob() == null) {
        throw new IllegalArgumentException("Job cannot be null");
    }
}

private RunEvent transformEvent(RunEvent event) {
    return eventTransformer != null ? eventTransformer.transform(event) : event;
}

private RunEvent addEnvironmentFacets(RunEvent event) {
    List<String> envVarNames = config.getFacets().getEnvironmentVariables();
    if (envVarNames == null || envVarNames.isEmpty()) {
        return event;
    }

    Map<String, String> envVars = collectEnvironmentVariables(envVarNames);
    if (!envVars.isEmpty()) {
        event.getRun().getFacets().put("environmentVariables",
            new EnvironmentVariablesRunFacet(envVars));
    }
    return event;
}

private Map<String, String> collectEnvironmentVariables(List<String> names) {
    Map<String, String> result = new HashMap<>();
    for (String name : names) {
        String value = System.getenv(name);
        if (value != null) {
            result.put(name, value);
        }
    }
    return result;
}

private boolean isCircuitBreakerOpen() {
    return circuitBreaker != null && circuitBreaker.isOpen();
}
```

**Benefits:**
- Improved readability
- Easier testing (can test each method independently)
- Single Responsibility Principle
- Reusability

### Pattern 2: Replace Conditional with Polymorphism

**Before:**
```python
# transport/http.py
class HttpTransport(Transport):
    def emit(self, event):
        if self.config.auth.type == "api_key":
            headers = {"Authorization": f"Bearer {self.config.auth.apiKey}"}
        elif self.config.auth.type == "basic":
            auth = (self.config.auth.username, self.config.auth.password)
            headers = {}
        elif self.config.auth.type == "oauth2":
            token = self._get_oauth_token()
            headers = {"Authorization": f"Bearer {token}"}
        else:
            headers = {}

        response = requests.post(
            self.config.url,
            json=event,
            headers=headers,
            auth=auth if self.config.auth.type == "basic" else None
        )
```

**After:**
```python
# transport/auth.py
from abc import ABC, abstractmethod

class AuthProvider(ABC):
    @abstractmethod
    def apply_auth(self, request_kwargs: dict) -> dict:
        """Apply authentication to request kwargs."""
        pass

class ApiKeyAuth(AuthProvider):
    def __init__(self, api_key: str):
        self.api_key = api_key

    def apply_auth(self, request_kwargs: dict) -> dict:
        request_kwargs.setdefault("headers", {})
        request_kwargs["headers"]["Authorization"] = f"Bearer {self.api_key}"
        return request_kwargs

class BasicAuth(AuthProvider):
    def __init__(self, username: str, password: str):
        self.username = username
        self.password = password

    def apply_auth(self, request_kwargs: dict) -> dict:
        request_kwargs["auth"] = (self.username, self.password)
        return request_kwargs

class OAuth2Auth(AuthProvider):
    def __init__(self, token_url: str, client_id: str, client_secret: str):
        self.token_url = token_url
        self.client_id = client_id
        self.client_secret = client_secret
        self._token = None

    def apply_auth(self, request_kwargs: dict) -> dict:
        token = self._get_or_refresh_token()
        request_kwargs.setdefault("headers", {})
        request_kwargs["headers"]["Authorization"] = f"Bearer {token}"
        return request_kwargs

    def _get_or_refresh_token(self) -> str:
        # Token refresh logic
        if not self._token or self._is_token_expired():
            self._token = self._fetch_new_token()
        return self._token

class NoAuth(AuthProvider):
    def apply_auth(self, request_kwargs: dict) -> dict:
        return request_kwargs

# Factory
class AuthProviderFactory:
    @staticmethod
    def create(config: AuthConfig) -> AuthProvider:
        if config.type == "api_key":
            return ApiKeyAuth(config.apiKey)
        elif config.type == "basic":
            return BasicAuth(config.username, config.password)
        elif config.type == "oauth2":
            return OAuth2Auth(config.tokenUrl, config.clientId, config.clientSecret)
        else:
            return NoAuth()

# transport/http.py
class HttpTransport(Transport):
    def __init__(self, config: HttpConfig):
        self.config = config
        self.auth_provider = AuthProviderFactory.create(config.auth)

    def emit(self, event):
        request_kwargs = {
            "url": self.config.url,
            "json": event
        }
        request_kwargs = self.auth_provider.apply_auth(request_kwargs)
        response = requests.post(**request_kwargs)
```

**Benefits:**
- Open/Closed Principle (open for extension, closed for modification)
- Easy to add new auth types
- Testable in isolation
- Clearer separation of concerns

### Pattern 3: Introduce Parameter Object

**Before:**
```java
public OpenLineageClient(
    String url,
    String endpoint,
    String apiKey,
    int timeout,
    boolean verify,
    HTTPAdapter adapter,
    CircuitBreaker circuitBreaker,
    MeterRegistry meterRegistry,
    EventTransformer transformer,
    List<String> environmentVariables,
    Map<String, String> tags
) {
    // 11 parameters!
}
```

**After:**
```java
@lombok.Builder
@lombok.Value
public class OpenLineageClientConfig {
    TransportConfig transport;
    CircuitBreakerConfig circuitBreaker;
    MetricsConfig metrics;
    FacetsConfig facets;
    TagsConfig tags;

    @lombok.Builder.Default
    List<EventTransformer> transformers = Collections.emptyList();
}

public OpenLineageClient(OpenLineageClientConfig config) {
    this.config = config;
    this.transport = createTransport(config.getTransport());
    this.circuitBreaker = createCircuitBreaker(config.getCircuitBreaker());
    // ...
}

// Usage
OpenLineageClient client = new OpenLineageClient(
    OpenLineageClientConfig.builder()
        .transport(transportConfig)
        .circuitBreaker(circuitBreakerConfig)
        .metrics(metricsConfig)
        .build()
);
```

**Benefits:**
- Reduced parameter count
- Named parameters via builder
- Easy to add new configuration
- Immutability with `@Value`

### Pattern 4: Remove Duplication (DRY)

**Spark Integration Example:**

**Before (duplicated across Spark 2/3/3.2 modules):**
```scala
// In spark2/, spark3/, spark31-40/
object DatasetExtractor {
    def extractDatasets(plan: LogicalPlan): Seq[Dataset] = {
        plan match {
            case relation: HiveTableRelation =>
                Seq(Dataset(
                    namespace = s"hive://${relation.tableMeta.database}",
                    name = relation.tableMeta.identifier.table
                ))
            case scan: DataSourceScanExec =>
                scan.relation.catalogTable.map { table =>
                    Dataset(
                        namespace = extractNamespace(table),
                        name = table.identifier.table
                    )
                }.toSeq
            // ... 20 more cases, duplicated 3 times!
        }
    }
}
```

**After (shared in common module):**
```scala
// In shared/
trait DatasetExtractor {
    // Template method
    def extractDatasets(plan: LogicalPlan): Seq[Dataset] = {
        plan match {
            case relation if isHiveTable(relation) =>
                extractHiveDataset(relation)
            case scan if isDataSourceScan(scan) =>
                extractDataSourceDataset(scan)
            case _ =>
                extractVersionSpecificDataset(plan)
        }
    }

    // Common implementations
    protected def extractHiveDataset(relation: Any): Seq[Dataset] = {
        // Common logic
    }

    protected def extractDataSourceDataset(scan: Any): Seq[Dataset] = {
        // Common logic
    }

    // Hook for version-specific cases
    protected def extractVersionSpecificDataset(plan: LogicalPlan): Seq[Dataset]
}

// In spark2/
class Spark24DatasetExtractor extends DatasetExtractor {
    override protected def extractVersionSpecificDataset(plan: LogicalPlan): Seq[Dataset] = {
        // Only Spark 2.4 specific cases here
        plan match {
            case spark24SpecificCase => // ...
            case _ => Seq.empty
        }
    }
}
```

**Benefits:**
- Single source of truth (reduce from 3 copies to 1)
- Bug fixes in one place
- Easier testing
- Clear version boundaries

### Pattern 5: Null Object Pattern

**Before:**
```python
class OpenLineageClient:
    def __init__(self, transport=None):
        self.transport = transport

    def emit(self, event):
        if self.transport is None:
            log.warning("No transport configured")
            return

        if hasattr(self.transport, 'emit'):
            self.transport.emit(event)
        else:
            log.error("Transport does not have emit method")
```

**After:**
```python
class NoopTransport(Transport):
    """Null object - does nothing but satisfies Transport interface."""

    kind = "noop"

    def emit(self, event):
        # Do nothing silently
        pass

class OpenLineageClient:
    def __init__(self, transport=None):
        self.transport = transport if transport is not None else NoopTransport()

    def emit(self, event):
        # No null check needed!
        self.transport.emit(event)
```

**Benefits:**
- Eliminates null checks
- Type safety
- Clear intent
- Consistent interface

---

## Module-Specific Refactoring Guides

### Refactoring Java Client

#### Common Tasks

##### 1. Adding a New Transport

**Step-by-step:**

1. **Create transport config class:**
```java
// client/java/src/main/java/io/openlineage/client/transports/MyNewTransportConfig.java

@ToString
@EqualsAndHashCode
@Getter
@Setter
public class MyNewTransportConfig implements TransportConfig {
    @NonNull private String endpoint;
    private int timeout = 5000;
    private Map<String, String> properties = new HashMap<>();
}
```

2. **Create transport implementation:**
```java
// MyNewTransport.java

public class MyNewTransport extends Transport {
    private final MyNewTransportConfig config;

    public MyNewTransport(MyNewTransportConfig config) {
        this.config = config;
    }

    @Override
    public void emit(RunEvent event) {
        // Implementation
    }

    @Override
    public void emit(DatasetEvent event) {
        // Implementation
    }

    @Override
    public void emit(JobEvent event) {
        // Implementation
    }
}
```

3. **Create transport builder:**
```java
// MyNewTransportBuilder.java

public class MyNewTransportBuilder implements TransportBuilder {
    @Override
    public String getType() {
        return "mynew";
    }

    @Override
    public TransportConfig getConfig() {
        return new MyNewTransportConfig();
    }

    @Override
    public Transport build(TransportConfig config) {
        return new MyNewTransport((MyNewTransportConfig) config);
    }
}
```

4. **Register in factory (via SPI or explicit):**
```java
// In TransportFactory

builders.put("mynew", new MyNewTransportBuilder());
```

5. **Add tests:**
```java
// MyNewTransportTest.java

class MyNewTransportTest {
    @Test
    void testEmitRunEvent() {
        MyNewTransportConfig config = new MyNewTransportConfig();
        config.setEndpoint("http://example.com");

        MyNewTransport transport = new MyNewTransport(config);

        RunEvent event = new RunEvent(/* ... */);
        assertDoesNotThrow(() -> transport.emit(event));
    }
}
```

6. **Update documentation:**
- Add to README
- Add configuration example
- Add to transport matrix

##### 2. Adding a New Circuit Breaker Strategy

```java
// CustomCircuitBreaker.java

public class CustomCircuitBreaker implements CircuitBreaker {
    private final CustomCircuitBreakerConfig config;
    private CircuitBreakerState state = CircuitBreakerState.CLOSED;

    public CustomCircuitBreaker(CustomCircuitBreakerConfig config) {
        this.config = config;
    }

    @Override
    public CircuitBreakerState currentState() {
        // Evaluate and return state
        if (shouldOpen()) {
            state = CircuitBreakerState.OPEN;
        }
        return state;
    }

    private boolean shouldOpen() {
        // Custom logic
        return false;
    }
}
```

##### 3. Refactoring Configuration Loading

**Current issue:** Configuration loading scattered across multiple methods.

**Refactoring approach:**

```java
// Before: scattered logic in OpenLineageClient constructor

// After: dedicated ConfigurationLoader class
public class ConfigurationLoader {
    private static final List<ConfigSource> CONFIG_SOURCES = Arrays.asList(
        new UserDefinedConfigSource(),
        new YamlFileConfigSource(),
        new EnvironmentVariableConfigSource(),
        new DefaultsConfigSource()
    );

    public OpenLineageConfig load(Map<String, Object> userConfig) {
        Map<String, Object> merged = new HashMap<>();

        for (ConfigSource source : CONFIG_SOURCES) {
            Map<String, Object> config = source.load();
            merged = deepMerge(merged, config);
        }

        return OpenLineageConfig.fromMap(merged);
    }
}

interface ConfigSource {
    Map<String, Object> load();
}
```

#### Testing Strategy for Java

**Unit Tests:**
```java
@ExtendWith(MockitoExtension.class)
class OpenLineageClientTest {
    @Mock
    private Transport transport;

    @Mock
    private CircuitBreaker circuitBreaker;

    @Test
    void testEmitWithClosedCircuitBreaker() {
        when(circuitBreaker.currentState()).thenReturn(CircuitBreakerState.CLOSED);

        OpenLineageClient client = OpenLineageClient.builder()
            .transport(transport)
            .circuitBreaker(circuitBreaker)
            .build();

        RunEvent event = new RunEvent(/* ... */);
        client.emit(event);

        verify(transport, times(1)).emit(event);
    }

    @Test
    void testEmitWithOpenCircuitBreaker() {
        when(circuitBreaker.currentState()).thenReturn(CircuitBreakerState.OPEN);

        OpenLineageClient client = OpenLineageClient.builder()
            .transport(transport)
            .circuitBreaker(circuitBreaker)
            .build();

        RunEvent event = new RunEvent(/* ... */);
        client.emit(event);

        verify(transport, never()).emit(any());
    }
}
```

**Integration Tests:**
```java
@SpringBootTest
class HttpTransportIntegrationTest {
    @Autowired
    private WireMockServer wireMock;

    @Test
    void testHttpTransportWithRealConnection() {
        wireMock.stubFor(post("/api/v1/lineage")
            .willReturn(ok()));

        HttpTransportConfig config = new HttpTransportConfig();
        config.setUrl("http://localhost:" + wireMock.port());

        HttpTransport transport = new HttpTransport(config);
        transport.emit(new RunEvent(/* ... */));

        wireMock.verify(postRequestedFor(urlEqualTo("/api/v1/lineage")));
    }
}
```

### Refactoring Python Client

#### Common Tasks

##### 1. Adding Type Hints

**Before:**
```python
def emit(self, event):
    if not self.transport:
        return
    self.transport.emit(event)
```

**After:**
```python
from typing import Union
from openlineage.client.event_v2 import RunEvent, DatasetEvent, JobEvent

Event = Union[RunEvent, DatasetEvent, JobEvent]

def emit(self, event: Event) -> None:
    if not self.transport:
        return
    self.transport.emit(event)
```

**Run MyPy:**
```bash
mypy src/openlineage/client/client.py
```

##### 2. Converting to Attrs

**Before:**
```python
class TransportConfig:
    def __init__(self, type, url, timeout=5):
        self.type = type
        self.url = url
        self.timeout = timeout

    def __eq__(self, other):
        return (self.type == other.type and
                self.url == other.url and
                self.timeout == other.timeout)
```

**After:**
```python
import attr

@attr.define
class TransportConfig:
    type: str
    url: str
    timeout: int = 5
```

**Benefits:**
- Automatic `__init__`, `__eq__`, `__repr__`
- Type annotations
- Validation support
- Immutability with `frozen=True`

##### 3. Async Refactoring

**Pattern for adding async support:**

```python
# sync version
class HttpTransport(Transport):
    def emit(self, event):
        response = requests.post(self.url, json=event)
        response.raise_for_status()

# async version
class AsyncHttpTransport(Transport):
    def __init__(self, config):
        self.config = config
        self.client = httpx.AsyncClient()

    async def emit(self, event):
        response = await self.client.post(self.url, json=event)
        response.raise_for_status()

    async def close(self):
        await self.client.aclose()

# Unified interface with protocol
from typing import Protocol, Union, Awaitable

class Transport(Protocol):
    def emit(self, event) -> Union[None, Awaitable[None]]:
        ...
```

#### Testing Strategy for Python

**Unit Tests with Pytest:**
```python
# tests/test_client.py

import pytest
from openlineage.client import OpenLineageClient
from openlineage.client.transport import NoopTransport

def test_client_initialization():
    client = OpenLineageClient()
    assert client.transport is not None

def test_emit_with_noop_transport():
    client = OpenLineageClient(
        config={"transport": {"type": "noop"}}
    )

    event = RunEvent(run=Run(runId=str(uuid.uuid4())), ...)
    client.emit(event)  # Should not raise

@pytest.fixture
def mock_http_server(httpserver):
    httpserver.expect_request("/api/v1/lineage").respond_with_json({})
    return httpserver

def test_http_transport_integration(mock_http_server):
    client = OpenLineageClient(
        config={
            "transport": {
                "type": "http",
                "url": mock_http_server.url_for("/api/v1/lineage")
            }
        }
    )

    event = RunEvent(...)
    client.emit(event)

    assert len(mock_http_server.log) == 1
```

**Property-Based Testing with Hypothesis:**
```python
from hypothesis import given, strategies as st

@given(st.text(min_size=1), st.integers(min_value=0))
def test_config_merge_is_commutative(key, value):
    config1 = {key: value}
    config2 = {}

    result1 = deep_merge_dicts(config1, config2)
    result2 = deep_merge_dicts(config2, config1)

    assert result1[key] == result2[key]
```

### Refactoring Spark Integration

#### Common Challenges

##### 1. Handling Multiple Spark Versions

**Strategy: Adapter Pattern**

```scala
// shared/src/main/scala/io/openlineage/spark/agent/lifecycle/plan/PlanUtils.scala

trait PlanUtils {
    // Common interface
    def extractTables(plan: LogicalPlan): Seq[TableIdentifier]

    // Version-specific hook
    protected def extractTablesVersionSpecific(plan: LogicalPlan): Seq[TableIdentifier]
}

// spark2/src/main/scala/.../Spark24PlanUtils.scala
object Spark24PlanUtils extends PlanUtils {
    override protected def extractTablesVersionSpecific(plan: LogicalPlan): Seq[TableIdentifier] = {
        // Spark 2.4 specific logic
        plan match {
            case InsertIntoTable(table, _, _, _) => Seq(table.identifier)
            case _ => Seq.empty
        }
    }
}

// spark3/src/main/scala/.../Spark30PlanUtils.scala
object Spark30PlanUtils extends PlanUtils {
    override protected def extractTablesVersionSpecific(plan: LogicalPlan): Seq[TableIdentifier] = {
        // Spark 3.0 specific logic
        plan match {
            case AppendData(table, _, _, _, _) => extractFromV2Table(table)
            case _ => Seq.empty
        }
    }
}

// Factory selects correct version
object PlanUtilsFactory {
    def create(): PlanUtils = {
        val version = org.apache.spark.SPARK_VERSION
        version match {
            case v if v.startsWith("2.4") => Spark24PlanUtils
            case v if v.startsWith("3.0") => Spark30PlanUtils
            case v if v.startsWith("3.1") => Spark31PlanUtils
            case v if v.startsWith("3.2") => Spark32PlanUtils
            case _ => throw new UnsupportedOperationException(s"Spark $version not supported")
        }
    }
}
```

##### 2. Column Lineage Extraction

**Refactoring approach:**

```scala
// Before: monolithic method with 300+ lines

// After: decomposed into steps
object ColumnLineageBuilder {
    def build(plan: LogicalPlan): ColumnLineageGraph = {
        val expressionTree = buildExpressionTree(plan)
        val dependencies = extractDependencies(expressionTree)
        val lineageEdges = buildLineageEdges(dependencies)
        ColumnLineageGraph(lineageEdges)
    }

    private def buildExpressionTree(plan: LogicalPlan): ExpressionTree = {
        // Step 1: Build AST
    }

    private def extractDependencies(tree: ExpressionTree): Map[Column, Set[Column]] = {
        // Step 2: Extract column dependencies
    }

    private def buildLineageEdges(deps: Map[Column, Set[Column]]): Seq[LineageEdge] = {
        // Step 3: Create graph edges
    }
}
```

#### Testing Spark Integration

```scala
class OpenLineageSparkListenerSpec extends FlatSpec with Matchers {
    "OpenLineageSparkListener" should "emit START event on job start" in {
        val mockTransport = mock[Transport]
        val listener = new OpenLineageSparkListener(mockTransport)

        val jobStart = SparkListenerJobStart(
            jobId = 0,
            time = System.currentTimeMillis(),
            stageInfos = Seq.empty
        )

        listener.onJobStart(jobStart)

        verify(mockTransport, times(1)).emit(any[RunEvent])
    }

    it should "extract datasets from HiveTableRelation" in {
        val relation = HiveTableRelation(
            tableMeta = CatalogTable(
                identifier = TableIdentifier("my_table", Some("my_db")),
                // ...
            ),
            // ...
        )

        val datasets = DatasetExtractor.extract(relation)

        datasets should have size 1
        datasets.head.namespace should be ("hive://my_db")
        datasets.head.name should be ("my_table")
    }
}
```

### Refactoring SQL Parser (Rust)

#### Common Tasks

##### 1. Adding New SQL Dialect

```rust
// integration/sql/impl/src/dialect.rs

use sqlparser::dialect::Dialect;

#[derive(Debug)]
pub struct CustomDialect;

impl Dialect for CustomDialect {
    fn is_identifier_start(&self, ch: char) -> bool {
        // Custom rules
        ch.is_alphabetic() || ch == '_' || ch == '$'
    }

    fn is_identifier_part(&self, ch: char) -> bool {
        ch.is_alphanumeric() || ch == '_' || ch == '$'
    }
}

// Add to dialect resolver
pub fn get_dialect(name: &str) -> Box<dyn Dialect> {
    match name.to_lowercase().as_str() {
        "ansi" => Box::new(AnsiDialect {}),
        "postgres" => Box::new(PostgreSqlDialect {}),
        "custom" => Box::new(CustomDialect {}),
        _ => Box::new(GenericDialect {}),
    }
}
```

##### 2. Refactoring FFI Interface

**Python FFI (PyO3):**

```rust
// integration/sql/iface-py/src/lib.rs

use pyo3::prelude::*;

#[pyclass]
struct SqlParser {
    dialect: String,
}

#[pymethods]
impl SqlParser {
    #[new]
    fn new(dialect: String) -> Self {
        SqlParser { dialect }
    }

    fn parse(&self, sql: &str) -> PyResult<SqlMeta> {
        let result = parse_sql(sql, &self.dialect)
            .map_err(|e| PyErr::new::<pyo3::exceptions::PyValueError, _>(
                format!("Parse error: {}", e)
            ))?;

        Ok(SqlMeta {
            inputs: result.inputs,
            outputs: result.outputs,
        })
    }
}

#[pymodule]
fn openlineage_sql(_py: Python, m: &PyModule) -> PyResult<()> {
    m.add_class::<SqlParser>()?;
    Ok(())
}
```

**Java FFI (JNI):**

```rust
// integration/sql/iface-java/src/main/rust/lib.rs

use jni::JNIEnv;
use jni::objects::{JClass, JString};
use jni::sys::jstring;

#[no_mangle]
pub extern "system" fn Java_io_openlineage_sql_SqlParser_parse(
    env: JNIEnv,
    _class: JClass,
    sql: JString,
    dialect: JString,
) -> jstring {
    let sql: String = env.get_string(sql).expect("Invalid SQL string").into();
    let dialect: String = env.get_string(dialect).expect("Invalid dialect").into();

    let result = parse_sql(&sql, &dialect).unwrap();
    let json = serde_json::to_string(&result).unwrap();

    let output = env.new_string(json).expect("Couldn't create Java string");
    output.into_inner()
}
```

---

## Testing Strategy

### Test Pyramid

```
         ╱╲
        ╱  ╲  E2E Tests (5%)
       ╱    ╲  - Full integration with Spark/Flink
      ╱      ╲  - Docker-based backend tests
     ╱        ╲
    ╱──────────╲ Integration Tests (20%)
   ╱            ╲ - Transport integration
  ╱              ╲ - Config loading
 ╱                ╲ - Multi-module interaction
╱──────────────────╲ Unit Tests (75%)
                      - Pure functions
                      - Mocked dependencies
                      - Fast feedback
```

### Test Categories

#### 1. Unit Tests

**Java (JUnit 5):**
```java
@Test
@DisplayName("Should merge configs with correct precedence")
void testConfigMerge() {
    Map<String, Object> base = Map.of("timeout", 5, "url", "http://base");
    Map<String, Object> override = Map.of("timeout", 10);

    Map<String, Object> result = ConfigMerger.merge(base, override);

    assertEquals(10, result.get("timeout")); // Overridden
    assertEquals("http://base", result.get("url")); // Preserved
}
```

**Python (Pytest):**
```python
def test_config_merge():
    base = {"timeout": 5, "url": "http://base"}
    override = {"timeout": 10}

    result = deep_merge_dicts(base, override)

    assert result["timeout"] == 10  # Overridden
    assert result["url"] == "http://base"  # Preserved
```

#### 2. Integration Tests

**Testing Transport End-to-End:**
```java
@Testcontainers
class KafkaTransportIntegrationTest {
    @Container
    static KafkaContainer kafka = new KafkaContainer(
        DockerImageName.parse("confluentinc/cp-kafka:7.4.0")
    );

    @Test
    void testKafkaTransportSendsEvents() throws Exception {
        // Setup consumer
        KafkaConsumer<String, String> consumer = createConsumer(kafka.getBootstrapServers());
        consumer.subscribe(List.of("openlineage.events"));

        // Setup transport
        KafkaTransportConfig config = new KafkaTransportConfig();
        config.setBootstrapServers(kafka.getBootstrapServers());
        config.setTopicName("openlineage.events");

        KafkaTransport transport = new KafkaTransport(config);

        // Emit event
        RunEvent event = createTestRunEvent();
        transport.emit(event);

        // Verify
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofSeconds(10));
        assertEquals(1, records.count());

        String eventJson = records.iterator().next().value();
        assertTrue(eventJson.contains(event.getRun().getRunId().toString()));
    }
}
```

#### 3. End-to-End Tests

**Spark Integration Test:**
```scala
class SparkE2ETest extends FunSuite with BeforeAndAfterAll {
    var spark: SparkSession = _
    var mockBackend: WireMockServer = _

    override def beforeAll(): Unit = {
        mockBackend = new WireMockServer(8080)
        mockBackend.start()

        spark = SparkSession.builder()
            .appName("OpenLineage E2E Test")
            .master("local[*]")
            .config("spark.openlineage.transport.type", "http")
            .config("spark.openlineage.transport.url", "http://localhost:8080")
            .config("spark.extraListeners", "io.openlineage.spark.agent.OpenLineageSparkListener")
            .getOrCreate()
    }

    test("Spark job should emit lineage events") {
        mockBackend.stubFor(post("/api/v1/lineage").willReturn(ok()))

        // Run Spark job
        spark.sql("CREATE TABLE test_table (id INT, name STRING)")
        spark.sql("INSERT INTO test_table VALUES (1, 'Alice')")

        // Verify events sent
        mockBackend.verify(atLeast(2), postRequestedFor(urlEqualTo("/api/v1/lineage")))

        val requests = mockBackend.findAll(postRequestedFor(urlEqualTo("/api/v1/lineage")))
        val events = requests.asScala.map(r => parseJson(r.getBodyAsString))

        // Verify START and COMPLETE events
        assert(events.exists(_.eventType == "START"))
        assert(events.exists(_.eventType == "COMPLETE"))
    }
}
```

### Test Data Management

**Fixtures:**
```python
# tests/conftest.py

import pytest
from openlineage.client.event_v2 import *

@pytest.fixture
def sample_run_event():
    return RunEvent(
        eventTime="2026-01-11T10:00:00.000Z",
        eventType=RunState.START,
        run=Run(runId=str(uuid.uuid4())),
        job=Job(namespace="default", name="test_job"),
        inputs=[],
        outputs=[],
        producer="test_producer"
    )

@pytest.fixture
def http_config():
    return {
        "type": "http",
        "url": "http://localhost:5000",
        "timeout": 10
    }
```

**Snapshot Testing:**
```python
# tests/test_serialization.py

def test_run_event_serialization(snapshot, sample_run_event):
    json_output = Serde.to_json(sample_run_event)
    snapshot.assert_match(json_output, "run_event.json")
```

### Performance Testing

**Benchmark Java Transport:**
```java
@State(Scope.Benchmark)
public class TransportBenchmark {
    private HttpTransport transport;
    private RunEvent event;

    @Setup
    public void setup() {
        transport = new HttpTransport(config);
        event = createLargeRunEvent(); // With 1000 input datasets
    }

    @Benchmark
    @BenchmarkMode(Mode.Throughput)
    public void benchmarkEmit() {
        transport.emit(event);
    }
}
```

---

## Code Quality & Standards

### Code Formatting

#### Java (Spotless)

**Configuration:** `client/java/build.gradle`
```gradle
spotless {
    java {
        googleJavaFormat('1.17.0')
        importOrder()
        removeUnusedImports()
        trimTrailingWhitespace()
        endWithNewline()
    }
}
```

**Run:**
```bash
./gradlew spotlessApply  # Format code
./gradlew spotlessCheck  # Verify formatting
```

#### Python (Ruff)

**Configuration:** `client/python/pyproject.toml`
```toml
[tool.ruff]
line-length = 120
target-version = "py39"

[tool.ruff.lint]
select = [
    "E",   # pycodestyle errors
    "F",   # pyflakes
    "I",   # isort
    "UP",  # pyupgrade
    "B",   # flake8-bugbear
]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
```

**Run:**
```bash
ruff check src/  # Lint
ruff format src/  # Format
```

### Static Analysis

#### Java (PMD)

```bash
./gradlew pmdMain
```

**Common issues to fix:**
- Unused variables
- Overly complex methods (cognitive complexity > 15)
- Missing null checks
- Resource leaks

#### Python (MyPy)

```bash
mypy src/openlineage/client/
```

**Common issues:**
- Missing type hints
- Incompatible return types
- Optional handling

### Code Review Checklist

**Before submitting PR:**

- [ ] All tests pass (`./gradlew test` or `pytest`)
- [ ] Code formatted (`spotlessApply` or `ruff format`)
- [ ] No linting errors (`pmdMain` or `ruff check`)
- [ ] Type checking passes (Java: compile, Python: `mypy`)
- [ ] Added tests for new functionality
- [ ] Updated documentation (README, docstrings)
- [ ] Backward compatibility maintained
- [ ] No hardcoded secrets or credentials
- [ ] Error handling added
- [ ] Logging added at appropriate levels

---

## Common Refactoring Scenarios

### Scenario 1: Extracting Shared Logic from Spark Versions

**Problem:** Same logic duplicated across `spark2/`, `spark3/`, `spark31-40/`

**Steps:**

1. **Identify common code:**
```bash
# Compare files
diff integration/spark/spark2/src/.../DatasetExtractor.scala \
     integration/spark/spark3/src/.../DatasetExtractor.scala
```

2. **Extract to shared module:**
```scala
// integration/spark/shared/src/main/scala/.../CommonDatasetExtractor.scala

trait CommonDatasetExtractor {
    def extractDatasets(plan: LogicalPlan): Seq[InputDataset] = {
        plan match {
            case relation: HiveTableRelation => extractHiveTable(relation)
            case scan: LogicalRelation => extractLogicalRelation(scan)
            case _ => extractVersionSpecific(plan)
        }
    }

    protected def extractHiveTable(relation: HiveTableRelation): Seq[InputDataset] = {
        // Common implementation - works for all Spark versions
        Seq(InputDataset(
            namespace = s"hive://${relation.tableMeta.database.getOrElse("default")}",
            name = relation.tableMeta.identifier.table
        ))
    }

    // Hook for version-specific logic
    protected def extractVersionSpecific(plan: LogicalPlan): Seq[InputDataset]
}
```

3. **Update version-specific modules:**
```scala
// spark2/
object Spark24DatasetExtractor extends CommonDatasetExtractor {
    override protected def extractVersionSpecific(plan: LogicalPlan): Seq[InputDataset] = {
        plan match {
            case InsertIntoTable(...) => // Spark 2.4 specific
            case _ => Seq.empty
        }
    }
}
```

4. **Write tests:**
```scala
class CommonDatasetExtractorSpec extends FlatSpec {
    "CommonDatasetExtractor" should "extract Hive tables correctly" in {
        val extractor = Spark24DatasetExtractor // or any version
        val relation = createHiveTableRelation("db", "table")

        val datasets = extractor.extractDatasets(relation)

        assert(datasets.size == 1)
        assert(datasets.head.namespace == "hive://db")
        assert(datasets.head.name == "table")
    }
}
```

### Scenario 2: Migrating Java Code to Use Builder Pattern

**Problem:** Constructor has too many parameters

**Steps:**

1. **Create builder class:**
```java
@lombok.Builder
@lombok.Value
public class HttpTransportConfig implements TransportConfig {
    @NonNull String url;

    @lombok.Builder.Default
    String endpoint = "api/v1/lineage";

    @lombok.Builder.Default
    int timeout = 5000;

    @lombok.Builder.Default
    boolean verifySsl = true;

    AuthConfig auth;
    Map<String, String> headers;
}
```

2. **Update constructor:**
```java
// Old constructor marked deprecated
@Deprecated
public HttpTransport(String url, int timeout, boolean verifySsl, AuthConfig auth) {
    this(HttpTransportConfig.builder()
        .url(url)
        .timeout(timeout)
        .verifySsl(verifySsl)
        .auth(auth)
        .build());
}

// New constructor
public HttpTransport(HttpTransportConfig config) {
    this.config = config;
    this.httpClient = createHttpClient(config);
}
```

3. **Update call sites:**
```java
// Before
HttpTransport transport = new HttpTransport(
    "http://localhost:5000",
    10000,
    true,
    new ApiKeyAuth("secret")
);

// After
HttpTransport transport = new HttpTransport(
    HttpTransportConfig.builder()
        .url("http://localhost:5000")
        .timeout(10000)
        .verifySsl(true)
        .auth(new ApiKeyAuth("secret"))
        .build()
);
```

4. **Add deprecation notice and migration timeline:**
```java
/**
 * @deprecated Use {@link #HttpTransport(HttpTransportConfig)} instead.
 * This constructor will be removed in version 2.0.
 */
@Deprecated(since = "1.5.0", forRemoval = true)
public HttpTransport(String url, int timeout, ...) {
    // ...
}
```

### Scenario 3: Adding Async Support to Python Client

**Problem:** Blocking HTTP calls in high-throughput scenarios

**Steps:**

1. **Create async transport interface:**
```python
from typing import Protocol, Union, Awaitable

class Transport(Protocol):
    """Base transport that supports both sync and async."""

    def emit(self, event: Event) -> Union[None, Awaitable[None]]:
        ...

    def close(self, timeout: float = -1.0) -> Union[bool, Awaitable[bool]]:
        ...
```

2. **Implement async HTTP transport:**
```python
import httpx
from openlineage.client.transport import Transport

class AsyncHttpTransport(Transport):
    def __init__(self, config: HttpConfig):
        self.config = config
        self.client = httpx.AsyncClient(
            timeout=config.timeout,
            verify=config.verify
        )

    async def emit(self, event: Event) -> None:
        json_data = Serde.to_dict(event)
        response = await self.client.post(
            self.config.url,
            json=json_data,
            headers=self._get_headers()
        )
        response.raise_for_status()

    async def close(self, timeout: float = -1.0) -> bool:
        await self.client.aclose()
        return True
```

3. **Update client to support both:**
```python
import asyncio
import inspect

class OpenLineageClient:
    def emit(self, event: Event) -> None:
        result = self.transport.emit(event)

        # If transport returns coroutine, run it
        if inspect.iscoroutine(result):
            asyncio.run(result)

    async def emit_async(self, event: Event) -> None:
        """Async version for use in async contexts."""
        result = self.transport.emit(event)

        if inspect.iscoroutine(result):
            await result
```

4. **Usage:**
```python
# Sync usage (unchanged)
client = OpenLineageClient(config={"transport": {"type": "http", ...}})
client.emit(event)

# Async usage
async_client = OpenLineageClient(config={"transport": {"type": "async_http", ...}})
await async_client.emit_async(event)

# Or in async context manager
async with OpenLineageAsyncClient(config) as client:
    await client.emit(event)
```

---

## Performance Optimization

### Profiling

#### Java (JFR - Java Flight Recorder)

```bash
# Enable JFR
java -XX:StartFlightRecording=duration=60s,filename=recording.jfr \
     -jar openlineage-client.jar

# Analyze with JMC (Java Mission Control)
jmc recording.jfr
```

**Look for:**
- Hot methods (CPU usage)
- Garbage collection pauses
- Lock contention
- I/O operations

#### Python (cProfile)

```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()

# Code to profile
client = OpenLineageClient()
for i in range(1000):
    client.emit(create_event())

profiler.disable()
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats(20)  # Top 20 functions
```

### Optimization Techniques

#### 1. Lazy Initialization

**Before:**
```python
class OpenLineageClient:
    def __init__(self, config=None):
        self.config = self._load_config(config)  # Expensive!
        self.transport = self._create_transport()  # Expensive!
```

**After:**
```python
class OpenLineageClient:
    def __init__(self, config=None):
        self._user_config = config
        self._config = None  # Lazy
        self._transport = None  # Lazy

    @property
    def config(self):
        if self._config is None:
            self._config = self._load_config(self._user_config)
        return self._config

    @property
    def transport(self):
        if self._transport is None:
            self._transport = self._create_transport()
        return self._transport
```

#### 2. Object Pooling

**HTTP Connection Pooling:**
```java
// Use Apache HttpClient with connection pooling
PoolingHttpClientConnectionManager connManager =
    new PoolingHttpClientConnectionManager();
connManager.setMaxTotal(100);
connManager.setDefaultMaxPerRoute(20);

CloseableHttpClient httpClient = HttpClients.custom()
    .setConnectionManager(connManager)
    .build();
```

#### 3. Batch Processing

**Before (one-by-one):**
```python
for event in events:
    transport.emit(event)  # 100 HTTP calls
```

**After (batched):**
```python
class BatchTransport(Transport):
    def __init__(self, delegate: Transport, batch_size: int = 100):
        self.delegate = delegate
        self.batch_size = batch_size
        self.buffer = []

    def emit(self, event: Event) -> None:
        self.buffer.append(event)
        if len(self.buffer) >= self.batch_size:
            self.flush()

    def flush(self) -> None:
        if self.buffer:
            self.delegate.emit_batch(self.buffer)
            self.buffer.clear()
```

#### 4. Caching

**Config parsing cache:**
```python
from functools import lru_cache

class ConfigLoader:
    @lru_cache(maxsize=1)
    def load_yaml(self, path: str) -> dict:
        with open(path) as f:
            return yaml.safe_load(f)
```

#### 5. Async I/O

**Concurrent event emission:**
```python
import asyncio

class AsyncBatchTransport:
    async def emit_batch(self, events: list[Event]) -> None:
        tasks = [self._emit_one(event) for event in events]
        await asyncio.gather(*tasks)

    async def _emit_one(self, event: Event) -> None:
        async with httpx.AsyncClient() as client:
            await client.post(self.url, json=event)
```

---

## Troubleshooting Guide

### Common Issues

#### 1. NoClassDefFoundError (Java)

**Symptom:**
```
java.lang.NoClassDefFoundError: io/openlineage/client/OpenLineageClient
```

**Cause:** Dependency conflict or missing JAR

**Solution:**
```bash
# Check classpath
./gradlew dependencies

# Ensure all transitive dependencies included
# Use shadow JAR for fat JAR
./gradlew shadowJar
```

#### 2. CircuitBreaker Always Open

**Symptom:** Events not being emitted, logs show circuit breaker open

**Debugging:**
```java
// Add detailed logging
circuitBreaker.currentState(); // Check state
log.info("Circuit breaker state: {}, reason: {}",
    circuitBreaker.currentState(),
    circuitBreaker.getReason());

// Check metrics
meterRegistry.get("openlineage.circuitbreaker.state").gauge().value();
```

**Common causes:**
- Timeout too aggressive
- Backend unreachable
- Memory threshold exceeded

#### 3. Python Import Error

**Symptom:**
```
ImportError: cannot import name 'OpenLineageClient' from 'openlineage.client'
```

**Solution:**
```bash
# Reinstall in editable mode
pip uninstall openlineage-python
pip install -e .

# Check installed version
pip show openlineage-python

# Check Python path
python -c "import sys; print(sys.path)"
```

#### 4. Spark Column Lineage Missing

**Symptom:** Events emitted but no column lineage in outputs

**Debugging:**
```scala
// Enable debug logging
spark.sparkContext.setLogLevel("DEBUG")

// Check if column lineage visitor is registered
// Look for logs like:
// "Visiting expression: Alias(col, name)"
```

**Common causes:**
- `SELECT *` queries (limitation)
- JDBC data sources (limitation)
- Complex UDFs (not supported)

#### 5. Configuration Not Loading

**Symptom:** Using console transport despite YAML config

**Debugging:**
```python
import logging
logging.getLogger("openlineage.client").setLevel(logging.DEBUG)

client = OpenLineageClient()
# Check logs for:
# "Using content of OpenLineage config file: /path/to/file"
# "OpenLineage config file is missing: /path"
```

**Solution:**
```bash
# Verify file exists and is readable
ls -la openlineage.yml
cat openlineage.yml  # Check syntax

# Set explicit path
export OPENLINEAGE_CONFIG=/path/to/openlineage.yml

# Or pass as argument
client = OpenLineageClient(config={"transport": {...}})
```

---

## Appendix: Refactoring Checklist

### Before Starting

- [ ] Understand the current implementation
- [ ] Read existing tests
- [ ] Check for related issues/PRs
- [ ] Discuss approach with team (for large changes)
- [ ] Create feature branch from main

### During Refactoring

- [ ] Make one logical change at a time
- [ ] Run tests after each change
- [ ] Keep commits atomic and well-described
- [ ] Update documentation as you go
- [ ] Add tests for new code paths

### Before Submitting PR

- [ ] All tests pass (unit + integration)
- [ ] Code formatted (Spotless/Ruff)
- [ ] No linting errors (PMD/Ruff)
- [ ] Backward compatibility verified
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] PR description explains what/why/how

### After PR Merged

- [ ] Update local main branch
- [ ] Delete feature branch
- [ ] Monitor CI/CD for integration issues
- [ ] Respond to user feedback

---

**Document Version:** 1.0
**Last Updated:** 2026-01-11
**Next Review:** 2026-07-11
