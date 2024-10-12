## Table of Contents

### 1. [Low-fidelity diagram](#Low-fidelity-diagram)
### 2. [Architecture diagram](#Architecture-diagram)

## Low fidelity diagram:

[Figma Link](https://www.figma.com/design/SDFYx5iBWYe1grbq6ZMfBZ/Textbook-Chatbot---Team3?node-id=0-1&t=33tVXRm7VDwR5YyQ-1)

![image](https://github.com/user-attachments/assets/3edf5359-99b6-4550-9800-6fe35c52d25c)


## Architecture diagram:
![Screenshot (80)](https://github.com/user-attachments/assets/e9fb5cc0-1e45-4215-8c2f-c44d63f2119e)

Description: 

- Frontend (Streamlit): Represents the user interface where users submit queries
- Backend: Handles the logic, response generation (Mistral 7B), and knowledge curation (LangChain, NeMo Curator, NeMo Guardrails)
- Database: Stores the SE Textbook Corpus, feedback, and statistics
- Streamlined interactions: The diagram is simplified while maintaining essential data flows between components
