# About
This documentation guides you through the process of containerizing a Streamlit application using Docker

# Table of Contents
1. [Installation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit/#1-installation)
2. [Configuration](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#2-configuration)
3. [Implementation](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#3-implementation)
4. [Usage](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#4-handling-state)
5. [Troubleshooting](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki/StreamLit#5-common-issues--troubleshooting)

# 1. Installation

## Step 1. Ensure that Python is installed on your machine
Streamlit requires Python 3.7 or later

### Instructions:
1. Check if Python is installed by running the command below:
```bash
python --version

```
<img width="570" alt="Screenshot 2024-10-13 at 5 13 39 PM" src="https://github.com/user-attachments/assets/64a25448-474e-49bd-a19b-0b81537fc9bd">


## Step 2. Install Streamlit
Now you can install Streamlit using the following command.
### Instructions:
1. Run the command to install Streamlit:
```bash
pip install streamlit

```
2. After the installation completes, verify the installation by checking the Streamlit version:
```bash
streamlit --version

```


# 2. Configuration

## Step 1. Include StreamLit inside the requirements.txt
requirements.txt should include the necessary dependencies such as Streamlit, jupyter, langchain and others:

<img width="287" alt="Screenshot 2024-10-11 at 3 03 41 PM" src="https://github.com/user-attachments/assets/3c746df6-e87d-487c-a974-6a13d11109cf">

## Step 2. Dockerfile Configuration
To run Streamlit in Docker, we need a Dockerfile that sets up the environment. Create a Dockerfile in your project directory with the following content:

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

## Step 3. Building the Docker Image
To build the Docker image, run the following command in the directory containing your Dockerfile:
```bash
docker build -t team3-app .

```
This command creates a Docker image named "team3-app"

<img width="821" alt="Screenshot 2024-10-11 at 3 35 28 PM" src="https://github.com/user-attachments/assets/6895250e-57c6-4df8-ba5b-1630754340d8">

To view the build details you can access that URL

## Step 4. Running the Docker Container
Once the image is built, you can run the container with the following command:
```bash
docker run --env-file .env -p 5003:5003 -v $(pwd):/app team3-app

```
This exposes the Streamlit app on port 5003 so you can now view your Streamlit app in your browser using the following URL:
```bash
http://0.0.0.0:5003/team3

```

# 3. Implementation

## Step 1. Import 
To import Streamlit into app.py, use:
```bash
import streamlit as st

```
<img width="979" alt="Screenshot 2024-10-11 at 4 11 34 PM" src="https://github.com/user-attachments/assets/e843d6a4-95f8-4a39-a732-0561b0e361ad">


## Step 2. Add widgets
* Container

st.container() is a layout element that allows you to create a section (or container) within your app where you can group and add multiple components (like text, buttons, charts, etc.)
 

<img width="846" alt="Screenshot 2024-10-11 at 4 15 58 PM" src="https://github.com/user-attachments/assets/f85f17ca-bb75-4da5-aee7-422e3b6a8181">


* Markdown

st.markdown() is a function used to display formatted text using Markdown syntax


<img width="810" alt="Screenshot 2024-10-11 at 4 19 36 PM" src="https://github.com/user-attachments/assets/42fed75b-e988-4ff0-a281-e5b6c039e88e">

* Sidebar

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



## Step 3. Add styling

* This is the file structure we followed for the styling in order to stay organized

<img width="253" alt="Screenshot 2024-10-11 at 4 27 11 PM" src="https://github.com/user-attachments/assets/e1e89314-0017-430d-afcd-aecc3c4ca547">

* To include the CSS file for styling the website, add the following code in app.py:


```bash
def load_css(file_name):
        with open(file_name) as f:
            st.markdown(f'<style>{f.read()}</style>', unsafe_allow_html=True)

load_css("Styles/style.css")

```

# 4. Usage

To maintain state across different user interactions within the container, use st.session_state:

<img width="1206" alt="Screenshot 2024-10-11 at 5 09 24 PM" src="https://github.com/user-attachments/assets/5f727e03-e458-41c8-9c56-28bd4b584b49">

Running the Application:

Start the application using the command specified in the Dockerfile. Access the app through your web browser using the provided URLs. If you see this message then the server is running and streamlet is working.

<img width="1080" alt="Screenshot 2024-10-13 at 5 26 14 PM" src="https://github.com/user-attachments/assets/008f7adb-7196-4221-9e88-979db7bc0900">

Interacting with the Chatbot:

Users can input their questions, receive responses, and navigate through various features of the application.

# 5. Troubleshooting

## 1. Access Issues:
If you cannot access the application, verify the ports specified in the Dockerfile and ensure there are no conflicts with other applications

Ex. Match the port exposed with the port of URL

<img width="691" alt="Screenshot 2024-10-11 at 5 16 44 PM" src="https://github.com/user-attachments/assets/a908aa5d-e232-4aa1-98bd-5034a82df321">


<img width="312" alt="Screenshot 2024-10-11 at 5 17 37 PM" src="https://github.com/user-attachments/assets/d87ec634-9f73-4c83-887a-2f9b2909e80d">

Both has to be same

## 2. Check for errors

Usually it shows errors in the terminal and on the browser screen when running the app

![3ae2f46a2945b420ad4327c51293288c80be40bb](https://github.com/user-attachments/assets/4904318a-f79a-47fd-b591-8bfb752b48b0)




