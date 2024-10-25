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

![1](https://github.com/user-attachments/assets/76b84ebb-abee-452d-9377-09416b946c4a)

**Image 1: Installing FAISS via pip**

Alternatively, if you have GPU support, install the GPU version:

```bash
pip install faiss-gpu
```

For our Docker-based project, we included FAISS in the `requirements.txt` file and used Docker to install the necessary libraries. This makes the installation process consistent across different environments and systems.

![2](https://github.com/user-attachments/assets/8f431b5f-2e53-4d6e-87b3-d2bb4cff690e)

**Image 2: Adding Faiss to the Requirements**
![3](https://github.com/user-attachments/assets/8b9f0147-d1f3-4c42-ad45-f379f1a9e667)

**Image 3: Installing FAISS via Docker**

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


![4](https://github.com/user-attachments/assets/a0269b94-0cf3-45db-a71c-1e521506f6cf)
  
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


![5](https://github.com/user-attachments/assets/3a68860e-a46d-4b1c-945e-a0f8b169261e)
**Image 5: Creating and Adding Data to a FAISS Index**

This example demonstrates the creation of a simple FAISS index (`IndexFlatL2`) and the addition of 1000 random vectors to it. The `IndexFlatL2` index type performs an exact search, which means it’s highly accurate but may become slower as the size of the dataset increases.

---

### Example 2: Saving and Loading the FAISS Index

Once you’ve created an index and added data, it’s useful to save the index to disk so that you don’t need to rebuild it every time you restart your application.

```python
import os
import faiss
import numpy as np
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

![6](https://github.com/user-attachments/assets/9cb69812-7cb8-4921-9fd7-936a889843d0)

 
**Image 6: Saving and Loading a FAISS Index**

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

![7](https://github.com/user-attachments/assets/ad6dcf1a-6dab-48b8-af9e-4f6831e84da2)
**Image 7: Performing a Similarity Search**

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


![8](https://github.com/user-attachments/assets/7a579115-bf52-4311-9e7d-a01a78f73493)
**Image 8: Adding More Data to the FAISS Index**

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
![9](https://github.com/user-attachments/assets/209a50bb-df6c-4616-aa1e-49fe876e477c)


**Image 9: Handling Directory Not Found Errors**

- **Dimension Mismatch**  
  Make sure that the dimensionality of the vectors you are adding matches the dimensionality of the FAISS index. If you create an index with `dimension = 128`, then the vectors being added should also have 128 dimensions.

- **Import Errors**  
  If you encounter import errors, ensure that all required libraries are installed. You can install FAISS and NumPy with the following command:

    ```bash
    pip install faiss-cpu numpy
    ```

![10](https://github.com/user-attachments/assets/8dc72373-7c44-47d2-bb13-5e8a75a392c8)
**Image 10: Handling Import Errors**

---

### Debugging Tips

- **Check the Total Number of Vectors**  
  You can check how many vectors are stored in the index by printing the `ntotal` property:

    ```python
    print("Number of vectors in the index:", index.ntotal)
    ```

![11](https://github.com/user-attachments/assets/b66ad461-3454-44c1-a88a-43bfc9fb2960) 
**Image 11: Checking the Total Number of Vectors in the Index**

- **Use Print Statements**  
  Print key variables, such as directory paths, index configurations, and search results, for troubleshooting purposes:

    ```python
    print("Directory path:", directory_path)
    print("Index path:", index_path)
    print("FAISS index configuration:", index)
    ```

![image](https://github.com/user-attachments/assets/9f97c3e5-8bec-4292-a023-b6d2c577af9a)
**Image 12: Using Print Statements for Debugging**

---

By following the steps outlined in this guide, you can now efficiently configure, implement, and use FAISS for vector similarity searches. Whether you are working on a recommendation system, search engine, or any other AI-driven project that requires fast retrieval of high-dimensional data, FAISS is a powerful tool that can help you achieve your goals.

