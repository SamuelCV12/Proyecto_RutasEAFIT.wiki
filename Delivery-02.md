# Deliverable 2: Solution design + Functionality preview

---
## 1. **Architecture & Data**
### 1.1. Deployment Diagram
---

## **Technical Overview: Deployment Architecture - RutasEAFIT**
The system follows a modern containerization architecture, ensuring the application is scalable, maintainable, and highly efficient in its resource consumption.
   1. **The Client Node (Frontend)**: The user journey begins on the student's device (Smartphone or PC), where a Web Browser serves as the execution   environment for the user interface.

* **Map Rendering:** The system integrates the Leaflet.js API, which communicates with external OpenStreetMap servers via HTTPS.

* **Efficiency:** By loading map tiles directly into the user's browser, we significantly reduce the processing load and bandwidth requirements on our main server.

 2. **Docker Host Infrastructure**: The core of the application is hosted within a Docker Host, allowing us to isolate distinct technologies into controlled environments known as containers.

   * **Web Service Container (Backend):**
      * This container is built on a lightweight Alpine Linux distribution to maximize performance and minimize security risks.
      * It runs Python 3.10.20 and the Django framework, which handles the complex routing logic and intelligent search filters, such as the "Fastest" or "Cheapest" route options.

   * **Database Service Container:**
       * We utilize PostgreSQL 15.17 to manage structured data, including stop coordinates, bus route names, and current fares in COP.
       * The Web and Database containers communicate via an internal TCP/IP network, ensuring the data remains isolated from the public internet for security purposes.

   3. **Persistence and Networking**: To ensure the system is both functional and reliable, we have implemented specific data handling strategies:
   * **Data Persistence:** A Docker Volume (+volume_from) links the containerized storage to the physical disk of the host machine. This ensures that route information and source code remain intact even if the containers are restarted or updated.
   *  **Network Protocols:** External access is managed through HTTP/HTTPS, providing a standard and secure entry point for the EAFIT community.

---

## **Deployment Diagram**

<img width="1313" height="541" alt="image" src="https://github.com/user-attachments/assets/7b8f9bcf-da09-41ed-841d-c9ceeeec51c0" />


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



