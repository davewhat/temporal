# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Temporal is a durable execution platform for building scalable applications. This repository contains the Temporal Server implementation written in Go, which executes workflows in a resilient manner with automatic failure handling and retries.

## Architecture

The Temporal server consists of four main services:
- **Frontend**: API gateway handling client requests (gRPC and HTTP)
- **History**: Core workflow execution engine managing workflow state
- **Matching**: Task queue management and worker polling
- **Worker**: Internal system workflows (archival, replication, etc.)

Key architectural patterns:
- Event sourcing for workflow state persistence
- Task-based architecture with queues
- Pluggable persistence layer (Cassandra, MySQL, PostgreSQL, SQLite)
- Multi-tenancy via namespaces
- Cross-datacenter replication support

## Common Development Commands

### Building
```bash
make                    # First-time build with all dependencies
make bins              # Build binaries only (faster)
make temporal-server   # Build just the server binary
```

### Testing
```bash
# Start dependencies first
make start-dependencies

# Run different test suites
make unit-test         # Unit tests only
make integration-test  # Integration tests (requires dependencies)
make functional-test   # End-to-end functional tests
make test             # All tests

# Run specific test
go test -v <path> -run <TestSuite> -testify.m <TestSpecificTaskName>

# Stop dependencies when done
make stop-dependencies
```

### Code Quality
```bash
make lint             # Run all linters
make lint-code        # Go code linting with golangci-lint
make goimports        # Format imports
make check            # All code quality checks
```

### Running Server Locally
```bash
# SQLite (default, easiest)
make start

# Cassandra + Elasticsearch
make install-schema-cass-es
make start-cass-es

# Other database options
make start-mysql8
make start-postgres12
```

### Protobuf/API Changes
```bash
make proto            # Regenerate protobuf code
make update-go-api    # Update API dependency to latest
```

## Code Organization

### Bootstrap & Server (`/cmd/`, `/temporal/`)
- `cmd/server/` - Main binary that launches the temporal server with configurable service flags
- `temporal/` - Bootstrap dependency injection (fx) logic and server configuration
  - `server_option.go` - Functional Options Pattern for individual server options
  - `server_options.go` - `serverOptions` struct containing full configuration
  - `fx.go` - Dependency injection glue, service provider logic based on `serviceNames` map

### Service Layer (`/service/`)
- **`frontend/`** - API handlers, HTTP server, request validation
  - `admin_handler.go` - Cross-datacenter namespace replication via `GetNamespaceReplicationMessages()`
  - `namespace_handler.go` - Namespace lifecycle (`RegisterNamespace()`, `UpdateNamespace()`)
- **`history/`** - Workflow execution engine, state machines, task processing
- **`matching/`** - Task queue management, worker polling, load balancing
- **`worker/`** - System workflows and background processing
  - `replicator/` - Manages namespace metadata replication across datacenters
    - `replicator.go` - Creates processors per remote cluster, handles cluster metadata changes
    - `namespace_replication_message_processor.go` - Polls remote clusters for namespace updates

### Core Libraries (`/common/`)
- **`persistence/`** - Database abstraction with decorator pattern
  - `data_interfaces.go` - High-level managers (`MetadataManager`, `ClusterMetadataManager`)
  - `persistence_interface.go` - Low-level stores (`MetadataStore`, `Queue`)
  - `persistence_metric_clients.go` - Metrics decorator
  - `persistence_rate_limited_clients.go` - Rate limiting decorator  
  - `persistence_retryable_clients.go` - Retry logic decorator
  - `namespace_replication_queue.go` - Namespace metadata replication queue operations
- **`cluster/`** - Multi-cluster and replication support
  - `metadata.go` - Cached cluster information with change callbacks
- **`namespace/`** - Namespace management and replication
  - `replication_task_executor.go` - Processes incoming namespace replication tasks
  - `transmission_task_handler.go` - Queues outgoing namespace replication tasks
- **`tasks/`** - Task scheduling and execution
  - `sequential_scheduler.go` - Primarily used for replication tasks
- `metrics/` - Observability and monitoring
- `log/` - Structured logging utilities
- `archiver/` - Workflow history archival
- `searchattribute/` - Visibility and search functionality

### Components (`/components/`)
- State machine implementations for workflows, callbacks, schedules
- Execution engines for different workflow features

### API Layer (`/api/`)
- Generated protobuf code for gRPC services
- Mock implementations for testing

## Testing

The codebase has three test categories:
1. **Unit tests**: No external dependencies, use mocks
2. **Integration tests**: Test service integration with databases
3. **Functional tests**: End-to-end testing of complete workflows

Test files follow Go conventions (`*_test.go`) and use testify for assertions.

## Development Notes

- Go modules used (no GOPATH dependency)
- Docker required for running dependencies during development
- Uses extensive code generation (protobuf, mocks, string enums)
- File handle limit may need adjustment on macOS: `ulimit -n 8192`
- The server supports multiple persistence backends via configuration
- Cross-datacenter replication requires multi-cluster setup

## Configuration

Configuration files in `/config/` directory:
- `development-*.yaml` - Various local development setups
- `dynamicconfig/` - Runtime configuration that can be changed without restarts

## Cross-Datacenter Replication Architecture

Temporal supports cross-datacenter replication for namespace metadata and workflow data:

### Namespace Replication Flow
1. **Local Changes**: `frontend/namespace_handler.go` handles namespace create/update operations
2. **Task Creation**: `common/namespace/transmission_task_handler.go` queues replication tasks
3. **Task Storage**: Tasks stored via `common/persistence/namespace_replication_queue.go`
4. **Remote Polling**: `service/worker/replicator/` components poll remote clusters for updates
5. **Task Processing**: `common/namespace/replication_task_executor.go` applies incoming changes

### Key Replication Components
- **Replicator**: Creates per-cluster processors, manages cluster topology changes
- **Message Processor**: Polls remote admin endpoints for namespace updates
- **Task Executor**: Processes incoming replication tasks (create/update/delete)
- **Metadata Manager**: Provides persistence layer for namespace and cluster information

### Persistence Layer Pattern
The persistence layer uses a decorator pattern with three levels:
1. **Store Level**: Direct database operations (`MetadataStore`, `Queue`)
2. **Manager Level**: Business logic (`MetadataManager`, `ClusterMetadataManager`) 
3. **Decorators**: Metrics, rate limiting, and retry logic wrap managers

## Key Files

- `Makefile` - Primary build system with all development targets
- `go.mod` - Go module dependencies
- `CONTRIBUTING.md` - Detailed contribution guidelines
- `/docs/architecture/README.md` - In-depth architecture documentation
- `temporal/fx.go` - Main dependency injection configuration
- `service/frontend/admin_handler.go` - Cross-datacenter replication endpoints
- `common/persistence/data_interfaces.go` - Core persistence manager interfaces