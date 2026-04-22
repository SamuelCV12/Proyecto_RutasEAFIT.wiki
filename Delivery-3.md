# **Delivery 3: MVP**

---
## **1. Architecture & Data**
### **1.1. Deployment Diagram**
<img width="1146" height="665" alt="image" src="https://github.com/user-attachments/assets/df6097b4-8116-4280-a473-595a274f7563" />

### **Link Deployment Diagram:** https://app.diagrams.net/#G1SyUbjJ20yDT-4D39FuskevH-_ZnwXaTI#%7B"pageId"%3A"mIe7aVsvKFNDiSale25p"%7D

### **Description**

The deployment diagram illustrates the network topology and containerized architecture of the RutasEAFIT application. The system is designed following a monolithic architecture using Docker. Although the services (web application and database) are separated into different containers to ensure process isolation and portability, the core application operates as a single monolith that centralizes all business logic.

## **System Components**

## **1. Client Device (Client Browser)**
Represents the end-user's web browser. This node has a dual communication responsibility:

 - **With the Main Server:** Performs HTTP/HTTPS requests to fetch the user interface and submit payload data (e.g., route searches, login credentials).

 - **With the External Map Node:** Connects directly and securely (HTTPS) to the OpenStreetMap external API to download visual map tiles rendered by the Leaflet.js library.

## **2. Execution Environment (Docker Host)**
This is the physical server or virtual machine hosting the container engine. Within this environment, two primary nodes (containers) operate, communicating via an isolated internal Docker network.

### **A. Web Node (RutasEAFIT_Web)**
The logical core of the application. It handles business logic, transfer calculations, AI service communication, and HTML template rendering.

 - **Operating System:** Built upon a lightweight Debian Linux base image to optimize resource consumption.
 - **Tech Stack: Executes** Python 3.10.20 and the Django 4.2 framework, encapsulating all RutasEAFIT application artifacts.
 - **Volume:** Utilizes a bind mount volume .:/app that links the local working directory to the container, facilitating real-time file synchronization.
 - **External Communication:** Establishes a secure connection (HTTPS) with the Google Generative AI API to power smart features within the platform.

### **B. Database Node (RutasEAFIT-DB:1.0)**
Manages the system's transactional persistence, storing locations, transport routes, geographic coordinates, and user accounts.

 - **Operating System:** Utilizes Alpine 3.23.3, an ultra-lightweight distribution focused on security and memory efficiency.
 - **Tech Stack:** Runs the PostgreSQL 15.17 relational database engine.
 - **Persistent Storage:** Since containers are ephemeral, the database mounts a persistent volume (postgres_data). This artifact ensures that all public transport data from Medellín survives system reboots or container updates.

## **3. External Nodes**
Third-party services hosted outside the project's infrastructure:

 - **Leaflet / OpenStreetMap API:** Provisions the open-source interactive maps that the client's browser consumes directly.
 - **Google Generative AI API:** A cloud service consumed by the backend web node to integrate generative artificial intelligence capabilities into the application's logic.

## **Changes made in this Sprint**

**1. AI Integration:** A new external node (<<external node>> Google Generative AI API) was added. The web container (RutasEAFIT_Web) now communicates with this API via the HTTPS protocol to incorporate generative features into the project.

**2. New Synchronization Volume:** A new volume (<<volume>> .:/app) was attached to the web node. This represents a bind mount that maps the host's source code directly inside the container.

---

### **1.2. Component Diagram**

---

### **1.3. Data Model**

---

## **2. Corporate Image** 

---

## **3. Usability & User Experience Acceptance Test**
### **3.1 System Information**

---

### **3.2 General Objective of the Test**

---
### **3.3 Scope of Evaluation**

---

### **3.4 Input and Output Criteria**

---
### **3.5 User Profile Definition**

---
### **3.6 Success Metrics**

---
### **3.7 Usability Indicators**

---
### **3.8 Scales and Instruments**

---
### **3.9 Test Procedure Description**

---
### **3.10 Evaluator Role**

---

### **3.11 Instructions for the User**

---
### **3.12 Test Execution Results (Minimum Two Users)**

---
### **3.13 Results Analysis**

---
### **3.14 Conclusions and Improvement Opportunities**

---

## **4. Project Management**
### **4.1 Weekly Meetings**

---
### **4.3. Retrospective**

---

## **5. Sprint Review**

---

## **Video implementación API IA:**

https://github.com/user-attachments/assets/20601dae-8546-4436-8a85-44edf40b1296

