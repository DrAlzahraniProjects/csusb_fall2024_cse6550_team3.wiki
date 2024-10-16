
# Mistral Documentation

## Table of Contents

1.  [Installation](#installation)
2.  [Configuration](#configuration)
3.  [Implementation](#implementation)
4.  [Usage](#usage)
5.  [Troubleshooting](#troubleshooting)

----------

## Installation

### Prerequisites:

Before installing Mistral, ensure that your environment meets the following prerequisites:

-   **Python**: Ensure you have Python 3.11 installed. Mistral is built to take advantage of features and performance improvements available in this version.
-   **Pip**: Make sure  `pip`  is installed. This is the package manager for Python, and it is essential for installing the necessary libraries and dependencies.
-   **FAISS**: FAISS (Facebook AI Similarity Search) is required for vector-based similarity searches. It’s a powerful library that allows efficient retrieval of documents based on similarity measures, which is crucial for Mistral's functionality.
-   **Mistral AI**: You will need access to the Mistral API, which provides the text generation capabilities. Ensure you have the appropriate API key to authenticate your requests.

### Required Packages:

To set up Mistral, you will need to install the necessary dependencies. Open your terminal and run the following command:
```
pip install langchain langchain-mistralai faiss-cpu python-dotenv
```

This command installs several critical libraries:

-   **Langchain**: A framework for building applications powered by language models.
-   **Langchain-Mistralai**: A specialized integration for using Mistral AI within the Langchain framework.
-   **FAISS**: As mentioned earlier, this library allows for fast and efficient similarity searches on high-dimensional vectors.
-   **Python-dotenv**: This package helps load environment variables from a  `.env`  file, ensuring that your API keys and other sensitive information remain secure and manageable.

### Setting Up Environment Variables:

To securely store your Mistral API key, create a  `.env`  file in your project’s root directory. This file will hold environment variables that can be accessed within your application. Here’s what you need to add:
```
MISTRAL_API_KEY=<your-mistral-api-key>
```

Replace  `<your-mistral-api-key>`  with your actual Mistral API key. Storing sensitive data like API keys in a  `.env`  file helps keep them private and reduces the risk of accidental exposure in your codebase.

![image](https://github.com/user-attachments/assets/6f6ed98f-5aad-43e9-afc2-2abf0582ab83)

*Figure 1: API Key Setup - This figure illustrates the process of adding your Mistral API key to a .env file. This ensures secure access to the Mistral API in your application.*

This API key will be used to authenticate requests made to the Mistral API, allowing your application to access its text generation capabilities securely.

----------

## Configuration

### Setting Up FAISS for Document Retrieval:

FAISS is integral to Mistral’s ability to efficiently retrieve documents based on their semantic relevance to the user’s queries. Follow these steps to set up FAISS:

1.  **Load Documents**: Start by loading your documents from a specified directory. In this example, we will load documents from the  `data/textbook`  directory. Ensure that your documents are in a supported format (like PDF or text).
    
2.  **Create a FAISS Vector Store**: After loading the documents, the next step is to create a FAISS vector store. This involves embedding the documents into high-dimensional vectors that FAISS can use for fast retrieval.
    

Here’s an example code snippet to illustrate how to load documents and configure FAISS:
```
from document_loading import (
    load_documents_from_directory,
    load_or_create_faiss_vector_store,
    get_hybrid_retriever
)

document_path = "data/textbook"
documents = load_documents_from_directory(document_path)
faiss_store = load_or_create_faiss_vector_store(documents, "pdf_collection", "faiss_indexes")
```

In this code:

-   **`load_documents_from_directory`**: This function fetches documents from the specified path, preparing them for processing.
-   **`load_or_create_faiss_vector_store`**: This function creates a FAISS vector store, storing the document embeddings for quick access during the retrieval process.

![image](https://github.com/user-attachments/assets/ed2c4a12-0e36-4b90-81b5-a1646a58a9f9)

*Figure 2: Document Loading Process - This figure depicts the process of loading documents from a specified directory. The documents are prepared for subsequent processing to create a vector store.*

![image](https://github.com/user-attachments/assets/5a13ca7f-1a82-4f1d-8c75-7c2602449e58)

*Figure 3: FAISS Vector Store Setup - This figure illustrates the creation of a FAISS vector store from loaded documents. The vector store is essential for fast document retrieval based on semantic similarity.*

### Mistral API Configuration:

Once FAISS is set up, you need to configure the Mistral AI model. This involves loading your API key and setting model parameters that influence how the model generates text.

Here’s how to configure the Mistral AI:
```
import os
from langchain_mistralai import ChatMistralAI

def load_llm_api():
    api_key = os.getenv("MISTRAL_API_KEY")
    return ChatMistralAI(
        model="open-mistral-7b",
        mistral_api_key=api_key,
        temperature=0.2,
        max_tokens=256,
        top_p=0.4
    )
``` 

In this code:

-   **API Key**: The API key is retrieved from the environment variable, ensuring it’s kept secure.
-   **Model Parameters**:
    -   **`temperature`**: Controls the randomness of the output. A lower temperature (e.g., 0.2) makes the output more deterministic, while a higher value allows for more variability.
    -   **`max_tokens`**: Defines the maximum number of tokens in the generated output. Adjust this based on your needs.
    -   **`top_p`**: Another parameter to control diversity. It uses nucleus sampling, where the model considers only the top  `p`  proportion of probability mass.

![image](https://github.com/user-attachments/assets/3c2c872e-29a1-4e74-9407-2c7f314f1d0c)

*Figure 4: Mistral API Configuration - This figure shows how to configure the Mistral AI model, including setting the API key and various model parameters that influence the text generation process.*

## Implementation

### Document Retrieval Chain:

The heart of the Mistral system is the combination of document retrieval using FAISS and text generation via Mistral AI. The retriever fetches the most relevant documents based on the user’s input query, which are then used to inform the AI's responses.

To create a hybrid retriever, you can use the following example code:
```
retriever = get_hybrid_retriever(
    documents=documents,
    vector_store=faiss_store, 
    k=15  # Number of documents to retrieve
)
```

Here,  `k`  specifies the number of relevant documents to retrieve from the vector store, allowing for flexibility in the volume of information provided to the Mistral model. This setup ensures that the AI has access to the most pertinent information, enhancing the quality of its responses.

![image](https://github.com/user-attachments/assets/361886fb-9c32-430e-b795-3c8f404fe94f)

*Figure 5: Hybrid Retriever Setup - This figure demonstrates the setup of a hybrid retriever that combines document retrieval from the FAISS vector store and user input for enhanced information retrieval.*



### Mistral Model Chain:

The Mistral model processes the retrieved documents along with the user’s query to generate informative answers. Here’s how to set up the model chain:
```
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_core.prompts import ChatPromptTemplate

system_prompt = """
    You are an assistant for question-answering tasks.
    Use the following retrieved context to answer the question.
    {context}
"""
prompt = ChatPromptTemplate.from_messages([("system", system_prompt), ("human", "{input}")])

def chat_completion(question):
    question_answer_chain = create_stuff_documents_chain(llm, prompt)
    rag_chain = create_retrieval_chain(retriever, question_answer_chain)
    response = rag_chain.invoke({"input": question})
    return response['answer']
```

In this implementation:

-   **`create_stuff_documents_chain`**: This function sets up a chain that combines document retrieval with answer generation.
-   **System Prompt**: The AI is guided to use the context provided in the retrieved documents to formulate answers. This approach is crucial for providing relevant and contextually accurate responses.

![image](https://github.com/user-attachments/assets/2f2837b3-d30b-4ded-8bf1-10a9a5445376)

*Figure 6: Mistral Model Chain Setup - This figure illustrates the setup of the model chain that integrates document retrieval with the Mistral AI to generate accurate answers based on user queries.*

----------

## Usage

### Querying the Model:

With the RAG (Retrieval-Augmented Generation) system set up, querying the model is straightforward. You can use the  `chat_completion`  function to get responses based on user input. Here’s an example:
```
question = "What are the key principles of quantum mechanics?"
response = chat_completion(question)
print(response)
```

This snippet sends a query to the model, which will retrieve relevant documents and generate a concise answer based on the Mistral AI model’s capabilities.


This process exemplifies how Mistral can be used in real-world applications, providing users with accurate and relevant information derived from a vast document corpus.

### Adding Additional Configuration:

To optimize the model’s performance, you can further configure the LLM by adjusting parameters such as  `temperature`and  `top_p`. These adjustments allow you to control the randomness and diversity of the generated outputs, tailoring the responses to your specific needs.

-   **Experiment with Different Values**: Feel free to experiment with different values for  `temperature`  and  `top_p`  to find the best configuration for your use case. Higher values can lead to more creative responses, while lower values will generate more focused and predictable answers.
    
-   **Context Length**: If you anticipate longer responses, consider increasing the  `max_tokens`  parameter to ensure the AI has enough capacity to provide comprehensive answers.
  
----------

## Troubleshooting

### Common Issues:

While working with Mistral, you may encounter several common issues. Here’s how to address them:

-   **Missing API Key**: If you forget to add your API key to the  `.env`  file, you will encounter an error when trying to run your application.
```
ValueError: "MISTRAL_API_KEY not found in .env"
```

Ensure that your  `.env`  file is correctly set up and contains the necessary API key for authentication.

-   **Document Retrieval Fails**: If the FAISS index is not created properly or the documents are not loaded as expected, check the following:
    
    -   Verify that the  `document_path`  is correct and points to a valid directory containing your documents.
        
    -   Make sure that FAISS and the required Python packages are installed correctly. Use  `pip show`  to verify installations.
        

![image](https://github.com/user-attachments/assets/6169c1e2-c768-4152-b1b5-9857d15b1d10)

*Figure 7: Document Retrieval Error - This figure illustrates potential errors in the document retrieval process, highlighting common issues and solutions.*

![Package Installation Screenshot](https://github.com/user-attachments/assets/f783cddb-cd1f-4359-8e7a-f3510d621526)

*Figure 8: This image shows the requirements.txt file. *
-   **API Key Authentication Fails**: If your API key is not working, double-check its validity by logging into the Mistral platform. Ensure that the key you’re using matches the one provided in your Mistral account settings.

![API Key Authentication Fail Screenshot](https://github.com/user-attachments/assets/1bcc1304-74b7-447d-850f-e0905dfa13a1)

*Figure 9: API Key Authentication Fail - This figure shows an authentication failure due to an invalid API key, stressing the need for accurate credentials.*

### Debugging:

If you encounter issues, consider the following debugging strategies:

-   **Logging Output**: Add print statements or logging within the  `chat_completion`  function to see real-time interactions between retrieval and generation. This will help you identify where the process might be failing.
    
-   **Token Limits**: Ensure that the  `max_tokens`  parameter is not set too low, as this can lead to incomplete responses. Adjust it based on the expected length of the answer. If you frequently encounter truncated responses, increasing this limit is advisable.
    

![Token Limit Adjustment Screenshot](https://github.com/user-attachments/assets/daa27660-3488-4e7a-9842-fa35771f4652)

*Figure 10: Token Limit Adjustment - This figure highlights how to adjust the max_tokens parameter to prevent truncated responses, ensuring that the AI generates complete answers.*

-   **Environment Verification**: Confirm that your Python environment is set up correctly and that all dependencies are installed as expected. Sometimes, conflicts in packages can lead to unexpected behavior.

----------