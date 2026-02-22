# Deliverable 1: Project Definition and Software Requirements Specification

## 1. Introduction
## 1.1 Product Perspective 🚍

### 1.1.1 Definition of the System's Relationship to Other Related Products: 🌐

The **Bus Route System** is an **independent application** designed to help users find public transportation routes from **EAFIT University** to key locations in Medellín and back. While it is a standalone tool, it **integrates with the existing public transportation system** in the city, retrieving real-time data on bus routes, stops, and schedules. 📍🚌

#### Relationship with Larger Systems:
- The system **does not rely on specific hardware** or other proprietary systems beyond the **public transport route database**. However, it must interact with external platforms, such as the **public transportation database of Medellín**, which provides route and stop information. 📡💻

---

### 1.1.2 Interfaces Between the Product and the Larger System: 🔗

**System Interfaces**:  
- The application communicates with **external transport databases** to retrieve and display route and schedule information. 🌐🗺️

**Hardware Interfaces**:  
- The application is compatible with both **mobile devices** 📱 and **desktop devices** 💻, requiring input and output interfaces like **touchscreens** 👆, **keyboards** ⌨️, **mice** 🖱️, and **displays**.

**Software Interfaces**:  
- The system consumes **web services** 🌍 to fetch transport data, which is processed and displayed in the app's user interface for seamless interaction. 📱💻

**Communications Interfaces**:  
- The system requires **internet connectivity** 🌐 to access external data sources and public transportation services in real-time.

**Memory**:  
- The application should be efficient with **memory usage** 🧠, storing only essential data locally, such as **user settings** ⚙️ or **previously searched routes** 🗺️, to optimize performance.

**Operations**:  
- The system should perform **fast real-time queries** ⚡ to the databases, displaying relevant routes without delays, especially when users search for information. 🔍🕐

**Site Adaptation Requirements**:  
- The application must be adaptable to different devices, ensuring it works seamlessly on **mobile** 📱, **tablet** 📲, and **desktop** 💻 devices. The layout and design should adjust automatically to each device's screen size for a consistent user experience. 🖥️

**Mockups**: [Mockups.pdf](https://github.com/user-attachments/files/25328258/Mockups.pdf)

---

### Summary 📋:
This section outlines the relationship of the **bus route system** 🚌 to other products and the necessary interfaces it requires to function within the larger system of Medellín's public transportation network 🚍. The system operates efficiently, providing **real-time data** 🌍 through simple and **user-friendly interfaces** 👩‍💻, optimized for a variety of devices 📱💻.

---
## 1.2 Product Functions 🛠️

The **Bus Route System** will have several key functionalities to ensure an intuitive and efficient user experience. Below are the main features:

1. **Route Search** 🔍: Users can input their starting point and destination to get the available bus routes that best fit their needs.

2. **Interactive Maps** 🗺️: The system will display a real-time map with bus routes, showing the user's current location and nearby bus stops.

3. **Alternative Route Suggestions** 🚗: The system will suggest alternative routes, showing the fastest options or those with fewer transfers.

4. **Results Screen** 📊: After performing a search, all available routes will be displayed, with detailed information about stops, travel duration, and possible transfers.

5. **User Interaction** 👩‍💻: The system will allow users to interact easily with the interface using buttons, dropdown menus, and sliders.

6. **User Profile** 👤: Users will be able to create an account, save their route preferences, and access a history of past searches.

7. **Mobile and Desktop Compatibility** 📱💻: The application will work seamlessly on mobile phones, tablets, and desktop computers.

---
## 1.3 User Characteristics 🧑‍💻

The **Bus Route System** is designed to be used by **everyone**, regardless of educational level, experience, or disability. Below are the general characteristics of the intended user groups for the application:

1. **Educational Level** 🎓:  
   Users may have various educational backgrounds, ranging from university students to individuals with basic education or no formal education. The interface should be clear, simple, and accessible to users with different levels of understanding.

2. **Previous Experience** 💻:  
   Users may have **different levels of experience with mobile and web applications**. Many will be **EAFIT students** and other people from Medellín, some with limited experience in technology. Therefore, the app must be **intuitive and easy to use** for all types of users.

3. **Disabilities** ♿:  
   The application is designed to be accessible to most users, including those with **hearing or mobility impairments**. Features like **alternative text** and **subtitles** should be included for accessibility. However, **blind users** may face difficulties using the app, as it does not currently support screen reading functionality or navigation specifically designed for blind users.

4. **Technical Expertise** 🛠️:  
   The system is intended for users who do not require **advanced technical knowledge**. The interface should be designed so that anyone can use it without prior experience with apps or public transport systems.

---

## 1.4 Limitations ⚠️

The **Bus Route System** will be subject to several **technical** and **regulatory limitations** that could affect the design and functionality of the application. Below are some key limitations:

1. **Regulatory Policies** 📜:
   - The system must comply with local **transportation regulations** in Medellín, including access to and use of data provided by the public transportation system.

2. **Hardware Limitations** 🖥️:
   - The system must be compatible with commonly used **mobile** and **desktop devices**. Older hardware devices may have limitations that affect the app’s smooth performance, especially on devices with limited resources.

3. **Interfaces with Other Applications** 🔗:
   - The application must **integrate with other transportation systems** in Medellín, such as the route and stop databases. However, the availability of **public APIs** or compatibility with certain systems may pose a **challenge**.

4. **Parallel Operation** ⚙️:
   - The system must handle **parallel operations** (such as multiple route searches simultaneously), which may require **optimization** to ensure the system remains efficient under load.

5. **Control Functions** 🛠️:
   - The system must ensure that the **information provided is accurate** in real-time. However, real-time **data updates** for bus routes may depend on external factors, such as database updates.

6. **Signal Handshake Protocols** 🔄:
   - Communication between the **app and external databases** must use **reliable communication protocols**, such as **XON-XOFF** or **ACK-NACK**, to ensure data transfer reliability.

7. **Quality Requirements** 🏅:
   - The system must be **reliable** and provide a **good user experience**. Technical failures, such as **communication disruptions** or lack of updated data, may affect service quality.

8. **Criticality of the Application** ⚡:
   - The application is **critical** for users who rely on public transport. Any failure could create confusion or delays, negatively impacting user trust.

9. **Safety and Security Considerations** 🔐:
   - The system must comply with **security standards** to protect user data, especially personal and location information.

10. **Physical/Mental Considerations** 💡:
   - The application must be **accessible** to **people with disabilities**, such as **hearing or mobility impairments**, but **blind users** may struggle to use the app due to the lack of integration with assistive technologies like **screen readers**.

---

## 2. References:

 This section explains why we are making this system and the information we used to plan it.


 1) Target Group and Needs

Based on our research and the **Product Vision Board**, we identified the following:
* **User Profile**: The application is aimed at **Universidad EAFIT students**, visitors, and people who are not familiar with Medellin's geography
* **Main Problems**: Users face a lack of clear information about which transportation modes to use (buses, metro, or cable cars) and how to combine them.
* **App Usage**: It is designed for users who need clear and reliable guidance to travel between **Universidad EAFIT** and important locations like hospitals and tourist attractions.

 2) Background Information

This project is an informative and interactive mobile application that allows users to plan public transportation routes.
* **Architecture**: The system uses a **Web/Backend Server** to manage business logic and route planning, connected via **HTTPS**.
* **Data Integration**: We use a **Database Server** containing specific data on Medellin's public transport, including key locations and routes.
* **Technical Foundation**: The logic is supported by a structured data model that includes entities like **Bus_Route**, **Stop_Schedule**, and **Bus_Fare** to manage costs and times.

3) Problems to Solve

The system wants to fix these specific problems:
* **Travel-related Stress**: It aims to reduce the confusion and stress many people face when using the public transportation system.
* **Uncertainty in Planning**: It solves the lack of step-by-step guidance, including walking times and transfer numbers between different modes.
* **Time Management**: Users currently cannot easily estimate how long each journey may take; the app optimizes their time by providing estimated travel durations.

PROYECTS SIMILAR TO OURS: 

[Análisis, diseño e implementación de una aplicación web para la consulta y visualización de los medios de transporte del municipio de Madrid](https://ruc.udc.es/entities/publication/e557e0a0-67f7-4d86-ba79-fe8e254a21b3)

[DESARROLLO DE UN SISTEMA WEB CON TECNOLOGÍA DE MAPEO Y GEOLOCALIZACIÓN EN TIEMPO REAL PARA LA GESTIÓN DE RUTAS DE TRANSPORTE URBANO EN SANTA ELENA, A TRAVÉS DEL PROCESAMIENTO Y ANÁLISIS DE DATOS](https://repositorio.upse.edu.ec/server/api/core/bitstreams/6fd4cfbb-e640-4de8-b92b-ae34127cba76/content)


--- 

## 3. Specific Requirements:

### 3.1 Functions:
**FR-01** 
The system shall allow users to select Universidad EAFIT as either the origin or destination of a trip.

**FR-02**
The system shall allow users to select a destination or origin from a list of key locations in Medellín.

**FR-03**
The system shall allow users to enter a custom starting point or destination.

**FR-04**
The system shall generate available public transportation routes between the selected origin and destination.

**FR-05**
The system shall display step-by-step route instructions for each generated route.

**FR-06**
The system shall indicate the required transportation modes (metro, bus, cable car, etc.) for each route.

**FR-07**
The system shall display transfer points and stations for each route.

**FR-08**
The system shall calculate and display the estimated total travel time.

**FR-09**
The system shall calculate and display estimated walking time to and from stations or stops.

**FR-10**
The system shall calculate and display the estimated transportation cost of each route.

**FR-11**
The system shall allow users to compare multiple route options.

**FR-12**
The system shall allow users to select and view detailed information for a specific route.

**FR-13**
The system shall display a visual representation of the route on a map.

**FR-14**
The system shall provide clear identification of starting and ending points on the map.

**FR-15**
The system shall allow users to filter routes based on criteria such as shortest time or lowest cost.

**FR-16**
The system shall notify users if no routes are available between the selected locations.

**FR-17**
The system shall allow users to update or modify their selected origin and destination.

**FR-18**
The system shall provide route information in an organized and easy-to-read format.

**FR-19**
The system shall store and retrieve frequently searched routes.

**FR-20**
The system shall allow users to access the system through a web interface.


---
### 3.2 Usability Requirements 🧑‍💻:
The Bus Route System shall satisfy the following usability requirements to ensure measurable effectiveness, efficiency, and user satisfaction in the context of urban mobility to and from Universidad EAFIT.


**UR01 – Route Search Effectiveness 🎯:**
The system shall enable at least 90% of first-time users to obtain a valid route between Universidad EAFIT and any location in Medellín on their first attempt without external assistance.  
A valid route shall include origin, destination, estimated travel time, and trip sections.  
**Verification:** Usability testing with representative users.


**UR02 – Route Search Response Time ⚡:**  
The system shall display route search results in less than 3 seconds in at least 95% of queries under normal network conditions.  
**Verification:** Performance testing and response time monitoring.


**UR03 – Route Search Interaction Efficiency 🖱️:** 
The system shall allow users to complete a standard route search in no more than 5 main user interactions.  
**Verification:** Interaction flow analysis and controlled usability testing.


**UR04 – User Satisfaction Level 😊:**  
The system shall achieve a minimum average user satisfaction rating of 4.0 on a 5-point scale after task completion.  
**Verification:** Post-task user satisfaction surveys.


**UR05 – Error Message Clarity 🛑:**
The system shall display a clear and understandable error message in 100% of invalid input cases during route searches.  
**Verification:** Controlled usability testing with predefined invalid input scenarios.


**UR06 – Error Recovery Time ⏱️:**  
The system shall allow users to correct invalid input and successfully complete the route search within 30 seconds in at least 90% of error scenarios.  
**Verification:** Controlled usability testing with timed error correction scenarios.


---
### 3.3 Logical Database Requirements 🗄️:
The Bus Route System shall define the following logical database requirements to ensure data consistency, integrity, availability, and controlled access.

**DBR01 – Route Data Storage 🚌**  
The system shall store route information including route ID, route name, estimated travel time, and route segments.  
**Frequency of use:** High.  
**Verification:** Database schema validation and functional testing.


**DBR02 – Stop-Route Relationship 📍**  
The system shall store bus stop information including stop ID, stop name, and geographic coordinates, and shall support a many-to-many relationship between routes and stops.  
**Frequency of use:** High.  
**Verification:** Entity-relationship model validation and query testing.


**DBR03 – User Email Uniqueness 👤**  
The system shall enforce uniqueness of the institutional email attribute for each registered user.  
**Frequency of use:** Medium.  
**Verification:** Database constraint testing.


**DBR04 – Search History Retention 🔎**  
The system shall retain user search history records, including origin, destination, date, and time, for a minimum period of 6 months.  
**Frequency of use:** Medium to High.  
**Verification:** Data retention policy validation.


**DBR05 – Referential Integrity Enforcement 🔐**  
The system shall enforce referential integrity between related route, stop, and user records in the database.  
**Verification:** Integrity constraint testing.


**DBR06 – Role-Based Access Control 🔒**  
The system shall restrict modification of route and stop data to authorized administrator roles and allow read-only access to regular users.  
**Verification:** Role-permission testing.

---

### 3.4 Constraints:

**1.**

  **Infrastructure and Resource Constraints (Project Limitations)**

Given that this project is developed within an academic environment, the solution's architecture is contingent upon the availability of free-to-use resources.

**Utilization of Free Tiers:**
- The system must be designed to operate within the limits of free-tier cloud services (e.g., AWS, Azure, or Google Cloud) and deployment platforms.

**Educational and Open Source Tools:**
- Priority will be given to open-source software and educational licenses (such as GitHub Student Developer Pack and JetBrains Academic) for version control and the development environment.

**Limited Scalability:**
- The design must optimize memory and processing consumption, as free servers typically impose restricted compute quotas that could impact performance during high user concurrency.

**2.**

 **Legal and Regulatory Compliance (Regulatory Requirements)**

 The system must integrate with the current legal framework in Colombian territory to guarantee the security of user information.


**Personal Data Protection Law (Statutory Law 1581 of 2012):**
- The platform must implement explicit authorization mechanisms for the processing of personal data from the first point of contact on the web interface.


**Principles of Truthfulness and Purpose:** 
- All collected information (such as emailUser or nameUser) must be used exclusively for the mobility information purposes declared in the product vision.


**Mandatory Security Protocols:**
- To protect the integrity of data in transit, it is imperative that all communication between the client and the server be conducted exclusively via the encrypted HTTPS protocol.

--- 
## 4. 📹 **Video :**  
Este video ofrece una explicación clara y visual sobre el proyecto.  
Ideal para profundizar, entender mejor y ver ejemplos en acción.

🔗 [Ver video en YouTube](https://www.youtube.com/watch?v=-M0Xe2S0Uyc)


## 5. Project Management

**Weekly01:**
[WeeklyPI01.pdf](https://github.com/user-attachments/files/25470205/WeeklyPI01.pdf)
