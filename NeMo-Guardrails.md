For your textbook chatbot project, you can explore how to use NeMo Guardrails to enhance the chatbot's capabilities. Here's a summary of how to integrate it into your GitHub project

# Table of Contents
1. [Installation](#installation)
2. [Configuration](#configuration)
3. [Implementation](#implementation)
4. [Usage](#usage)
5. [Troubleshooting](#troubleshooting)
---

## Installation
### Prerequisites:
- Python 3.12 (to avoid compatibility issues)
<img width="564" alt="Screenshot 2024-10-11 at 1 37 06 PM" src="https://github.com/user-attachments/assets/d9fab842-c40c-4fb6-9169-3519b0de3bb3">

- Git
<img width="564" alt="Screenshot 2024-10-11 at 1 37 22 PM" src="https://github.com/user-attachments/assets/fd4eece5-ad51-4a5d-94a5-e37bf3354277">

- Pip (latest version)
<img width="568" alt="Screenshot 2024-10-11 at 1 38 06 PM" src="https://github.com/user-attachments/assets/7a4ace69-510b-442d-876b-9d04aa669748">

### Steps:
- Clone the project repository:
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git
```
- Install the required dependencies: 
```bash
pip install --upgrade pip setuptools
```
<img width="570" alt="Screenshot 2024-10-11 at 12 28 07 PM" src="https://github.com/user-attachments/assets/6dfefd85-5917-4f43-8d6d-4a3a79126a75">

- Check that the dependencies are up to date
- Install NeMo and other dependencies:
```bash
pip install 'nemo_toolkit[all]'
```
<img width="808" alt="Screenshot 2024-10-11 at 12 50 40 PM" src="https://github.com/user-attachments/assets/7fc8f7d4-21e9-4e9f-b50c-c5300f6a7f51">

## Configuration
- Create a YAML file for guardrails Define rules for chatbot behavior, safety filters, and conversational context limits
``` bash
chatbot:
  settings:
    safety:
      - prevent_inappropriate_language: true
    control:
      - keep_conversation_within_textbook_chapters: true

  conversational_rules:
    - question: "What is Chapter 1 about?"
      response: "Chapter 1 focuses on..."

  responses:
    default: "I'm here to help you with the textbook. Please ask me about any chapter!"
    inappropriate_language: "Let's keep our conversation respectful and focused on the textbook."
    chapter_reference: "Please provide the chapter name you'd like to discuss."
```
<img width="957" alt="Screenshot 2024-10-11 at 1 02 02 PM" src="https://github.com/user-attachments/assets/262a9f8e-4f23-40ad-806b-aa96a24b8597">

- Link Guardrails to Chatbot: In your chatbot’s Python script, import the Guardrails functionality
```bash
from nemo_guardrails import configure_guardrails
```
- Sample code
<img width="717" alt="Screenshot 2024-10-11 at 1 17 42 PM" src="https://github.com/user-attachments/assets/8506de5f-4f1a-4dfb-b357-3713c8791579">

## Implementation
### Textbook Chatbot Framework:
#### The main components include:
- Question Processing: Extract chapter names from user input.
- Guardrails Integration: Ensure conversations stay relevant to the textbook content.
- Response Generation: Map input to predefined answers.
#### Here’s how you integrate NeMo Guardrails:
```bash
from nemo_guardrails import Guardrails
chatbot = Guardrails.load('Nemo.yaml')

while True:
    user_input = input("Ask me something: ")
    response = chatbot.respond(user_input)
    print(response)
```
- Sample Code 
<img width="632" alt="Screenshot 2024-10-11 at 1 23 17 PM" src="https://github.com/user-attachments/assets/8f05c158-c8cd-41d4-bec0-ac3032797c3b">

## Usage
### Activate your environment:
- Open the environment
```bash
python3 -m venv venv
ls venv
```
<img width="566" alt="Screenshot 2024-10-11 at 1 41 47 PM" src="https://github.com/user-attachments/assets/043796e0-137b-4e23-8674-d1befd6f1581">

- Activate the environment:
```bash
source venv/bin/activate  
```
<img width="569" alt="Screenshot 2024-10-11 at 1 28 40 PM" src="https://github.com/user-attachments/assets/a0315c7c-834f-4aaa-b808-1b1724d36bd5">

- Start the chatbot:
```bash
python Implement.py
```

# Troubleshooting
- Dependency Errors: If you encounter package installation issues (e.g., wheel errors), ensure you're using Python 3.11 and update pip
- Guardrails Not Working:
> - Check that the .yaml file is properly formatted.
> - Ensure that the correct conversational flows are mapped in the configuration file.
- Chatbot Unresponsive:
> - Verify the NeMo Guardrails integration by logging responses.
> - Ensure all dependencies are correctly installed and up to date.
- Port Conflicts: 
> - If you're deploying the chatbot on a local server and facing port conflicts, ensure the port (e.g., 5003) is free or configure a different 
one in your Flask or Streamlit settings.



