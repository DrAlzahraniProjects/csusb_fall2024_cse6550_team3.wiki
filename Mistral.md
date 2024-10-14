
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

-   *Python*: Ensure you have Python 3.11 installed.
-   *Pip*: Make sure ⁠ pip ⁠ is installed to manage Python packages.
-   *FAISS*: For vector-based similarity search, FAISS needs to be installed.
-   *Mistral AI*: Requires access to Mistral API for text generation.

### Required Packages:

Install the necessary dependencies:

pip install langchain langchain-mistralai faiss-cpu python-dotenv

### Setting Up Environment Variables:

Create a ⁠ .env ⁠ file in your project’s root directory with the following:

```
MISTRAL_API_KEY=<your-mistral-api-key>
```
<img width="1154" alt="Screenshot 2024-10-11 at 9 59 16 PM" src="https://github.com/user-attachments/assets/f91060a2-4c54-4040-a11f-ac06d8e9c32f">

This API key is used to authenticate requests to the Mistral API.

----------

## Configuration

### Setting Up FAISS for Document Retrieval:

1.  Load documents from the directory (⁠ data/textbook ⁠ in this example).
2.  Create a FAISS vector store to embed documents for fast retrieval.

Example code to load and configure FAISS:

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
![image](https://github.com/user-attachments/assets/76c82160-74c5-4eb3-8587-0a433508b2b8)

<img width="1281" alt="Screenshot 2024-10-11 at 10 01 16 PM" src="https://github.com/user-attachments/assets/9c1206a2-b411-4223-9c7f-8193fd78ca3b">

### Mistral API Configuration:

To configure the Mistral AI model, load the API key and set parameters like ⁠ temperature ⁠ and ⁠ max_tokens ⁠:

```
⁠ from langchain_mistralai import ChatMistralAI

def load_llm_api():
    api_key = os.getenv("MISTRAL_API_KEY")
    return ChatMistralAI(
        model="open-mistral-7b",
        mistral_api_key=api_key,
        temperature=0.2,
        max_tokens=256,
        top_p=0.4
    )
 ⁠   
```
![image](https://github.com/user-attachments/assets/2dc54a91-b284-4d8e-b8eb-8843156663da)

## Implementation

### Document Retrieval Chain:

The system combines document retrieval (using FAISS) with Mistral AI for generating answers. The retriever fetches relevant documents based on the input query.

Example code to create a hybrid retriever:
```
retriever = get_hybrid_retriever(
    documents=documents,
    vector_store=faiss_store, 
    k=15  # Number of documents to retrieve
)

```
![image](https://github.com/user-attachments/assets/50b3fc87-cff4-44e0-8c41-c8798ba92e2b)

### Mistral Model Chain:

The Mistral model generates answers by processing the retrieved documents along with the user’s query:
```
⁠ from langchain.chains.combine_documents import create_stuff_documents_chain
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
    ⁠
```
![image](https://github.com/user-attachments/assets/0a8c0dd4-2eeb-4bca-ae61-12a544c16116)

----------

## Usage

### Querying the Model:

Once the RAG system is set up, you can easily query the model using the ⁠ chat_completion ⁠ function. Example usage:
```
question = "What are the key principles of quantum mechanics?"
response = chat_completion(question)
print(response)

```
![image](https://github.com/user-attachments/assets/d24c813c-70f5-46c5-89b7-c34c7aec2cd8)

This will retrieve the most relevant documents and generate a concise answer based on the Mistral AI model.

### Adding Additional Configuration:

You can further configure the LLM by adjusting parameters like ⁠ temperature ⁠ and ⁠ top_p ⁠ to control output randomness and diversity.

----------

## Troubleshooting

### Common Issues:

-   *Missing API Key*: Ensure your ⁠ .env ⁠ file contains a valid ⁠ MISTRAL_API_KEY ⁠. If not found, the system will raise an error:
    
```
    
⁠     ValueError: "MISTRAL_API_KEY not found in .env"
     ⁠
```    
-   *Document Retrieval Fails*: If the FAISS index is not created properly or documents aren't loaded:
    
    -   Verify the ⁠ document_path ⁠ is correct.
![image](https://github.com/user-attachments/assets/6b542abc-3192-4193-8c97-ec6540a75550)

    -   Check if FAISS and required Python packages are installed correctly.
<img width="989" alt="Screenshot 2024-10-11 at 10 19 24 PM" src="https://github.com/user-attachments/assets/f783cddb-cd1f-4359-8e7a-f3510d621526">

-   *API Key Authentication Fails*: Double-check your Mistral API key validity by logging into the Mistral platform and verifying token usage.

![image](https://github.com/user-attachments/assets/1bcc1304-74b7-447d-850f-e0905dfa13a1)

![image](https://github.com/user-attachments/assets/daa27660-3488-4e7a-9842-fa35771f4652)

    

### Debugging:

-   *Logging Output*: Add print statements or logging within the ⁠ chat_completion ⁠ function to see real-time interactions between retrieval and generation.
-   *Token Limits*: Ensure that ⁠ max_tokens ⁠ is not set too low to avoid cutting off answers. Adjust accordingly based on the query length.