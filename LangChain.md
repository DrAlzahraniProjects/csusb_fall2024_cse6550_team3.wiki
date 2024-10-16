## About LangChain

LangChain is a framework designed to make it easier to build applications that leverage the power of large language models (LLMs). It provides a modular and flexible way to connect LLMs to various data sources and tools, allowing you to create a wide range of applications, from chatbots and question-answering systems to content generation and summarization

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#Implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)


# Installation

**Prerequisites:**

* Python: Ensure you have Python 3.7 or later installed. You can download it from the official Python website: https://www.python.org/

* Pip: Make sure pip, the Python package manager, is installed. It should come bundled with Python


### Windows:

* During installation, check the box for "Add Python to PATH". Install pip: pip is bundled with Python, but if you need to reinstall or upgrade it.

```bash
   python -m ensurepip --upgrade
```
**Create a Virtual Environment** 

* Virtual environments isolate Python packages and their dependencies, preventing conflicts.

* To create a virtual environment, run the following command

```bash
   python -m venv langchain-env
```

**Activate the Virtual Environment**

* If you created a virtual environment, activate it using the following command

```bash
   langchain-env\Scripts\activate
```
![image](https://github.com/user-attachments/assets/5277e49e-b1c7-4c35-beee-81fcea6983fb)

**Install LangChain**

* Use pip to install LangChain and its dependencies

```bash
   pip install langchain
   pip install transformers
   pip install torch
```

![image](https://github.com/user-attachments/assets/bc59f590-6df3-4245-9f95-87c4befc1476)

![image](https://github.com/user-attachments/assets/5946d9cb-abbc-40f9-9395-555c7e05eb4c)

### MacOS:

* Install Python: macOS comes with Python, but it might be outdated. It’s recommended to install a modern version via [Homebrew](https://brew.sh/):

 ```bash
   brew install python
```  
* Set Up Virtual Environment:

```bash
   python3 -m venv langchain-env
   source langchain-env/bin/activate
```

* Install LangChain and any additional dependencies:

```bash
   pip install langchain
   pip install transformers
   pip install torch
```

### Linux:

* Install Python: Most Linux distributions have Python pre-installed, but ensure it's the correct version:

```bash
   python3 --version
```

* Install pip: Install pip if it’s not already installed:

```bash
   sudo apt-get update
   sudo apt-get install python3-pip
```

* Set Up Virtual Environment:
```bash
   python3 -m venv chatbot-env
   source chatbot-env/bin/activate
```

* Install LangChain and additional dependencies:

```bash
   pip install langchain
   pip install transformers
   pip install torch
```

# Configuration

* After installation, you need to set up your environment for Langchain.

## Import the libraries
```bash
import os
from roman import toRoman
from langchain.chains.retrieval import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate
from langchain_mistralai import ChatMistralAI
```
![LC 1](https://github.com/user-attachments/assets/1186b5d8-c202-44fc-a00f-c4b78439d5c8)


## Loading and setting up the environment

* This loads environment variables (like API keys) from a .env file using python-dotenv. The override=True ensures that the loaded variables will replace any existing variables

![LC 2](https://github.com/user-attachments/assets/957c9be3-6fa1-419f-a9b8-151e8eafdc0b)



##  Loading Documents and Creating the FAISS Vector Store

* Documents are loaded from the data/textbook directory.
* The FAISS vector store is created (or loaded if it already exists) to store document embeddings, which allow for efficient similarity searches.
* A hybrid retriever is set up to query these documents. The retriever searches the documents using the FAISS vector store and returns the top 15 documents most relevant to the query.


![LC 3](https://github.com/user-attachments/assets/eaebf18a-7a82-471d-9bc5-64cb86d4c0dc)

## Loading the LLM (Mistral AI)

* Retrieves the Mistral API key from the environment and loads the Mistral language model. The model is configured with parameters such as:
* temperature=0.2 (lower temperatures make the model more deterministic),
* max_tokens=256 (limit on the number of tokens generated),
* top_p=0.4 (controls diversity).

![LC 4](https://github.com/user-attachments/assets/da1daddb-0323-452b-8d66-a2e9286e3769)


# Implenmentation

## Defining the System Prompt

* This prompt tells the language model what its role is and how to respond using the retrieved documents. The placeholder {context} will be filled with the context from the retriever.

![LC 5](https://github.com/user-attachments/assets/ae7164e3-3ecf-4e2c-a8e3-89d6f733508b)

## Creating the Chat Prompt

* This combines the system prompt with a human input prompt. The {input} placeholder will be replaced with the actual user query during execution.

![LC 6](https://github.com/user-attachments/assets/6e258c9b-9e02-421c-8c71-5b719a8cf2b4)

## Extracting Answers and Formatting Sources

* The get_answer_with_source function processes the response from the model and extracts the source document information. It does the following:
* Extracts the answer from the model's output.
* Collects the metadata from the retrieved documents, including file names and page numbers.
* Adjusts page numbers to be relative to some base (e.g., 33).
* Formats page numbers as Roman numerals if they are negative.
* Constructs hyperlinks to the source documents.

![LC 8](https://github.com/user-attachments/assets/9b291f5b-cbe3-416d-a0f4-7c2f92c9ced2)

# Usage

## Completing the Question Answering Process

* The chat_completion function runs the RAG chain:
* It creates a question-answer chain using the create_stuff_documents_chain function.
* It creates a retrieval chain that retrieves relevant documents and uses them to generate an answer.
* It invokes the chain with the user’s input question and formats the final response using get_answer_with_source.

```bash
def chat_completion(question):
    print(f"Running prompt: {question}")
    question_answer_chain = create_stuff_documents_chain(llm, prompt)
    rag_chain = create_retrieval_chain(retriever, question_answer_chain)
    response = rag_chain.invoke({"input": question})
    final_answer = get_answer_with_source(response)
    return final_answer
```

![LC 9](https://github.com/user-attachments/assets/9cf81187-30d9-4fe2-9155-9b9556cb2381)


# Troubleshooting

* API Key Errors: Ensure your API keys are correct and that you have sufficient permissions for the services.
* Dependency Conflicts: Use a virtual environment (e.g., venv or conda) to avoid package conflicts.
* Memory Issues: If your chatbot doesn’t remember context, check the memory implementation.
* FAISS Errors: Ensure the FAISS index path is correctly set and that you’ve indexed your documents.







