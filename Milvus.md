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

### Step 1: Customizing Milvus Configuration

To modify Milvus settings, you can edit the docker-compose.yml file or pass environment variables directly when running the container.

For instance, if you want to adjust the cache capacity for Milvus:

Modify the environment variables in the docker-compose.yml file as follows:

```bash
# Example environment variable to set cache capacity
export MILVUS_CACHE_CAPACITY=16GB
```
![ss on cofig -1 ](https://github.com/user-attachments/assets/d9f93f7a-81cd-4adf-a428-ebead0e7b5f8)

### Step 2: Make sure you remove the existing container and try restarting the Milvus container:
```
docker-compose down
docker-compose up -d
```
![image](https://github.com/user-attachments/assets/a43809c5-ad6d-420d-9741-e60688c42949)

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
![image](https://github.com/user-attachments/assets/6b534aef-27d2-437b-ba99-5a1c4d819fe8)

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
![image](https://github.com/user-attachments/assets/d03ed7bd-2890-48ee-9cde-a0909b69394d)

## Troubleshooting

### Common Issues and Solutions

- **Connection issues**: Ensure that Docker is running and Milvus ports are not blocked by firewalls.
- **Performance tuning**: Adjust the configuration files and environment variables to optimize performance.

### Step 1: Checking Logs for Errors

Log inspection and direct interaction with the container can be performed to diagnose problems:

```bash
docker logs milvus-standalone
```
![image](https://github.com/user-attachments/assets/9dffa7ef-6b53-498d-ae07-e2ad680c7250)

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
![image](https://github.com/user-attachments/assets/63b4be27-fac3-48fc-9ff7-08994707a777)

For further troubleshooting, refer to our project’s development guidelines or the [Milvus official troubleshooting guide](https://milvus.io/docs/troubleshooting.md#Troubleshooting).
