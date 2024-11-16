## Table of Contents

### 1. [Low-fidelity diagram](#Low-fidelity-diagram)
### 2. [Architecture diagram](#Architecture-diagram)

## Low fidelity diagram:

[Figma Link](https://www.figma.com/design/SDFYx5iBWYe1grbq6ZMfBZ/Textbook-Chatbot---Team3?node-id=0-1&t=33tVXRm7VDwR5YyQ-1)

![image](https://github.com/user-attachments/assets/3edf5359-99b6-4550-9800-6fe35c52d25c)


## Architecture diagram:

![Screenshot (149)](https://github.com/user-attachments/assets/0c7b32e9-f370-451d-9c10-8a09ebe64ccc)

**Description:**

This diagram illustrates the architecture of a chatbot system designed to leverage the Software Engineering Body of Knowledge (SWEBOK) as a knowledge base. The system is divided into two main components: the Frontend (Streamlit interface) and the Backend (core logic and AI processing).

**User Interaction (Frontend):**

- The user inputs a query through the Streamlit-based User Interface.
- The prompt is sent to the backend for processing.

**Backend Components:**

- Orchestrator (LangChain): Enhances the prompt, retrieving relevant information from the SWEBOK corpus and enhancing the context using the FAISS vector database and the LLM (Mistral 7B). LangChain manages the integration and communication between these components to improve accuracy and context.

- FAISS Vector Database: Stores embeddings of the SWEBOK content and retrieves relevant chunks of knowledge to generate precise, context-aware responses.

- LLM (Mistral 7B): Generates the response based on the user prompt and the enriched context from the SWEBOK database.

- Safeguard (NeMo Guardrails): Ensures that the generated response adheres to safety, relevance, and appropriateness guidelines, adding a layer of filtering before sending the response back to the user.

Error Handling and Logging:

- If the prompt cannot be processed or an error occurs, the system triggers an error handling mechanism, logs the issue, and notifies the user with a relevant error message. This ensures continuous system reliability.
Security and Privacy Considerations:

- The system ensures that user data is handled securely and that sensitive information is never stored without encryption, following industry-standard data protection protocols (GDPR, CCPA).

Scalability and Fault Tolerance:

- The system is designed to scale horizontally as the user base grows, with the ability to add more instances of backend components or increase database capacity. Built-in fault tolerance ensures that the system remains operational even during partial failures.

Response Delivery:
- The enhanced and safeguarded response is returned to the user via the frontend interface