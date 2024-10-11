# About
This documentation guides you through the process of containerizing a Streamlit application using Docker

# Table of Contents
1. Configuration

# 1. Configuration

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


