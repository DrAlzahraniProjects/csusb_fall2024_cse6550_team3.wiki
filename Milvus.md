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

## Implementation

### Milvus SDK Integration

The Milvus SDK is integrated into our application to interact with the vector database programmatically:

```bash
pip install pymilvus
```

### Example Operations

Here's how we create collections and insert data in our project:

```python
from pymilvus import Collection, DataType

# Define a collection schema
schema = CollectionSchema([
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True),
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
], description="vector search")

# Create and use a collection
collection = Collection(name="vector_search", schema=schema)
```

## Usage

### Accessing Milvus in Our Application

Data ingestion and querying are fundamental operations performed by our application, demonstrated as follows:

```python
# Insert data into Milvus
data = [[random.random() for _ in range(128)] for _ in range(1000)]
ids = collection.insert(data)

# Search for similar vectors
search_params = {"metric_type": "L2", "params": {"nprobe": 10}}
results = collection.search(data[:10], "vector", search_params, limit=5)
```

## Troubleshooting

### Common Issues and Solutions

- **Connection issues**: Ensure that Docker is running and Milvus ports are not blocked by firewalls.
- **Performance tuning**: Adjust the configuration files and environment variables to optimize performance.

### Debugging

Log inspection and direct interaction with the container can be performed to diagnose problems:

```bash
docker logs milvus-standalone
```

For further troubleshooting, refer to our project’s development guidelines or the [Milvus official troubleshooting guide](https://milvus.io/docs/troubleshooting.md#Troubleshooting).
