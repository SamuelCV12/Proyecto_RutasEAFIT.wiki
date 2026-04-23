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
 - **System Name:** [RutasEAFIT]
 - **Version:** [MVP v1.0]

---
### **3.2 General Objectives of the Test**

- **Navigation Objective:** Validate that a new user can search for a route from "EAFIT University" to "San Antonio (Centro)", filter by the "Fastest" option, and access the route details view in under 2 minutes, unassisted. 
- **AI Interaction Objective:** Verify that the user locates the "Interactive Map", opens it, and clicks on at least two stops to read the AI Assistant's recommendations within 2 minutes. 
- **User Perception Objective:** Confirm that at least 80% of test users rate the AI-generated tips as "Useful" for real-world mobility scenarios.

---
### **3.3 Scope of Evaluation**

For this usability and acceptance test, the scope will be limited to the four core modules of the user flow, integrating both standard navigation and the new Artificial Intelligence capabilities.

**1. Authentication and Registration Module**

- **Account Creation:** Evaluation of the registration form.

- **Log In:** Access validation for pre-registered users.

**2. Smart Search Module (Route Finder)**

- **Journey Selection:** Accurate input of origin and destination points.

- **Optimization Filters:** Validate the proper functionality of route filters (Fastest / Most Direct / Most Economical).

- **Result Selection:** Comprehension of the available routes list and selection of the optimal choice.

**3. Route Details and Advisory Module**

- **Itinerary Review:** Comprehension of the stops timeline, total fare, and estimated time of arrival (ETA).

- **Alternatives Management:** Usage of the bottom section ("Choose Your Bus") to explore different schedules.

- **AI Advisor Validation:** Evaluation of the clarity, relevance, and usefulness of the general advice generated by the AI, based on the selected time and route.

**4. Interactive Map and Context Module (Map Page)**

- **Spatial Viewer Launch:** Successful transition from the route details to the full Leaflet map.

- **Step-by-step Navigation:** Usage of iterative controls ("Next Step" and "Prev") to progress geographically along the route.

- **AI Popups Validation:** Interaction with map markers (pins) to display and evaluate the contextual AI recommendations (landmarks, safety, and area utility at each specific stop).

---

### **3.4 Input and Output Criteria**

### **Input:**
To ensure the testing session proceeds without technical disruptions and generates valid results, the following prerequisites must be strictly met before any peer begins their evaluation:

**1. Deployed and Stable Test Environment**

- The system must be running correctly in the local environment (localhost:8000) via Docker container orchestration.

- Both the web service (Django) and the database service (PostgreSQL) must report an active status (Up) with no critical errors in the terminal logs.

**2. Initialized Database**

- The PostgreSQL data model must not be empty.

- The initial data must be pre-loaded using the fixtures file (data_rutas.json).

**3. Active External Services Integration**

- The local .env file must be properly configured with a valid API key (GEMINI_API_KEY) to ensure the AI Advisor featuresb can process requests.

- A stable internet connection on the testing machines is strictly required to enable communication with the Google API and the rendering of the Leaflet maps.

**4. Test Session Management**

- The system must be in a "clean" state.

- If evaluating the registration flow for new users, there must be no active sessions stored in the browser cache that would bypass the "Create your account" screen (testing in Incognito/Private mode is recommended).

**5. Tester Device Conditions**

- The test must be conducted on computers running up-to-date, modern web browsers.

- It must be verified that there are no extensions or content blockers (such as aggressive script blockers) enabled that could prevent the execution of the JavaScript required for the interactive map to function properly.

### **Output**

**1. 100% Test Subject Participation**

- The test will be considered complete only when 100% of the test subjects (assigned peers) have attempted to complete the critical tasks defined in the scope: from logging in to interacting with the map popups.

- A task is considered "executed" whether the user completes it successfully or ultimately fails after several attempts, provided the outcome is properly logged.

**2. Comprehensive Metric Data Collection**

- Execution times for each task must be fully consolidated.

- A recorded success/failure rate must be available for each evaluated feature (with special emphasis on the display of AI-generated advice).

**3. Preliminary Results Report**

- The testing phase is formally closed when the team delivers their verdict on the executed tests, assessing whether the obtained results meet the Acceptance Criteria (e.g., verifying if the average completion time was under 5 minutes).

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

