# Software Requirements Specification
for 

***SE textbook chatbot***

Prepared by

***Name***: Maddu, Ganesh (008771081@coyote.csusb.edu)


***Group Name***: [csusb_fall2024_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3)




***Instructor***: [Dr. Alzahrani, Nabeel](https://www.csusb.edu/profile/alzahran)

***Course***: CSE 6550: Software Engineer Concepts Fall 2024 

## Table of Contents
- [1 Introduction](#1-Introduction)
>  * 1.1 Purpose
>  * 1.2 Document Conventions
>  * 1.3 Intended Audience and Reading Suggestions
>  * 1.4 Product Scope
>  * 1.5 References
- [2 Overall Description](#2-overall-description)
>  * 2.1 Product Perspective
>  * 2.2 Product Features
>  * 2.3 User Classes and Characteristics
>  * 2.4 Operating Environment
>  * 2.5 Design and Implementation Constraints
>  * 2.6 User Documentation
>  * 2.7 Assumptions and Dependencies
- [3 External Interface Requirements](#3-External-Interface-Requirements)
>  * 3.1 User Interfaces
>  * 3.2 Hardware Interfaces
>  * 3.3 Software Interfaces
>  * 3.4 Communication Interfaces

- [4 System Features](#4-System-Features)
>  * 4.1 System Feature 1: Query Answering
>  * 4.2 System Feature 2: Feedback Mechanism
- [5 Other Nonfunctional Requirements](#5-Other-Nonfunctional-Requirements)
>  * 5.1 Performance Requirements
>  * 5.2 Safety Requirements
>  * 5.3 Security Requirements
>  * 5.4 Software Quality Attributes
- [6 Other Requirements](#6-Other-Requirements)
- [7 Appendices](#7-Appendices)


--- 
# 1. Introduction
The Software Requirements Specification (SRS) for the SE Textbook Chatbot outlines the system’s goals, constraints, and functional requirements. This chatbot is developed to assist users primarily students and educator in retrieving relevant information from the textbook "Software Engineering: A Practitioner’s Approach". By answering user queries, the chatbot aims to enhance learning by making textbook material more accessible. This document provides essential details for developers, testers, project managers, and other stakeholders, ensuring the successful delivery of a functional, reliable, and secure chatbot.
### 1.1 Purpose
The SE Textbook Chatbot is designed to assist students and educators by providing a more efficient way to access content from the textbook "Software Engineering: A Practitioner’s Approach." With real-time query processing, the chatbot enables users to receive accurate and relevant answers to their questions, minimizing the time spent searching for specific textbook information. The chatbot is a vital tool in enhancing the learning experience by offering features such as citation references, highlighted sections of the textbook, and a user-friendly web interface. Through Docker-based deployment, the chatbot ensures easy scalability and reliability, making it an essential educational tool across various platforms and devices.

This document follows the IEEE standards for software requirements specification and outlines the functional and non-functional requirements for developing the chatbot. Each requirement is assigned a unique identifier for traceability and easy reference. The document is structured to serve as a comprehensive guide for developers, testers, project managers, and stakeholders involved in the project.

### 1.2 Document Conventions
This document adheres to IEEE standards for software requirements documentation. Each functional requirement is assigned a unique identifier such as REQ-1, REQ-2, etc., for easy reference and tracking. Headings follow a hierarchical format to distinguish between sections and subsections, providing a clear and structured presentation of the system’s requirements. Important terms and definitions are explained in the appendices to provide additional clarity for readers.

### 1.3 Intended Audience and Reading Suggestions
The primary audience for this SRS includes developers, testers, project managers, and end-users involved with the SE Textbook Chatbot. Developers should refer to Sections 3 and 4 for a comprehensive understanding of both functional and non-functional requirements. Testers will find performance and security specifications in Section 5 particularly useful, while project managers can focus on Section 2 to understand the overall product description and scope. Users who wish to understand the chatbot’s behavior and capabilities can review Sections 4 and 5.

### 1.4 Product Scope
The SE Textbook Chatbot is a tool designed to interact with users by answering their queries about the textbook "Software Engineering: A Practitioner’s Approach." Its scope covers responding to textbook-related questions, providing citations, highlighting relevant content, and offering real-time feedback to enhance the learning process. This system is built to handle a high volume of users concurrently and is deployed through Docker, ensuring seamless integration into various environments. The chatbot's key objective is to improve access to textbook material by offering a quick, efficient method for retrieving information. By implementing a robust and scalable architecture, the chatbot ensures a fast and responsive experience for all users.

### 1.5 References
* GitHub Repository, "csusb_fall2024_cse6550_team3," [Online]. Available: https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3.
* GitHub Wiki, "Wiki for SE Textbook Chatbot," [Online]. Available: https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki.
* SRS WiKi format, "SRS in IEEE standards format reference," [Online]. Available: https://dspmuranchi.ac.in/pdf/Blog/srs_template-ieee.pdf.

# 2. Overall Description

### 2.1 Product Perspective
The SE Textbook Chatbot is part of a broader educational initiative aimed at streamlining access to academic content. It fits into a suite of tools designed to improve the way students interact with learning materials, particularly textbooks. The chatbot acts as a digital assistant, capable of retrieving specific information from the textbook based on user input. By leveraging Retrieval-Augmented Generation (RAG) architecture, the chatbot processes user queries in real-time and retrieves relevant sections from the e-version of the textbook. This design allows for quick, accurate responses, improving the overall user experience.

The chatbot’s deployment through Docker containers ensures compatibility across various platforms, including cloud-based university servers. The system is designed to be highly scalable, able to accommodate up to 100 concurrent users, with minimal downtime. The chatbot’s architecture allows for seamless integration with the university’s existing infrastructure, providing a reliable and consistent user experience.



### 2.2 Product Features
The SE Textbook Chatbot for Team 3 is designed as a retrieval-augmented generation (RAG) system that helps users query the e-version of "Software Engineering: A Practitioner’s Approach." The chatbot’s primary function is to deliver accurate responses to user queries in less than 3 seconds by retrieving relevant sections from the textbook, thus aiding in the educational process. One of its key features is that it not only provides answers but also includes citation references with highlighted content from the textbook. This allows users to trace the source of the information easily. Furthermore, the chatbot integrates an interactive feedback mechanism, where users can rate responses as either ‘right’ or ‘wrong,’ which helps the system continually improve the accuracy and relevance of its answers.

Another important feature is a detailed 10-statistic report that monitors the chatbot's performance. These metrics include the number of questions asked, the number of correct and incorrect answers, user engagement levels, response time, accuracy rates, and common topics or keywords. Additionally, the chatbot will track user satisfaction ratings, improvement over time in response quality, and provide a feedback summary. This data is presented daily and overall, offering administrators insights into system performance and user behavior. To manage server resources efficiently and avoid overloading, a rate-limiting feature is also included, restricting users to 10 questions per minute. If the limit is exceeded, the system will notify the user with a message asking them to try again in 3 minutes.

### 2.3 User Classes and Characteristics
The SE Textbook Chatbot caters to two primary user groups: students and teachers.

Students will use the chatbot to assist with their studies, particularly when preparing for exams or working on assignments. The chatbot simplifies the process of retrieving textbook content, making it easier for students to find specific sections or references. This is particularly useful when students need to cite textbook material in their work or when they are trying to understand complex topics covered in the course.

Teachers can utilize the chatbot as a resource when preparing lectures or assignments. The chatbot can quickly retrieve textbook information, allowing teachers to reference material during lectures or provide students with detailed answers to their questions. By offering easy access to textbook content, the chatbot supports educators in maintaining a structured and resource-rich learning environment.

Each user class will interact with the chatbot through a web-based interface, making it accessible from any device with an internet connection. The system is designed to accommodate users of varying technical expertise, requiring no advanced knowledge of software engineering to use the chatbot effectively.

### 2.4 Operating Environment
The SE Textbook Chatbot is deployed in a Dockerized environment, which ensures that it is platform-independent and can be easily scaled. The chatbot is accessible via common web browsers such as Chrome, Edge, and Brave, providing users with a seamless experience on both desktop and mobile devices. The system is hosted on university or cloud-based servers, depending on the specific deployment setup. This infrastructure is designed to handle a high volume of users, with the capability to support up to 100 concurrent users while maintaining a response time of less than 3 seconds.

By leveraging cloud infrastructure, the chatbot can be easily updated and maintained without requiring downtime, ensuring that users always have access to the latest version of the system. The system is also designed to integrate with the university’s existing authentication systems, ensuring that only authorized users (students and teachers) can access the chatbot’s features.

### 2.5 Design and Implementation Constraints
The SE Textbook Chatbot’s development and deployment are subject to various design and implementation constraints to ensure the system functions efficiently and meets performance and security standards. The chatbot heavily relies on generative AI tools, including ChatGPT and LangChain, for natural language processing and FAISS for fast document retrieval. Additionally, the system incorporates Mistral 7b, a powerful language model that enhances the quality of the chatbot’s responses. NeMo Curator is used to manage the large datasets that drive the chatbot’s ability to retrieve relevant textbook sections, while NeMo Guardrails ensures that all outputs adhere to predefined safety and interaction guidelines, maintaining both security and content appropriateness.

To ensure scalability, the chatbot is deployed using Docker containers, encapsulating all the necessary components such as app.py, Dockerfile, README.md, and requirements.txt. The system exposes port 5003 for Team 3’s deployment and is designed to handle up to 100 concurrent users while ensuring a response time of less than 3 seconds. To avoid overloading the system, Denial-of-Service (DoS) protection is enforced, limiting users to 10 queries per minute.

The project uses nine key GitHub features to support development, documentation, and collaboration:

1. **Pages:** Hosts the project’s website, including user-facing documentation and project resources.
2. **Wiki:** Maintains detailed project documentation, including the Software Requirements Specification (SRS), overall architecture design, and development guides.
3. **Copilot Chat:** Provides real-time coding assistance, improving development efficiency by generating suggestions and solving coding queries.
4. **Copilot X:** Offers advanced code completion to assist in writing more complex functions and components.
5.** Actions:** Automates workflows, including continuous integration (CI), continuous deployment (CD), and other repetitive tasks.
6. **Projects:** Organizes tasks and milestones, tracking the development team's progress throughout the project lifecycle.
7. **Discussions:** Facilitates communication among team members and stakeholders, featuring tabs for Q&A, general discussions, announcements, and ideas.
8. **Issue Tracking:** Allows the team to manage tasks, assign work, and track progress, ensuring smooth project management.
9. **Pull Requests:** Enables team members to review, discuss, and merge code changes collaboratively.

In addition, Jupyter Notebook is utilized to create interactive documentation and tutorials, helping both developers and users understand the system’s inner workings. It also serves as a platform for development experimentation and prototyping.

### 2.6 User Documentation
The SE Textbook Chatbot project provides comprehensive user documentation to support both developers and end-users. This documentation includes several key components to ensure that users and contributors can understand and utilize the system effectively. The README file outlines the project’s objectives, installation instructions, and steps for deploying the chatbot within a Docker container. It also provides an overview of the core technologies used, such as ChatGPT, FAISS, LangChain, and Mistral 7b.

The Wiki serves as a central repository for detailed project documentation, including the Software Requirements Specification (SRS), architecture design, and a step-by-step guide for setting up the system. Furthermore, a Jupyter Notebook is included in the repository, offering an interactive environment for users and developers to explore the system’s functionalities. This notebook documents key code components, provides tutorials, and showcases how the chatbot handles queries and retrieves information. It is particularly useful for users who want to understand the system from a technical perspective.

# 3. External Interface Requirements

### 3.1 User Interfaces
The SE Textbook Chatbot features a user-friendly web interface built using StreamLit. This interface allows users to input queries, receive real-time responses, and view feedback and performance statistics. In addition to handling queries, the interface presents various statistics to users, enabling them to track the system’s performance. These statistics include the number of questions asked, the accuracy rate (based on user feedback), common topics or keywords queried, and response time analysis. A feedback dashboard displays overall user satisfaction and improvements in response accuracy over time. This information is updated daily and made available for users to review, providing transparency into how the chatbot performs and evolves.

### 3.2 Hardware Interfaces
The SE Textbook Chatbot does not require any specialized hardware beyond standard web-based systems. It is designed to run on university servers or cloud infrastructure, with Docker containers managing the chatbot's environment. These servers should be equipped with enough memory and processing power to handle multiple users simultaneously while delivering real-time responses. The servers should be capable of handling up to 100 concurrent users, with sufficient memory and processing power to ensure a fast response time of under 3 seconds. The server infrastructure needs to support the chatbot’s scalable architecture, which ensures that the system can handle fluctuations in user traffic, especially during peak usage periods such as exams or assignment deadlines. The hardware used must also comply with the university's data protection policies, ensuring secure handling and storage of any user data collected during chatbot interactions.

### 3.3 Software Interfaces
The chatbot interacts with several software components to deliver a smooth and efficient user experience. It integrates LangChain, which handles natural language processing, and FAISS, which is responsible for rapid document retrieval, enabling the system to respond quickly to user queries. These backend systems are crucial for efficiently managing the chatbot’s core functionality. Docker ensures that all components of the system are packaged in a lightweight container, making it easy to deploy the chatbot across multiple environments while maintaining consistent performance.

The chatbot communicates with users via HTTP/HTTPS protocols, and real-time interaction is enabled through WebSockets or other similar technologies. This allows the system to maintain fast, interactive communication with users, ensuring that responses are delivered within the required 3-second timeframe. Security tools such as Burp Suite Community Edition (BSCE) and Zed Attack Proxy (ZAP) are employed to identify and fix any vulnerabilities in the system, while Docker Scout helps detect and resolve vulnerabilities within the container environment. This combination of interfaces ensures that the chatbot remains secure, responsive, and scalable.
### 3.4 Communication Interfaces
Communication between the chatbot and its users occurs over standard HTTP/HTTPS protocols. The system will provide an API for handling user requests and delivering responses. The chatbot will also use WebSockets or similar real-time communication methods to ensure fast, interactive responses to user queries. Additionally, the system will maintain secure communication channels, adhering to encryption standards to protect user data and ensure privacy. The chatbot’s communication with backend services like FAISS and LangChain will be handled through internal APIs that are optimized for fast, efficient data retrieval and processing.




# 4. System Features

### 4.1 System Feature 1: Query Answering
The core feature of the SE Textbook Chatbot is its ability to answer user queries based on content from the textbook "Software Engineering: A Practitioner’s Approach." When a user submits a query, the chatbot retrieves relevant sections from the textbook and presents a detailed response. In addition to providing the answer, the chatbot also includes the page number and a direct link to the appropriate page in the textbook's PDF version. This feature allows users to verify the response by directly accessing the original content, enhancing the credibility and educational value of the chatbot.

### 4.2 System Feature 2: Feedback Mechanism
The chatbot includes a feedback mechanism that allows users to rate responses as either “right” or “wrong.” This feedback is recorded and stored for future analysis, contributing to the ongoing improvement of the chatbot’s accuracy. Moreover, users can view aggregated feedback statistics through the user interface. These statistics provide insights into the chatbot’s performance, including accuracy rates, user satisfaction levels, and common topics that were marked as correct or incorrect. By making this feedback visible to users, the chatbot fosters a transparent relationship between the system and its users, encouraging participation and trust in the system’s capabilities.


# 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements
Performance is a key consideration for the SE Textbook Chatbot, especially given its intended use in academic environments. The system must be able to handle up to 100 concurrent users, each of whom may submit multiple queries within a short time frame. To maintain performance, the chatbot has been optimized to provide responses within 3 seconds, ensuring that users do not experience delays, even during peak usage times.

The chatbot’s backend has been designed to scale horizontally, allowing for additional resources to be allocated dynamically as user demand increases. This ensures that the system remains responsive and reliable, even under heavy loads. Regular performance testing will be conducted to verify that the system can meet these benchmarks, especially during critical periods such as exams.

### 5.2 Safety Requirements
The SE Textbook Chatbot prioritizes several key safety requirements to ensure that it operates securely and reliably. First, the system must adhere to the data protection policies mandated by the CSE department and the university, ensuring that sensitive user information, such as query history and feedback data, is handled securely. This includes encrypting data transmission and ensuring that personal information is only accessible to authorized personnel. The chatbot must also implement a robust Denial-of-Service (DoS) protection mechanism to prevent overloading the system. To achieve this, users are limited to a maximum of 10 queries per minute. If they exceed this limit, they will be prompted with a message asking them to wait for 3 minutes before submitting additional queries. This protects the system’s resources and prevents malicious or unintentional overloads.

In addition to DoS protection, NeMo Guardrails will be used to enhance the chatbot’s security. NeMo Guardrails is a tool specifically designed to help AI applications follow predefined safety and interaction guidelines. This ensures that the chatbot operates within set boundaries, preventing it from generating inappropriate or unsafe responses. NeMo Guardrails will enforce content moderation rules, making sure that the chatbot only provides responses that align with educational and institutional standards. This layer of protection is critical for ensuring that the chatbot operates in a secure and trustworthy manner.

Furthermore, the chatbot will undergo regular vulnerability scans using tools such as Burp Suite Community Edition (BSCE), Zed Attack Proxy (ZAP), and Docker Scout. These tools will help detect and mitigate potential security vulnerabilities within the system, and any issues identified through these scans will be resolved promptly. Reports generated by these tools will be used to ensure continuous improvements in the system’s security posture. Lastly, the system will implement a reliable backup and recovery strategy to prevent data loss in the event of system failures. This strategy ensures that the chatbot remains available to users with minimal downtime and can recover quickly from unexpected crashes or errors.
### 5.3 Security Requirements
The SE Textbook Chatbot must adhere to strict security standards to protect user data and prevent unauthorized access. The system implements DoS protection, limiting users to 10 queries per minute to prevent server overload. Additionally, NeMo Guardrails ensures that the chatbot only provides appropriate and safe responses, aligning with institutional guidelines on content generation.

To further enhance security, the chatbot undergoes regular vulnerability scans using tools such as Burp Suite Community Edition (BSCE), Zed Attack Proxy (ZAP), and Docker Scout. These tools help identify and mitigate potential security risks, ensuring that the system is secure from external threats. All vulnerabilities detected through these scans must be addressed promptly, with detailed reports generated to document the fixes.
### 5.4 Software Quality Attributes
The SE Textbook Chatbot is designed to meet high standards of reliability, maintainability, and scalability. The system is expected to maintain 99.9% uptime during the academic year, ensuring that it is always available to students and teachers when needed. Backup and recovery systems are in place to ensure data integrity in the event of a system failure, minimizing downtime and data loss.

The chatbot is also built with modularity in mind, allowing developers to update individual components without disrupting the entire system. This modular design ensures that the chatbot can evolve over time, incorporating new features or improvements based on user feedback. Finally, the system’s scalability ensures that it can handle increasing user loads as adoption of the chatbot grows.

# 6. Other Requirements
In addition to the functional and non-functional requirements outlined in previous sections, the SE Textbook Chatbot must comply with university guidelines regarding the use of third-party libraries and services. The chatbot integrates with GitHub for version control, ensuring that all code changes are tracked, reviewed, and approved through pull requests. The system also relies on cloud infrastructure to host its services, providing scalability and cost-efficiency.

Any updates or changes to the chatbot must be thoroughly tested in a staging environment before being deployed to production. This ensures that the system remains stable and that any issues are identified and resolved before they affect end-users. Additionally, the system should provide administrators with detailed usage reports, allowing them to monitor system performance, user engagement, and feedback trends.

# 7. Appendices

**Appendix A:** **Glossary**

* **RAG (Retrieval-Augmented Generation):** A system combining document retrieval and generative AI for answering queries based on existing documents.
* **LangChain:** A language processing framework used for building applications powered by large language models.
* **FAISS:** A library for efficient similarity search and clustering of dense vectors, essential for quick document retrieval.
* **Docker:** A platform used to develop, ship, and run applications inside containers, providing a lightweight environment for consistent deployment.
* **StreamLit:** An open-source Python framework used to create web applications for machine learning and data science.
* **Mistral 7b:** A powerful language model used to enhance the chatbot’s ability to generate coherent, contextually relevant responses.
* **NeMo Guardrails:** A tool that enforces predefined safety and interaction rules in AI systems, ensuring that chatbot responses are appropriate and safe.
* **NeMo Curator:** A tool used to manage large datasets for efficient retrieval and content generation within the chatbot.
* **Jupyter Notebook:** An interactive environment used for documentation, testing, and providing tutorials on chatbot development.
* **DoS Protection:** A security measure to prevent Denial-of-Service attacks by limiting the rate of user queries.

**Appendix B: Analysis Models**

The SE Textbook Chatbot follows a modular system design, ensuring that various components interact seamlessly to provide accurate and fast responses to user queries. The chatbot uses a **Retrieval-Augmented Generation (RAG)** architecture, which integrates document retrieval with AI-based generation of responses.

When a user submits a query through the chatbot interface, the backend processes the input using **LangChain**, which is responsible for understanding the query and determining the appropriate response. The system then utilizes **FAISS** to retrieve relevant sections from the e-version of "Software Engineering: A Practitioner’s Approach." After retrieving the necessary information, a generative AI model like ChatGPT creates a detailed response, which is presented to the user along with citations and highlighted sections from the textbook.

Throughout this process, **NeMo Guardrails** ensures that the chatbot operates within predefined safety and content guidelines, providing accurate and appropriate answers. Additionally, a feedback mechanism allows users to rate the correctness of the responses, with all feedback collected and stored for performance improvements. Various performance metrics, such as response times and accuracy rates, are tracked continuously to ensure that the chatbot remains responsive and efficient under varying loads.

Security is a crucial component of the chatbot’s architecture. **DoS Protection** is implemented to limit users to 10 queries per minute, preventing system overload and ensuring fair resource allocation. Furthermore, vulnerability scanning tools such as **Burp Suite Community Edition (BSCE)**, **Zed Attack Proxy (ZAP)**, and **Docker Scout** are used to identify and mitigate security risks. These tools ensure that the system operates securely and complies with the institution's data protection policies.


**Appendix C: Project Data**

Key variables and their descriptions:

* **chatbotResponseTime:** Measures the time taken for the chatbot to respond to a user query (target: under 3 seconds).
* **concurrentUsers:** The number of users interacting with the system at once (target: up to 100 users).
* **feedbackRating:** Tracks user feedback on the chatbot’s responses using ‘right’ or ‘wrong’ icons.
* **DoSProtection:** Prevents server overload by limiting users to 10 queries per minute.
* **citationList:** Stores textbook citations retrieved for each query.
* **userEngagementMetrics:** Data collected to analyze user interactions, including the number of questions asked, user satisfaction ratings, and response accuracy over time.
