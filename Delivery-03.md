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

## **1.2. Component Diagram**

<img width="1132" height="841" alt="Diagrama_componentesP1_drawio (1) drawio" src="https://github.com/user-attachments/assets/73df40a8-1072-4b83-b175-ede6e133b51b" />

### **Link Deployment Diagram:** https://drive.google.com/file/d/1SSZ-_hYUlqSX9eAUbf7rf3CAyIgzJDO1/view?usp=sharing

The diagram represents a service-oriented architecture designed to provide intelligent route planning and user interaction through modern technologies.

At the frontend layer, the system includes both web and mobile interfaces, allowing users to interact with the platform. This layer also manages the language switch feature and integrates an interactive map using Leaflet for real-time route visualization.

The frontend communicates with the API layer, developed using Spring Boot. This layer acts as the central entry point for all client requests through REST APIs. It handles route-related operations, integrates artificial intelligence services, and manages currency conversion functionalities.

A key feature of the system is the integration with Google Gemini, which provides intelligent route recommendations based on user context and preferences. This enhances decision-making beyond simple distance calculations.

The backend layer, built with Django, is responsible for core business logic, including route management, search operations, authentication, and data processing through an ORM.

Data persistence is handled by PostgreSQL, which stores all relevant system information such as users, routes, and transactions.

Additionally, the system connects to external services, including AI and currency exchange APIs, enabling advanced features like real-time recommendations and currency conversion.

Overall, this architecture separates concerns into distinct components, ensuring scalability, maintainability, and efficient integration of intelligent services.
---

## **1.3. Data Model**

<img width="1152" height="676" alt="image" src="https://github.com/user-attachments/assets/ef2607ec-ba3e-403e-9969-62c2a1b432eb" />

### PDF: [DiagClase1.pdf](https://github.com/user-attachments/files/27108373/DiagClase1.pdf)

---
User: Manages the credentials and profile of the student. It handles the security layer, including login, registration, and session authentication using Django's built-in security framework.

Place: Represents a physical geographic point within the city or university. It stores the exact coordinates (latitude and longitude) and the formal name. This class is the foundation for calculating distances and rendering the interactive map.

Route: The core entity of the transport system.  this class integrates transport information, pricing, and timing. It uses a desynchronized paradas_intermedias (TextField) to store stops.

Entire_Trip : A dynamic class that manages the business logic of a search. It calculates if a trip is direct or requires a transfer (Transbordo) by connecting two Ruta objects. 

## Relations between classes

User (1) ---- (0..*) Entire_Trip (Association)
One user can perform multiple search queries and generate various trips according to their needs.

 Place (2) ---- (1) Route (Association)
Each route is strictly defined by exactly two places: an Origin and a Destination.

Route (1..2) ----<> (1) Entire_Trip (Aggregation)
An Entire_Trip is composed of either one direct route or two routes in the case of a transfer (Transbordo).

Route (*) ---- (1) Place (Association)
Multiple routes can share the same Place as a starting or ending point (e.g., many routes start or end at Universidad EAFIT).


---

## **2. Corporate Image** 


[marcaRutasEAFIT.pdf](https://github.com/user-attachments/files/27107769/marcaRutasEAFIT.pdf)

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

#### User 1 — University Student

**Profile Description:**
University student.

**Tasks Performed:**
Searched for a route from Universidad EAFIT to Parque San Antonio, selecting the fastest option.

**Metrics Collected:**
- Task completion time: 2 minutes 40 seconds
- Task completion rate: 100% — successfully completed
- Errors: 0

**Usability Scores (Likert 1–5):**
- Ease of use: 4/5
- AI Utility: 4/5
- Visual clarity of map: 4/5
- Confidence for real-world use: 4/5

**Observations and Issues Encountered:**
- Successfully identified the different stops along the route.
- Suggested that the AI should not take as long to load the stop information.
- Found the detailed stop breakdown useful within the interface.
- Did not consider stop photos necessary since they already know the stops, but valued the detailed stop descriptions.
- Noted that the AI took a noticeable amount of time to load the stop information.

---

#### User 2 — University Student

**Profile Description:**
University student.

**Tasks Performed:**
Searched for a route from Universidad EAFIT to Parque San Antonio, successfully registered, and selected the fastest route.

**Metrics Collected:**
- Task completion time: 3 minutes 17 seconds
- Task completion rate: 100%
- Errors: 0

**Usability Scores (Likert 1–5):**
- Ease of use: 4/5
- AI Utility: 5/5
- Visual clarity of map: 4/5
- Confidence for real-world use: 4/5

**Observations and Issues Encountered:**
- Described the app as very fluid and fast with good overall performance.
- Noted that even for foreign users, the interface feels very intuitive.
- Found the AI-generated tips very interesting, especially those related to EAFIT as an origin or destination.
- Suggested adding a language toggle option to the interface.

---

#### User 3 — University Student

**Profile Description:**
University student.

**Tasks Performed:**
Performed the same task: searched for a route from Universidad EAFIT to Parque San Antonio.

**Metrics Collected:**
- Task completion rate: 100%
- Errors: 1 — attempted to set the same location as both origin and destination

**Usability Scores (Likert 1–5):**
- Ease of use: 4/5
- AI Utility: 4/5
- Visual clarity of map: 4/5
- Confidence for real-world use: 4/5

**Observations and Issues Encountered:**
- Noted that parts of the interface appear in English while others appear in Spanish simultaneously — recommended fixing the language inconsistency.
- Suggested exploring whether the app could be connected or integrated with the Moovit application.
- Highlighted that the system handles errors well when the user attempts to set the same place as both origin and destination.
- Pointed out that some routes that do not directly involve EAFIT still pass through the university.
- Suggested merging the "Most Direct" and "Cheapest" filters since both currently display the same price.
- Recommended adding bus photos to help users identify the correct bus at the stop.

---

#### User 4 — Professor

**Profile Description:**
University professor.

**Tasks Performed:**
Searched for a route from Universidad EAFIT to Parque San Antonio and navigated through the interactive map.

**Metrics Collected:**
- Task completion time: 1 minute 40 seconds
- Task completion rate: 100%
- Errors: 0

**Usability Scores (Likert 1–5):**
- Ease of use: 5/5
- AI Utility: 5/5
- Visual clarity of map: 5/5
- Confidence for real-world use: 5/5

**Observations and Issues Encountered:**
- Described the app as very intuitive.
- Emphasized the importance of having both Spanish and English versions and recommended implementing a language selector.
- Appreciated that the map visually displays the route progression alongside the corresponding stops.
- Compared the scheduled time display to how airline routes present timetables — considered it an excellent reference for understanding travel schedules.
- Praised the fare display, noting that many buses in Medellín do not even show their price on a sign.
- Considered the current version solid but recommended progressively adding more routes.
- Suggested making it explicit that all routes always pass through Universidad EAFIT.
- Appreciated the map for the spatial orientation it provides to the user.
- Recommended adding GPS in a future version so the map automatically follows the user's position.
- Highlighted that the map helps users discover different landmarks and orient themselves effectively.
- Noted that the app loads very quickly.

---

---
### **3.13 Results Analysis**

**Common Usability Issues:**
- **Language inconsistency:** Two users flagged that the interface mixes English and Spanish content. The professor also recommended officially supporting both languages through a language selector.
- **Undifferentiated filters:** User 3 noted that the "Most Direct" and "Cheapest" filters cause confusion because they display the same price for both options.
- **AI loading time:** User 1 noticed that the AI takes a noticeable amount of time to generate stop information on the map.
- **Route coverage:** Multiple users mentioned that the system needs more routes to be fully useful for daily commuting.

**Differences in Performance:**
- User 4 (professor) was the fastest, completing the full flow in 1 minute 40 seconds with zero errors.
- User 1 completed the task in 2 minutes 40 seconds and User 2 in 3 minutes 17 seconds, both within the defined success threshold of 4 minutes.
- User 3 was the only one who made an error by attempting to set the same location as both origin and destination, though the system handled it correctly.

**Strengths of the System:**
- All four users completed the full task flow with a 100% completion rate.
- Overall loading speed was praised across all users, particularly by the professor.
- The AI-generated tips were valued as interesting and useful, especially for users unfamiliar with the city.
- The interactive map was well received for its ability to visually orient the user throughout the route.
- Error handling was specifically highlighted as a positive aspect of the system.
- The fare and scheduled time display were considered differentiating features compared to other existing transport apps.

**Critical Pain Points:**
- Language inconsistency throughout the interface.
- AI response time for stop descriptions on the map.
- "Most Direct" and "Cheapest" filters lack clear price differentiation.
- Absence of bus photos makes real-world stop identification harder.
- Limited number of routes currently available in the system.

---

---
### **3.14 Conclusions and Improvement Opportunities**

**Does the system meet usability expectations?**
Yes. All four users successfully completed the full task flow. Completion times were within the established success criteria, and the AI-generated tips received positive ratings from all participants. The system demonstrated strong usability fundamentals, with an intuitive navigation flow and effective error handling.

**Key Improvements to Implement:**
- **Language selector:** Implement a language toggle (Spanish / English) so users can choose their preferred language, eliminating the current inconsistency.
- **Filter differentiation:** Review the pricing logic between the "Most Direct" and "Cheapest" filters so they offer genuinely different results, or merge them if the price will always be the same.
- **AI response time optimization:** Reduce the loading time for AI-generated tips on the map stop popups.
- **Bus photos:** Add reference photos or visual icons for each bus line to help users identify the correct bus at a stop.
- **Route expansion:** Increase the number of available routes in the system to improve coverage across Medellín.

**Prioritized Recommendations for Future Iterations:**
1. Implement a language selector (Spanish / English).
2. Optimize the AI response time for map stop popups.
3. Review and differentiate the "Most Direct" and "Cheapest" filters.
4. Add bus photos or visual icons for route identification.
5. Expand the route database to cover more of Medellín's transport network.
6. Integrate real-time GPS tracking so the map automatically follows the user's position.
7. Explore integration with external applications such as Moovit.

---

## **4. Project Management**
### **4.1 Weekly Meetings**

* **Weekly 03:** [WeeklyPI.pdf](https://github.com/user-attachments/files/27108836/WeeklyPI.pdf)
* **Weekly 04:** [WeeklyPI (1).pdf](https://github.com/user-attachments/files/27108856/WeeklyPI.1.pdf)


---
### **4.3. Retrospective**

#### What should we continue to do? (Best Practices)
- Maintaining clear and descriptive commit messages in the repository.
- Holding weekly meetings to track progress and identify blockers early.
- Dividing tasks according to each team member's strengths.
- Documenting each feature and decision made during the sprint.

#### What should we start doing? (Process Improvements)
- Implementing a language selector to offer the interface in both Spanish and English.
- Adding more routes progressively to increase the system's coverage across Medellín.
- Optimizing the AI response time for the map stop popups.
- Adding bus photos to help users identify the correct vehicle at each stop.

#### What should we stop doing? (Process Problems and Bottlenecks)
- Leaving interface language inconsistencies unresolved — mixing English and Spanish content affects the user experience.
- Waiting until the last sprint to address usability issues that could have been identified earlier.
- Having undifferentiated filters ("Most Direct" and "Cheapest") that display the same price, causing user confusion.

---

## **5. Sprint Review**

**Pitch:** Presented by Ana Sofía Angarita Barrios.

**Demo:** The team demonstrated the most representative functionalities developed during this sprint:

- AI integration into the interactive map, showcasing the contextual stop descriptions generated by the Gemini API.
- Route search flow from Universidad EAFIT to Parque San Antonio, including the fastest, most direct, and cheapest filters.
- Step-by-step navigation on the interactive map with AI-generated landmarks and contextual data for each stop.
- AI-Based Recommendations: The system uses AI to suggest optimal routes based on user context.
- Language Switching: Users can switch between Spanish and English dynamically

**Requirements developed in this Sprint:**
- US-01: Search for Bus Routes from EAFIT University to Other Parts of Medellín (The system allows users to search for routes) ✔
- US-02: Check Bus Routes to EAFIT University from Anywhere in Medellín ✔
- US-03: Step-by-Step Route Instructions for Users Unfamiliar with Public Transportation (The system provides AI-based route recommendations.) ✔
- US-04: Guidance for Combining Bus Routes to Complete the Trip Correctly ✔
- The system allows switching between languages.
- The system displays routes on an interactive map.

---

## **Video implementación API IA:**

https://github.com/user-attachments/assets/20601dae-8546-4436-8a85-44edf40b1296

