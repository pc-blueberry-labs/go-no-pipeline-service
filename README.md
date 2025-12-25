# Go No Pipeline Service

A simple Go HTTP service created for testing Tekton Pipeline Manager agent's pipeline creation capability.

## Overview

This service is a minimal Go application that:
- Provides a `/health` endpoint for health checks
- Returns a simple JSON response at the root endpoint
- Is containerized using Docker
- Intentionally has NO pipeline (agent will create one)

## Purpose

This repository is used to test the Tekton Pipeline Manager agent's ability to:
1. Detect Go service from `go.mod`
2. Analyze repository structure
3. Generate appropriate Tekton pipeline configuration
4. Create `.planton/pipeline.yaml` with git-checkout, buildkit, and kustomize-build tasks
5. Submit a pull request with the generated pipeline

## Test Case

This service supports test case `550e8400-e29b-41d4-a716-446655440003` in the Tekton Pipeline Manager smoke tests:
- **Test**: Create Pipeline for Go Service
- **Expected**: Agent detects Go from go.mod, creates pipeline with standard tasks, validates YAML, and submits PR

## Local Development

### Prerequisites

- Go 1.21 or higher

### Running Locally

```bash
# Install dependencies
go mod download

# Run the server
go run main.go
```

The server will start on port 8080 (or the PORT environment variable if set).

### Testing Endpoints

```bash
# Health check
curl http://localhost:8080/health

# Root endpoint
curl http://localhost:8080/
```

## Docker

### Build

```bash
docker build -t go-no-pipeline-service .
```

### Run

```bash
docker run -p 8080:8080 go-no-pipeline-service
```

## Planton Cloud Integration

This service is onboarded to Planton Cloud under the `blueberry-labs` organization:
- Pipeline provider: Self-managed
- Image build: Dockerfile
- Deployments: Disabled (build-only)
- **Pipeline status**: No pipeline (intentionally, for testing agent creation)

## License

MIT

