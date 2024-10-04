# Milvus

Milvus is an open-source vector database optimized for embedding similarity search, ideal for AI applications. Our project integrates Milvus to handle large-scale vector datasets efficiently within a Docker-managed environment.

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

## Installation

### Step 1: Download Milvus Docker Compose File

To deploy Milvus using Docker Compose, start by downloading the docker-compose.yml file.

```bash
curl -L -o docker-compose.yml https://github.com/milvus-io/milvus/releases/download/v2.4.12/milvus-standalone-docker-compose.yml

```
![image](https://github.com/user-attachments/assets/f79c0602-ca6e-4755-b6d9-2fcfe8f6ca7d)

### Step 2: Start Milvus Using Docker Compose

Once the docker-compose.yml file is downloaded, use Docker Compose to start Milvus, etcd, and MinIO services.

####1. Run the following command to bring up the services:

```bash
docker-compose up -d

```
![Docker Compose yml file ](https://github.com/user-attachments/assets/fe8cd2a6-2f2a-4ed7-aa62-1a23cab7b84c)

### Step 3: Verify Milvus Services
Verify that Milvus, etcd, and MinIO containers are running by checking the Docker services with the following command:

```bash
docker ps
```
![image](https://github.com/user-attachments/assets/e2373767-2eb8-4159-a6f5-0b3cc714022d)

### Step 4: Visual Confirmation via Docker Desktop
Open Docker Desktop to visually confirm that all Milvus-related containers are running.
![image](https://github.com/user-attachments/assets/466b96b1-8494-464b-b5da-b27b90decae2)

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
