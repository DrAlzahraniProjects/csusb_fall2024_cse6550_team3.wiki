# Milvus

Milvus is an open-source vector database optimized for embedding similarity search, ideal for AI applications. Our project integrates Milvus to handle large-scale vector datasets efficiently within a Docker-managed environment.

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

## Installation

### Pull Milvus Docker Image

As part of our continuous integration and deployment pipeline, the Milvus Docker image is pulled and managed directly through our GitHub Actions workflows:

```bash
docker pull milvusdb/milvus:v2.0.0
```

### Start Milvus Container

The Milvus Docker container is configured to start automatically with predefined settings suitable for our project:

```bash
docker run -d --name milvus-standalone -p 19530:19530 -p 19121:19121 milvusdb/milvus:v2.0.0
```

### Verify Installation

Ensure that the Milvus service is active within our Docker environment:

```bash
docker ps | grep milvus
```

## Configuration

### Milvus Configuration in Docker

Configuration adjustments are made through environment variables and a custom `milvus.yaml` that are baked into our Dockerfile or adjusted via Docker Compose settings:

```bash
# Example environment variable to set cache capacity
export MILVUS_CACHE_CAPACITY=16GB
```

