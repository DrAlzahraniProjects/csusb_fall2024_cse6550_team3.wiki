# Welcome to the csusb_fall2024_cse6550_team3 wiki!

## About Project
The Textbook Chatbot project for CSE 6550 is designed to assist with queries related to the textbook. "Software Engineering: A Practitioner's Approach." The chatbot serves as an educational tool, helping users by providing information, answering questions, and possibly retrieving content from the textbook.

## Steps to navigate to project
Cloning :
```bash
git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git

```

Project directory : 
```bash
cd csusb_fall2024_cse6550_team3
```

Updating local repo : 
``` bash 
git pull origin main
```

Build docker image : 
```bash
docker build -t team3-app .
```

Running docker container: 
```bash
docker run -p 83:83 -p 5003:5003 -p 6003:6003 team3-app
```

## Access to application: 
http://127.0.0.1:5003/ or http://localhost:5003/

Accessing Jupyter Notebook http://localhost:6003/



