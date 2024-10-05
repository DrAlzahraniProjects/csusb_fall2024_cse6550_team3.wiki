# Software Requirements Specification
for 

***SE textbook chatbot***

Prepared by

***Group Name***: - [csusb_fall2024_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3)




***Instructor***: - [Dr. Alzahrani](https://www.csusb.edu/profile/alzahran)

***Course***: - CSE 6550: Software Engineer Concepts - Fall 2024 

## Table of Contents
- [1 Introduction](#1-introduction)
- [2 Overall Description](#2-overall-description)
- [3 External Interface Requirements](#3-External-Interface-Requirements)
- [4 System Features](#4-System-Features)
- [5 Other Nonfunctional Requirements](#5-Other-Nonfunctional-Requirements)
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


#### 3.3.1 Data Flow Diagram

```bash
https://www.plantuml.com/plantuml/png/PP8nSy8m38Lt_mfTbauCXAr33-uCN3SApGzm4a5z3J9dAmN-VHs5k0dTE7tlIU_XB0CRp-svKI-WyMW9WRyGrZT6JwQ1DR7bkp8LEmz5G0ycGA6cQctOm24gCAWw_YvDGCW-ySQbSz-2kr7MUVLy9DaWrgMfdYNvq_wTTnM64BTxhDZGgObU2VDEbvR5j9kFuNwr7LoMJhqWdmWmN1m5X252hrbqbwNEfd5NA96lYFGeJlKeIG6psLky2g-FA1yj-dkcuaH0te43Kfr0Ba2BGsRm_nzIUcnF_123MqTfINzsYuJUCC9G9bqlEhn7RZqb2EoaHnOhfjPIS-YoaCXjURQS177beiyjYUIHHr3doIe7lSMVFmv7vs55fha76sHJwZPz-amjaUhu5Vu2
```

![Data Flow diagram](https://www.plantuml.com/plantuml/png/PP8nSy8m38Lt_mfTbauCXAr33-uCN3SApGzm4a5z3J9dAmN-VHs5k0dTE7tlIU_XB0CRp-svKI-WyMW9WRyGrZT6JwQ1DR7bkp8LEmz5G0ycGA6cQctOm24gCAWw_YvDGCW-ySQbSz-2kr7MUVLy9DaWrgMfdYNvq_wTTnM64BTxhDZGgObU2VDEbvR5j9kFuNwr7LoMJhqWdmWmN1m5X252hrbqbwNEfd5NA96lYFGeJlKeIG6psLky2g-FA1yj-dkcuaH0te43Kfr0Ba2BGsRm_nzIUcnF_123MqTfINzsYuJUCC9G9bqlEhn7RZqb2EoaHnOhfjPIS-YoaCXjURQS177beiyjYUIHHr3doIe7lSMVFmv7vs55fha76sHJwZPz-amjaUhu5Vu2)

#### 3.3.2 Layered architecture diagram:

```bash
https://www.plantuml.com/plantuml/png/TLHDRzim3BtxLt0vT2s6OlSTXcRDnm8aHUQqs5cHsLYeBNcYl3OhzjydAYPgnsjlV2IjznvVSqD1-T3MLVQXm4TZ4VBvxVtqRhcUWwuKKPPzXAr7GXjKCCx2MXtHPszJat5t0eg6IwyPnBzFy1FtyCsxPqBV8RUb2diNu67L0G-n1olRj04MpjSTcYCrpXB2p51JgMFsbubDcwOo-XrUmwRGwgElPnpMxc1qXzsjjp2t1sFndC4IBVhJ1oxpwH8shi3ggiz-XqJStYYh3bYZ3ObknFrlet5CTT18D0KHYjFj2fOguBCw2jA64cqGBHS9SDxyIRMGZYkmDhK9nXxWSkPsyIukeEOPuHnb7xXz4QLO4voFXJYZT9asSomCVTvWhIE2nTL9q4m5DLRJeI8bbQ9ZDuTxV8bkkoV8iN74xucanVJ729Gy1FGgiORlXdhj-KliM5MnGtHYbMELFA3ID9GDSdXz_NMGW2_ilIq8Mdx5SEeccGp8WjmY3aVpD18XWR8566RLU0m4lrhq1ccIoJ0lidBUMc3G9HHSFNfNWnUDQOEdpj_9CRJUGX2hUBV_xP4ABe-mRybO98AAavmueYsLZJk-Y-zOdXZKDqJ64VPAFq5moQ19-fyh2iEZgk8R3sypSdiWYYyvZkqWel_tBmPK3lJs5AWUpMZZJQJDlsF_0000
```

![ Layered architecture diagram](https://www.plantuml.com/plantuml/png/TLHDRzim3BtxLt0vT2s6OlSTXcRDnm8aHUQqs5cHsLYeBNcYl3OhzjydAYPgnsjlV2IjznvVSqD1-T3MLVQXm4TZ4VBvxVtqRhcUWwuKKPPzXAr7GXjKCCx2MXtHPszJat5t0eg6IwyPnBzFy1FtyCsxPqBV8RUb2diNu67L0G-n1olRj04MpjSTcYCrpXB2p51JgMFsbubDcwOo-XrUmwRGwgElPnpMxc1qXzsjjp2t1sFndC4IBVhJ1oxpwH8shi3ggiz-XqJStYYh3bYZ3ObknFrlet5CTT18D0KHYjFj2fOguBCw2jA64cqGBHS9SDxyIRMGZYkmDhK9nXxWSkPsyIukeEOPuHnb7xXz4QLO4voFXJYZT9asSomCVTvWhIE2nTL9q4m5DLRJeI8bbQ9ZDuTxV8bkkoV8iN74xucanVJ729Gy1FGgiORlXdhj-KliM5MnGtHYbMELFA3ID9GDSdXz_NMGW2_ilIq8Mdx5SEeccGp8WjmY3aVpD18XWR8566RLU0m4lrhq1ccIoJ0lidBUMc3G9HHSFNfNWnUDQOEdpj_9CRJUGX2hUBV_xP4ABe-mRybO98AAavmueYsLZJk-Y-zOdXZKDqJ64VPAFq5moQ19-fyh2iEZgk8R3sypSdiWYYyvZkqWel_tBmPK3lJs5AWUpMZZJQJDlsF_0000)


# 4. System Features

### 4.1 User Interface
* A text input box on a web interface where users can type queries.
* Replies are shown together with a "Right" or "Wrong" evaluation system.
* View data and user reviews on the admin dashboard.

### 4.2 Hardware Interface
* The application will be hosted on a cloud server or the university’s CSE department server.

### 4.3 Software Interface
* **Docker** for containerization of the application.
* **Streamlit** to provide the front-end interface.
* **LangChain** and **FAISS** for text retrieval and document processing.


# 5. Other Nonfunctional Requirements

### 5.1 High-Level Architecture
**Client** (Web browser) → **API Gateway** (nginx) → **Backend Processing** (app.py) → **RAG Model **(LangChain + FAISS) → **Textbook Data**.

### 5.2 Data Flow
1. A query is entered by the user via the web interface.
2. The query is submitted to the backend, where LangChain is used to handle it.
3. FAISS retrieves pertinent sections from the textbook.
4. The user receives a response that includes a citation back.

# 6. Other Requirements
* The system assumes that the textbook is available in a digital format that can be indexed for document retrieval.
* Internet access is required for Docker image builds and security scans.
* GitHub will be used for continuous integration and version control.

# 7. Appendices
* **LangChain:** A framework to integrate language models into applications.
* **FAISS:** A library for efficient similarity search and clustering of dense vectors.
* **DoS:** Denial-of-Service attack, which aims to overwhelm a system with excessive requests.


# References
* [GitHub Repo](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/tree/main)
* [Wiki](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki)


# Meeting timings
* From 12:00pm(PST) to 1:00pm(PST) on Every Monday and Friday 





