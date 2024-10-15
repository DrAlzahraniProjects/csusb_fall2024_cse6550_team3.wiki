# About
This documentation serves as a complete guide to containerizing a Streamlit application using Docker for deploying a chatbot based on a software engineering textbook. By following this guide, you'll not only learn how to set up your development environment but also understand how to implement, configure, and troubleshoot your containerized application effectively.

# Table of Contents
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit/#1-installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#2-configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#3-implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#4-usage)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#5-troubleshooting)

# 1. Installation
Containerizing a Streamlit application begins with ensuring that your development environment is properly set up. Here, we will walk through the necessary steps to install Python and Streamlit, essential for building a containerized application.

## Step 1. Ensure that Python is installed on your machine
Streamlit requires Python version 3.7 or later. This step ensures that you have the correct Python version installed.


### Instructions:
1. Open your terminal and run the following command to verify if Python is installed:
```bash
python --version

```

The output should display the installed version of Python, as shown in the screenshot below:

<img width="570" alt="Screenshot 2024-10-13 at 5 13 39 PM" src="https://github.com/user-attachments/assets/64a25448-474e-49bd-a19b-0b81537fc9bd">

2. If Python is not installed, you can download it from the [official Python website](https://www.python.org/downloads/). After downloading, follow the installation instructions specific to your operating system.


## Step 2. Install Streamlit
Once Python is installed, the next step is to install Streamlit. This will allow you to create interactive web applications directly in Python.

### Instructions:
1. Install Streamlit using the following pip command:
```bash
pip install streamlit

```
2. After installation, verify that Streamlit was installed correctly by checking the version:

```bash
streamlit --version

```
This command should return the installed version of Streamlit, confirming a successful installation.


# 2. Configuration
Configuration is crucial for setting up your development environment and preparing the Streamlit application for Dockerization. The following steps will help you create the necessary files and configuration settings.

## Step 1. Create a requirements.txt File
The requirements.txt file is used to define the dependencies required for your Streamlit application, ensuring consistent installations across different environments.

Example requirements.txt:

<img width="287" alt="Screenshot 2024-10-11 at 3 03 41 PM" src="https://github.com/user-attachments/assets/3c746df6-e87d-487c-a974-6a13d11109cf">

This file lists all the necessary packages for the application. You can generate this file manually, or if you already have the dependencies installed, you can export them using:
```bash
pip freeze > requirements.txt

```

## Step 2. Dockerfile Configuration
The Dockerfile is the blueprint for creating your Docker image. It specifies how to set up the environment where your application will run. Here’s a step-by-step guide to building your Dockerfile:

* Use Python as the base image
```bash
FROM python:3.11-slim

```
* Copy requirements.txt into the container
```bash
COPY requirements.txt /app/requirements.txt

```
* Install Python packages from requirements.txt
```bash
RUN mamba install --yes --file requirements.txt && mamba clean --all -f -y

```
* Expose the port that Streamlit will run on
```bash
EXPOSE 5003

```
* Command to run the Streamlit app
```bash
CMD ["streamlit", "run", "app.py"]

```

Explanation:
1. FROM: Specifies the base image (python:3.11-slim) to keep the container lightweight.
2. WORKDIR: Sets the working directory within the container.
3. COPY: Transfers files into the container.
4. RUN: Installs the necessary Python dependencies.
5. EXPOSE: Opens the required port for the Streamlit application.
6. CMD: Specifies the default command to run the application when the container starts.


## Step 3. Building the Docker Image
Once the Dockerfile is ready, you can create a Docker image using the following command:
```bash
docker build -t team3-app .

```
This command creates a Docker image named team3-app. The terminal will display the build process, and a successful build should output something similar to the screenshot below:

<img width="821" alt="Screenshot 2024-10-11 at 3 35 28 PM" src="https://github.com/user-attachments/assets/6895250e-57c6-4df8-ba5b-1630754340d8">

To view the build details you can access that URL

## Step 4. Running the Docker Container
After the image is built, you can run your container using:

```bash
docker run --env-file .env -p 5003:5003 -v $(pwd):/app team3-app

```
Explanation:
1. --env-file .env: Loads environment variables from the .env file (if any).
2. -p 5003:5003: Maps the host’s port 5003 to the container’s port 5003.
3. -v $(pwd):/app: Mounts the current directory into the container to enable changes without rebuilding the image.

This exposes the Streamlit app on port 5003 so you can now view your Streamlit app in your browser using the following URL:
```bash
http://0.0.0.0:5003/team3

```

# 3. Implementation
After setting up the environment, the next step is to implement the Streamlit application itself. The goal here is to demonstrate how to integrate various widgets, handle application state, and add custom styling.

## Step 1. Importing Streamlit
Begin by importing the necessary libraries into your app.py file.
```bash
import streamlit as st

```
<img width="979" alt="Screenshot 2024-10-11 at 4 11 34 PM" src="https://github.com/user-attachments/assets/e843d6a4-95f8-4a39-a732-0561b0e361ad">


## Step 2. Add widgets
Streamlit offers a variety of widgets and layout components to create interactive web apps.
* Container Widget

st.container() is a layout element that allows you to create a section (or container) within your app where you can group and add multiple components (like text, buttons, charts, etc.)
 

<img width="846" alt="Screenshot 2024-10-11 at 4 15 58 PM" src="https://github.com/user-attachments/assets/f85f17ca-bb75-4da5-aee7-422e3b6a8181">


* Markdown Widget

st.markdown() is a function used to display formatted text using Markdown syntax


<img width="810" alt="Screenshot 2024-10-11 at 4 19 36 PM" src="https://github.com/user-attachments/assets/42fed75b-e988-4ff0-a281-e5b6c039e88e">

* Sidebar Widget

Streamlit's sidebar feature is handy for navigation or filters.
It allows you to add widgets (e.g., sliders, text inputs, buttons) to a sidebar
> For example

```bash
st.sidebar.markdown(f'<h1 class="title-stat">Statistics Reports</h1>', unsafe_allow_html=True)

```

<img width="1461" alt="Screenshot 2024-10-11 at 4 55 33 PM" src="https://github.com/user-attachments/assets/7437e9b6-4dd8-48a9-aa66-f9d6d8f5d83a">


```bash
st.sidebar.markdown(f"""
            <div class='btn-stat-container'>
                <a href="#" class="btn-stat">{stat}</a>
            </div>
        """, unsafe_allow_html=True)

```

<img width="1466" alt="Screenshot 2024-10-11 at 4 57 03 PM" src="https://github.com/user-attachments/assets/aca88930-1a96-43c9-8e8f-30a491cb2475">



## Step 3. Adding Custom CSS for Styling

To enhance the user interface, you can include custom CSS. Streamlit allows injecting custom HTML and CSS.

* This is the file structure we followed for the styling in order to stay organized

<img width="253" alt="Screenshot 2024-10-11 at 4 27 11 PM" src="https://github.com/user-attachments/assets/e1e89314-0017-430d-afcd-aecc3c4ca547">

* Here’s how to load a custom CSS file:


```bash
def load_css(file_name):
        with open(file_name) as f:
            st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)

load_css("Styles/style.css")

```
This function loads the style.css file and applies the styles to your Streamlit app.

# 4. Usage

To maintain state across sessions, use st.session_state to store user inputs or application states.

<img width="1206" alt="Screenshot 2024-10-11 at 5 09 24 PM" src="https://github.com/user-attachments/assets/5f727e03-e458-41c8-9c56-28bd4b584b49">

This ensures that the application retains certain values between different user interactions.

## Step 1: Starting the Application
Start the application using the command specified in the Dockerfile.
```bash
docker run --env-file .env -p 5003:5003 -v $(pwd):/app team3-app

```

Access the app through your web browser using the provided URLs. If you see this message then the server is running and streamlet is working.

<img width="1080" alt="Screenshot 2024-10-13 at 5 26 14 PM" src="https://github.com/user-attachments/assets/008f7adb-7196-4221-9e88-979db7bc0900">

## Step 2: Interacting with the Chatbot:

Once the app is live, users can interact with the chatbot by typing in their queries. The chatbot uses an LLM (language model) to generate responses based on the input. The interface is designed for smooth navigation and user interaction.

Examples of Interaction:
1. User inputs a question.
2. The chatbot processes the query using the underlying LLM model.
3. The application returns a response and may suggest follow-up actions.

# 5. Troubleshooting

Despite careful configuration, errors may occur during the development or deployment of your Streamlit application. Here are some common issues and their solutions.


## 1. Access Issues
If you cannot access the application in your browser, verify the following:

* Ports: Ensure that the port specified in the Dockerfile matches the port in your URL. For example, if your Dockerfile exposes port 5003, make sure the URL is http://0.0.0.0:5003.

Ex. Match the port exposed with the port of URL

<img width="691" alt="Screenshot 2024-10-11 at 5 16 44 PM" src="https://github.com/user-attachments/assets/a908aa5d-e232-4aa1-98bd-5034a82df321">


<img width="312" alt="Screenshot 2024-10-11 at 5 17 37 PM" src="https://github.com/user-attachments/assets/d87ec634-9f73-4c83-887a-2f9b2909e80d">

Both has to be same

## 2. Check for errors

Check both the terminal and browser for error messages. Typically, Streamlit will display useful logs in the terminal that can help debug issues. Below is an example of a browser error:

![3ae2f46a2945b420ad4327c51293288c80be40bb](https://github.com/user-attachments/assets/4904318a-f79a-47fd-b591-8bfb752b48b0)

## 3. Dependency Issues
Make sure that all dependencies are installed correctly by verifying the requirements.txt file. If a required package is missing or has an incompatible version, you can update it by running:

```bash
pip install <package> --upgrade

```

## 4. Debugging in Docker
Use Docker logs to troubleshoot issues inside the container. You can view the logs using:
```bash
docker logs <container-id>

```

This will give you detailed information about the application’s runtime behavior.

# Conclusion
By following this guide, you now have a fully containerized Streamlit application running within Docker, ready to be deployed as an interactive chatbot. You've learned how to install the necessary dependencies, configure Docker, build and run the application, and even troubleshoot common issues.

This approach ensures that your Streamlit application is portable, scalable, and easy to deploy across different environments, making it an excellent choice for developing and deploying LLM-based projects like a software engineering textbook chatbot.


