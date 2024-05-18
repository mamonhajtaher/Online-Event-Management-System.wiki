# Table of Content
1. [Introduction](#Introduction)
1. [System Architecture](#System-Architecture)
1. [Design Patterns and Principles](#Design-Patterns-and-Principles)
1. [Data Design](#Data-Design)
1. [User Interface Design](#User-Interface-Design)
1. [Dependencies](#Dependencies)

# Introduction
### Purpose
This software design document describes the architecture and the design of the application, "EventHub"; including all the application's pages and navigation between them. 
### Scope
"EventHub" is an application that is designed to facilitate planning, execution, and monitoring of events entirely online. Its scope includes a wide range of event organizers to create and manage various types of events, as well as attendees to easily join these events and give feedback about them. This online management system's primary goals are enhance the efficiency of event planning and management processes. Ensure accessibility for both event organizers and attendees. 



# System Architecture
 ### Overview
In this application, the layered architecture pattern is used by dividing the whole system into subsystems. The presentation subsystem, the business logic subsystem, and the integration subsystem. The presentation subsystem contains the UI in general; either the Admin or the Attendee UI and their views, as well as the controllers for them to communicate with other subsystems. In the business logic subsystem, all the authentication and authorization of the admins is implemented. Never forget the integration subsystem where the various APIs are connected. Such as the calendar API, the payment gateway API, analytics and reports API, and the file storage API.

![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/component%20diagram.drawio.png)

### Components
![Class Diagram](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/eventHub%20classDiagram.png)

### Interactions
**The admin signs in with their email and password, and the system displays if the sign up is successful (Sign In use case).**
**The admin shall then be able to create an event with its information and publish it to all users, and the system displays event card for the user to join (Create Event use case).**
**The attendee shall be able to join the event displayed in the home screen by inserting their personal information. Then the system displays the ticket information (Join Event use case).**
<br><br>
![SSD](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/SSD.jpg)

# Design Patterns and Principles
### Design Patterns
Layered Architecture Pattern.
The Layered Architecture pattern is a commonly used design pattern in mobile application development as well as in many other types of software projects. It helps to organize the codebase into distinct layers, each responsible for a specific aspect of the application's functionality.

**1. Presentation Layer (UI):**
* This layer is responsible for presenting the user interface to the users.
* This layer will include user interface management like authentication and authorization.
* The presentation layer interacts with the user and sends user actions to the business logic layer for processing.

**2.  Business Logic Layer (Application Layer):**
* This layer contains the business logic and rules of the application.
* It processes user input from the presentation layer, performs computations, and interacts with the data layer to retrieve or modify data.
* In mobile applications, this layer often includes model/view/controller (in MVC architecture).

**3.  Data Access Layer:**
* This layer is responsible for interacting with the data sources, such as databases, web services, or local storage.
* It handles data retrieval, storage, and manipulation operations.
* In mobile development, this layer includes repositories or data access objects (DAOs).

### Principles
Design principles are fundamental guidelines that help in designing systems that are scalable, maintainable, and robust. In this application, SOLID principles are used. 

**1. SRP (Single Responsibility Principle):**
* A module should be responsible to one and only one actor.
* **Change Management:** Classes or modules with multiple responsibilities are more likely to undergo changes for various reasons. With SRP, each class or module is focused on a single responsibility, reducing the impact of changes. When a change is needed, it only affects the class or module responsible for that particular aspect of functionality, minimizing the risk of unintended side effects.
* **Collaboration:** When classes or modules adhere to SRP, it becomes easier for multiple developers to collaborate on the same codebase. Each class or module is focused on a specific aspect of functionality, reducing the likelihood of conflicts or misunderstandings among team members.
* **Reusability:** Classes or modules with a single responsibility are more likely to be reusable in different contexts. They encapsulate a specific behavior or functionality, making them easier to incorporate into other parts of the system without introducing unnecessary coupling.

**2. Open/Closed Principle (OCP):**
* Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification. In other words, you should be able to add new features to the system without modifying existing code. For example, the system should be designed to easily incorporate new types of events, payment gateways, or communication channels.

* **Maintainability:**
Code that follows OCP tends to be more maintainable because it is less likely to require extensive changes when new features are introduced. By designing systems to be open for extension but closed for modification, developers can isolate changes to specific areas of the codebase, making it easier to understand and maintain over time.

* **Code Reusability:**
OCP encourages the creation of reusable components and abstractions that can be extended and reused in different contexts. By designing systems with extensibility in mind, developers can create modules and classes that are more adaptable and reusable, leading to more efficient development and reduced duplication of effort.

**3. Liskov Substitution Principle (LSP):**
* Objects of a superclass should be replaceable with objects of a subclass without affecting the correctness of the program. In the context of event management, this means that any subclass representing a specific type of event should be able to replace the superclass (e.g., generic event) without causing errors or unexpected behavior.

* **Correctness and Consistency:** One of the primary problems addressed by LSP is ensuring that subclasses can be substituted for their base classes without altering the correctness of the program. Without adhering to LSP, subclasses may behave in unexpected ways or violate the contracts established by their base classes, leading to incorrect behavior and inconsistencies in the system. LSP ensures that subclasses adhere to the same behavior and constraints as their base classes, promoting correctness and consistency in the system.

* **Flexibility and Extensibility:** LSP promotes flexibility and extensibility by allowing new subclasses to be added to the system without modifying existing code. Subclasses can introduce new functionality or behavior while still adhering to the contracts established by their base classes, making it easier to adapt the system to changing requirements and business needs.

* **Maintainability:** Code that adheres to LSP tends to be more maintainable because it reduces the likelihood of unexpected behavior when modifying or extending existing classes. By ensuring that subclasses can be used interchangeably with their base classes, developers can make changes to the system with confidence, knowing that the behavior of existing code will not be affected.
has context menu

**4. Interface Segregation Principle (ISP):**
* Clients should not be forced to depend on interfaces they do not use. This principle is especially relevant when designing APIs for the event management system. Interfaces should be granular and focused on specific functionalities, allowing clients to use only what they need without unnecessary dependencies.
* **Code Reusability:** ISP promotes code reusability by allowing interfaces to be more granular and focused on specific functionalities. This makes it easier to reuse interfaces in different contexts without introducing unnecessary dependencies or coupling. By adhering to ISP, developers can create interfaces that are more reusable and adaptable to different scenarios, leading to more efficient development and reduced duplication of effort.
* **Enhanced Testability:** Interfaces that adhere to ISP are easier to test because they are focused on specific functionalities and have fewer dependencies. This makes it easier to write test cases for individual components and ensures that the behavior of the system remains consistent and predictable under different conditions.
has context menu





# Data Design
### Entity Relation Diagram
![ERD](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/er%20Diagram.png)




# User Interface Design
### Wireframes
![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/wireframe1.jpeg) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/wireframe2.jpeg)

### Navigation
![Navigation](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Site%20Map.png)

### UI Components
![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Splash%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Splash%20Screen-1.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Home%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Search%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Notification%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Event%20Description%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Join%20Event%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Join%20Event%20Screen-1.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Join%20Event%20Screen-2.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/User%20Settings%20Guest%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Sign%20In%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Sign%20up%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Sign%20up%20Screen%20Info.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/CreateEvent%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/CreatEvent%20Screen-1.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/User%20Settings%20Admin%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Insight%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Event%20Description%20Insight%20Screen%20with%20Delete.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Admin%20Search%20Screen.png) ![](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Admin%20Notification%20Screen.png) 

### Figma File Link
You can run this prototype by clicking on the link given: [EventHub](https://www.figma.com/file/CXagXw9H7v6mnaiTMxITU2/Project-Prototype?type=design&node-id=0%3A1&mode=design&t=Gty7POzL9MZu3dXD-1)


# Dependencies
### External Libraries
1. **React Native:** Developed by Facebook, React Native allows you to build mobile applications using JavaScript and React. It provides a way to create cross-platform apps with a single codebase, while still allowing for native performance and access to device features.

### Services
1. **Firebase SDK:**
Firebase provides a comprehensive set of tools for building mobile applications, including authentication, real-time database, cloud storage, and cloud messaging. It's particularly useful for features like user authentication, data synchronization, and push notifications.
1. **Google Calendar API:**
The Google Calendar API allows you to access and manipulate users' calendar data programmatically. Integrating the Google Calendar API allows users to add event details directly to their Google Calendar from your mobile application.
1. **ZXing (Zebra Crossing) Barcode Scanner:**
ZXing is a popular open-source library for scanning and decoding barcodes and QR codes. Integrating the ZXing Barcode Scanner allows users to easily check-in to events by scanning tickets or QR codes with their mobile devices, improving the event check-in process.
1. **Braintree SDK:**
Braintree, a subsidiary of PayPal, offers a payment processing SDK for mobile applications. Integrating the Braintree SDK allows you to accept a variety of payment methods, including credit/debit cards, PayPal, and more, for event ticketing, merchandise sales, or donations.