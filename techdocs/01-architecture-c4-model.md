# OpenLineage Architecture Documentation (C4 Model)

> **Document Version:** 1.0
> **Date:** 2026-01-11
> **Author:** Technical Architecture Team
> **Status:** Active

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [C4 Model Level 1: System Context](#c4-level-1-system-context)
3. [C4 Model Level 2: Container](#c4-level-2-container)
4. [C4 Model Level 3: Component](#c4-level-3-component)
5. [C4 Model Level 4: Code](#c4-level-4-code)
6. [Architecture Review & Analysis](#architecture-review--analysis)
7. [Improvement Recommendations](#improvement-recommendations)
8. [Technical Debt & Risks](#technical-debt--risks)

---

## Executive Summary

OpenLineage is an open-source standard for metadata and lineage collection designed to instrument data jobs as they're running. It's an LF AI & Data Foundation Graduate project that provides a generic, extensible model for capturing run, job, and dataset lineage across heterogeneous data platforms.

**Key Architectural Characteristics:**
- **Pattern:** Event-Driven Architecture with Plugin System
- **Deployment Model:** Embedded Library (Java, Python) + JVM Agent
- **Integration Strategy:** Non-invasive instrumentation
- **Extensibility:** Facet-based metadata system
- **Transport Layer:** Pluggable backends (HTTP, Kafka, Cloud-native)

---

## C4 Level 1: System Context

### System Context Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Data Platform Ecosystem                       │
│                                                                       │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐          │
│  │ Apache Spark │    │ Apache Flink │    │     dbt      │          │
│  │   Cluster    │    │   Cluster    │    │   Project    │          │
│  └───────┬──────┘    └───────┬──────┘    └───────┬──────┘          │
│          │                    │                    │                  │
│          │ (instrumented)     │ (instrumented)     │ (instrumented)  │
│          │                    │                    │                  │
│          └────────────────────┴────────────────────┘                 │
│                               │                                       │
│                               ▼                                       │
│                    ┌─────────────────────┐                           │
│                    │                     │                           │
│                    │   OpenLineage      │◄─────── Config Files      │
│                    │   Client Library   │         (YAML, ENV)       │
│                    │                     │                           │
│                    └──────────┬──────────┘                           │
│                               │                                       │
│          ┌────────────────────┼────────────────────┐                 │
│          │                    │                    │                  │
│          ▼                    ▼                    ▼                  │
│   ┌─────────────┐      ┌─────────────┐     ┌─────────────┐         │
│   │   Marquez   │      │    Kafka    │     │ AWS DataZone│         │
│   │   Backend   │      │   Cluster   │     │  / GCP      │         │
│   └─────────────┘      └─────────────┘     └─────────────┘         │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘

External Actors:
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│  Data        │         │  Platform    │         │  Governance  │
│  Engineers   │────────▶│  Operators   │◄────────│  Teams       │
└──────────────┘         └──────────────┘         └──────────────┘
       │                        │                        │
       └────────────────────────┴────────────────────────┘
                                │
                                ▼
                      Access lineage through
                      metadata backends
```

### Context Description

**OpenLineage System** acts as a **metadata collection layer** that sits between:

1. **Data Processing Platforms** (North)
   - Apache Spark (batch/streaming)
   - Apache Flink (streaming)
   - dbt (transformation framework)
   - Apache Airflow (orchestration)
   - Future: Any data processing system

2. **Metadata Backends** (South)
   - Marquez (reference implementation)
   - Apache Kafka (event streaming)
   - Cloud-native lineage services (AWS DataZone, GCP Lineage)
   - Datadog (observability)
   - Custom backends via plugin architecture

3. **External Users** (East/West)
   - Data Engineers: Track pipeline execution
   - Platform Operators: Monitor data infrastructure
   - Governance Teams: Enforce compliance and audit trails

### Key Interactions

| From | To | Protocol | Purpose |
|------|-----|----------|---------|
| Spark/Flink/dbt | OpenLineage Client | In-process (JVM/Python) | Lineage event emission |
| OpenLineage Client | HTTP Backend | REST API (JSON) | Send lineage events |
| OpenLineage Client | Kafka | Binary protocol | Publish events to topics |
| OpenLineage Client | Cloud Services | Native APIs (AWS/GCP) | Cloud-native integration |
| Configuration System | OpenLineage Client | File/Env Vars (YAML) | Dynamic configuration |

---

## C4 Level 2: Container

### Container Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          OpenLineage System                                  │
│                                                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │                         Client Libraries                                │ │
│  │                                                                          │ │
│  │  ┌──────────────────────────┐      ┌──────────────────────────┐       │ │
│  │  │   Java Client Library    │      │  Python Client Library   │       │ │
│  │  │  (openlineage-java)      │      │  (openlineage-python)    │       │ │
│  │  │                          │      │                          │       │ │
│  │  │  - OpenLineageClient     │      │  - OpenLineageClient     │       │ │
│  │  │  - Transport Layer       │      │  - Transport Layer       │       │ │
│  │  │  - Circuit Breaker       │      │  - Filter System         │       │ │
│  │  │  - Metrics (Micrometer)  │      │  - Config Management     │       │ │
│  │  │  - Config Management     │      │  - Serde (JSON)          │       │ │
│  │  │                          │      │                          │       │ │
│  │  │  Language: Java 8+       │      │  Language: Python 3.9+   │       │ │
│  │  │  Build: Gradle           │      │  Build: UV/PyProject     │       │ │
│  │  └────────────┬─────────────┘      └────────────┬─────────────┘       │ │
│  │               │                                  │                      │ │
│  └───────────────┼──────────────────────────────────┼──────────────────────┘ │
│                  │                                  │                        │
│  ┌───────────────┼──────────────────────────────────┼──────────────────────┐ │
│  │               │     Integration Layer            │                      │ │
│  │               │                                  │                      │ │
│  │  ┌────────────▼────────────┐      ┌──────────────▼──────────┐         │ │
│  │  │  Spark Integration      │      │  dbt Integration        │         │ │
│  │  │  (JVM Agent/Listener)   │      │  (Python Wrapper)       │         │ │
│  │  │                         │      │                         │         │ │
│  │  │  - SparkListener        │      │  - Manifest Parser      │         │ │
│  │  │  - SQL Handler          │      │  - Adapter Support      │         │ │
│  │  │  - Column Lineage       │      │  - Column Lineage       │         │ │
│  │  │  - Multi-version (2-4)  │      │  - Multi-adapter        │         │ │
│  │  │                         │      │                         │         │ │
│  │  │  Language: Scala        │      │  Language: Python       │         │ │
│  │  └─────────────────────────┘      └─────────────────────────┘         │ │
│  │                                                                          │ │
│  │  ┌─────────────────────────┐      ┌─────────────────────────┐         │ │
│  │  │  Flink Integration      │      │  SQL Parser             │         │ │
│  │  │  (JVM Agent)            │      │  (Rust Library)         │         │ │
│  │  │                         │      │                         │         │ │
│  │  │  - FlinkListener        │      │  - Multi-dialect        │         │ │
│  │  │  - Table Lineage        │      │  - Python FFI (PyO3)    │         │ │
│  │  │                         │      │  - Java FFI (JNI)       │         │ │
│  │  │                         │      │                         │         │ │
│  │  │  Language: Scala/Java   │      │  Language: Rust         │         │ │
│  │  └─────────────────────────┘      └─────────────────────────┘         │ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
│  ┌──────────────────────────────────────────────────────────────────────────┐ │
│  │                        Specification Layer                                │ │
│  │                                                                            │ │
│  │  ┌──────────────────────────────────────────────────────────────────────┐│ │
│  │  │  OpenLineage Specification (JSON Schema + OpenAPI)                   ││ │
│  │  │                                                                        ││ │
│  │  │  - OpenLineage.json (JSON Schema 2020-12)                            ││ │
│  │  │  - OpenLineage.yml (OpenAPI 3.x)                                     ││ │
│  │  │  - Facet Registry                                                     ││ │
│  │  │  - Code Generators                                                    ││ │
│  │  │                                                                        ││ │
│  │  │  Storage: /spec directory                                            ││ │
│  │  └──────────────────────────────────────────────────────────────────────┘│ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘

External Dependencies:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  HTTP/REST   │  │    Kafka     │  │     S3/GCS   │  │  Cloud APIs  │
│   Backends   │  │   Clusters   │  │   Storage    │  │  (AWS/GCP)   │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
```

### Container Descriptions

#### 1. Java Client Library (`client/java/`)

**Technology:** Java 8+ (built with Java 17), Gradle
**Responsibilities:**
- Core lineage event creation and emission
- Transport abstraction layer (HTTP, Kafka, S3, Kinesis, etc.)
- Circuit breaker patterns for resilience
- Metrics collection (Micrometer integration)
- Configuration management with hierarchical merging
- Dataset namespace resolution
- Event transformation pipelines

**Key Dependencies:**
- Jackson 2.15.3 (JSON serialization)
- Apache HttpComponents 5.5.1
- Micrometer 1.16.0
- Lombok 1.18.42

**Deployment:** Maven Central (`io.openlineage:openlineage-java`)

#### 2. Python Client Library (`client/python/`)

**Technology:** Python 3.9-3.13, UV/PyProject
**Responsibilities:**
- Python-native lineage API
- Transport implementations (HTTP sync/async, Kafka, File, Console)
- Event filtering system
- Configuration from YAML/env vars/dicts
- Cloud-native integrations (DataZone, GCP Lineage, Datadog)
- Serialization/deserialization

**Key Dependencies:**
- attrs 20.0+
- requests 2.32.4, httpx 0.27.0
- pyyaml 5.4+
- confluent-kafka 2.1.1+

**Deployment:** PyPI (`openlineage-python`)

#### 3. Spark Integration (`integration/spark/`)

**Technology:** Scala 2.12/2.13, Java
**Responsibilities:**
- Spark job instrumentation via Listener pattern
- Multi-version support (Spark 2.4, 3.x, 4.0)
- SQL execution context tracking
- Column-level lineage extraction
- RDD lineage support
- Databricks compatibility

**Integration Method:** JVM agent (`-javaagent`) or SparkListener registration

#### 4. dbt Integration (`integration/dbt/`)

**Technology:** Python
**Responsibilities:**
- dbt manifest and artifact parsing
- Multi-adapter support (BigQuery, Snowflake, Redshift, etc.)
- Column-level lineage from dbt models
- Metadata extraction from dbt graph

**Integration Method:** CLI wrapper (`dbt-ol run`)

#### 5. Flink Integration (`integration/flink/`)

**Technology:** Java/Scala
**Responsibilities:**
- Flink job instrumentation
- Table API lineage capture
- Streaming and batch support

**Integration Method:** JVM agent

#### 6. SQL Parser (`integration/sql/`)

**Technology:** Rust (core), PyO3 (Python FFI), JNI (Java FFI)
**Responsibilities:**
- High-performance SQL parsing
- Multi-dialect support (BigQuery, Postgres, Snowflake, etc.)
- Table lineage extraction
- Column lineage extraction

**Build:** Cargo (Rust), Maturin (Python wheels)

#### 7. Specification Container (`spec/`)

**Technology:** JSON Schema 2020-12, OpenAPI 3.x
**Responsibilities:**
- Define canonical data model
- Schema validation
- API contract definition
- Code generation source of truth

**Storage:** Version-controlled specification files

### Data Flow

```
┌─────────────┐
│ Spark Job   │
│ Execution   │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│ SparkListener       │
│ (captures events)   │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ Java Client         │
│ - Transform event   │
│ - Apply filters     │
│ - Circuit breaker   │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ Transport Layer     │
│ (HTTP/Kafka/Cloud)  │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│ Marquez Backend     │
│ (stores lineage)    │
└─────────────────────┘
```

---

## C4 Level 3: Component

### Java Client Components

```
┌────────────────────────────────────────────────────────────────────┐
│                     OpenLineageClient (Facade)                      │
│                                                                      │
│  Public API:                                                        │
│  - emit(RunEvent|DatasetEvent|JobEvent)                            │
│  - close(timeout)                                                   │
│                                                                      │
└────┬───────────────────┬───────────────────┬────────────────────────┘
     │                   │                   │
     │                   │                   │
     ▼                   ▼                   ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────────┐
│   Config    │   │  Transport  │   │ CircuitBreaker  │
│ Management  │   │   Factory   │   │    System       │
└─────────────┘   └──────┬──────┘   └─────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│    HTTP     │   │    Kafka    │   │  Composite  │
│  Transport  │   │  Transport  │   │  Transport  │
└─────────────┘   └─────────────┘   └─────────────┘
        │                │                │
        ▼                ▼                ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│     S3      │   │   Kinesis   │   │  DataZone   │
│  Transport  │   │  Transport  │   │  Transport  │
└─────────────┘   └─────────────┘   └─────────────┘
```

#### Key Components

##### 1. OpenLineageClient

**Location:** `client/java/src/main/java/io/openlineage/client/OpenLineageClient.java`

**Responsibilities:**
- Main facade for event emission
- Thread-safe event processing
- Coordinate configuration, transport, and metrics
- Apply event transformers and filters

**Key Methods:**
```java
void emit(RunEvent event)
void emit(DatasetEvent event)
void emit(JobEvent event)
void close()
```

**Dependencies:**
- Transport (abstract)
- OpenLineageConfig
- CircuitBreaker
- MeterRegistry

##### 2. Transport (Interface + Implementations)

**Location:** `client/java/src/main/java/io/openlineage/client/transports/`

**Pattern:** Strategy + Factory

**Interface:**
```java
interface Transport {
    void emit(RunEvent event);
    void emit(DatasetEvent event);
    void emit(JobEvent event);
    void close();
}
```

**Implementations:**
- **HttpTransport**: REST API with authentication (API Key, OAuth2, Basic)
- **KafkaTransport**: Kafka topic publishing with serialization
- **ConsoleTransport**: stdout printing (development/debugging)
- **FileTransport**: Local file storage
- **S3Transport**: AWS S3 object storage
- **GcsTransport**: Google Cloud Storage
- **KinesisTransport**: AWS Kinesis streaming
- **DataZoneTransport**: AWS DataZone metadata catalog
- **GcpLineageTransport**: Google Cloud Data Lineage API
- **CompositeTransport**: Multiple transports in pipeline
- **NoopTransport**: Silent/disabled mode

##### 3. CircuitBreaker

**Location:** `client/java/src/main/java/io/openlineage/client/circuitBreaker/`

**Pattern:** Circuit Breaker (resilience pattern)

**Implementations:**
- **TimeoutCircuitBreaker**: Timeout-based failure detection
- **StaticCircuitBreaker**: Pre-configured on/off state
- **MemoryCircuitBreaker**: JVM memory threshold
- **RuntimeCircuitBreaker**: Runtime condition evaluation
- **TaskQueueCircuitBreaker**: Task queue size monitoring

**Purpose:** Prevent cascading failures when backends are unavailable

##### 4. Configuration System

**Location:** `client/java/src/main/java/io/openlineage/client/OpenLineageConfig.java`

**Pattern:** Hierarchical Configuration Merging

**Sources (precedence order):**
1. User-defined config (constructor parameter)
2. YAML file (`openlineage.yml`)
3. Environment variables (`OPENLINEAGE__*`)
4. Legacy env vars (`OPENLINEAGE_URL`, `OPENLINEAGE_API_KEY`)
5. Defaults

**Config Structure:**
```java
class OpenLineageConfig {
    TransportConfig transport;
    FacetsConfig facets;
    CircuitBreakerConfig circuitBreaker;
    MetricsConfig metrics;
    DatasetConfig dataset;
    JobConfig job;
}
```

##### 5. Dataset Management

**Components:**
- **DatasetNamespaceResolver**: Maps database hosts to canonical namespaces
- **DatasetPartitionTrimmer**: Optimizes partition metadata representation
- **DatasetConfig**: Dataset naming and resolution configuration

**Resolvers:**
- HostListNamespaceResolver
- PatternNamespaceResolver
- PatternMatchingGroupResolver

##### 6. Metrics System

**Location:** `client/java/src/main/java/io/openlineage/client/metrics/`

**Technology:** Micrometer 1.16.0

**Metrics Tracked:**
- `openlineage.emit.start` - Event emission initiated
- `openlineage.emit.complete` - Event successfully sent
- `openlineage.emit.time` - Emission duration
- `openlineage.circuitbreaker.state` - Circuit breaker status

**Backends:** StatsD, Prometheus, CloudWatch, Datadog (via Micrometer)

##### 7. Event Transformation

**Components:**
- EventTransformer interface
- EventFilter system
- Facet manipulation utilities

**Pipeline:**
```
Event Creation
    ↓
Add Environment Facets
    ↓
Update Tags
    ↓
Apply Transformers
    ↓
Filter Events
    ↓
Transport.emit()
```

### Spark Integration Components

```
┌──────────────────────────────────────────────────────────────┐
│           OpenLineageSparkListener                            │
│           (extends org.apache.spark.scheduler.SparkListener)  │
└────┬──────────────────────┬──────────────────────────────────┘
     │                      │
     ▼                      ▼
┌─────────────┐      ┌─────────────────┐
│  Lifecycle  │      │  EventEmitter   │
│  Manager    │      │                 │
└─────────────┘      └─────────────────┘
     │                      │
     ▼                      ▼
┌─────────────────────────────────┐
│    ExecutionContext Registry    │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│    SQL Execution Handlers       │
│  - SelectHandler                │
│  - InsertHandler                │
│  - CreateTableHandler           │
│  - DropTableHandler             │
│  - MergeHandler                 │
└─────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│    Column Lineage Extractor     │
└─────────────────────────────────┘
```

**Key Components:**

1. **OpenLineageSparkListener** (`integration/spark/app/`)
   - Registers for Spark scheduler events
   - Lifecycle: onApplicationStart, onJobStart, onJobEnd, onSQLExecution
   - Manages ExecutionContext for each job

2. **ExecutionContext**
   - Tracks job metadata, inputs/outputs
   - Maintains parent-child relationships
   - Manages facet collection

3. **SQL Handlers**
   - Parse Spark logical plans
   - Extract table dependencies
   - Build column lineage graphs

4. **Column Lineage Extractor**
   - Traverses Spark Expression trees
   - Maps source columns to target columns
   - Handles transformations and functions

---

## C4 Level 4: Code

### Critical Code Patterns

#### 1. Event Emission Flow

**Python Client:**

```python
# client/python/src/openlineage/client/client.py

class OpenLineageClient:
    def emit(self, event: Event) -> None:
        # 1. Add environment facets
        event = self.add_environment_facets(event)

        # 2. Update tags
        event = self.update_event_tags_facets(event)

        # 3. Debug logging
        if log.isEnabledFor(logging.DEBUG):
            val = Serde.to_json(event).encode("utf-8")
            log.debug("OpenLineageClient will *try* to emit event %s", val)

        # 4. Check transport availability
        if not self.transport:
            log.error("Tried to emit OpenLineage event, but transport is not configured.")
            return

        # 5. Check if disabled
        if self.transport.kind == NoopTransport.kind:
            log.debug("OpenLineage is disabled. No events will be emitted.")
            return

        # 6. Apply filters
        if self._filters and self.filter_event(event) is None:
            log.debug("OpenLineage event has been filtered out and will not be emitted.")
            return

        # 7. Emit via transport
        self.transport.emit(event)
        log.debug("OpenLineage event successfully emitted.")
```

**Design Pattern:** Template Method + Chain of Responsibility

#### 2. Configuration Resolution

**Python Client:**

```python
# Configuration sources merged hierarchically

@property
def config(self) -> OpenLineageConfig:
    if self._config is None:
        config_dict: dict[str, Any] = {}

        # 1. Start with user-defined config (highest priority)
        if self.user_defined_config:
            config_dict = self.user_defined_config

        # 2. Merge with YAML file config
        if config_path := self._find_yaml_config_path():
            config_dict = deep_merge_dicts(
                self._get_config_file_content(config_path),
                config_dict
            )

        # 3. Merge with environment variable config
        if config_from_env_vars := self._load_config_from_env_variables():
            config_dict = deep_merge_dicts(config_from_env_vars, config_dict)

        # 4. Parse into typed config object
        self._config = OpenLineageConfig.from_dict(config_dict)

    return self._config
```

**Design Pattern:** Lazy Initialization + Strategy + Builder

#### 3. Transport Factory Pattern

**Java Client:**

```java
// client/java/src/main/java/io/openlineage/client/transports/TransportFactory.java

public interface TransportFactory {
    Transport create(Config config);
}

// Implementation uses reflection and SPI
public class DefaultTransportFactory implements TransportFactory {
    private Map<String, TransportBuilder> builders = new HashMap<>();

    public DefaultTransportFactory() {
        // Register built-in transports
        register("http", new HttpTransportBuilder());
        register("kafka", new KafkaTransportBuilder());
        register("console", new ConsoleTransportBuilder());
        // ... more transports
    }

    @Override
    public Transport create(Config config) {
        String type = config.getType();
        TransportBuilder builder = builders.get(type);
        if (builder == null) {
            throw new IllegalArgumentException("Unknown transport type: " + type);
        }
        return builder.build(config);
    }
}
```

**Design Pattern:** Abstract Factory + Registry

#### 4. Circuit Breaker Implementation

**Java Client:**

```java
// client/java/src/main/java/io/openlineage/client/circuitBreaker/CircuitBreaker.java

public interface CircuitBreaker {
    CircuitBreakerState currentState();

    default boolean isOpen() {
        return currentState() == CircuitBreakerState.OPEN;
    }
}

// Timeout-based implementation
public class TimeoutCircuitBreaker implements CircuitBreaker {
    private final int timeoutMillis;
    private final long checkIntervalMillis;
    private long lastCheckedAt = 0;
    private CircuitBreakerState state = CircuitBreakerState.CLOSED;

    @Override
    public CircuitBreakerState currentState() {
        long now = System.currentTimeMillis();
        if (now - lastCheckedAt < checkIntervalMillis) {
            return state; // Return cached state
        }

        lastCheckedAt = now;
        // Re-evaluate state based on timeout
        if (timeoutReached()) {
            state = CircuitBreakerState.OPEN;
        }
        return state;
    }
}
```

**Design Pattern:** State + Strategy

#### 5. Facet Extension System

**Specification:**

```yaml
# spec/facets/custom_facet.json

{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://openlineage.io/spec/facets/2-0-2/CustomRunFacet.json",
  "type": "object",
  "properties": {
    "_producer": {
      "type": "string",
      "format": "uri"
    },
    "_schemaURL": {
      "type": "string",
      "format": "uri"
    },
    "customProperty": {
      "type": "string"
    }
  },
  "required": ["_producer", "_schemaURL"]
}
```

**Generated Code (Python):**

```python
# Generated from spec

@attr.define
class CustomRunFacet:
    _producer: str
    _schemaURL: str
    customProperty: str | None = None
```

**Design Pattern:** Code Generation + Schema-First Design

#### 6. Column Lineage Graph

**Spark Integration:**

```scala
// integration/spark/app/src/main/scala/io/openlineage/spark/agent/lifecycle/ColumnLineageBuilder.scala

case class ColumnLineage(
  inputs: Seq[ColumnMeta],
  output: ColumnMeta,
  transformations: Seq[Transformation]
)

object ColumnLineageBuilder {
  def build(plan: LogicalPlan): Seq[ColumnLineage] = {
    plan.transformAllExpressions {
      case Alias(child, name) =>
        extractLineage(child, name)
      case attr: AttributeReference =>
        resolveSource(attr)
    }
  }

  private def extractLineage(expr: Expression, outputName: String): ColumnLineage = {
    val inputs = expr.collect {
      case attr: AttributeReference => ColumnMeta(attr.name, attr.qualifier)
    }
    ColumnLineage(inputs, ColumnMeta(outputName), extractTransformations(expr))
  }
}
```

**Design Pattern:** Visitor + Graph Traversal

---

## Architecture Review & Analysis

### Strengths

#### 1. **Schema-First Design** ⭐⭐⭐⭐⭐

**Analysis:**
The use of JSON Schema as the single source of truth for all data models is exemplary. Code generation ensures type safety and consistency across Java, Python, and documentation.

**Evidence:**
- `/spec/OpenLineage.json` defines canonical model
- Automated code generation in build pipeline
- Version URLs embedded in events for compatibility tracking

**Benefits:**
- Eliminates drift between implementations
- Enforces backward compatibility
- Enables automatic validation
- Clear API contracts

#### 2. **Plugin Architecture** ⭐⭐⭐⭐⭐

**Analysis:**
The pluggable transport system with factory pattern allows seamless extension without modifying core code. Composite transport enables sophisticated pipelines.

**Evidence:**
- 10+ built-in transports
- SPI-based extension mechanism
- Clean abstraction boundaries
- Transport-agnostic client code

**Benefits:**
- Easy to add new backends
- No vendor lock-in
- Testability (console/noop transports)
- Production flexibility (multi-target)

#### 3. **Resilience Patterns** ⭐⭐⭐⭐

**Analysis:**
Circuit breaker implementation prevents cascading failures. Multiple strategies (timeout, memory, runtime) provide flexibility.

**Evidence:**
- 5 circuit breaker implementations
- Graceful degradation on transport failure
- Configurable thresholds
- Metrics integration for observability

**Benefits:**
- Non-blocking lineage collection
- Infrastructure resilience
- Operational visibility
- Performance protection

#### 4. **Multi-Language Support** ⭐⭐⭐⭐⭐

**Analysis:**
First-class Java and Python clients with feature parity. Rust SQL parser with FFI to both languages demonstrates polyglot commitment.

**Evidence:**
- Java client: 15k+ LOC
- Python client: 8k+ LOC
- Rust SQL parser with PyO3/JNI bindings
- Consistent API design across languages

**Benefits:**
- Broad ecosystem coverage
- Native language idioms
- Performance optimization per language
- Wide adoption potential

#### 5. **Facet-Based Extensibility** ⭐⭐⭐⭐⭐

**Analysis:**
The facet system allows unlimited metadata extension while maintaining core model stability. Naming conventions ensure discoverability.

**Evidence:**
- 20+ standard facets
- Custom facet support via naming convention
- Versioned facet schemas
- Registry for discovery

**Benefits:**
- Future-proof core model
- Domain-specific metadata
- Incremental adoption
- Backward compatibility

#### 6. **Configuration Flexibility** ⭐⭐⭐⭐

**Analysis:**
Hierarchical configuration merging from multiple sources provides excellent deployment flexibility. Environment variable support enables 12-factor compliance.

**Evidence:**
- 5 configuration sources
- Deep merge strategy
- YAML/JSON/env var support
- Clear precedence order

**Benefits:**
- Deployment flexibility
- Secret management compatibility
- Override capability
- Developer ergonomics

### Weaknesses & Limitations

#### 1. **Complex Multi-Version Support** ⚠️

**Issue:** Spark integration maintains separate codebases for Spark 2.4, 3.0-3.1, 3.2-4.0

**Location:** `integration/spark/spark2/`, `integration/spark/spark3/`, `integration/spark/spark31-40/`

**Impact:**
- Code duplication (estimated 40% overlap)
- Testing complexity (3x test matrix)
- Maintenance burden
- Bug fix propagation challenges

**Risk:** Medium-High

#### 2. **Incomplete Column Lineage** ⚠️

**Issue:** Flink integration lacks column-level lineage. Spark has limitations with `SELECT *` and JDBC.

**Evidence:**
- README.md lines 60-61: "Flink: Column-level lineage :x:"
- Known limitation documented

**Impact:**
- Feature gap for governance use cases
- Incomplete data lineage graphs
- User workarounds required

**Risk:** Medium

#### 3. **Limited Error Handling Visibility** ⚠️

**Issue:** Circuit breaker opens silently; events are dropped without guaranteed notification.

**Location:** `client/java/.../circuitBreaker/`

**Impact:**
- Silent data loss
- Difficult troubleshooting
- Metrics required for detection
- User awareness gap

**Risk:** Medium

#### 4. **Configuration Complexity** ⚠️

**Issue:** 5 configuration sources with deep merge can lead to unexpected behavior and difficult debugging.

**Evidence:**
```
User config → YAML → Env vars (OPENLINEAGE__*) → Legacy env → Defaults
```

**Impact:**
- Configuration bugs hard to diagnose
- Steep learning curve
- Unexpected override behavior
- Documentation burden

**Risk:** Low-Medium

#### 5. **Transport Initialization Fragility** ⚠️

**Issue:** Default fallback to ConsoleTransport can mask configuration errors in production.

**Location:** `client/python/client.py:264-267`

**Code:**
```python
# 6. If all else fails, print events to console
log.warning("Couldn't find any OpenLineage transport configuration; will print events to console.")
return ConsoleTransport(ConsoleConfig())
```

**Impact:**
- Production misconfigurations not immediately fatal
- Events may go to wrong destination
- Security risk (console logging sensitive metadata)

**Risk:** Medium

#### 6. **Python Async Transport Limitations** ⚠️

**Issue:** Async HTTP transport has different configuration path than sync, causing confusion.

**Evidence:** Special-case handling in `_alias_env_vars()` method

**Impact:**
- API inconsistency
- Migration complexity
- Documentation overhead

**Risk:** Low

#### 7. **SQL Parser Binary Interface** ⚠️

**Issue:** Rust SQL parser uses FFI (not JSON API), creating tight coupling and version dependencies.

**Location:** `integration/sql/iface-py/`, `integration/sql/iface-java/`

**Impact:**
- Binary compatibility challenges
- Version lock-in
- Deployment complexity (native libs)
- Cross-platform build issues

**Risk:** Medium

#### 8. **Metrics Backend Coupling** ⚠️

**Issue:** Java client tightly coupled to Micrometer; Python lacks comprehensive metrics.

**Evidence:**
- Java: Full Micrometer integration
- Python: No equivalent metrics library

**Impact:**
- Observability gap in Python deployments
- Inconsistent monitoring experience
- Operations blind spots

**Risk:** Low-Medium

---

## Improvement Recommendations

### Priority 1: Critical Improvements

#### 1.1 Enhanced Error Handling & Observability

**Problem:** Silent failures when circuit breaker opens or transport fails.

**Recommendation:**
```java
// Add guaranteed error callback mechanism
public interface TransportErrorHandler {
    void onTransportFailure(Event event, Throwable cause);
    void onCircuitBreakerOpen(CircuitBreakerState state);
}

// Client configuration
OpenLineageClient client = OpenLineageClient.builder()
    .transport(httpTransport)
    .errorHandler(new LoggingErrorHandler())
    .build();

// Implementation example
class LoggingErrorHandler implements TransportErrorHandler {
    @Override
    public void onTransportFailure(Event event, Throwable cause) {
        log.error("Failed to emit event {}: {}", event.getRunId(), cause.getMessage());
        // Could write to DLQ, local file, metrics, etc.
    }
}
```

**Benefits:**
- Guaranteed error visibility
- Dead letter queue support
- Metric emission on failure
- User awareness

**Effort:** Medium (2-3 weeks)
**Impact:** High

#### 1.2 Unified Configuration Validation

**Problem:** Configuration errors discovered at runtime, often silently.

**Recommendation:**
```python
# Add explicit validation phase

class OpenLineageClient:
    def __init__(self, config=None):
        self._config = self._load_and_validate_config(config)
        self.transport = self._resolve_transport()

    def _load_and_validate_config(self, user_config):
        config = self._merge_config_sources(user_config)

        # Validate against schema
        errors = ConfigValidator.validate(config)
        if errors:
            raise ConfigurationError(
                f"Invalid OpenLineage configuration: {errors}"
            )

        # Warn about common mistakes
        if config.transport.type == 'http' and not config.transport.url:
            log.warning("HTTP transport configured without URL")

        return config
```

**Benefits:**
- Fail-fast on misconfiguration
- Clear error messages
- Reduced troubleshooting time
- Production safety

**Effort:** Small (1 week)
**Impact:** High

#### 1.3 Dead Letter Queue (DLQ) Support

**Problem:** Events lost when transport fails and circuit breaker opens.

**Recommendation:**
```yaml
# Configuration
transport:
  type: http
  url: https://marquez.example.com
  dlq:
    type: file
    path: /var/openlineage/dlq
    maxSize: 100MB
    rotation: daily
```

**Implementation:**
```python
class DLQTransport(Transport):
    def __init__(self, primary_transport, dlq_config):
        self.primary = primary_transport
        self.dlq = FileTransport(dlq_config)

    def emit(self, event):
        try:
            self.primary.emit(event)
        except Exception as e:
            log.error(f"Primary transport failed: {e}")
            self.dlq.emit(event)  # Fallback to DLQ
```

**Benefits:**
- Zero event loss
- Replay capability
- Audit trail
- Debugging support

**Effort:** Medium (2 weeks)
**Impact:** High

### Priority 2: Important Enhancements

#### 2.1 Consolidate Spark Multi-Version Code

**Problem:** 40% code duplication across Spark version modules.

**Recommendation:**

**Current Structure:**
```
integration/spark/
├── shared/          # Common code
├── spark2/          # Spark 2.4 specific
├── spark3/          # Spark 3.0-3.1 specific
└── spark31-40/      # Spark 3.2-4.0 specific
```

**Proposed Structure:**
```
integration/spark/
├── core/            # 80% shared logic
├── adapters/
│   ├── spark24/     # Only version-specific adapters
│   ├── spark30/
│   └── spark32/
└── api/             # Common interfaces
```

**Pattern:**
```scala
// Define version-agnostic interface
trait SparkPlanVisitor {
  def visitLogicalPlan(plan: LogicalPlan): Seq[InputDataset]
}

// Version-specific implementations
class Spark24PlanVisitor extends SparkPlanVisitor {
  override def visitLogicalPlan(plan: LogicalPlan) = {
    // Spark 2.4 specific logic
  }
}

// Factory selects correct implementation
object SparkPlanVisitorFactory {
  def create(): SparkPlanVisitor = {
    val version = SparkContext.SPARK_VERSION
    version match {
      case v if v.startsWith("2.4") => new Spark24PlanVisitor()
      case v if v.startsWith("3.") => new Spark3PlanVisitor()
      case _ => throw new UnsupportedVersionException(version)
    }
  }
}
```

**Benefits:**
- Reduce duplication from 40% to ~10%
- Centralize bug fixes
- Easier testing
- Clearer version boundaries

**Effort:** Large (4-6 weeks)
**Impact:** Medium-High

#### 2.2 Add Column Lineage to Flink

**Problem:** Flink integration lacks column-level lineage (competitive gap vs Spark).

**Recommendation:**

**Implementation Approach:**
1. Leverage Flink's Table API plan analysis
2. Build column dependency graph from RelNode tree
3. Extract column mappings from Calcite expressions

**Code Sketch:**
```java
// Flink column lineage extractor
public class FlinkColumnLineageVisitor extends RelShuttleImpl {
    private Map<RelNode, ColumnLineage> lineageMap = new HashMap<>();

    @Override
    public RelNode visit(TableScan scan) {
        // Record input columns
        lineageMap.put(scan, ColumnLineage.fromSchema(scan.getRowType()));
        return super.visit(scan);
    }

    @Override
    public RelNode visit(LogicalProject project) {
        List<RexNode> projects = project.getProjects();
        ColumnLineage inputLineage = lineageMap.get(project.getInput());

        ColumnLineage outputLineage = new ColumnLineage();
        for (int i = 0; i < projects.size(); i++) {
            RexNode proj = projects.get(i);
            Set<String> dependencies = extractColumnReferences(proj);
            outputLineage.addColumn(
                project.getRowType().getFieldNames().get(i),
                dependencies
            );
        }

        lineageMap.put(project, outputLineage);
        return super.visit(project);
    }
}
```

**Benefits:**
- Feature parity with Spark
- Governance capability
- Competitive advantage

**Effort:** Large (6-8 weeks)
**Impact:** High

#### 2.3 Python Metrics Library Integration

**Problem:** Python client lacks comprehensive metrics (unlike Java/Micrometer).

**Recommendation:**

**Integration with OpenTelemetry:**
```python
from opentelemetry import metrics

class OpenLineageClient:
    def __init__(self, config=None):
        # ... existing init ...
        self._setup_metrics()

    def _setup_metrics(self):
        meter = metrics.get_meter("openlineage.client")

        self.emit_counter = meter.create_counter(
            "openlineage.emit.count",
            description="Number of events emitted",
            unit="events"
        )

        self.emit_duration = meter.create_histogram(
            "openlineage.emit.duration",
            description="Event emission duration",
            unit="ms"
        )

        self.circuit_breaker_state = meter.create_gauge(
            "openlineage.circuitbreaker.state",
            description="Circuit breaker state (0=closed, 1=open)"
        )

    def emit(self, event):
        start = time.time()
        try:
            # ... existing emit logic ...
            self.emit_counter.add(1, {"status": "success"})
        except Exception as e:
            self.emit_counter.add(1, {"status": "failure"})
            raise
        finally:
            duration = (time.time() - start) * 1000
            self.emit_duration.record(duration)
```

**Benefits:**
- Consistent observability across languages
- OpenTelemetry ecosystem compatibility
- Production monitoring
- Performance insights

**Effort:** Medium (2-3 weeks)
**Impact:** Medium

#### 2.4 Configuration Schema & Auto-Completion

**Problem:** Complex configuration without IDE support or validation.

**Recommendation:**

**Generate JSON Schema for configuration:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "OpenLineage Configuration",
  "type": "object",
  "properties": {
    "transport": {
      "type": "object",
      "properties": {
        "type": {
          "type": "string",
          "enum": ["http", "kafka", "console", "file", "composite"]
        }
      },
      "required": ["type"],
      "allOf": [
        {
          "if": {"properties": {"type": {"const": "http"}}},
          "then": {
            "properties": {
              "url": {"type": "string", "format": "uri"},
              "endpoint": {"type": "string"},
              "auth": {"type": "object"}
            },
            "required": ["url"]
          }
        }
      ]
    }
  }
}
```

**Benefits:**
- IDE auto-completion (VS Code, IntelliJ)
- Pre-deployment validation
- Documentation generation
- Reduced configuration errors

**Effort:** Small (1 week)
**Impact:** Medium

### Priority 3: Nice-to-Have Improvements

#### 3.1 GraphQL API for Specification

**Problem:** Current OpenAPI spec is event-submission focused, not querying.

**Recommendation:**
Provide GraphQL schema for lineage querying:

```graphql
type Job {
  namespace: String!
  name: String!
  latestRun: Run
  inputs: [Dataset!]!
  outputs: [Dataset!]!
}

type Dataset {
  namespace: String!
  name: String!
  schema: SchemaFacet
  producedBy: [Job!]!
  consumedBy: [Job!]!
  columnLineage: [ColumnLineage!]!
}

type Query {
  job(namespace: String!, name: String!): Job
  dataset(namespace: String!, name: String!): Dataset
  lineage(
    dataset: DatasetId!,
    depth: Int = 3,
    direction: Direction = BOTH
  ): LineageGraph
}
```

**Benefits:**
- Rich query capabilities
- Client library generation
- Better API ergonomics
- Modern API standard

**Effort:** Large (6-8 weeks)
**Impact:** Low-Medium

#### 3.2 Local Testing Mode

**Problem:** Testing lineage integration requires full backend setup.

**Recommendation:**

```python
# In-memory testing transport
from openlineage.client.testing import MockTransport

def test_spark_lineage():
    mock_transport = MockTransport()

    # Configure OpenLineage with mock
    spark = SparkSession.builder \
        .config("spark.openlineage.transport.type", "mock") \
        .getOrCreate()

    # Run Spark job
    spark.sql("SELECT * FROM table").show()

    # Assert lineage captured
    events = mock_transport.get_events()
    assert len(events) == 3  # START, RUNNING, COMPLETE
    assert events[0].job.name == "my_job"
    assert len(events[0].inputs) == 1
```

**Benefits:**
- Unit testing support
- CI/CD integration
- Faster feedback
- Offline development

**Effort:** Medium (2-3 weeks)
**Impact:** Medium

#### 3.3 Lineage Visualization Library

**Problem:** Users must build own visualization or use Marquez.

**Recommendation:**

```python
from openlineage.viz import LineageGraph

# Standalone visualization
graph = LineageGraph.from_events(events)
graph.render("lineage.html")  # Interactive D3.js graph
graph.to_graphviz("lineage.dot")  # Graphviz format
graph.to_mermaid("lineage.mmd")  # Mermaid diagram
```

**Benefits:**
- Quick debugging
- Documentation generation
- Presentation tooling
- Reduced Marquez dependency

**Effort:** Medium (3-4 weeks)
**Impact:** Low

---

## Technical Debt & Risks

### Technical Debt Inventory

| Item | Location | Severity | Estimated Effort |
|------|----------|----------|------------------|
| Spark version duplication | `/integration/spark/` | High | 6 weeks |
| Deprecation warnings in Python | `/client/python/client.py` | Low | 1 week |
| Legacy env var support | Both clients | Low | 2 weeks |
| SQL parser binary interface | `/integration/sql/` | Medium | 8 weeks (to redesign) |
| Missing type hints (Python) | Various Python files | Medium | 3 weeks |
| Inconsistent error handling | Both clients | Medium | 2 weeks |
| Test coverage gaps | Integration tests | Medium | 4 weeks |

### Risk Assessment

#### Risk 1: Breaking Changes in Spark 4.x+

**Probability:** Medium
**Impact:** High
**Mitigation:**
- Continuous testing against Spark nightly builds
- Active participation in Spark community
- Adapter pattern for version isolation

#### Risk 2: Specification Evolution

**Probability:** High
**Impact:** Medium
**Mitigation:**
- Semantic versioning for spec
- Schema evolution guidelines
- Backward compatibility tests
- Deprecation policy (2 major versions)

#### Risk 3: Transport Backend Failures

**Probability:** High
**Impact:** Medium
**Mitigation:**
- Circuit breaker patterns (implemented)
- DLQ support (recommended above)
- Monitoring and alerting
- Graceful degradation

#### Risk 4: SQL Dialect Explosion

**Probability:** Medium
**Impact:** Medium
**Mitigation:**
- Leverage sqlparser-rs community
- Test suite per dialect
- Contribution guidelines for new dialects

#### Risk 5: Multi-Language Maintenance Burden

**Probability:** High
**Impact:** Low
**Mitigation:**
- Spec-first design ensures consistency
- Cross-language integration tests
- Shared test fixtures
- Code generation reduces manual sync

---

## Appendix: Architecture Decision Records (ADRs)

### ADR-001: Schema-First Design

**Status:** Accepted
**Date:** 2020 (estimated)

**Context:**
Multiple language implementations (Java, Python) need consistent data models.

**Decision:**
Use JSON Schema as single source of truth, generate code in all languages.

**Consequences:**
- ✅ Guaranteed consistency
- ✅ Automatic validation
- ✅ Clear versioning
- ❌ Build complexity (code generation)
- ❌ Less flexible for rapid prototyping

### ADR-002: Pluggable Transports

**Status:** Accepted

**Context:**
Users deploy to diverse environments (on-prem, cloud, hybrid) with different backend systems.

**Decision:**
Abstract transport layer with factory pattern, support 10+ backends.

**Consequences:**
- ✅ Maximum flexibility
- ✅ No vendor lock-in
- ✅ Easy testing (console/noop)
- ❌ Configuration complexity
- ❌ Maintenance burden for transports

### ADR-003: Facet-Based Extension

**Status:** Accepted

**Context:**
Core model must remain stable while supporting domain-specific metadata.

**Decision:**
Extensible facet system with naming conventions and versioned schemas.

**Consequences:**
- ✅ Future-proof core model
- ✅ Unlimited extensibility
- ✅ Backward compatibility
- ❌ Discovery challenge (20+ facets)
- ❌ Naming convention enforcement

### ADR-004: JVM Agent for Spark

**Status:** Accepted

**Context:**
Spark jobs need instrumentation without code changes.

**Decision:**
Implement as SparkListener + optional JVM agent for maximum compatibility.

**Consequences:**
- ✅ Zero code changes required
- ✅ Works with existing jobs
- ✅ Column-level lineage possible
- ❌ Complex multi-version support
- ❌ Debugging difficulty

### ADR-005: Rust for SQL Parser

**Status:** Accepted
**Date:** 2022 (estimated)

**Context:**
SQL parsing is performance-critical and needed from both Java and Python.

**Decision:**
Implement parser in Rust with FFI to Java (JNI) and Python (PyO3).

**Consequences:**
- ✅ High performance
- ✅ Single implementation
- ✅ Memory safety
- ❌ Build complexity
- ❌ Binary compatibility challenges
- ❌ Deployment complexity (native libs)

---

## Conclusion

OpenLineage demonstrates excellent architectural practices with its schema-first design, plugin architecture, and multi-language support. The primary areas for improvement are:

1. **Error handling and observability** - Add guaranteed error callbacks and DLQ support
2. **Configuration management** - Simplify and validate configuration
3. **Code consolidation** - Reduce Spark version duplication
4. **Feature parity** - Add column lineage to Flink
5. **Metrics consistency** - Add comprehensive metrics to Python client

The architecture is well-positioned for long-term evolution while maintaining backward compatibility. The specification-driven approach ensures consistency across implementations and provides a solid foundation for future growth.

---

**Document Control:**
- Next Review: 2026-07-11
- Owner: Architecture Team
- Reviewers: Engineering Leads, Product Management
