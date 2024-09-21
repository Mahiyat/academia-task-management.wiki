# Database Schema

## Authors
Mahiyat Tanzim, Snigdha Rahman, S.I.M. Adnan, Taufiq Islam, Md. Soad Anam, Abrar Hameem

## Description
![Database Schema Diagram](resources/images/academia_db_schema.png)

A database schema visually represents the relationships between different tables in a database. The relationship between the tables as shown in the figure are described below:
* Each user has a role.
* A course can be assigned to one or more teachers. 
* A teacher can take one or more courses.
* A semester consists of many courses.
* Each Kanban board is linked to a specific course.
* A Kanban board consists of many lists.
* A list consists of zero or more cards.
* Each card has a specific label.
* A message will have a sender and a receiver, where both the sender and the receiver are users.