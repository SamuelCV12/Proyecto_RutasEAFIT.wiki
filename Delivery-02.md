# Deliverable 2: Solution design + Functionality preview

---
## 1. **Architecture & Data**
### **1.1. Deployment Diagram**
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

## **Deployment Diagram**

<img width="1230" height="512" alt="image" src="https://github.com/user-attachments/assets/7ee4915b-b035-44a8-8936-dd2127701f84" />

### Link **Deployment Diagram**: https://drive.google.com/file/d/1SyUbjJ20yDT-4D39FuskevH-_ZnwXaTI/view?usp=drive_link

---

## 1.2 **Diagrama de Componentes**

---

## 1.3. **Data Model**

---

## **2. Mockups**

---

## **3. Video**

---

## **5. Project management**



