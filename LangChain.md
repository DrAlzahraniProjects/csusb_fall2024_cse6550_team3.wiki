## About LangChain

* Langchain is a powerful open-source framework designed to simplify the development of applications that integrate with large language models (LLMs) like OpenAI's GPT, and other similar AI models. It provides tools and abstractions that allow developers to build complex AI-driven applications, especially those involving tasks such as natural language processing, information retrieval, and task automation.

### Key Features of Langchain:

1. **Chain of Thought (CoT) Reasoning:** Langchain emphasizes reasoning and complex workflows, enabling the chaining of different prompts and models. This allows the developer to build sophisticated pipelines where outputs from one model or step can feed into another.

2. **Document Interaction:** Langchain provides built-in tools to handle text-based interaction with documents. It enables developers to create applications that can efficiently search, retrieve, and interact with large datasets or knowledge bases using LLMs.

3. **Integration with External APIs:** Langchain can connect to external APIs and knowledge sources. This means the LLMs can work alongside other tools such as search engines, databases, or custom APIs to fetch real-time data and information.

4. **Memory and Persistence:** Langchain has a memory system that allows applications to remember past interactions. This is particularly useful for chatbots and assistants where continuous context over a conversation is important.

5. **Modularity**: It offers modular components, making it easy to swap models, tools, and data sources. For example, you can switch between different LLMs (like GPT-3, Cohere, etc.) without changing your application’s core logic.

6. **Agents:** One of the standout features of Langchain is its ability to create “agents,” which are LLM-powered applications that take decisions based on external information sources. These agents can run tasks independently, making the system highly interactive and dynamic.

7. **Customizable:** Langchain is designed with flexibility in mind. It can be tailored to specific needs, be it developing a customer support bot, content generation tool, knowledge assistant, or more complex AI-driven workflows.

### Use Cases:

1. **AI-powered Chatbots:** Build chatbots that can handle complex conversations with context and memory.
2. **Automated Research Assistants:** Tools that can search for information, summarize documents, and answer queries.
3. **Task Automation:** Systems that can interact with APIs or databases, execute tasks based on user instructions.
4. **Content Generation:** Applications that create human-like text for blogging, marketing, or educational content.

* By providing high-level abstractions and interfaces, Langchain allows developers to harness the power of LLMs without needing to manage the intricate details of model interactions, memory, and external API connections. This makes it easier to build more intelligent, capable, and context-aware applications.

## Table of Contents

1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#Implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)


# Installation

### 1. Pre-Installation Setup: Tools and Requirements

1.1. **Python Installation**

* Langchain is a Python-based framework, so the primary requirement is to have Python 3.7+ installed. Here’s how to check and install Python:

   * Check if Python is already installed:

   1. Open your terminal (Command Prompt, PowerShell, or Terminal on macOS/Linux).
   2. Type

      ```bash
      python --version
      ```
   3. If Python is installed, the version number will appear (e.g., Python 3.8.10).
   4. If not installed, follow the installation steps for your OS below.

      * Download and install Python (if not installed):
      * Go to the [Python official website](https://www.python.org/downloads/).
      * Download the latest version of Python and run the installer.
      * For Windows, make sure to check the box that says “Add Python to PATH” during installation.
      * For macOS/Linux, you can also install Python via a package manager like brew or apt.



### 2. Installation on Windows:

1. **Install pip (Python’s package installer)**

* Most Python distributions come with pip already installed. To check if pip is installed, run:

```bash
pip --version
```
* If it’s not installed, you can manually install it by downloading get-pip.py from [here](https://bootstrap.pypa.io/get-pip.py), and then running:
```bash
python get-pip.py
```
2. **Install Langchain using pip**

* Now, use pip to install Langchain
```bash
pip install langchain
```
* Alternatively, if you are using conda as a package manager, you can run:
```bash
conda install -c conda-forge langchain
```
3. **Verify Installation**

* To verify that Langchain has been installed, open a Python shell
```bash
python
```
* Try importing Langchain
```bash
import langchain
print(langchain.__version__)
```
### 3. Installation on macOS:

1. **Install Python (if not installed)**

* macOS usually comes with Python pre-installed, but it may be an older version. To install the latest version, use Homebrew (a package manager for macOS):

1. First, install Homebrew by running:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Once Homebrew is installed, use it to install Python:

```bash
brew install python
```
2. **Install pip**

* After installing Python via Homebrew, pip should come pre-installed. Verify its installation:
```bash
pip3 --version
```
3. **Install Langchain using pip**

* Once Python and pip are set up, install Langchain using:
```bash
pip3 install langchain
```
4. **Verify Installation**

* Open the terminal and start a Python shell:
```bash
python3
```
* Import Langchain to verify installation:
```bash
import langchain
print(langchain.__version__)
```
### 4. Installation on Linux (Ubuntu/Debian)

1. **Update Your Package List**

* Before installing anything, ensure your package list is updated:
```bash
sudo apt update && sudo apt upgrade
```
2. **Install Python (if not installed)**

* Most Linux distributions come with Python pre-installed. If not, you can install Python 3 with:
```bash
sudo apt install python3
```
* Verify the installation:
```bash
python3 --version
```
3. **Install pip (Package Manager)**

* If pip isn’t installed, you can install it with:
```bash
sudo apt install python3-pip
```
4. **Install Langchain using pip**

* Now, install Langchain using pip:
```bash
pip3 install langchain
```
5. **Verify Installation**

* Launch a Python shell:
```bash
python3
```
* Import Langchain and check the version:
```bash
import langchain
print(langchain.__version__)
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



* ```import os``` : The ```os``` module in Python provides functions for interacting with the operating system. It allows you to work with directories, files, environment variables, and other OS-level operations.

* ```from roman import toRoman``` : This import is used to convert integers to Roman numerals. The ```roman``` package in Python is typically used for converting between Roman numerals and integers.

* ```from langchain.chains.retrieval import create_retrieval_chain``` :  This import is from the Langchain framework, which is designed for chaining together different components (LLMs, APIs, etc.) for tasks like document retrieval. The ```create_retrieval_chain``` method is used to build chains that retrieve relevant documents based on a query.

* ```from langchain.chains.combine_documents import create_stuff_documents_chain``` : This is another Langchain component that helps in combining documents retrieved in response to a query. The ```create_stuff_documents_chain``` function allows you to aggregate multiple documents (usually from a retrieval chain) into one response.

* ```from langchain_core.prompts import ChatPromptTemplate``` : The ```ChatPromptTemplate``` is a utility from Langchain that simplifies the creation of chat-based prompts for large language models. It allows you to structure and format input for AI-driven chat models.

* ```from langchain_mistralai import ChatMistralAI``` : ```ChatMistralAI``` is likely a module for integrating Mistral AI into Langchain, enabling the use of the Mistral language model for chat or other LLM tasks. Mistral AI is a company that develops advanced language models similar to GPT models from OpenAI.


## Loading and setting up the environment

* This loads environment variables (like API keys) from a .env file using python-dotenv. The override=True ensures that the loaded variables will replace any existing variables

![LC 2](https://github.com/user-attachments/assets/957c9be3-6fa1-419f-a9b8-151e8eafdc0b)

* ```from dotenv import load_dotenv``` : This line imports the ```load_dotenv``` function from the ```dotenv``` module, which is part of the python-dotenv library. The load_dotenv function reads key-value pairs from a .env file and loads them as environment variables into your application.

* ```dotenv``` : This package allows you to define environment variables in a ```.env``` file, which you can then easily load into your Python code.

* ```load_dotenv(override=True)``` : The ```load_dotenv()``` function loads environment variables from a ```.env``` file into the system environment. These variables can then be accessed in your Python code using os.getenv().

* ```override=True``` : This argument tells ```load_dotenv()``` to override any existing environment variables with values from the .env file, even if those variables are already set in the system environment.


##  Loading Documents and Creating the FAISS Vector Store

* Documents are loaded from the data/textbook directory.
* The FAISS vector store is created (or loaded if it already exists) to store document embeddings, which allow for efficient similarity searches.
* A hybrid retriever is set up to query these documents. The retriever searches the documents using the FAISS vector store and returns the top 15 documents most relevant to the query.


![LC 3](https://github.com/user-attachments/assets/eaebf18a-7a82-471d-9bc5-64cb86d4c0dc)

* ```document_path = "data/textbook"``` :  The ```document_path`` is a directory (folder) that contains the documents (such as PDFs, text files, or other formats) that you want to process. In this case, it points to a folder called ```textbook``` inside the ```data``` directory.

* ```documents = load_documents_from_directory(document_path)```:  This line loads all documents from the specified directory into memory using the function ```load_documents_from_directory.```

* ```faiss_store = load_or_create_faiss_vector_store(documents, "pdf_collection", "faiss_indexes")``` : This line either creates a new FAISS vector store or loads an existing one, depending on whether it already exists. A vector store is a data structure used to store vector representations (embeddings) of documents or text for similarity-based retrieval.

* ```retriever = get_hybrid_retriever(documents=documents, vector_store=faiss_store, k=15)``` : This line creates a hybrid retriever, which combines different retrieval methods (e.g., keyword-based search and vector similarity search) to find relevant documents. The retriever will return the top k most relevant documents for a given query.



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







