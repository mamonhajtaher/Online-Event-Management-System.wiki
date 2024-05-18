# Table of Content
1. [Introduction](#Introduction)
1. [Functional Requirements](#Functional-Requirements)
1. [Quality Attributes](#Quality-Attributes)
1. [Constraints](#Constraints)
1. [Actors and Roles](#Actors-and-Roles)
1. [Assumptions](#Assumptions)
1. [Use Case Diagram](#Use-Case-Diagram)
1. [Use Case Description](#Use-Case-Description)
1. [Context Diagram](#Context-Diagram)

# Introduction
In today's fast-paced world, organizing and managing events efficiently is crucial for success. Whether it's a corporate conference, a music festival, or a community gathering, the complex details involved in planning and executing events can be overwhelming without the right tools. Metallica, a music band, had difficulties in organizing their latest music concerts. This is where online event management systems step in, restructuring the way events are planned, organized, and executed. As well as reaching a wide range of audience who wants to attend the concert. 


# Functional Requirements
1. The admin shall be able to create an account with their personal information. 
1. The admin shall be able to login to the system.
1. The admin shall be able to edit their profile information.
1. The admin shall be able to create an event and state its description.
1. the admin shall be able to delete an event.
1. The system shall display all events and their description to all users. 
1. The attendee shall be able to anonymously join the events created by the admin. <br>
   6.1 The attendee shall be able to fill their information in the event form. <br>
   6.2 The system shall provide the attendee a soft copy of the event ticket.
1. The attendee shall be able to contact the admin for any questions related to the event.
1. The system shall notify all users about newly added events and keep them updated.
1. The system shall give insights to the admin about the event they created. 
1. The user shall be able to search for the published events.
1. The system shall allow an attendee to become an admin by creating an event.
1. The admin shall be able to sign out of the application.


# Quality Attributes
1. All images shall have High-quality with optimized loading times for a seamless user experience. 
1. The application shall have an intuitive navigation for easy exploration of the events and their description.
1. The application shall ensure accessibility features for users with disabilities, such as alternative text for images and keyboard navigation.
1. The application shall have reliable database that provides accurate and consistent data storage and retrieval, ensuring that data integrity is maintained even under high loads and concurrent access.
1. The application shall be highly available with minimum down time mechanisms for failover and disaster recovery to ensure continuous access to data. 
1. The application shall be compatible with existing systems and tools, allowing seamless integration with applications and data analysis tools.
1. The application shall have robust security measures in place to protect sensitive data from unauthorized access, ensuring confidentiality integrity and availability of data.
1. The application shall perform efficiently, with fast response time for queries and transactions.


# Constraints
1. Event costs should be kept within a specified budget.
1. The application is constrained by its reliance on stable internet connectivity for optimal access and functionality that might impact event operations and attendee experience.


# Actors and Roles
* Metallica (Admin): A metal/rock band looking to advertise their concerts/events to reach a wide range of audience.
* Audience (Attendee): Individuals that are interested in joining a certain type of events.


# Assumptions
1. Events are created by the admins.
1. In order for the admins to create an event, they must have an account.
1. Attendees join the event during the registration period stated by the admins.


# Use Case Diagram

![Use Case Diagram ](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/Final%20UseCase.png)

# Use Case Description

|Use Case: |Create Event|
---|---
|ID: |1|
|Brief Description: |The system displays a form for the admin to create an event with necessary information.|
|Primary Actors: |Admin|
|Secondary Actors: |None|
|Preconditions: |1. The admin must have an active account. <br>2. The admin must be logged in to the system.|
|Postconditions: |1. The system displays the event to all users. <br>2. The system displays event insights to the admin.|
|Alternative Flows: |The attendee can create an event by signing up and becoming an admin.|
<br>

|Use Case: |Receive Insight|
---|---
|ID: |2|
|Brief Description: |The system displays a dashboard screen for the admin to check the information of the created event.|
|Primary Actors: |Admin|
|Secondary Actors: |None|
|Preconditions: |1. The admin must have an active account. <br>2. The admin must be logged in to the system. <br>3. The Event must be created.|
|Postconditions: |None|
|Alternative Flows: |None|
<br>

|Use Case: |Receive Notification|
---|---
|ID: |3|
|Brief Description: |The system notifies all users about newly added events, and keep them updated.|
|Primary Actors: |Users (Admins and Attendees)|
|Secondary Actors: |None|
|Preconditions: |1. An event must be created by an admin. <br>2. The attendee must join the event.|
|Postconditions: |None|
|Alternative Flows: |None|
<br>

|Use Case: |View Event|
---|---
|ID: |4|
|Brief Description: |The system displays event card with its information; event name, organizer, location, and time.|
|Primary Actors: |Users (Admins and Attendees)|
|Secondary Actors: |None|
|Preconditions: |1. An event must be created by an admin.|
|Postconditions: |1. The system displays event description to all users.|
|Alternative Flows: |None|
<br>

|Use Case: |Join Event|
---|---
|ID: |5|
|Brief Description: |The system allows attendees to fill up an event form and join it.|
|Primary Actors: |Attendee|
|Secondary Actors: |None|
|Preconditions: |1. An event must be created by an admin.|
|Postconditions: |1. The system shall allow the attendee to fill up their information.|
|Alternative Flows: |None|
<br>

|Use Case: |Provide Soft Copy Ticket|
---|---
|ID: |6|
|Brief Description: |The system provides the attendee a soft copy of the event ticket.|
|Primary Actors: |Attendee|
|Secondary Actors: |None|
|Preconditions: |1. An event must be created by an admin. <br>2. The attendee must be joined in the event.|
|Postconditions: |None|
|Alternative Flows: |None|





# Context Diagram
![context diagram](https://github.com/mamonhajtaher/Online-Event-Management-System/blob/main/ContextDiagram.drawio.png)

