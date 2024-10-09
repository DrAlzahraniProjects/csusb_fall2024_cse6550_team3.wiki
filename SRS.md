# Software Requirements Specification
for 

***SE textbook chatbot***

Prepared by

***Group Name***: - [csusb_fall2024_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3)




***Instructor***: - [Dr. Alzahrani](https://www.csusb.edu/profile/alzahran)

***Course***: - CSE 6550: Software Engineer Concepts - Fall 2024 

## Table of Contents
- [1 Introduction](#1-Introduction)
> - [1.1 Purpose](#1.1-purpose)
> - [1.2 Document Conventions](#1.2-Document Conventions)
> - [1.3 Intended Audience and Reading Suggestions](#1.3-Intended Audience and Reading Suggestions)
> - [1.4 Product Scope](#1.4-Product Scope)
> - [1.5 References](#1.5-References)
- [2 Overall Description](#2-overall-description)
> - [2.1 Product Perspective](#2.1-Product Perspective)
> - [2.2 Product Features](#2.2-Product Features)
> - [2.3 User Classes and Characteristics](#2.3-User Classes and Characteristics)
> - [2.4 Operating Environment](#2.4-Operating Environment)
> - [2.5 Design and Implementation Constraints](#2.5-Design and Implementation Constraints)
> - [2.6 User Documentation](#2.6-User Documentation)
> - [2.7 Assumptions and Dependencies](#2.7-Assumptions and Dependencies)
- [3 External Interface Requirements](#3-External-Interface-Requirements)
> - [3.1 User Interfaces](#3.1-User Interfaces)
> - [3.2 Hardware Interfaces](#3.2-Hardware Interfaces)
> - [3.3 Software Interfaces](#3.3-Software Interfaces)
> - [3.4 Communication Interfaces](#3.4-Communication Interfaces)
> > - [3.4.1 Data Flow Diagram](#3.4.1-Data Flow Diagram)
> > - [3.4.2 Layered architecture diagram:](#3.4.2-Layered architecture diagram:)
- [4 System Features](#4-System-Features)
> - [4.1 System Feature 1: Query Answering](#4.1-System Feature 1: Query Answering)
> - [4.2 System Feature 2: Feedback Mechanism](#4.2-System Feature 2: Feedback Mechanism)
- [5 Other Nonfunctional Requirements](#5-Other-Nonfunctional-Requirements)
> - [5.1 Performance Requirements](#5.1-Performance Requirements)
> - [5.2 Safety Requirements](#5.2-Safety Requirements)
> - [5.3 Security Requirements](#5.3-Security Requirements)
> - [5.4 Software Quality Attributes](#5.4-Software Quality Attributes)
- [6 Other Requirements](#6-Other-Requirements)
- [7 Appendices](#7-Appendices)


--- 
# 1. Introduction

### 1.1 Purpose
This SRS outlines the prerequisites for developing the SE Textbook Chatbot. The chatbot will assist users in querying and retrieving information from the textbook "Software Engineering: A Practitioner's Approach." It serves as a learning aid by providing data, citations, and relevant textbook references to aid users in studying software engineering topics.

### 1.2 Document Conventions
This document follows IEEE standards for software documentation. All functional requirements are given unique identifiers such as REQ-1, REQ-2, etc.

### 1.3 Intended Audience and Reading Suggestions
The SRS is intended for developers, testers, project managers, and users of the SE Textbook Chatbot. Developers should pay close attention to Sections 3 and 4 for detailed functional and non-functional requirements. Testers may focus on Section 5 for performance and security requirements.

### 1.4 Product Scope
The SE Textbook Chatbot is designed to interact with students and teachers by providing textbook references in response to their questions. It operates within a Dockerized environment, accessible through a web interface.

### 1.5 References
* [GitHub Repo](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/tree/main)
* [Wiki](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki)


# 2. Overall Description

### 2.1 Product Perspective
The chatbot is an independent web service that employs a Retrieval-Augmented Generation (RAG) architecture for answering questions. It is Dockerized and integrates with GitHub for version control.

### 2.2 Product Features
* **Query Answering:** The chatbot can answer questions from users by retrieving relevant information from the textbook.
* **Source Highlighting:** The chatbot will provide citations and highlight the relevant section of the textbook in its response.
* **Feedback Mechanism:** Users can rate the responses as "Right" or "Wrong."
* **Usage Statistics:** The chatbot tracks user questions, response times, accuracy rates, and feedback over time.
* **Resource Usage Limits:** Prevents DoS attacks by limiting users to 10 questions per minute.

### 2.3 User Classes and Characteristics
The following are this system's main users:

* **Students:** Looking for information to aid in their learning relating to the textbook.
* **Teachers:** Making use of the chatbot to help with homework assignments and textbook references.

### 2.4 Operating Environment
The system will run on university servers using Docker containers. The frontend interface is built with Streamlit, and backend functionalities utilize LangChain and FAISS for text retrieval.

### 2.5 Design and Implementation Constraints
The system must handle up to 100 concurrent users, with a response time of less than 3 seconds. The chatbot must also comply with OWASP security standards.
### 2.6 User Documentation
Users will have access to an online manual covering how to interact with the chatbot and rate responses.
### 2.7 Assumptions and Dependencies
* The textbook is available in a digital format.
* The system requires internet access for deployment and updates.

# 3. External Interface Requirements

### 3.1 User Interfaces
The chatbot interface will allow users to enter text-based queries and rate responses. The admin dashboard will display statistics on chatbot performance and user engagement.

### 3.2 Hardware Interfaces
The chatbot will be hosted on cloud or university servers, with standard specifications for handling the processing load.

### 3.3 Software Interfaces
The chatbot will interface with:

* **Docker** for containerization.
* **LangChain** for query processing.
* **FAISS** for document indexing.
### 3.4 Communication Interfaces
The system communicates via HTTP, using standard APIs for request handling.


#### 3.4.1 Data Flow Diagram

```bash
https://www.plantuml.com/plantuml/png/PP8nSy8m38Lt_mfTbauCXAr33-uCN3SApGzm4a5z3J9dAmN-VHs5k0dTE7tlIU_XB0CRp-svKI-WyMW9WRyGrZT6JwQ1DR7bkp8LEmz5G0ycGA6cQctOm24gCAWw_YvDGCW-ySQbSz-2kr7MUVLy9DaWrgMfdYNvq_wTTnM64BTxhDZGgObU2VDEbvR5j9kFuNwr7LoMJhqWdmWmN1m5X252hrbqbwNEfd5NA96lYFGeJlKeIG6psLky2g-FA1yj-dkcuaH0te43Kfr0Ba2BGsRm_nzIUcnF_123MqTfINzsYuJUCC9G9bqlEhn7RZqb2EoaHnOhfjPIS-YoaCXjURQS177beiyjYUIHHr3doIe7lSMVFmv7vs55fha76sHJwZPz-amjaUhu5Vu2
```

![Data Flow diagram](https://www.plantuml.com/plantuml/png/PP8nSy8m38Lt_mfTbauCXAr33-uCN3SApGzm4a5z3J9dAmN-VHs5k0dTE7tlIU_XB0CRp-svKI-WyMW9WRyGrZT6JwQ1DR7bkp8LEmz5G0ycGA6cQctOm24gCAWw_YvDGCW-ySQbSz-2kr7MUVLy9DaWrgMfdYNvq_wTTnM64BTxhDZGgObU2VDEbvR5j9kFuNwr7LoMJhqWdmWmN1m5X252hrbqbwNEfd5NA96lYFGeJlKeIG6psLky2g-FA1yj-dkcuaH0te43Kfr0Ba2BGsRm_nzIUcnF_123MqTfINzsYuJUCC9G9bqlEhn7RZqb2EoaHnOhfjPIS-YoaCXjURQS177beiyjYUIHHr3doIe7lSMVFmv7vs55fha76sHJwZPz-amjaUhu5Vu2)

#### 3.4.2 Layered architecture diagram:

```bash
https://www.plantuml.com/plantuml/png/TLHDRzim3BtxLt0vT2s6OlSTXcRDnm8aHUQqs5cHsLYeBNcYl3OhzjydAYPgnsjlV2IjznvVSqD1-T3MLVQXm4TZ4VBvxVtqRhcUWwuKKPPzXAr7GXjKCCx2MXtHPszJat5t0eg6IwyPnBzFy1FtyCsxPqBV8RUb2diNu67L0G-n1olRj04MpjSTcYCrpXB2p51JgMFsbubDcwOo-XrUmwRGwgElPnpMxc1qXzsjjp2t1sFndC4IBVhJ1oxpwH8shi3ggiz-XqJStYYh3bYZ3ObknFrlet5CTT18D0KHYjFj2fOguBCw2jA64cqGBHS9SDxyIRMGZYkmDhK9nXxWSkPsyIukeEOPuHnb7xXz4QLO4voFXJYZT9asSomCVTvWhIE2nTL9q4m5DLRJeI8bbQ9ZDuTxV8bkkoV8iN74xucanVJ729Gy1FGgiORlXdhj-KliM5MnGtHYbMELFA3ID9GDSdXz_NMGW2_ilIq8Mdx5SEeccGp8WjmY3aVpD18XWR8566RLU0m4lrhq1ccIoJ0lidBUMc3G9HHSFNfNWnUDQOEdpj_9CRJUGX2hUBV_xP4ABe-mRybO98AAavmueYsLZJk-Y-zOdXZKDqJ64VPAFq5moQ19-fyh2iEZgk8R3sypSdiWYYyvZkqWel_tBmPK3lJs5AWUpMZZJQJDlsF_0000
```

![ Layered architecture diagram](https://www.plantuml.com/plantuml/png/TLHDRzim3BtxLt0vT2s6OlSTXcRDnm8aHUQqs5cHsLYeBNcYl3OhzjydAYPgnsjlV2IjznvVSqD1-T3MLVQXm4TZ4VBvxVtqRhcUWwuKKPPzXAr7GXjKCCx2MXtHPszJat5t0eg6IwyPnBzFy1FtyCsxPqBV8RUb2diNu67L0G-n1olRj04MpjSTcYCrpXB2p51JgMFsbubDcwOo-XrUmwRGwgElPnpMxc1qXzsjjp2t1sFndC4IBVhJ1oxpwH8shi3ggiz-XqJStYYh3bYZ3ObknFrlet5CTT18D0KHYjFj2fOguBCw2jA64cqGBHS9SDxyIRMGZYkmDhK9nXxWSkPsyIukeEOPuHnb7xXz4QLO4voFXJYZT9asSomCVTvWhIE2nTL9q4m5DLRJeI8bbQ9ZDuTxV8bkkoV8iN74xucanVJ729Gy1FGgiORlXdhj-KliM5MnGtHYbMELFA3ID9GDSdXz_NMGW2_ilIq8Mdx5SEeccGp8WjmY3aVpD18XWR8566RLU0m4lrhq1ccIoJ0lidBUMc3G9HHSFNfNWnUDQOEdpj_9CRJUGX2hUBV_xP4ABe-mRybO98AAavmueYsLZJk-Y-zOdXZKDqJ64VPAFq5moQ19-fyh2iEZgk8R3sypSdiWYYyvZkqWel_tBmPK3lJs5AWUpMZZJQJDlsF_0000)


# 4. System Features

### 4.1 System Feature 1: Query Answering
* **Description:** The chatbot retrieves relevant content from the textbook based on user queries.
* **Priority: High**
* **Functional Requirements:**
REQ-1: The system shall retrieve information from the textbook,
REQ-2: The response time must not exceed 3 seconds.

### 4.2 System Feature 2: Feedback Mechanism
* **Description:** Users can rate the responses provided by the chatbot.
* **Priority:** Medium
* **Functional Requirements:**
REQ-3: The system shall allow users to rate responses as "Correct" or "Incorrect",
REQ-4: The system shall store feedback for later analysis.


# 5. Other Nonfunctional Requirements

### 5.1 Performance Requirements
* The chatbot must handle up to 100 concurrent users without performance degradation.
* The average response time must be less than 3 seconds.

### 5.2 Safety Requirements
* Regular security checks must be conducted to ensure data safety.
### 5.3 Security Requirements
* The system must limit user requests to prevent Denial-of-Service (DoS) attacks.
* Use Docker Scout for vulnerability scans.
### 5.4 Software Quality Attributes
* Availability: 99.9% uptime during the academic year.
* Reliability: Backup and recovery mechanisms in place.

# 6. Other Requirements
* Compliance with university data protection policies.
* Use of GitHub for continuous integration and version control.

# 7. Appendices
**Appendix A:** **Glossary**
* **RAG:** Retrieval-Augmented Generation.
* **LangChain:** A language processing framework.
* **FAISS:** A library for fast similarity search.

**Appendix B: Analysis Models**
* Include diagrams like Data Flow and Layered Architecture.


**Appendix C:**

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




# Meeting timings
* From 12:00pm(PST) to 1:00pm(PST) on Every Monday and Friday 





