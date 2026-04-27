# Deliverable 2: Solution design + Functionality preview

---
## 1. **Architecture & Data**
### **1.1. Deployment Diagram**
---
<img width="1230" height="512" alt="image" src="https://github.com/user-attachments/assets/7ee4915b-b035-44a8-8936-dd2127701f84" />

### Link **Deployment Diagram**: https://drive.google.com/file/d/1SyUbjJ20yDT-4D39FuskevH-_ZnwXaTI/view?usp=drive_link
---
## **Description**

The deployment diagram illustrates the network topology and containerized architecture of the RutasEAFIT application. The system is designed following a microservices-oriented approach using Docker, which ensures process isolation, code portability, and seamless deployment across any compatible host environment.

## **System Components**
### **1. Client Device (Client Browser)**
Represents the end-user's web browser. This node has a dual communication responsibility:

 - **With the Main Server:** Performs HTTP/HTTPS requests to fetch the user interface and submit payload data (e.g., route searches, login credentials).
 - **With the External Map Node:** Connects directly and securely (HTTPS) to the OpenStreetMap external API to download visual map tiles rendered by the Leaflet.js library. This design pattern significantly offloads processing load from the main backend server.

### **2. Execution Environment (Docker Host)**
This is the physical server or virtual machine hosting the container engine. Within this environment, two primary nodes (containers) operate, communicating via an isolated internal Docker network.

### **A. Web Node (RutasEAFIT_Web)**
The logical core of the application. It handles business logic, transfer calculations, and HTML template rendering.

 - **Operating System:** Built upon a lightweight Debian Linux base image (derived from python:3.10-slim) to optimize resource consumption.

 - **Tech Stack:** Executes Python 3.10 and the Django 4.2 framework, encapsulating all RutasEAFIT application artifacts.

### **B. Database Node (RutasEAFIT-DB:1.0)**
Manages the system's transactional persistence, storing locations, transport routes, geographic coordinates, and user accounts.

 - **Operating System:** Utilizes Alpine Linux 3.23.3, an ultra-lightweight distribution focused on security and memory efficiency.

 - **Tech Stack:** Runs the PostgreSQL 15.17 relational database engine.

### **C. Persistent Storage (DB Data)**
Since containers are ephemeral by nature (data is lost upon termination), the database mounts a persistent volume (postgres_data). This artifact ensures that all real-world public transport data from Medellín survives system reboots, container rebuilds, or updates.

### **3. External Node (Leaflet / OpenStreetMap API)**
A third-party service hosted outside the project's infrastructure. It provisions the open-source interactive maps that the client's browser consumes directly, driven by the frontend configuration.

## **Communication Protocols**
- **HTTP/HTTPS:** Utilized for all external communications between the end-user, the web server, and third-party map services.

- **TCP/IP (Port 5432):** Dedicated internal and private communication channel between the Web container and the Database container. By deliberately not exposing the database to the public internet, a crucial cybersecurity layer is established.

## **Technical Justification**
This specific architecture was selected for the Minimum Viable Product (MVP) due to the following reasons:

1. **High Cohesion and Low Coupling:** If the database tier requires additional resources, it can be scaled or migrated independently from the web server.

2. **Resource Efficiency:** The strategic use of slim and alpine base images keeps the overall project footprint minimal, enabling cost-effective deployment on cloud platforms (e.g., Render, Railway).

3. **Optimized User Experience (UX):** Delegating the heavy graphical rendering of the map to the client's browser and leveraging an external CDN prevents computational bottlenecks on the backend server.

---

## 1.2 **Component diagram**

<img width="1091" height="612" alt="Diagrama_componentesP1_drawio (1) drawio" src="https://github.com/user-attachments/assets/4de83f06-e76d-4fc3-afa8-4a5be5c0ba14" />

### Link **Components Diagram**: https://drive.google.com/file/d/1SSZ-_hYUlqSX9eAUbf7rf3CAyIgzJDO1/view?usp=sharing

---
## **DESCRIPTION:**

The system is divided into three main layers. 
- **The Front layer:** contains two interface components: the Web Interface, built with Django Templates, HTML5 and Bootstrap 5, and the Mobile Interface, which supports responsive design and PWA. All communication from this layer to the backend goes exclusively through an HTTP Request port — the frontend never connects directly to the database.

- **The Backend layer:** built on Python 3.10 and Django 4.2, is the core of the application. It contains six components: the Django Web Server acts as the main HTTP entry point and dispatches requests to the Route Manager (business logic), the URL Manager (HTTP routing), the Authentication module (session management), the Search Manager (route filtering), and the Search History module (query log). 

- The Django Web Server also communicates with Django Admin for administrative tasks. An external Leaflet.js API connects to the frontend to provide map tiles and route visualization, labeled as ROUTES.

- **The Database layer:** contains only PostgreSQL as the relational engine, accessed exclusively by the backend through the Django ORM (which lives inside the Backend layer) via a Data Access port. This ensures no other layer can read or write to the database directly.

---

## 1.3. **Data Model**



## PDF: [DiagClase1.pdf](https://github.com/user-attachments/files/27108373/DiagClase1.pdf)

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
An Entire_Trip is composed of either one direct route or two routes in the case of a transfer (Transbordo). This replaces the old "Section" model for a more efficient execution.

Route (*) ---- (1) Place (Association)
Multiple routes can share the same Place as a starting or ending point (e.g., many routes start or end at "Universidad EAFIT").
---

## **2. Mockups**
### **User Interface (UI) and User Experience (UX) Design - Sprint 2 Mockups** 

This section documents the visual design and information architecture of the RutasEAFIT (Route Finder) application, represented through high-fidelity mockups. The design employs a modern aesthetic based on Glassmorphism (translucent cards) and a high-contrast color palette to ensure readability and accessibility.

Below is a detailed breakdown of how the solution's views address the Sprint 2 requirements:

### **1. What? (Main content groups)**
The interface logically groups information into five main functional blocks, designed to guide the user from access to real-time navigation:
- **Authentication & Access Group:** Contains the login and registration forms, grouping credential capture fields (email, password, full name).
- **Search & Preferences Group:** Located on the main screen, it groups the origin and destination selectors alongside trip optimization filters (Fastest, Direct, Cheapest).
- **Results & Summary Group:** Displays the catalog of available routes based on the search query. It groups key metrics for each option: bus name/number, route type (direct or mixed), estimated time, and total fare.
- **Detailed Itinerary Group:** Upon selecting a route, the information is broken down into:
  * **Trip Header:** Departure/arrival times and total cost.
  * **Timeline:** A sequential grouping of all transit stops along the route.
  * **Alternatives:** A list of other buses or services at different schedules.
- **Geographic Navigation Group:** In the interactive map view, content is divided into the spatial representation (the map) and a step-by-step navigation sidebar.

### **2. Where? (Structure of the information)**
The information architecture is hierarchically structured to reduce cognitive load, utilizing a Card-based UI design:
- **Top-Down Hierarchy:** The natural reading flow consistently begins with primary actions at the top (e.g., selecting Origin/Destination) and renders the output vertically below.
- **Visual Isolation via Cards:** Each route or information component (e.g., the "Choose Your Bus" or "All Stops Along Route" blocks) is encapsulated within its own card featuring rounded corners and soft drop shadows, establishing clear context boundaries.
- **Itinerary Structure (Timeline):** Stop data is structured along a vertical axis (Timeline) on the left, connecting numbered nodes that visually map the progress from the starting point (orange) to the destination (teal).
- **Spatial Distribution in Navigation:** In the interactive map view, the viewport is strategically partitioned: 70% of the visual area (left) is dedicated to the geographic context (map), while 30% (right) is structured as a floating sidebar containing actionable data and navigation controls.

### **3. How? (Basic description and visualization of user-interface interaction)**
The design proposes intuitive interactions with immediate visual feedback:
- **Input Interactions:** Users interact via standard text fields for authentication, and clear dropdown menus to define departure and arrival points. A quick-interaction toggle button (swap icon) allows users to reverse origin and destination with a single click.
- **Active State Feedback:** The system communicates the active selection through prominent color shifts. For instance, applying the "Fastest" filter transforms the inactive state (white) into a solid blue block, confirming the action. Similarly, badges change to green or orange to highlight elements like "BEST" or "Selected".
- **Step-by-Step Wizard Interaction:** Within the map interface, users control their progress through a pagination or wizard system. Interacting with the "Next Step" button simultaneously updates the highlighted map marker and the textual instruction in the sidebar, synchronizing the reading flow with the geographic location.

### Mockups: 
[MockupsRutasEAFIT2.0.pdf](https://github.com/user-attachments/files/26040059/MockupsRutasEAFIT2.0.pdf)




---

## **3. Video**

### **Link:** https://youtu.be/XhSeGAW-_hc?feature=shared

---
## **5. Project management**

### Weekly Meetings
* **Weekly02:** [WeeklyPI (1).pdf](https://github.com/user-attachments/files/26213789/WeeklyPI.1.pdf)

*(Note: Individual answers regarding tasks and obstacles are recorded in the attached PDF).*

### Sprint Retrospective
* **What should we continue to do (best practices)?**
  * We should continue to help each other when issues arise during the project's development. It is also important to keep researching the technologies we are using, in order to gain a deeper understanding that allows us to solve problems more quickly and efficiently.
* **What should we start doing (process improvements)?**
  * We should start defining tasks clearly at the beginning of each sprint and assigning responsibilities immediately to avoid confusion. We also need to track progress consistently and communicate more frequently as a team to ensure alignment during development.
* **What should we stop doing (process problems and bottlenecks)?**
  * We should stop working in isolation and delaying decisions, as this slows down progress and creates inconsistencies. It is important to avoid poor communication and lack of coordination, since these are the main causes of delays in the project.

### Class Assignments
* Class assignments have been documented and developed in the project repository.

### Requirements
* You can see requirements with updated status, sprint, and responsible individuals here: https://github.com/users/SamuelCV12/projects/2
















