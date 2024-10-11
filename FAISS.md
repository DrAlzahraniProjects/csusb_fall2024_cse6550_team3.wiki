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

Install FAISS via pip to use it in your Python project. Run the following command in your terminal:

```bash
pip install faiss-cpu
```
![FAISS Installation](https://github.com/user-attachments/assets/379886ff-3c2e-46de-aa9b-e589f2a41acd)

## Configuration

### Step 1: Directory Setup for FAISS Indexes

Define a directory where FAISS indexes will be saved:

```python
import os

# Define the directory path where the index will be saved
directory_path = "faiss_indexes"

# Create the directory if it does not exist
if not os.path.exists(directory_path):
    os.makedirs(directory_path)

# Define the full path for the index file
index_path = os.path.join(directory_path, "my_faiss_index.index")
print("Directory setup complete.")
```
![Directory Setup](https://github.com/user-attachments/assets/0390e841-e812-41d1-82f3-b1d850df31f0)

## Implementation

### Example 1: Creating and Adding Data to a FAISS Index

To use FAISS, you first need to create an index and add data to it. The example below shows how to create a FAISS index with random data:

```python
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
![Creating and Adding Data](https://github.com/user-attachments/assets/4c136e57-f218-41a5-aaef-55efcf65fac1)

### Example 2: Saving and Loading the FAISS Index

Save the created FAISS index to a file, and later load it back:

```python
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
![Saving and Loading](https://github.com/user-attachments/assets/570c2dcd-7e77-4afc-8667-7c98f3084ddb)

## Usage

### Example 1: Performing a Similarity Search

Perform similarity searches using a FAISS index:

```python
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
![Similarity Search](https://github.com/user-attachments/assets/495645fb-b7b7-4dce-81aa-ac872a198109)

### Example 2: Adding More Data to the Index

You can add more vectors to the existing FAISS index:

```python
import numpy as np
import faiss

# Define the dimensionality of the vectors
dimension = 128  # Example dimensionality

# Generate random data and add it to the index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')

# Create a FAISS index
index = faiss.IndexFlatL2(dimension)  # L2 distance index

# Add vectors to the index
index.add(vectors)
print(f"Added {num_vectors} vectors to the index.")
```
![Adding More Data](https://github.com/user-attachments/assets/71ca9d27-d742-491e-892f-3ea0cdf32867)

---

## Troubleshooting

### Common Issues and Solutions

- **Directory Not Found**  
  If you encounter errors like "No such file or directory," ensure the directory for the index path exists before saving:

    ```python
    if not os.path.exists(directory_path):
        os.makedirs(directory_path)
    ```
![image](https://github.com/user-attachments/assets/a81bcdab-7eff-449d-a6c5-134d4d29bd10)


- **Dimension Mismatch**  
  Ensure the dimensionality of the vectors matches the index configuration. For example, if you create an index with `dimension = 128`, make sure the vectors being added have 128 dimensions.

- **Import Errors**  
  Verify all required libraries are installed (`faiss`, `numpy`). If you encounter import errors, you can install the libraries with:

    ```bash
    pip install faiss-cpu numpy
    ```
![image](https://github.com/user-attachments/assets/3442f978-9621-4b66-99f9-aa7446515f78)

### Debugging Tips

- **Check the Total Number of Vectors**  
  You can check the total number of vectors in the index to ensure that data is being added correctly:

    ```python
    print("Number of vectors in the index:", index.ntotal)
    ```
![image](https://github.com/user-attachments/assets/5b9cc0ab-c927-44fd-a640-e2ea72a9de36)


- **Use Print Statements for Confirmation**  
  Add print statements to confirm the directory path, index configuration, and other important variables:

    ```python
    print("Directory path:", directory_path)
    print("Index path:", index_path)
    print("FAISS index configuration:", index)
    ```
![image](https://github.com/user-attachments/assets/6401cc55-568c-45be-bf3f-35d0dcf180b0)


By following these troubleshooting steps, you can diagnose and resolve common issues when working with FAISS in your project.

