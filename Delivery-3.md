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

### **Functionalities / Modules to Evaluate:**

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

### **Out of Scope Features**
To ensure the usability test remains focused on the core user flow and the Artificial Intelligence interaction, the following features will not be evaluated during this testing session:

**1. Real-Time Geolocation**

- The platform renders the route path and map nodes based on static data from the PostgreSQL database.

- Live GPS tracking of buses in transit and real-time traffic updates will not be evaluated.

**2. Financial Transactions and Payment Gateways**

- Although the UI displays projected fares, the application will not process real or simulated payments.

- Balance top-ups and integrations with payment systems are strictly excluded from this assessment.

**3. Advanced User Management**

- The authentication module will be tested strictly on its "happy path" (ideal flow).

- Secondary features such as email password recovery or advanced user profile editing are not part of the success criteria for this test.

**4. Administration Panel and Data Loading**

- The test is designed exclusively for the client-facing interface (student/campus visitor role).

- The usability of the internal backend administration panel and the console commands used to load route data files will not be evaluated.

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

**Type of User to Evaluate:** University Student / Campus Visitor

**1. Technological Proficiency Level**

- **Level:** Intermediate
- **Description:** The user must be familiar with the daily use of smartphones and web applications. Prior experience using mapping tools (such as Google Maps, Waze, or Apple Maps) and on-demand service apps (like Uber, Rappi, or similar) is expected, ensuring that standard UI patterns like map "pins", "routes", and "hamburger menus" are intuitive to them.

**2. Target Age Group**

- **Range:** 17 to 26 years old.

- **Context:** Focused on the university student demographic, who are digital natives and expect immediate feedback from user interfaces. Testing with this demographic ensures a rigorous evaluation of the AI's response times and the map's overall fluidity.

3. **Prior Knowledge**

- **Domain Expertise:** No technical knowledge of programming or databases is required. However, the user must possess a basic geographical awareness of key landmarks in Medellin (or at a minimum, be able to identify Metro station names and major shopping malls).
---
### **3.6 Success Metrics**

**Metrics and Success Criteria**

**1. Effectiveness: Task Completion Rate**

 - **Metric:** Percentage of users who successfully complete the flow from Login to opening a popup on the map.

 - **Success Criteria:** 100%. Given the linear nature of the flow, any drop-off or interruption is considered a critical system failure.

**2. Efficiency: Average Time on Task**

 - **Search Task:** The user must find and select a route in under 2 minutes.

 - **AI Query Task:** The user must open the map and read a stop advisory in under 30 seconds from the moment they enter the route details view.

 - **Success Criteria:** An overall average navigation time (from start to the map view) of under 4 minutes.

**3. Technical Quality: API Error Rate**

- **Metric:** Number of content generation failures (e.g., 429 Quota Exceeded or 404 Model Not Found errors) during the testing sessions.

- **Success Criteria:** 0 technical errors. This validates that the implemented caching and error-handling mechanisms ensure the user always receives a fallback message, even in the event of an API failure.

**4. Qualitative Usability: AI Utility Scale**

- **Metric:** Rating of the tips provided by Gemini on a 1 to 5 scale (where 1 is "Not useful at all" and 5 is "Very useful for my journey").

- **Success Criteria:** An average rating of 3 or higher. This will validate that the engineered prompt is successfully generating accurate, specific references for Medellín.

**5. Memorability: Perceived Ease of Use**

- **Metric: Binary response (Yes/No) to the question:** "Could you repeat this process tomorrow without needing an explanation of how the app works?"

- **Success Criteria:** 80% affirmative responses.

---
### **3.7 Usability Indicators**

To measure the performance of RutasEAFIT, the following Key Performance Indicators (KPIs) will be utilized:

### **1. Effectiveness Indicators**
Measures whether the user achieves their goal without critical errors.

- **Task Success Rate:** Calculated by dividing the number of successfully completed tasks by the total number of attempted tasks.

- **Formula:** (Successful Tasks / Total Tasks) * 100

- **Target:** 100% for the search flow and 80% for the AI advice query.

- **User Error Rate:** Number of erroneous clicks or navigational confusions (e.g., clicking on non-interactive elements).

- **Target:** An average of fewer than 3 errors per session.

### **2. Efficiency Indicators**
Measures the speed and effort required for the user to navigate the app.

**Average Time on Task:** Total time it takes the user from initiating the search to viewing the map.

- **Target:** 4 minutes.

**Level of Autonomy:** Percentage of users who complete the flow without asking questions to the evaluation team.

- **Formula:** (Unassisted Users / Total Users) * 100

- **Target:** 100% (The application must be inherently intuitive).

### **3. Satisfaction Indicators**
Measures the comfort and acceptability of the system, particularly regarding the AI integration.

**Perceived Usability Scale:** A quick post-test questionnaire where the user rates how easy the app was to use on a scale of 1 to 5.

- **Target:** Average score greater than 3/5.

**AI Utility Score:** A specific question assessing whether the "AI Advisor" advice or the map popups genuinely aided the user's spatial orientation.

- **Target:** 3/5.

Recommendation Level: Based on the question, "Would you recommend this app to an exchange student?"

Target: 80% affirmative responses.

---
### **3.8 Scales and Instruments**

To ensure comprehensive data collection, a mixed-methods approach will be employed, combining quantitative data (metrics) and qualitative data (perceptions). The selected instruments are:

### **1. Direct Observation Guide**

- **Components:** Stopwatch to measure Time on Task.

    - Binary checklist (Pass / Fail) for Task Success Rate.

    - **"Friction Points" log:** A dedicated space to record user doubts or errors (e.g., "The user attempted to click the text instead of the button").

- **Objective:** To obtain objective data regarding system efficiency and effectiveness.

### **2. Satisfaction Questionnaire (1–5 Likert Scale)**
Upon completing the test, the user will answer a structured questionnaire using a Likert scale, where 1 is "Strongly Disagree / Very Difficult" and 5 is "Strongly Agree / Very Easy".

- **Evaluation Items:**

     - **Ease of Use:** "I found it easy to find a route to my destination."

     - **AI Utility:** "The AI Advisor's tips provided me with information I didn't previously know."

     - **Visual Clarity:** "The pins and the route line on the map are easy to interpret."

     - **Confidence:** "I would follow this application's recommendations for a real-world trip."

- **Objective:** To quantify the user's subjective perception.

### **3. Semi-structured Interview (Open-ended Questions)**
A brief final dialogue to dive deeper into the user experience.

- "What surprised you the most about the advice provided by the artificial intelligence?"

- "At what point in the process did you experience the most confusion or doubt?"

- "If you had to use this app to get to an exam in 15 minutes, which feature would give you the most confidence?"

---
### **3.9 Test Procedure Description**

The process will be conducted individually with each test user and will strictly adhere to the following phases:

### **Phase 1: Technical Preparation (Pre-test)**

 - **Setup:** The evaluation team verifies that the Docker containers are running and the database is populated with the route data.

 - **Environment Reset:** Browser cache and cookies are cleared to ensure the user starts from the Login screen.

 - **Tool Provisioning:** The evaluator prepares the observation sheet and the stopwatch.

### **Phase 2: Briefing and Instructions**

 - **Onboarding:** The peer tester is welcomed, and the objective of the test is explained.

 - **Script Reading:** Initial instructions are read, and the user is asked to employ the "Think Aloud" protocol.

 - **User Scenario:** The user is presented with the following use case: "You are a student who just finished class at EAFIT and need to get to San Antonio park quickly for an appointment. Use the application to find the best option and understand what you will encounter along the way."

### **Phase 3: Task Execution**
The user must perform the following actions while the evaluator times and observes the process:

 - **Registration/Access:** Create an account or log into the platform.

 - **Search:** Input "EAFIT University" as the origin and "San Antonio" as the destination.

 - **Filtering:** Select the "Fastest" option from the search results.

 - **Details Analysis:** Enter the selected route, review the fare and ETA (Estimated Time of Arrival), and read the AI-generated advice.

 - **Map Navigation:** Open the interactive map, progress through the stops using the navigation controls, and click on at least two markers to read the AI-generated landmarks and contextual data.

**Phase 4: Feedback Collection**

- **Quantitative Questionnaire:** The test user is asked to rate several platform features on a scale of 1 to 5 (with 5 being the highest score and 1 the lowest).

- **Qualitative Interview:** The evaluator asks the 3 open-ended questions regarding the user's overall experience, frustrations, and suggestions.

---
### **3.10 Evaluator Role**

- **Set the Context:** Provide the initial scenario and use case to the test user.

- **Observe:** Track the user's every move, paying close attention to where they click, where they hesitate, and which interface elements they ignore.

- **Encourage the "Think Aloud" Protocol:** If the user remains silent for an extended period, the evaluator may briefly intervene with neutral prompts such as, "What are you thinking right now?" or "What do you expect to happen if you click there?"

- **Record Evidence:** Log execution times, errors committed, and any spontaneous comments made by the test user.

- **Manage the Closure:** Administer the data collection instruments (Likert scale and open-ended questions) once the interaction is completely finished.

---

### **3.11 Instructions for the User**

### **1. Welcome and Appreciation**

- "Hello, and thank you very much for participating in this session. Your help is essential to our team. We are currently developing a mobility tool, and we want to get your honest feedback on how it works."

### **2. Purpose of the Test**

- "Before we begin, I want to make it completely clear that we are evaluating the application today, not you. There are no right or wrong actions. Any difficulties you encounter will help us identify areas for improvement in the design. Please be as honest as possible; critical feedback is actually more useful to us than positive feedback."

### **3. Methodology: Think Aloud Protocol**

- "While you are completing the tasks, I am going to ask a special favor of you: please think out loud. Tell me what you are looking at, what you are trying to do, what you expect to happen when you click a certain button, and if anything confuses you. This helps us understand your thought process as you navigate the app."

### **4. Evaluator Role and Autonomy**

- "I will be right here observing and taking notes. I likely won't answer questions like 'How do I do this?' immediately, because we want to see how you would naturally resolve the situation if you were using the app entirely on your own. Once the test is over, we will have a dedicated space to discuss any questions or doubts you had."

### **5. Presentation of the Initial Scenario**

"Now, I'd like you to imagine the following situation: 'You need to get from EAFIT University to San Antonio Park at a specific time, and you want to find the fastest option available.' When you are ready, you can start with the first task, which is to register and log in to the application. After that, attempt to complete your goal of navigating to San Antonio from the University."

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

