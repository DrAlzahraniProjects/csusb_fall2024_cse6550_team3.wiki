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
- Python 3.11 (to avoid compatibility issues)
- Git
- Pip (latest version)

### Steps:
- Clone the project repository:
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git
```
- Install the required dependencies: 
```bash
pip install --upgrade pip setuptools
```
- Check that the dependencies are up to date
- Install NeMo and other dependencies:
```bash
pip install 'nemo_toolkit[all]'
```

## Configuration
- Create a YAML file for guardrails Define rules for chatbot behavior, safety filters, and conversational context limits
``` bash
safety:
  - prevent inappropriate language
control:
  - keep conversation within textbook chapters
```
- Link Guardrails to Chatbot: In your chatbot’s Python script, import the Guardrails functionality
```bash
from nemo_guardrails import configure_guardrails
```
- Customizing responses: Map textbook-specific queries to responses in the configuration example
```bash
conversational_rules:
  - question: "What is Chapter 1 about?"
    response: "Chapter 1 focuses on..."
```

## Implementation
### Textbook Chatbot Framework:
#### The main components include:
- Question Processing: Extract chapter names from user input.
- Guardrails Integration: Ensure conversations stay relevant to the textbook content.
- Response Generation: Map input to predefined answers.
#### Here’s how you integrate NeMo Guardrails:
```bash
from nemo_guardrails import Guardrails

chatbot = Guardrails.load('guardrails.yaml')

while True:
    user_input = input("Ask me something: ")
    response = chatbot.respond(user_input)
    print(response)
```

## Usage
### Activate your environment:
- Activate the environment:
```bash
source venv/bin/activate  
```
- Start the chatbot:
```bash
python chatbot.py
```
- Accessing the Chatbot:
```bash
http://localhost:5003/team3
```
# Troubleshooting
- Dependency Errors: If you encounter package installation issues (e.g., wheel errors), ensure you're using Python 3.11 and update pip
```bash
pip install --upgrade pip
```
- Guardrails Not Working:
> - Check that the .yaml file is properly formatted.
> - Ensure that the correct conversational flows are mapped in the configuration file.
- Chatbot Unresponsive:
> - Verify the NeMo Guardrails integration by logging responses.
> - Ensure all dependencies are correctly installed and up to date.
- Port Conflicts: 
> - If you're deploying the chatbot on a local server and facing port conflicts, ensure the port (e.g., 5003) is free or configure a different 
one in your Flask or Streamlit settings.



