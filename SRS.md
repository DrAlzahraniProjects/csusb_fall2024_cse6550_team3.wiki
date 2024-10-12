# Software Requirements Specification
for 

***SE textbook chatbot***

Prepared by

***Name***: - Maddu, Ganesh (008771081@coyote.csusb.edu)


***Group Name***: - [csusb_fall2024_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3)




***Instructor***: - [Dr. Alzahrani](https://www.csusb.edu/profile/alzahran)

***Course***: - CSE 6550: Software Engineer Concepts - Fall 2024 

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
>  * 3.4.1 Data Flow Diagram
>  * 3.4.2 Layered architecture diagram:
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
The SE Textbook Chatbot is designed to simplify the process of querying information from the textbook. Its core purpose is to enable users to ask questions related to the textbook content and receive accurate, relevant answers. This chatbot will serve as an educational tool for students and teachers, enabling a smoother learning experience. By providing real-time answers, citation references, and relevant sections of the textbook, the chatbot minimizes the time spent searching for specific information. The system operates through a web interface, powered by LangChain and FAISS for processing queries, and Docker for containerization, ensuring ease of deployment and scaling.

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
The SE Textbook Chatbot is part of a broader initiative to enhance educational tools for students. It fits into an ecosystem of learning aids designed to simplify the process of retrieving educational material. The chatbot is a stand-alone service, designed to function independently, yet capable of integration with university systems via Docker containerization. Its primary function is to enable users to query the textbook by asking questions through a web interface. The chatbot uses a Retrieval-Augmented Generation (RAG) architecture to pull relevant sections of the textbook and deliver concise, accurate responses to user queries. The system’s design emphasizes ease of use and deployment, making it accessible on multiple platforms and ensuring that users experience minimal downtime.

### 2.2 Product Features
The SE Textbook Chatbot for Team 3 is designed as a retrieval-augmented generation (RAG) system that helps users query the e-version of "Software Engineering: A Practitioner’s Approach." The chatbot’s primary function is to deliver accurate responses to user queries in less than 3 seconds by retrieving relevant sections from the textbook, thus aiding in the educational process. One of its key features is that it not only provides answers but also includes citation references with highlighted content from the textbook. This allows users to trace the source of the information easily. Furthermore, the chatbot integrates an interactive feedback mechanism, where users can rate responses as either ‘right’ or ‘wrong,’ which helps the system continually improve the accuracy and relevance of its answers.

Another important feature is a detailed 10-statistic report that monitors the chatbot's performance. These metrics include the number of questions asked, the number of correct and incorrect answers, user engagement levels, response time, accuracy rates, and common topics or keywords. Additionally, the chatbot will track user satisfaction ratings, improvement over time in response quality, and provide a feedback summary. This data is presented daily and overall, offering administrators insights into system performance and user behavior. To manage server resources efficiently and avoid overloading, a rate-limiting feature is also included, restricting users to 10 questions per minute. If the limit is exceeded, the system will notify the user with a message asking them to try again in 3 minutes.

### 2.3 User Classes and Characteristics
The chatbot is designed for two main classes of users: students and teachers. Students will use the chatbot to assist with learning software engineering concepts and finding textbook references for homework, projects, and exam preparation. Teachers, on the other hand, may use the chatbot to aid in preparing lectures or to assist students with queries about the textbook. Both user classes are expected to interact with the chatbot through a web-based interface, making it easy to access the system from different browsers. Each user class is expected to have some level of familiarity with software engineering topics, but no advanced technical knowledge is required to use the chatbot.

### 2.4 Operating Environment
The SE Textbook Chatbot operates in a Dockerized environment, ensuring platform independence and ease of deployment. It can be accessed via common web browsers such as Chrome, Edge, and Brave, allowing users to interact with the system from their desktop or mobile devices. The system is designed to handle up to 100 concurrent users, with a response time of less than 3 seconds. University or cloud servers are used to host the chatbot, providing reliable infrastructure to ensure consistent performance.

### 2.5 Design and Implementation Constraints
The SE Textbook Chatbot’s development and deployment must adhere to several design and implementation constraints to ensure it functions effectively and aligns with the university’s infrastructure. The chatbot relies heavily on generative AI tools like ChatGPT and LangChain for processing language queries, while FAISS is used for fast document retrieval. All of these technologies must be packaged efficiently within a Docker container to ensure seamless integration with the CSE department's web servers. Moreover, the chatbot must be capable of handling up to 100 concurrent users while maintaining a response time of under 3 seconds. This is a crucial performance constraint, as the system is expected to deliver quick and accurate responses in real-time.

Another major constraint involves ensuring that the chatbot operates within a Dockerized environment. The Docker container must include all necessary components such as app.py, Dockerfile, README.md, and requirements.txt, and the system must expose port 5003 to allow web access for Team 3's deployment. Additionally, the chatbot's user interface must be intuitive and polished, closely resembling the experience of ChatGPT to ensure that users can interact with it easily. The UI is built using StreamLit, which provides a simple and effective frontend that integrates with the backend AI models. Finally, project management and collaboration must take place through GitHub, with features like Codespaces, Pages, Actions, and Issue Tracking ensuring that development is well-documented and follows best practices.
### 2.6 User Documentation
The system will be accompanied by comprehensive user documentation that outlines how to install, interact with, and troubleshoot the chatbot. The documentation will cover everything from setting up the Docker environment to navigating the user interface. Detailed instructions will be provided on how to ask queries, interpret responses, and submit feedback. Additionally, administrators will have access to a dashboard that tracks system performance, usage statistics, and feedback.
### 2.7 Assumptions and Dependencies
Several assumptions are made regarding the operating environment and user behavior. It is assumed that users will have internet access and be able to interact with the chatbot via a web browser. The system also depends on the availability of the textbook in a digital format, as this forms the core content from which answers are drawn. Moreover, the chatbot relies on access to university servers or cloud services to ensure high availability and performance. Lastly, it assumes that users will have a basic understanding of querying systems and will not intentionally overload the system with repetitive or malicious requests.

# 3. External Interface Requirements

### 3.1 User Interfaces
The user interface will be web-based, allowing users to interact with the chatbot through text-based input fields. Users will submit queries in natural language, and the chatbot will display answers in a clean, readable format, along with citations from the textbook. The interface will also include a feedback mechanism, allowing users to rate the quality of the answers. Additionally, administrators will have access to a dashboard for managing system performance, monitoring user activity, and reviewing feedback.

### 3.2 Hardware Interfaces
The SE Textbook Chatbot does not require any specialized hardware beyond the standard infrastructure for web-based systems. The chatbot will be deployed on university or cloud-based servers, using Docker containers to manage its environment. The servers should be capable of handling up to 100 concurrent users, with sufficient memory and processing power to ensure a fast response time of under 3 seconds. Standard server hardware is required to support the chatbot's containerization and scaling needs, ensuring that the system remains operational even under high usage periods.

### 3.3 Software Interfaces
The chatbot interacts with several software components to deliver a smooth and efficient user experience. It integrates LangChain, which handles natural language processing, and FAISS, which is responsible for rapid document retrieval, enabling the system to respond quickly to user queries. These backend systems are crucial for efficiently managing the chatbot’s core functionality. Docker ensures that all components of the system are packaged in a lightweight container, making it easy to deploy the chatbot across multiple environments while maintaining consistent performance.

The chatbot communicates with users via HTTP/HTTPS protocols, and real-time interaction is enabled through WebSockets or other similar technologies. This allows the system to maintain fast, interactive communication with users, ensuring that responses are delivered within the required 3-second timeframe. Security tools such as Burp Suite Community Edition (BSCE) and Zed Attack Proxy (ZAP) are employed to identify and fix any vulnerabilities in the system, while Docker Scout helps detect and resolve vulnerabilities within the container environment. This combination of interfaces ensures that the chatbot remains secure, responsive, and scalable.
### 3.4 Communication Interfaces
Communication between the chatbot and its users occurs over standard HTTP/HTTPS protocols. The system will provide an API for handling user requests and delivering responses. The chatbot will also use WebSockets or similar real-time communication methods to ensure fast, interactive responses to user queries. Additionally, the system will maintain secure communication channels, adhering to encryption standards to protect user data and ensure privacy. The chatbot’s communication with backend services like FAISS and LangChain will be handled through internal APIs that are optimized for fast, efficient data retrieval and processing.




# 4. System Features

### 4.1 System Feature 1: Query Answering
The primary feature of the SE Textbook Chatbot is its ability to answer user queries based on textbook content. Users will be able to submit questions in natural language, and the chatbot will process these queries using its retrieval-augmented generation (RAG) architecture. The system will locate relevant sections of the textbook, extract the necessary information, and present it in a user-friendly format. This feature allows students to quickly access specific content without manually searching through the textbook. Additionally, the chatbot will provide source citations to help users reference the material. The query-answering feature is designed for high accuracy, with performance targets ensuring that most queries are processed within 3 seconds, even under load.

### 4.2 System Feature 2: Feedback Mechanism
The feedback mechanism is an essential feature that allows users to rate the responses they receive from the chatbot. After receiving an answer, users can mark the response as either "Correct" or "Incorrect," providing valuable data that helps improve the system's accuracy over time. Feedback is stored and analyzed to identify areas where the chatbot's performance can be enhanced. This feature also enables the development team to track user satisfaction and make necessary adjustments to the system's algorithms. The feedback mechanism ensures that the chatbot continuously evolves, offering more accurate responses with each iteration.


# 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements
The SE Textbook Chatbot is required to maintain high performance, even under heavy usage. It must be able to handle up to 100 concurrent users, with each query processed and responded to within 3 seconds. To achieve this, the system utilizes efficient text retrieval technologies like FAISS and a scalable architecture powered by Docker containers. Regular load testing will be conducted to ensure that the system meets its performance benchmarks, even during peak times, such as exam periods. The chatbot must also maintain optimal performance across various platforms and web browsers to provide a seamless user experience.

### 5.2 Safety Requirements
The SE Textbook Chatbot prioritizes several key safety requirements to ensure that it operates securely and reliably. First, the system must adhere to the data protection policies mandated by the CSE department and the university, ensuring that sensitive user information, such as query history and feedback data, is handled securely. This includes encrypting data transmission and ensuring that personal information is only accessible to authorized personnel. The chatbot must also implement a robust Denial-of-Service (DoS) protection mechanism to prevent overloading the system. To achieve this, users are limited to a maximum of 10 queries per minute. If they exceed this limit, they will be prompted with a message asking them to wait for 3 minutes before submitting additional queries. This protects the system’s resources and prevents malicious or unintentional overloads.

In addition to DoS protection, NeMo Guardrails will be used to enhance the chatbot’s security. NeMo Guardrails is a tool specifically designed to help AI applications follow predefined safety and interaction guidelines. This ensures that the chatbot operates within set boundaries, preventing it from generating inappropriate or unsafe responses. NeMo Guardrails will enforce content moderation rules, making sure that the chatbot only provides responses that align with educational and institutional standards. This layer of protection is critical for ensuring that the chatbot operates in a secure and trustworthy manner.

Furthermore, the chatbot will undergo regular vulnerability scans using tools such as Burp Suite Community Edition (BSCE), Zed Attack Proxy (ZAP), and Docker Scout. These tools will help detect and mitigate potential security vulnerabilities within the system, and any issues identified through these scans will be resolved promptly. Reports generated by these tools will be used to ensure continuous improvements in the system’s security posture. Lastly, the system will implement a reliable backup and recovery strategy to prevent data loss in the event of system failures. This strategy ensures that the chatbot remains available to users with minimal downtime and can recover quickly from unexpected crashes or errors.
### 5.3 Security Requirements
The SE Textbook Chatbot must adhere to stringent security standards to protect against common threats such as denial-of-service (DoS) attacks, data breaches, and unauthorized access. To prevent overuse of system resources, the chatbot limits the number of queries a user can make within a given timeframe, typically 10 queries per minute. Additionally, Docker Scout is employed to scan for vulnerabilities within the system’s containers. Regular security audits and updates are conducted to ensure that the system remains compliant with university policies and industry standards, such as OWASP guidelines for web security.
### 5.4 Software Quality Attributes
The software must meet high standards of reliability, maintainability, and scalability. The chatbot is expected to maintain 99.9% uptime during the academic year, ensuring it is available whenever students and teachers need to access it. Backup and recovery systems will be in place to ensure data integrity in the event of a system failure. The chatbot is designed to be modular and maintainable, allowing developers to easily update individual components without disrupting the entire system. Furthermore, the system should be scalable, able to handle increasing loads as the number of users grows over time.

# 6. Other Requirements
In addition to the functional and non-functional requirements outlined in previous sections, the SE Textbook Chatbot must comply with university guidelines regarding the use of third-party libraries and services. The chatbot integrates with GitHub for version control, enabling continuous integration and development. It also relies on cloud infrastructure for hosting and must be optimized for cost-efficient resource usage. Any updates or changes to the chatbot must be thoroughly tested and documented to ensure system stability and maintain user trust. Moreover, the system should provide administrators with tools to monitor usage, track performance, and manage user feedback.

# 7. Appendices

**Appendix A:** **Glossary**

* **RAG (Retrieval-Augmented Generation):** A system combining document retrieval and generative AI for answering queries based on existing documents.
* **LangChain:** A language processing framework used for building applications powered by large language models.
* **FAISS:** A library for efficient similarity search and clustering of dense vectors, essential for quick document retrieval.
* **Docker:** A platform used to develop, ship, and run applications inside containers, providing a lightweight environment for consistent deployment.
* **StreamLit:** An open-source Python framework used to create web applications for machine learning and data science.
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
