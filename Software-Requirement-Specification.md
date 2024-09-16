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
The audience for this document includes developers, testers, business analysts, project managers, system architects, and institutional stakeholders.

### 1.3 Intended Use <a name="intended-use"></a>
This document is intended for use by developers for system design, testers for validation, and project managers to track milestones.

### 1.4 Product Scope <a name="product-scope"></a>
The Academia system provides tools for managing course and exam schedules, tracking performance, and facilitating communication between faculty and administrative members.

### 1.5 Risk Definition <a name="risk-definition"></a>
Key risks include data security, authentication, scalability, usability, and compatibility issues.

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

### 2.2 User Needs <a name="user-needs"></a>
#### 2.2.1 Superadmin Needs <a name="superadmin-needs"></a>
- Needs a user-friendly interface for managing user permissions and tracking security.

#### 2.2.2 Department Chairman Needs <a name="department-chairman-needs"></a>
- Requires tools to assign exam committees, monitor semester progress, and evaluate teachers.

#### 2.2.3 Exam Committee Needs <a name="exam-committee-needs"></a>
- Needs functionality for assigning teachers to courses and managing academic calendars.

#### 2.2.4 Course Teacher Needs <a name="course-teacher-needs"></a>
- Needs tools for managing course schedules and tracking their own academic performance.

### 2.3 Operating Environment <a name="operating-environment"></a>
- The system must support major web browsers, operate on Linux, Windows, macOS, and mobile OS, and ensure secure data handling.

### 2.4 Constraints <a name="constraints"></a>
- Users must have basic digital literacy. The system must be optimized for performance and easy to maintain.

### 2.5 Assumptions <a name="assumptions"></a>
- The system will integrate with existing institutional systems and handle peak usage without performance degradation.

---

## 3. Requirements <a name="requirements"></a>
### 3.1 Functional Requirements <a name="functional-requirements"></a>
1. Assign exam committees, track semester progress, and monitor teacher performance.
2. Teachers will manage course schedules, track class progress, and generate AI-driven performance reports.

### 3.2 Non-Functional Requirements <a name="non-functional-requirements"></a>
#### 3.2.1 Performance Requirements <a name="performance-requirements"></a>
- The system must support at least 100 concurrent users and generate reports within 5 seconds.

#### 3.2.2 Safety Requirements <a name="safety-requirements"></a>
- Ensures data accuracy, consistency, and protection during operations.

#### 3.2.3 Security Requirements <a name="security-requirements"></a>
- Secures data with encryption and enforces user access control.

#### 3.2.4 Software Quality Attributes <a name="software-quality-attributes"></a>
- The system must guarantee 99.9% uptime, be user-friendly, maintainable, and portable across platforms.

