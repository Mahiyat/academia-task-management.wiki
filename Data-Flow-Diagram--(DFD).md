# Data Flow Diagram (DFD)

## Authors
Mahiyat Tanzim, Snigdha Rahman, S.I.M. Adnan, Taufiq Islam, Md. Soad Anam, Abrar Hameem

## Description
![Data Flow Diagram Using Software Tool](resources/images/Academia.png)
<p style="text-align:center;">Figure: Data Flow Diagram Using Software Tool (Visual Paradigm)</p>

![Hand-drawn Data Flow Diagram](resources/images/academia-hand-drawn.jpg)
<p style="text-align:center;">Figure: Hand-drawn Data Flow Diagram</p>

Data Flow Diagrams (DFDs) are essential tools for understanding, designing, and optimizing the flow of data within a system. The above figures show the level 1 DFD using software tool and hand-drawn version respectively for the system Academia. This DFD provides a detailed overview of how the
system operates, showing the workflow of data through various processes
and entities. It highlights key functions like semester tracking, teacher performance assessment, course assignment, and task management through kanban boards, all while facilitating effective communication between involved stakeholders. The detailed description of the components and interactions in the diagram is given below:

### Key Components

1. **External Entities**
   - **Department Chairman**: Interacts with the system to manage and monitor processes related to exam committees, semester progress, and teacher performance.
   - **Exam Committee**: Involved in course assignments and communicating with the course teachers.
   - **Course Teacher**: Engages with the system to manage their classes, tutorials, kanban boards, and send messages.

2. **Processes**
   - **0. Assign Exam Committee**: This process involves the Department Chairman assigning exam committee members, with data flowing from the chairman to the system.
   - **1. Track Semester Progress**: The Department Chairman monitors all the semesters’ progress, and the Exam Committee monitors its respective semester’s progress, with semester data being tracked and stored.
   - **2. Track Teacher Performance**: This process tracks the performance of teachers, using teacher data provided by either the Department Chairman, Exam Committee, or the respective Course Teacher.
   - **3. Assign Course**: Courses are assigned by the Exam Committee, with course and teacher data interacting with this process.
   - **4. View Dashboard**: Allows the Course Teacher to view their personal dashboard, which includes various data related to their courses (e.g., class schedule, academic calendar, and upcoming events).
   - **5. View Class and Tutorial**: Provides the Course Teachers access to class and tutorial data, helping them manage their instructional tasks.
   - **6. Manage Kanban Board**: Allows Course Teachers to create and manage kanban boards for task management, involving kanban data and list creation.
   - **7. Send Message**: Facilitates communication between the Course Teacher and other entities, with message data being transferred.

3. **Data Source**
   - **Teacher Information File**: Stores data related to teacher details, performance, and assignments.
   - **Semester Information File**: Contains semester-specific data, including course lists and exam committee members.
   - **Course Information File**: Stores details of courses, including who is teaching them and their schedules.
   - **Kanban Information File**: Stores data related to kanban boards, including lists and task cards.
   - **List Information File**: Stores data about lists within the kanban boards, which are used for task categorization.
   - **Card Information File**: Contains details of individual cards created within kanban boards for task tracking.
   - **Message Information File**: Stores messages exchanged between the Course Teachers and other entities.

### Interactions and Data Flows

- **Data Exchange**: Data flows between the external entities, sub-processes, and data stores to support various functions, such as tracking performance, assigning courses, and managing communication.
- **Flow of Information**:
  - **From Department Chairman to System**: Committee information, semester data, and teacher performance data are sent into the system.
  - **From Exam Committee to System**: Course data and committee-related information are fed into the system.
  - **From Course Teacher to System**: Teachers interact with their dashboards, classes, tutorials, kanban boards, and messaging features.
- **Kanban Creation and Management**: The creation of boards, lists, and cards for task management by Course Teachers is prominently featured, indicating the importance of task and project management in the system.
