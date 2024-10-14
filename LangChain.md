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

## Environment Variables

* Langchain may require API keys or configuration parameters based on the services you use. Create a .env file in your project directory and add your configurations:

```bash
   MISTRAL_API_KEY= = <Mistral AI key>
   # Add other relevant environment variables here
```

* For no API keys:

```bash
   if prompt := st.chat_input("Ask your question?"):
    # Append user message
    st.session_state.messages.append({"role": "user", "content": prompt})
    st.markdown(f"<div class='user-message'>{prompt}</div>", unsafe_allow_html=True)

    # Generate a response (for example, from an LLM)
    response = generate_bot_response(prompt)  # Replace with your logic or model
    
    # Append bot response
    st.session_state.messages.append({"role": "bot", "content": response})
    st.markdown(f"<div class='bot-message'>{response}</div>", unsafe_allow_html=True)
```

![image](https://github.com/user-attachments/assets/526f8210-4c9c-409b-9206-d151fa514b33)

![image](https://github.com/user-attachments/assets/f4128e81-c265-4c64-ae9b-84dafec52c71)

# Implenmentation

### Basic Setup

* Here's a simple example of setting up a chatbot using Langchain:

```bash
   from langchain import HuggingFacePipeline
   from transformers import pipeline
   from langchain.prompts import PromptTemplate
   from langchain.chains import LLMChain

   # Load a local model (GPT-2 in this case)
   generator = pipeline('text-generation', model='gpt2')

   # Wrap Hugging Face pipeline for LangChain compatibility
   llm = HuggingFacePipeline(pipeline=generator)

   # Create a prompt template
   template = "You are an academic assistant. Answer the following question: {question}"
   prompt = PromptTemplate(input_variables=["question"], template=template)

   # Create a LangChain instance
   llm_chain = LLMChain(llm=llm, prompt=prompt)

   # Example question
   question = "What is the difference between artificial intelligence and machine learning?"
   response = llm_chain.run(question)

   # Print the result
   print(response)
```

![image](https://github.com/user-attachments/assets/26a1411c-5e5b-41e5-806d-5b3e8fe1559d)

![image](https://github.com/user-attachments/assets/d0123fbf-0b7b-4047-aac1-957c353825e2)

### Adding Memory

* If you want your chatbot to remember context across conversations, you can implement memory:

```bash
   from langchain.memory import ConversationBufferMemory

   # Initialize memory
   memory = ConversationBufferMemory()

   # Integrate memory with your chatbot
   chatbot_with_memory = LLMChain(llm=llm, memory=memory)

   # Use the chatbot with memory
   response = chatbot_with_memory.run(prompt)
   print(response)
```

### FAISS for Retrieval

```bash
   If you are using FAISS for retrieval, you can set it up like this:
   from langchain.vectorstores import FAISS
   from langchain.embeddings import OpenAIEmbeddings

   # Initialize embeddings and FAISS
   embeddings = OpenAIEmbeddings(openai_api_key=api_key)
   faiss_index = FAISS(embedding_function=embeddings)

   # Add documents to FAISS
   faiss_index.add_documents(["Document 1 content", "Document 2 content"])

   # Query the FAISS index
   retrieved_docs = faiss_index.similarity_search("What is Document 1 about?")
   print(retrieved_docs)
```

# Usage

* Activate the virtual environment:

```bash
 .\langchain-env\Scripts\activate
```
* Run the python script without API key:

```bash
 python chatbot.py
```

* You can now use your Langchain-powered chatbot in various ways:

Interactive Chatbot: Create a loop to continuously accept user input and provide responses.

Integrations: Integrate with web frameworks (e.g., Flask or FastAPI) for deploying your chatbot as a web app.

Logging: Implement logging to keep track of interactions for future analysis.

![image](https://github.com/user-attachments/assets/9831edc5-74bd-4b85-a5a5-cae7c218fbe5)


# Troubleshooting

* API Key Errors: Ensure your API keys are correct and that you have sufficient permissions for the services.
* Dependency Conflicts: Use a virtual environment (e.g., venv or conda) to avoid package conflicts.
* Memory Issues: If your chatbot doesn’t remember context, check the memory implementation.
* FAISS Errors: Ensure the FAISS index path is correctly set and that you’ve indexed your documents.







