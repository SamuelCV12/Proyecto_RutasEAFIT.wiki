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

## 2. References

## 3. Specific Requirements

### 3.1 Functions

---
### 3.2 Usability Requirements 🧑‍💻:
The Bus Route System must ensure quality in use by defining measurable criteria of effectiveness, efficiency, and user satisfaction within the context of urban mobility to and from Universidad EAFIT.

1. **Effectiveness in Route Search 🎯:** The system must allow users to successfully complete a route search between EAFIT University and any location in Medellín without external assistance. At least 90% of first-time users must obtain a valid route on their first attempt. A valid route must include origin, destination, estimated travel time, and trip sections.  
**Measurement:** Usability testing with representative users.

2. **Efficiency in Response Time ⚡:** The system must display route search results quickly. Results must be shown in less than 3 seconds in 95% of queries under normal network conditions. A visual loading indicator must be displayed while processing the request.  
**Measurement:** Performance testing and response time monitoring.

3. **Efficiency in User Interaction 🖱️:** The route search process must require a minimal number of steps. A standard route search must be completed in no more than 5 main interactions. The interface must not require advanced technical knowledge.  
**Measurement:** Interaction flow analysis and user testing.

4. **User Satisfaction Level 😊:** The system must provide a clear and trustworthy user experience. At least 85% of users must rate the application 4 or higher on a 5-point scale after using it. Users must perceive the route information as clear and useful.  
**Measurement:** Post-task user satisfaction surveys.

5. **Error Prevention and Recovery 🛑:** The system must facilitate quick correction of user input errors. In 100% of invalid input cases, the system must display a clear and understandable error message. Users must be able to correct the error and complete the search in less than 30 seconds.  
**Measurement:** Controlled usability testing with predefined error scenarios.

---
### 3.3 Logical Database Requirements 🗄️:
The Bus Route System must define the logical requirements for all information stored in the database, ensuring data consistency, integrity, availability, and proper access control to support urban mobility to and from Universidad EAFIT.

1. **Route Information Management 🚌:** The system must store detailed information about public transport routes, including route ID, route name, associated stops, estimated travel time, and route segments. This information must support the route search functionality.  
Frequency of use: High (used in every route search query).  
Measurement: Database structure validation and functional testing.

2. **Bus Stop and Location Management 📍:** The system must store bus stop data including unique stop ID, name, geographic coordinates, and associated routes. A route may include multiple stops, and a stop may belong to multiple routes (many-to-many relationship).  
Frequency of use: High (each time a route is calculated).  
Measurement: Entity-relationship model validation and query testing.

3. **User Data Management 👤:** The system must store registered user information including unique user ID, institutional email, and saved route preferences. The email field must be unique for each user.  
Frequency of use: Medium (during login and saved route access).  
Integrity constraint: Unique constraint on email attribute.  
Measurement: Database constraint testing.

4. **Search History Records 🔎:** The system must store user search history including origin, destination, date, and time of query for system improvement and usage analysis.  
Frequency of use: Medium to High.  
Data retention requirement: Search history data must be retained for a minimum period of 6 months.  
Measurement: Data retention policy verification.

5. **Data Integrity and Access Control 🔐:** The database must enforce referential integrity between routes, stops, and users. The system must prevent deletion of routes or stops if related records exist without prior update. Only administrators may modify route and stop data, while regular users may only perform read operations.  
Accessing capabilities: Role-based access control must be implemented.  
Measurement: Role-permission testing and integrity validation.

---
### 3.4 Constraints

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


***
--- 
## 4. Video

## 5. Project Management
