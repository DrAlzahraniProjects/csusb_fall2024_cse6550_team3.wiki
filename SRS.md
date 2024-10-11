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


# 2. Overall Description

### 2.1 Product Perspective
The SE Textbook Chatbot is part of a broader initiative to enhance educational tools for students. It fits into an ecosystem of learning aids designed to simplify the process of retrieving educational material. The chatbot is a stand-alone service, designed to function independently, yet capable of integration with university systems via Docker containerization. Its primary function is to enable users to query the textbook by asking questions through a web interface. The chatbot uses a Retrieval-Augmented Generation (RAG) architecture to pull relevant sections of the textbook and deliver concise, accurate responses to user queries. The system’s design emphasizes ease of use and deployment, making it accessible on multiple platforms and ensuring that users experience minimal downtime.

### 2.2 Product Features
The SE Textbook Chatbot offers a range of features to improve user interaction and engagement. Users can submit text-based queries, and the system will retrieve relevant sections from the textbook to provide an answer. Additionally, the chatbot provides citation information, ensuring that users can verify and locate the sources of the answers. A feedback mechanism allows users to rate the quality of responses, which the system uses to improve its accuracy over time. The chatbot also tracks key performance metrics such as response time and accuracy to optimize its functionality. Furthermore, security measures, including a query limit per user, are implemented to prevent denial-of-service (DoS) attacks and ensure the system’s availability.

### 2.3 User Classes and Characteristics
The chatbot is designed for two main classes of users: students and teachers. Students will use the chatbot to assist with learning software engineering concepts and finding textbook references for homework, projects, and exam preparation. Teachers, on the other hand, may use the chatbot to aid in preparing lectures or to assist students with queries about the textbook. Both user classes are expected to interact with the chatbot through a web-based interface, making it easy to access the system from different browsers. Each user class is expected to have some level of familiarity with software engineering topics, but no advanced technical knowledge is required to use the chatbot.

### 2.4 Operating Environment
The SE Textbook Chatbot operates in a Dockerized environment, ensuring platform independence and ease of deployment. It can be accessed via common web browsers such as Chrome, Edge, and Brave, allowing users to interact with the system from their desktop or mobile devices. The system is designed to handle up to 100 concurrent users, with a response time of less than 3 seconds. University or cloud servers are used to host the chatbot, providing reliable infrastructure to ensure consistent performance.

### 2.5 Design and Implementation Constraints
The chatbot must meet several design and implementation constraints to function efficiently within the university’s system. It is required to be deployed via Docker, utilizing LangChain for language processing and FAISS for fast document retrieval. Additionally, the system must meet security and performance standards, including OWASP compliance to protect against vulnerabilities and ensuring that the average response time does not exceed 3 seconds. The system must also be scalable, allowing it to handle increased user load during peak periods, such as exam weeks.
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
The chatbot interfaces with several software systems to deliver its functionalities. It relies on Docker for containerization, LangChain for natural language processing, and FAISS for document retrieval. These tools work together to ensure that the chatbot processes user queries efficiently and retrieves the appropriate sections of the textbook. Additionally, the chatbot interacts with the university's authentication systems to verify users, ensuring that only authorized students and teachers can access the service. All these software systems must be compatible and integrated seamlessly to deliver the expected performance.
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
The system must be designed with safety in mind, especially when handling user data and interactions. It is essential that the chatbot adheres to university data protection policies, ensuring that all user data is stored securely and is only accessible to authorized personnel. The system should be able to recover quickly from crashes or other failures, employing backup and recovery mechanisms to prevent data loss. Furthermore, the chatbot should have safeguards in place to ensure that inappropriate or harmful content is filtered out of responses, promoting a safe and educational environment for all users.
### 5.3 Security Requirements
The SE Textbook Chatbot must adhere to stringent security standards to protect against common threats such as denial-of-service (DoS) attacks, data breaches, and unauthorized access. To prevent overuse of system resources, the chatbot limits the number of queries a user can make within a given timeframe, typically 10 queries per minute. Additionally, Docker Scout is employed to scan for vulnerabilities within the system’s containers. Regular security audits and updates are conducted to ensure that the system remains compliant with university policies and industry standards, such as OWASP guidelines for web security.
### 5.4 Software Quality Attributes
The software must meet high standards of reliability, maintainability, and scalability. The chatbot is expected to maintain 99.9% uptime during the academic year, ensuring it is available whenever students and teachers need to access it. Backup and recovery systems will be in place to ensure data integrity in the event of a system failure. The chatbot is designed to be modular and maintainable, allowing developers to easily update individual components without disrupting the entire system. Furthermore, the system should be scalable, able to handle increasing loads as the number of users grows over time.

# 6. Other Requirements
In addition to the functional and non-functional requirements outlined in previous sections, the SE Textbook Chatbot must comply with university guidelines regarding the use of third-party libraries and services. The chatbot integrates with GitHub for version control, enabling continuous integration and development. It also relies on cloud infrastructure for hosting and must be optimized for cost-efficient resource usage. Any updates or changes to the chatbot must be thoroughly tested and documented to ensure system stability and maintain user trust. Moreover, the system should provide administrators with tools to monitor usage, track performance, and manage user feedback.

# 7. Appendices
**Appendix A:** **Glossary**
* **RAG (Retrieval-Augmented Generation):** A system architecture used for combining retrieval-based and generative techniques to provide answers based on existing documents.
* **LangChain:** A framework for building language model-powered applications.
* **FAISS:** A library for fast similarity search, used for efficient document indexing and retrieval.

**Appendix B: Analysis Models**
This appendix contains various diagrams, including the Data Flow Diagram (DFD) and the Layered Architecture Diagram, which detail how the chatbot processes queries and interacts with backend services. These diagrams provide a low-level overview of the system’s design and implementation, offering insights into how data flows through the system.


**Appendix C:**
This section includes variable descriptions, states, operations, and requirements for different components of the chatbot. For instance:

* **chatbotResponseTime:** The time taken by the chatbot to respond to a query, with a target of less than 3 seconds.
* **concurrentUsers:** The number of users interacting with the system simultaneously, with a limit of 100 users.
* **DoSProtection:** A security measure that prevents denial-of-service attacks by limiting query rates and monitoring system usage.

##  Project Data

| Variable/Constant | Description | Possible States/Values | Operations/Requirements |
|-------------------|-------------|------------------------|-------------------------|
| userQuery | User's input question about the textbook | Text input | The chatbot retrieves the user’s query for processing and response generation. |
| chatbotResponseTime | Time taken by the chatbot to respond to user queries | Numeric (in seconds) | Must respond in < 3 seconds (Performance Requirement). |
| response | Generated answer by the chatbot | Text output | Provides answers or references from the textbook. |
| feedbackRating | User’s feedback on the chatbot's response | ‘Like’, ‘Dislike’ | Used to track user satisfaction (FR-4). |
| userEngagementMetrics | Data tracking user interaction (e.g., clicks, inputs) | Metrics data | Used to track user satisfaction and improve chatbot accuracy (FR-3). |
| citationList | List of textbook citations used in the chatbot's responses | Array of text links | Cited for transparency and to refer users to the textbook source (FR-2). |
| concurrentUsers | Number of users interacting with the system simultaneously | Numeric | Must handle up to 100 concurrent users (Performance Requirement). |
| feedbackStats | Statistical report tracking user feedback | Numeric data | Used for admin reports and chatbot improvement. |
| DoSProtection | Security measure to prevent Denial-of-Service attacks | Boolean: 'Enabled', 'Disabled' | Must be enabled to prevent overuse of system resources (Security). |
| userSessionID | Unique identifier associated with each user session | Alphanumeric | Tracks session for personalized responses and history. |
| serverStatus | Status of the server hosting the chatbot | Enum: 'Running', 'Down', 'Maintenance' | Indicates server health and availability. |
| queryLimit | Maximum number of queries a user can ask in a set time | Numeric | Limited to 10 queries per minute to prevent system overload (Security). |
| chatWindowState | Health status of the server | Enum: 'Open', 'Closed' | Tracks whether the chat session is active or idle. |
| userLanguagePreference | User's preferred language for chatbot responses | Enum: 'English', 'Spanish', 'French', etc. | Provides localized responses based on user preference. |









