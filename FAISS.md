# FAISS

FAISS (Facebook AI Similarity Search) is an efficient library developed by Facebook AI Research that enables similarity search and clustering of dense vectors. It is widely used in AI-driven applications such as image recognition, natural language processing (NLP), recommendation systems, and large-scale search engines, where fast similarity searches on high-dimensional vectors are critical.

FAISS is built for speed and scalability, supporting both exact and approximate nearest neighbor searches. The library also provides optimized implementations for multi-core CPUs and GPUs, making it ideal for large-scale data retrieval tasks.

This guide will walk you through the installation, configuration, implementation, usage, and troubleshooting of FAISS in a Dockerized environment. By the end, you'll have a clear understanding of how to leverage FAISS to handle vector-based retrieval tasks in your AI applications.

---

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)

---

## Installation

FAISS can be installed using pip for CPU-based operations or you can opt for the GPU version if your setup supports it. The library is highly optimized for large-scale vector searches and provides different versions for both CPU and GPU execution. In this section, we'll walk through the steps to install FAISS.

---

### Step 1: Install FAISS

To install FAISS in your Python environment, use the following command for the CPU version:

```bash
pip install faiss-cpu
```

![image](https://github.com/user-attachments/assets/5bd66747-a3e5-4623-a076-66476622ba76)

**Image 1: Installing FAISS via pip**

Alternatively, if you have GPU support, install the GPU version:

```bash
pip install faiss-gpu
```

For our Docker-based project, we included FAISS in the `requirements.txt` file and used Docker to install the necessary libraries. This makes the installation process consistent across different environments and systems.

![FAISS Installation Using Docker](https://github.com/user-attachments/assets/aa78f55e-450a-4e7f-8677-5af0e3c967ff)  
**Image 2: Installing FAISS via Docker**

---

## Configuration

Once FAISS is installed, you can configure the environment to store and manage your FAISS indexes. FAISS allows you to save indexes to disk and load them as needed, which is particularly useful for large datasets and when working in a distributed environment.

---

### Step 1: Directory Setup for FAISS Indexes

It is essential to set up a proper directory structure for storing FAISS indexes. This ensures that the indexes can be saved and reloaded efficiently. Here’s how you can define a directory for storing your FAISS indexes:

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

![image](https://github.com/user-attachments/assets/25b4a89b-e6dc-4a0e-99b2-846189ecbd8b)
  
**Image 3: Setting up Directory for FAISS Indexes**

This setup will create a directory called `faiss_indexes`, and your index will be stored in the specified file path. Saving indexes is crucial for large-scale applications, as it avoids the need to rebuild the index every time you run your program.

---

## Implementation

FAISS offers a variety of index types that cater to different use cases. The most basic type is `IndexFlatL2`, which uses Euclidean distance to find the nearest neighbors. More advanced types, like `IVF` and `HNSW`, are used for approximate searches and are faster for large datasets.

Let’s start with basic FAISS usage and progress to more complex implementations.

---

### Example 1: Creating and Adding Data to a FAISS Index

Here’s how to create a basic FAISS index using the L2 (Euclidean) distance metric and add random data to it:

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

![image](https://github.com/user-attachments/assets/26334d3d-6cf4-47be-bb38-25d180ce3f08)

**Image 4: Creating and Adding Data to a FAISS Index**

This example demonstrates the creation of a simple FAISS index (`IndexFlatL2`) and the addition of 1000 random vectors to it. The `IndexFlatL2` index type performs an exact search, which means it’s highly accurate but may become slower as the size of the dataset increases.

---

### Example 2: Saving and Loading the FAISS Index

Once you’ve created an index and added data, it’s useful to save the index to disk so that you don’t need to rebuild it every time you restart your application.

```python
import os
import faiss

# Create a FAISS index as in Example 1
dimension = 128
index = faiss.IndexFlatL2(dimension)

# Generate random data and add it to the index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
index.add(vectors)

# Define the directory for storing the index
directory_path = "faiss_indexes"
if not os.path.exists(directory_path):
    os.makedirs(directory_path)

# Save the index
index_path = os.path.join(directory_path, "my_faiss_index.index")
faiss.write_index(index, index_path)
print(f"FAISS index saved to {index_path}.")

# Load the FAISS index from the file
loaded_index = faiss.read_index(index_path)
print(f"FAISS index loaded from {index_path}.")
```

![image](https://github.com/user-attachments/assets/719af4fb-903e-4cd2-95d0-7b657fa65877)
 
**Image 5: Saving and Loading a FAISS Index**

This allows you to save the FAISS index after it has been built and load it later when needed, reducing the time spent in rebuilding the index for large datasets.

---

## Usage

FAISS supports both exact and approximate nearest neighbor searches. In this section, we will walk through performing similarity searches using the created FAISS index and adding more data to an existing index.

---

### Example 1: Performing a Similarity Search

Performing a similarity search in FAISS is straightforward. You pass a query vector to the FAISS index, and it returns the nearest neighbors.

```python
import numpy as np
import faiss

# Create the FAISS index and add data as before
dimension = 128
index = faiss.IndexFlatL2(dimension)

# Generate random data and add it to the index
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
index.add(vectors)

# Define query data (e.g., one random vector)
query_vector = np.random.random((1, dimension)).astype('float32')

# Perform a search for the top 5 similar vectors
k = 5
distances, indices = index.search(query_vector, k)

# Display search results
print("Top 5 results (indices):", indices)
print("Top 5 distances:", distances)
```

![image](https://github.com/user-attachments/assets/7070c051-b8db-41fa-93ea-c5a85a994294)

**Image 6: Performing a Similarity Search**

This example shows how to search for the top 5 vectors that are most similar to the query vector using FAISS. The search results return the indices of the nearest neighbors along with the distances (similarity scores).

---

### Example 2: Adding More Data to the Index

You can add more vectors to an existing FAISS index to continuously expand the dataset.

```python
import numpy as np
import faiss

# Create the FAISS index as before
dimension = 128
index = faiss.IndexFlatL2(dimension)

# Generate and add initial data
num_vectors = 1000
vectors = np.random.random((num_vectors, dimension)).astype('float32')
index.add(vectors)

# Add more vectors to the index
new_vectors = np.random.random((500, dimension)).astype('float32')
index.add(new_vectors)

print("More data added to the index.")
```

![image](https://github.com/user-attachments/assets/4e71cdb2-5014-43ff-a703-0ef2c6dfa0b2)

**Image 7: Adding More Data to the FAISS Index**

In real-world scenarios, you may need to incrementally update the index by adding new vectors as more data becomes available. FAISS makes

 it easy to add more data without rebuilding the entire index.

---

## Troubleshooting

FAISS is designed to be highly performant, but like any software, it can run into issues during configuration or usage. Here are some common issues and how to resolve them.

---

### Common Issues and Solutions

- **Directory Not Found**  
  Ensure that the directory where the FAISS index is being saved exists before attempting to save it. You can use `os.makedirs()` to create the directory if it does not exist:

    ```python
    if not os.path.exists(directory_path):
        os.makedirs(directory_path)
    ```

![image](https://github.com/user-attachments/assets/67994a96-e1d3-44f7-880f-389154fa3cd9)

**Image 8: Handling Directory Not Found Errors**

- **Dimension Mismatch**  
  Make sure that the dimensionality of the vectors you are adding matches the dimensionality of the FAISS index. If you create an index with `dimension = 128`, then the vectors being added should also have 128 dimensions.

- **Import Errors**  
  If you encounter import errors, ensure that all required libraries are installed. You can install FAISS and NumPy with the following command:

    ```bash
    pip install faiss-cpu numpy
    ```

![image](https://github.com/user-attachments/assets/7154cbf5-8b67-485d-a00c-9f730e0ac5b7)
**Image 9: Handling Import Errors**

---

### Debugging Tips

- **Check the Total Number of Vectors**  
  You can check how many vectors are stored in the index by printing the `ntotal` property:

    ```python
    print("Number of vectors in the index:", index.ntotal)
    ```

![image](https://github.com/user-attachments/assets/35b2797c-9ab6-4b59-a23f-ee042ae4f59e)
 
**Image 10: Checking the Total Number of Vectors in the Index**

- **Use Print Statements**  
  Print key variables, such as directory paths, index configurations, and search results, for troubleshooting purposes:

    ```python
    print("Directory path:", directory_path)
    print("Index path:", index_path)
    print("FAISS index configuration:", index)
    ```

![image](https://github.com/user-attachments/assets/de8cdb5a-73c8-4e43-8901-a2ddf4d0478b)

**Image 11: Using Print Statements for Debugging**

---

By following the steps outlined in this guide, you can now efficiently configure, implement, and use FAISS for vector similarity searches. Whether you are working on a recommendation system, search engine, or any other AI-driven project that requires fast retrieval of high-dimensional data, FAISS is a powerful tool that can help you achieve your goals.

