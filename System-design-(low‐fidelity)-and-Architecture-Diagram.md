## Table of Contents

### 1. [Low-fidelity diagram](#Low-fidelity-diagram)
### 2. [Architecture diagram](#Architecture-diagram)

## Low fidelity diagram:

[Figma Link](https://www.figma.com/design/SDFYx5iBWYe1grbq6ZMfBZ/Textbook-Chatbot---Team3?node-id=0-1&t=33tVXRm7VDwR5YyQ-1)

![image](https://github.com/user-attachments/assets/3edf5359-99b6-4550-9800-6fe35c52d25c)


## Architecture diagram:

![Screenshot (149)](https://github.com/user-attachments/assets/0c7b32e9-f370-451d-9c10-8a09ebe64ccc)

Description: 

This diagram illustrates the architecture of a chatbot system designed to leverage SWEBOK (Software Engineering Body of Knowledge) as a knowledge base. The system is divided into Frontend and Backend components:

**Flow Description:**
1. User Interaction (Frontend):
- The user inputs a prompt through a Streamlit-based User Interface.
- The prompt is sent to the backend for processing.

2. Backend Components:
- Orchestrator (LangChain):
    - Enhances the prompt and provides additional context by interacting with the FAISS vector database and the LLM (Mistral 7B).
    - It retrieves relevant information from the Corpus (SWEBOK) to refine the response.
- FAISS Vector Database:
    - Stores and retrieves embeddings of SWEBOK content to ensure precise contextual responses.
- LLM (Mistral 7B):
    - Generates a response by understanding the prompt and using the provided context.
- Safeguard (Nemo Guardrails):
    - Ensures the response is safe, accurate, and aligns with defined rules before sending it back to the user.
3. Response Delivery:
    - The enhanced and safeguarded response is returned to the user through the frontend interface.

**Introduction to Key Components:**
- Frontend (Streamlit): Provides an interactive platform for user input and output display.
- LangChain Orchestrator: Manages the integration between the user input, the knowledge base, and the LLM.
- FAISS Vector Database: Optimizes content retrieval for contextual answers.
- LLM (Mistral 7B): A language model used to process and generate responses.
- Nemo Guardrails: Adds safety measures to ensure responses are relevant and appropriate.
- This flow ensures effective, safe, and contextually enriched communication for software engineering knowledge retrieval.






