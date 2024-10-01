# Software Requirements Specification
for ***SE textbook chatbot***

Prepared by

***Group Name***: - [csusb_fall2024_cse6550_team3](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3)
## Prepared by

| Name           | Student   | E-mail                  |
|----------------|-----------|-------------------------|
|   Kollipara, Ritesh Chowdary | 008764724 | 008764724@coyote.csusb.edu|
|   Kommuri, Aneela | 008459523 | 008459523@coyote.csusb.edu|
|   Kunchala, Pavan Kumar Reddy | 008436851 | 008436851@coyote.csusb.edu|
|   Ladanyi, Fruzsina | 008455051 | 008455051@coyote.csusb.edu |
|   Maddu, Ganesh Krishna Mohan | 008771081 | 008771081@coyote.csusb.edu |
|   Mangireddygari Prakash | 008742429 | 008742429@coyote.csusb.edu |
|   Muthavarapu, Parameswara Teja | 008444989 |008444989@coyote.csusb.edu |
|   Nallagopu, Vamsi Kishore | 008743690 | 008743690@coyote.csusb.edu |
|   Nandipati, Sumanth  | 008779661 |008779661@coyote.csusb.edu |
|   Nandipati, Trinath Reddy | 008476956 | 008476956@coyote.csusb.edu|
|   Navapara, Kaushalkumar Vipulbhai | 008492413 | 008492413@coyote.csusb.edu |
|   Parab, Purav Prakash| 008418118 | 008418118@coyote.csusb.edu |
|   Pilli, Durga Prakash| 008775215 |008775215@coyote.csusb.edu |
|   Rajandla, Thrinethra Reddy | 008443494 | 008443494@coyote.csusb.edu |
|   Ramidevi, Pavan Kalyan | 008732939 | 008732939@coyote.csusb.edu |

***Instructor***: - [Dr. Alzahrani](https://www.csusb.edu/profile/alzahran)

***Course***: - CSE 6550: Software Engineer Concepts - Fall 2024 

## Contents
- [1 Introduction](#1-introduction)
- [2 Overall Description](#2-overall-description)
- [3 Specific Requirements](#3-specific-requirements)
- [4 Other Non-functional Requirements](#4-other-non-functional-requirements)
- [5 Validation and Verification](#5-Validation-and-Verification)
- [Appendix - Group Log](#appendix---group-log)

--- 
# 1. Introduction

### 1.1 Purpose
Outlining the prerequisites for the creation of a textbook chatbot is the aim of this Software Requirements Specification (SRS) document. Users can ask questions about the textbook "Software Engineering: A Practitioner's Approach" and receive assistance from this chatbot. The goal of the chatbot is to serve as an instructional aid by offering data and references from the textbook. It can also be used to highlight important subjects and provide citations for its answers.

### 1.2 Scope
The Textbook Chatbot will:

* Permit users to post questions about software engineering subjects that are covered in the course material.
* Provide responses that allude to particular sections of the text book.
* Keep track of and present data on feedback, accuracy, and user involvement.
* operate in a Dockerized environment and be reachable online.
* possess mechanisms to prevent users from abusing the server's resources.

### 1.3 Definitions, Acronyms, and Abbreviations
* **RAG (Retrieval-Augmented Generation):** A chatbot architecture that retrieves external information to generate answers.
* **Docker:** A tool for creating and running containers to deploy applications.
* **UI:** User Interface.
* **NLP:** Natural Language Processing, a field of AI that deals with the interaction between computers and human languages.
* **API:** Application Programming Interface, a set of functions and procedures for building software.



# 2. Overall Description

### 2.1 Product Perspective
An independent web service called Textbook Chatbot responds to inquiries using a Retrieval-Augmented Generation (RAG) paradigm. It will use GitHub for version control and Docker for deployment. Security features will be incorporated into the chatbot to guard against misuse and guarantee efficient operation.

### 2.2 Product Features
* **Query Answering:** The chatbot can answer questions from users by retrieving relevant information from the textbook.
* **Source Highlighting:** The chatbot will provide citations and highlight the relevant section of the textbook in its response.
* **Feedback Mechanism:** Users can rate the responses as "Right" or "Wrong."
* **Usage Statistics:** The chatbot tracks user questions, response times, accuracy rates, and feedback over time.
* **Resource Usage Limits:** Prevents DoS attacks by limiting users to 10 questions per minute.

### 2.3 User Characteristics
The following are this system's main users:

* **Students:** Looking for information to aid in their learning relating to the textbook.
* **Teachers:** Making use of the chatbot to help with homework assignments and textbook references.

### 2.4 Constraints
* The chatbot must provide answers within 3 seconds.
* Users will be restricted to asking 10 questions per minute.
* All data will be contained within a Docker container and hosted on a university web server.




# 3. Specific Requirements

### 3.1 Functional Requirements
* **User Interface (UI):**

> * The chatbot will have a simple UI that resembles popular chat interfaces like ChatGPT.
> * The UI must include two feedback icons for users to rate the response as correct or incorrect.
* **Backend Processing:**

> * The system must retrieve relevant content from the textbook to generate responses.
> * Implement LangChain to handle complex query processing and FAISS for fast document indexing.
* **Citation and Highlighting:**

> * When answering questions, the chatbot must provide citations with references to the textbook and highlight the relevant part of the content.
* **Security:**

> * Limit the number of queries per minute to prevent DoS attacks.
> * Implement scanning for security vulnerabilities using Burp Suite Community Edition (BSCE) and Zed Attack Proxy (ZAP).
* **Statistics and Metrics:**

> * Track the following statistics and display them in the admin dashboard:
> * Number of questions asked per user.
> * Number of correct vs incorrect responses.
> * Average response time.
> * User satisfaction ratings.
> * Common topics or keywords.
> * Overall chatbot performance and feedback trends.




### 3.2 Non-Functional Requirements
* **Performance:**

> * The chatbot must respond to user queries within 3 seconds.
> * The system must handle up to 100 concurrent users without performance degradation.
* **Security:**

> * Use Docker Scout to scan the Docker image for vulnerabilities.
> * Ensure that the application follows OWASP guidelines to prevent common vulnerabilities such as SQL injection and Cross-Site Scripting (XSS).
* **Reliability and Availability:**

> * The chatbot must be available 99.9% of the time during the academic year.
> * Implement a backup and recovery process to handle system failures.
* **Maintainability:**

> * The codebase should be well-documented using Python docstrings and comments.
> * Regular updates and patches must be applied to keep the software secure and up to date.

### 3.3 System Models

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


# 4. External Interface Requirements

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


# 5. System Design Diagrams

### 5.1 High-Level Architecture
**Client** (Web browser) → **API Gateway** (nginx) → **Backend Processing** (app.py) → **RAG Model **(LangChain + FAISS) → **Textbook Data**.

### 5.2 Data Flow
1. A query is entered by the user via the web interface.
2. The query is submitted to the backend, where LangChain is used to handle it.
3. FAISS retrieves pertinent sections from the textbook.
4. The user receives a response that includes a citation back.

# 6. Assumptions and Dependencies
* The system assumes that the textbook is available in a digital format that can be indexed for document retrieval.
* Internet access is required for Docker image builds and security scans.
* GitHub will be used for continuous integration and version control.

# 7. Glossary
* **LangChain:** A framework to integrate language models into applications.
* **FAISS:** A library for efficient similarity search and clustering of dense vectors.
* **DoS:** Denial-of-Service attack, which aims to overwhelm a system with excessive requests.


# References
* [GitHub Repo](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/tree/main)
* [Wiki](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team3/wiki)


# Meeting timings
* From 12:00pm(PST) to 1:00pm(PST) on Every Monday and Friday 





