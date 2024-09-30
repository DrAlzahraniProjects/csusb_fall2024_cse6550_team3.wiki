Welcome to the csusb_fall2024_cse6550_team3 wiki!

# About Project
The Textbook Chatbot project for CSE 6550 is designed to assist with queries related to the textbook. "Software Engineering: A Practitioner's Approach." The chatbot serves as an educational tool, helping users by providing information, answering questions, and possibly retrieving content from the textbook.

# Useful Links
To get started, first clone the repository to your local machine:
[Clone here](git clone https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.git)

After cloning the repository, navigate to the project directory: cd csusb_fall2024_cse6550_team3

Update Local Repository: git pull origin main

Once you are in correct folder, build the Docker image: docker build -t team3-app .

Now, run the Docker container: docker run -p 83:83 -p 5003:5003 -p 6003:6003 team3-app


