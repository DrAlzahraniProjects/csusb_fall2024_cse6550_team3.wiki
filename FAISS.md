# FAISS

FAISS (Facebook AI Similarity Search) is an efficient library for similarity search and clustering of dense vectors. In this guide, FAISS is used to manage vector data efficiently and perform similarity searches for AI applications.

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

## Installation

### Step 1: Install FAISS

You need to install FAISS via pip to use it in your Python project. Run the following command in your terminal:
```
pip install faiss-cpu
```
![image](https://github.com/user-attachments/assets/379886ff-3c2e-46de-aa9b-e589f2a41acd)

##Configuration

### Step 1: Directory Setup for FAISS Indexes

Define a directory where FAISS indexes will be saved:
```
#python
import os

# Define the directory path where the index will be saved
directory_path = "faiss_indexes"

# Create the directory if it does not exist
if not os.path.exists(directory_path):
    os.makedirs(directory_path)

# Define the full path for the index file
index_path = os.path.join(directory_path, "my_faiss_index.index")
print("Created")
```
![WhatsApp Image 2024-10-10 at 03 50 03_54bb1124](https://github.com/user-attachments/assets/0390e841-e812-41d1-82f3-b1d850df31f0)

## Implementation

### Example 1: Creating and Adding Data to a FAISS Index

To use FAISS, you first need to create an index and add data to it. The example below shows how to create a FAISS index with random data:

```
#python
import numpy as np
import faiss

# Define the dimensionality of the vectors
dimension = 128  # Example dimensionality

# Create a FAISS index with L2 (Euclidean) distance
index = faiss.IndexFlatL2(dimension)

# Generate some random data and add it to the index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
index.add(vectors)

print("FAISS index created and data added.")
```
![image](https://github.com/user-attachments/assets/4c136e57-f218-41a5-aaef-55efcf65fac1)

### Example 2: Saving and Loading the FAISS Index

Save the created FAISS index to a file and later load it back:
```
#python
import numpy as np
import faiss
import os

# Define the dimensionality of the vectors
dimension = 128  # Example dimensionality

# Create a FAISS index with L2 (Euclidean) distance
index = faiss.IndexFlatL2(dimension)

# Generate some random data and add it to the index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
index.add(vectors)

print("FAISS index created and data added.")

# Define the directory path where the index will be saved
directory_path = "faiss_indexes"

# Create the directory if it does not exist
if not os.path.exists(directory_path):
    os.makedirs(directory_path)

# Define the full path for the index file
index_path = os.path.join(directory_path, "my_faiss_index.index")

# Save the FAISS index to the file
faiss.write_index(index, index_path)
print(f"FAISS index saved to {index_path}.")

# Load the FAISS index from the file
loaded_index = faiss.read_index(index_path)
print(f"FAISS index loaded from {index_path}.")

```
![image](https://github.com/user-attachments/assets/570c2dcd-7e77-4afc-8667-7c98f3084ddb)

## Usage

### Example 1: Performing a Similarity Search

Perform similarity searches using a FAISS index:
```
#python
import numpy as np
import faiss

# Define the dimensionality of the vectors
dimension = 128  # Example dimensionality

# Create a FAISS index with L2 distance
index = faiss.IndexFlatL2(dimension)

# Generate some random data and add it to the index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
index.add(vectors)
print("FAISS index created and data added.")

# Define query data for the search
query_vector = np.random.random((1, dimension)).astype('float32')

# Search for the top 5 most similar vectors
k = 5
distances, indices = index.search(query_vector, k)

# Display search results
print("Top 5 results (indices):", indices)
print("Top 5 distances:", distances)

```
![image](https://github.com/user-attachments/assets/495645fb-b7b7-4dce-81aa-ac872a198109)

### Example 2: Adding More Data to the Index

You can add more vectors to the existing FAISS index:
```
#python
import numpy as np
import faiss

# Define the dimensionality of the vectors
dimension = 128  # You can set this to any value as needed

# Generate random data and add it to the index
num_vectors = 1000  # Number of vectors
vectors = np.random.random((num_vectors, dimension)).astype('float32')  # Generate random vectors

# Create a FAISS index
index = faiss.IndexFlatL2(dimension)  # L2 (Euclidean) distance index

# Add vectors to the index
index.add(vectors)
print(f"Added {num_vectors} vectors to the index.")

```

![image](https://github.com/user-attachments/assets/71ca9d27-d742-491e-892f-3ea0cdf32867)

## Troubleshooting

