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
![00000001](https://github.com/user-attachments/assets/a7c0b5ff-83e0-4b9c-8478-6e1032bb0fff)

### Step 2: Start Milvus Using Docker Compose

Once the docker-compose.yml file is downloaded, use Docker Compose to start Milvus, etcd, and MinIO services.

1. Run the following command to bring up the services:

```bash
docker-compose up -d

```
![000000002](https://github.com/user-attachments/assets/6cada8ee-142d-4182-9194-457de2108855)

### Step 3: Verify Milvus Services
Verify that Milvus, etcd, and MinIO containers are running by checking the Docker services with the following command:

```bash
docker ps
```
![000000003](https://github.com/user-attachments/assets/629fa9ae-c0f5-446f-895e-7fefc08edae9)

### Step 4: Visual Confirmation via Docker Desktop
Open Docker Desktop to visually confirm that all Milvus-related containers are running.
![NOW](https://github.com/user-attachments/assets/6123afa4-965c-4b3e-b6e4-6b34c46e1524)


## Configuration

### Step 1: Customizing Milvus Configuration

To modify Milvus settings, you can edit the docker-compose.yml file or pass environment variables directly when running the container.

For instance, if you want to adjust the cache capacity for Milvus:

Modify the environment variables in the docker-compose.yml file as follows:

```bash
# Example environment variable to set cache capacity
export MILVUS_CACHE_CAPACITY=16GB
```
![MILVUS NOW -](https://github.com/user-attachments/assets/28d778b8-a5c7-4a0c-8653-5f411350bcf7)


### Step 2: Make sure you remove the existing container and try restarting the Milvus container:
```
docker-compose down
docker-compose up -d
```
![000000004](https://github.com/user-attachments/assets/2524fb3d-9955-447e-8336-209e7a3ac438)


## Implementation

### Step 1: Install the Milvus Python Client

To interact with Milvus programmatically, you'll need to install the Milvus Python SDK (pymilvus):

```bash
pip install pymilvus
```
![image](https://github.com/user-attachments/assets/48d5f3b4-f205-4103-b381-a5ad0ccc6774)

### Step 2: Connecting to Milvus and Creating Collections

Here's how we create collections and insert data in our project:

```python
from pymilvus import connections, Collection, FieldSchema, CollectionSchema, DataType

# Establish a connection to Milvus
connections.connect("default", host="localhost", port="19530")

# Define the schema for a collection
schema = CollectionSchema([
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True),
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=128)
])

# Create a collection
collection = Collection(name="example_collection", schema=schema)

# Insert random data into the collection
import random

# Generate 1000 IDs
ids = [i for i in range(1000)]

# Generate 1000 vectors, each with 128 dimensions
vectors = [[random.random() for _ in range(128)] for _ in range(1000)]

# Insert both ids and vectors into the collection
collection.insert([ids, vectors])

print("Data inserted successfully into Milvus.")

```
![0001](https://github.com/user-attachments/assets/6fd49f58-7b23-4dd6-9bb1-22a23b006b8c)


## Usage

### Perform Vector Searches in Milvus
Once you have inserted your data into the Milvus collection, you can perform vector similarity searches to find the nearest vectors. Milvus supports various similarity metrics, such as L2 (Euclidean distance), IP (Inner Product), and others.

```python
from pymilvus import connections, Collection, DataType
import random

# Establish a connection to Milvus
connections.connect("default", host="localhost", port="19530")

# Load the collection you created earlier
collection = Collection("example_collection")

# Create an index on the 'vector' field of the collection
index_params = {
    "index_type": "IVF_FLAT",  # You can choose other types like IVF_SQ8, HNSW, etc.
    "metric_type": "L2",  # L2 distance metric for similarity
    "params": {"nlist": 128}
}

# Build the index
collection.create_index(field_name="vector", index_params=index_params)

# Load the collection into memory
collection.load()

# Define query data for the search (first 10 random vectors)
query_data = [[random.random() for _ in range(128)] for _ in range(10)]  # Generate 10 random vectors

# Perform a similarity search in Milvus
search_params = {"metric_type": "L2", "params": {"nprobe": 10}}

# Search for the top 5 vectors similar to the query data
results = collection.search(query_data, "vector", search_params, limit=5)

# Display the search results
for i, result in enumerate(results):
    print(f"Results for query vector {i}:")
    for match in result:
        print(f"  - ID: {match.id}, Distance: {match.distance}")

```
![image](https://github.com/user-attachments/assets/67f247f6-0337-4cc9-b319-f259845e1f2a)

## Troubleshooting

### Common Issues and Solutions

- **Connection issues**: Ensure that Docker is running and Milvus ports are not blocked by firewalls.
- **Performance tuning**: Adjust the configuration files and environment variables to optimize performance.

### Step 1: Checking Logs for Errors

Log inspection and direct interaction with the container can be performed to diagnose problems:

```bash
docker logs milvus-standalone
```
![000000005](https://github.com/user-attachments/assets/5108307e-2333-4991-916a-12314dab8bff)

### Step 2: Restarting Milvus Services
If you encounter issues with the Milvus service, restart the container using the following commands:
```
docker restart milvus-standalone
```
![image](https://github.com/user-attachments/assets/dfdb08be-e0c5-430f-af07-8ae2306841f5)

Alternatively, if using Docker Compose:
```
docker-compose restart
```
![000000006](https://github.com/user-attachments/assets/ddb645f7-21db-4763-8143-2e83ccf3c645)
![000000006 5](https://github.com/user-attachments/assets/5ee85043-2e1f-4544-86d0-8778be7e942e)


For further troubleshooting, refer to our project’s development guidelines or the [Milvus official troubleshooting guide](https://milvus.io/docs/troubleshooting.md#Troubleshooting).
