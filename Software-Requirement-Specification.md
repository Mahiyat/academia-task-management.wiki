<!-- # Software Requirements Specification (SRS) for Academia: Class and Exam Tracking System

**Prepared by:**
- Mahiyat Tanzim (Roll: 361)
- Snigdha Rahman (Roll: 360)
- S.I.M. Adnan (Roll: 378)
- Taufiq Islam (Roll: 384)
- Md. Soad Anam (Roll: 385)
- Abrar Hameem (Roll: 398)

## Table of Contents
1. [Introduction](#introduction)
   - 1.1 [Purpose](#purpose)
   - 1.2 [Intended Audience](#intended-audience)
   - 1.3 [Intended Use](#intended-use)
   - 1.4 [Product Scope](#product-scope)
   - 1.5 [Risk Definition](#risk-definition)
2. [Overall Description](#overall-description)
   - 2.1 [User Classes and Characteristics](#user-classes-and-characteristics)
     - 2.1.1 [Superadmin](#superadmin)
     - 2.1.2 [Department Chairman](#department-chairman)
     - 2.1.3 [Exam Committee](#exam-committee)
     - 2.1.4 [Course Teacher](#course-teacher)
   - 2.2 [User Needs](#user-needs)
     - 2.2.1 [Superadmin](#superadmin-needs)
     - 2.2.2 [Department Chairman](#department-chairman-needs)
     - 2.2.3 [Exam Committee](#exam-committee-needs)
     - 2.2.4 [Course Teacher](#course-teacher-needs)
   - 2.3 [Operating Environment](#operating-environment)
   - 2.4 [Constraints](#constraints)
   - 2.5 [Assumptions](#assumptions)
3. [Requirements](#requirements)
   - 3.1 [Functional Requirements](#functional-requirements)
   - 3.2 [Non-Functional Requirements](#non-functional-requirements)
     - 3.2.1 [Performance Requirements](#performance-requirements)
     - 3.2.2 [Safety Requirements](#safety-requirements)
     - 3.2.3 [Security Requirements](#security-requirements)
     - 3.2.4 [Software Quality Attributes](#software-quality-attributes)

--- -->

## 1. Introduction <a name="introduction"></a>
### 1.1 Purpose <a name="purpose"></a>
The purpose of this Software Requirement Specification (SRS) document is to define the functional and non-functional requirements for the academic activity management system, named Academia. This system aims to streamline and manage the academic activities of a specific department of a university, by providing tools for class scheduling, performance tracking, course management, and exam committee assignments.

### 1.2 Intended Audience <a name="intended-audience"></a>
-  **Developers:** To fully understand the functional and non-functional requirements needed to build the system.
- **Testers:** To design detailed test cases and validation scenarios that will help create a bug-free and smooth user experience.
- **Business Analysts:** To ensure that the system requirements align with the business goals and user needs.
- **Project Managers:** To manage the project’s scope, track progress, ensure team coordination and seamless feature integration so that development activities stay in line with institutional stakeholders’ requirements.
- **System Architects:** To design the system architecture based on the specified requirements
- **Institutional Stakeholders:** To verify that the SRS accurately reflects the needs of the Department and teachers, ensuring that the system will meet their expectations.


### 1.3 Intended Use <a name="intended-use"></a>
- Developers will use the SRS to guide the design and implementation of the system’s features, ensuring
that the Class and Exam Tracking System meets all specified functional and non-functional requirements
- Testers will use the SRS to create test cases and validation scenarios, ensuring that the system functions
as intended and meets the quality standards.
- Project Managers will use the SRS to track project milestones, monitor progress, and ensure that the
development aligns with stakeholder expectations.

- System Architects will refer to the SRS to design the system architecture in a way that supports the
required functionalities and performance criteria.
- Institutional Stakeholders, such as department administrators or IT consultants, will review the SRS to
confirm that it accurately reflects the needs of the department and teachers, ensuring that the system
will meet their expectations.

### 1.4 Product Scope <a name="product-scope"></a>
This web application will provide:
- **Course and Exam Management:** Scheduling, monitoring, and evaluating academic activities.

- **Performance Tracking:** Detailed tracking of class progress and teaching performance.
- **Communication and Notification System**: Facilitating communication between teachers, exam
committees, and department chairs.

### 1.5 Risk Definition <a name="risk-definition"></a>
- **Data Security and Privacy:** This system would likely handle sensitive information, including personal
data of students and faculty and records of academic misconduct. If not properly secured, this data could
be exposed to unauthorized access or breaches.
- **User Authentication and Access Control:** Unauthorized access to the system could lead to data
tampering, academic fraud, or data theft.
- **Inaccurate or Incomplete Data:** Inaccurate data entry or incomplete records could lead to incorrect
decisions, potentially harming the academic integrity of the institution.
- **Ethical Considerations:** The use of such a system could raise ethical concerns, particularly regarding
surveillance and the handling of sensitive academic data.
- **Scalability and Performance Issues:** As the number of users and the volume of data grows, the
system might experience performance issues or fail to scale effectively.
- **Usability Issues:** If the system is not user-friendly, it may lead to frustration and errors, decreasing
overall productivity.
- **Growth Challenges:** As the department grows, the system may struggle to scale up, leading to performance issues.
- **Support and Updates:** Inadequate vendor support or delayed updates could affect the system’s performance and security.
- **Compatibility Issues:** Integrating the AAMS with existing systems, such as Department Management
system might present technical challenges.
- **Downtime & Data Loss:** If the system experiences frequent downtimes or crashes, it can disrupt
academic activities, affecting both students and staff and poor backup procedures could lead to loss of
important academic data due to system failures or human error.

---

## 2. Overall Description <a name="overall-description"></a>
### 2.1 User Classes and Characteristics <a name="user-classes-and-characteristics"></a>
#### 2.1.1 Superadmin <a name="superadmin"></a>
* Characteristics
    * A member related to the department
    * Can be either a teacher, current student, or alumni of the department
* Roles
    * Manages access control
    * Manages user permission
- **Characteristics**
  - A member related to the department
  - Can be either a teacher, current student, or alumni of the department
- **Roles**
  - Manages access control
  - Manage user permission

#### 2.1.2 Department Chairman <a name="department-chairman"></a>
* Characteristics
    * Primary spokesperson for department faculty, staff, and students
    * Represents the central administration to department members
    * Implements university policies and directives in the department
    * Gets changed after three years
* Roles
    * Oversees all semester progress
    * Assigns exam committees and monitors them
    * Tracks the performance of teachers
#### 2.1.2 Department Chairman <a name="department-chairman"></a>
- **Characteristics**
  - Primary spokesperson for department faculty, staff, and students
  - Represents the central administration to department members
  - Implements university policies and directives in the department
  - Gets changed after three years
- **Roles**
  - Oversees all semester progress
  - Assigns exam committees and monitors them
  - Tracks the performance of teachers

#### 2.1.3 Exam Committee <a name="exam-committee"></a>
* Characteristics
    * Consists of three members, one of them being assigned the exam committee chairman
    * Carries out examinations in smooth manner 
    * Keeps the record of each and every issue related to the examination
    * Gets changed after a year
* Roles
    * Assigns course teachers
    * Monitors the progress of courses under the semester
    * Uploads the academic calendar to the system
- **Characteristics**
  - Consists of three members, one of them being assigned the exam committee chairman
  - Carries out examinations in smooth manner
  - Keeps the record of each and every issue related to the examination
  - Gets changed after a year

- **Roles**
  - Assigns course teachers
  - Monitors the progress of courses under the semester
  - Uploads the academic calendar to the system

#### 2.1.4 Course Teacher <a name="course-teacher"></a>
* Characteristics
    * Has expertise in the assigned courses
    * Teaches the students
    * Takes exams and evaluates students' performance
    * Manages classroom
    * Completes the course within the given time
    * Retires after the age of 65
* Roles
    * Plans activities like taking classes and tutorials as per course schedule and academic calendar
    * Tracks own academic performance
    * Reports issues
- **Characteristics**
  - Has expertise in the assigned courses
  - Teaches the students
  - Takes exams and evaluates students’ performance
  - Manages classroom
  - Completes the course within the given time
  - Retires after the age of 65
- **Roles**
  - Plans activities like taking classes and tutorials as per course schedule and academic calendar
  - Tracks own academic performance
  - Reports issues

### 2.2 User Needs <a name="user-needs"></a>
#### 2.2.1 Superadmin Needs <a name="superadmin-needs"></a>
- Needs an user-friendly interface for managing and adjusting user access and permissions.
- Needs a system for tracking changes and receiving alerts for potential security issues.

#### 2.2.2 Department Chairman Needs <a name="department-chairman-needs"></a>
- Needs a comprehensive dashboard to monitor and manage semester progress.
- Needs features to assign members to exam committees and oversee their activities.
- Needs features to evaluate and track faculty performance.

#### 2.2.3 Exam Committee Needs <a name="exam-committee-needs"></a>
- Needs functionality to assign course teachers to appropriate courses, based on their expertise and availability
- Needs features to monitor the progress of courses throughout the semester
- Needs a feature to upload and manage the academic calendar within the system

#### 2.2.4 Course Teacher Needs <a name="course-teacher-needs"></a>
- Needs tools to plan and manage class activities and tutorials according to the course schedule and
academic calendar
- Needs a system to track and evaluate their academic performance through visual graphs and analyzed
data.
-  Needs a platform to report any issues related to the course or classroom.

### 2.3 Operating Environment <a name="operating-environment"></a>
- Web Browser Compatibility
  - Supports recent versions of major browsers:
    - Google Chrome (Version 119.0 and above)
    - Mozilla Firefox ( Version 120.0 and above)
    - Microsoft Edge (Version 119.0 and above)
    - Brave(Version 1.64 and above)
    - Safari ( Version 17.1 (macOS) and above)
- Server Infrastructure:
  - Hosted on a secure web server.
  - Supports modern web technologies.

- Operating System
  - Linux (Ubuntu 22.04 LTS and above)
  - Windows (Windows 11 (23H2) and above)
  - macOS ( macOS Sonoma (14.0) and above)
  - Android (Version 11 and above)
  - iOS (Version 14 and above)

- Network and Security
  - Secured with firewalls, SSL/TLS(TLS 1.2 or TLS 1.3) encryption, and other security measures
- User Devices
  - Accessible from desktops, laptops, tablets, and smartphones.

### 2.4 Constraints <a name="constraints"></a>
- The users must have basic digital literacy skills and understanding of navigating web applications.
- The system must have adequate IT infrastructure for data storage and backups.
- The system should be optimized for quick load times and efficient processing, even under heavy loads.
- There should be adequate technical support available to resolve issues that users might face.
- The system should be easy to maintain and update, allowing for quick bug fixes and feature upgrades.

### 2.5 Assumptions <a name="assumptions"></a>
- The system will adhere to institutional academic regulations and policies.
- The department chairman and exam committee will provide accurate course and academic data.
- It will integrate with other institutional systems like Department Management Systems.
- The system will handle peak usage times, such as during registration periods or exam seasons, without
crashing.
- Data privacy and security will be maintained.

---

## 3. Requirements <a name="requirements"></a>
### 3.1 Functional Requirements <a name="functional-requirements"></a>
1. As a department chairman, I want to assign an exam committee for semesters, so that I can ensure proper faculty management for exam supervision.

    - Success:  
        - The department chairman is presented with an intuitive browser window displaying a list of faculty members.  
        - By simply clicking on the names of available teachers, the chairman can easily assemble the exam committee.  
        - Any teacher who is already assigned to another exam committee or is unavailable will have their name grayed out, ensuring there’s no confusion or double-booking.  
        - Once the selection is complete, a confirmation message appears, and all selected members are instantly notified with their exam duties.  

    - Failure:  
      Display message:
      - "Assignment failed – invalid user selected."
      - "Notification failed – please try again."
      - "System error – cannot assign committee at the moment."  
      <br>

2. As a department chairman, I want to view semester progress, so that I can monitor how courses are advancing throughout the academic term.
    - Success:
      -  The system displays the progress of active and running semesters using real-time, accurate
      data.
      -  Each semeter’s progress is represented as a percentage, visualized through intuitive progress
      bars (e.g., "Course A: 23% complete").
      -  The data is dynamically updated, ensuring the chairman always has the most up-to-date information.

    - Failure:   Display message -  
      - "Unable to load semester data."  
      - "Course data missing."  
      - "System error – Please try again later."  
      - "Some data are missing, please reload." in case of partial loading
      <br>




### 3.2 Non-Functional Requirements <a name="non-functional-requirements"></a>
#### 3.2.1 Performance Requirements <a name="performance-requirements"></a>
- The system must handle at least 100 concurrent users without significant performance loss.
- All system processes should execute within an acceptable time frame (e.g., reports, workflows generated
within 5 seconds).


#### 3.2.2 Safety Requirements <a name="safety-requirements"></a>
- The system must ensure that data is accurate and consistent, with mechanisms to prevent data corruption
or loss during operations such as backups, updates, and system failures. Transaction handling should
ensure that all changes are atomic, consistent, isolated, and durable (ACID properties).
- Adhere to relevant national regulations and university policies, including data protection and privacy
laws, to ensure compliance with institutional and legal requirements.

#### 3.2.3 Security Requirements <a name="security-requirements"></a>
- The system must ensure secure data transmission using encryption (e.g., SSL/TLS).
- User roles and access control must be implemented to restrict unauthorized data access.

#### 3.2.4 Software Quality Attributes <a name="software-quality-attributes"></a>
- Availability
  - **Up-time guarantee :** The system must guarantee 99.9% up-time, ensuring continuous availability,
  especially during critical academic periods (e.g., evaluations , academic meeting periods).
  - **Redundancy and Failover:** Implement redundancy in critical system components (e.g., database,
  application servers) to ensure failover in the event of hardware or software failures.
- Usability
  - **User-Friendly Interface:** The system should have an intuitive and consistent user interface that
  allows users to navigate the platform without needing extensive training. All core features should
  be accessible with minimal clicks.
  - **Responsiveness:** The system should be responsive and adaptable to various screen sizes and
  devices (e.g., desktops, tablets, smartphones), ensuring a seamless user experience across platforms.
- Maintainability
  - **Modular Architecture:** The system should follow a modular architecture to allow for easy updates and maintenance. Each module should be independent enough to be updated or fixed without
  affecting other parts of the system.
  - **Code Documentation:** The codebase must be well-documented to facilitate maintenance, debugging, and further development.
- Portability
  - **Cross-Platform Compatibility:** The system should be portable across different operating systems (e.g., Windows, macOS, Linux) without requiring significant modifications.


