# Important Entities

### Members
There are 3 kinds of members students, teachers, and admins. Each of these will be implemented with the same member class to cut DAO redundancies and busy work. Members will have access to there different functionalities based on the permissions they are given.

### Openings
Openings show when a teacher is available for tutoring. A teacher declares their availability in terms of time, date, and when this opening schedule expires. Students are able to sign up for tutoring sessions during this availability and make an appointment.

### Appointments
Appointments are scheduled by the student during a tutors available hours. Opening an appointment requires a date and amount of time from a student and an opening from a teacher. When the appointment is made it closes the opening. The appointment keeps track of the date, time, student, and teacher until the appointment date and then expires. If an appointment is cancelled the opening can reopen depending on when the appointment was cancelled.

### Teacher Reviews
Students can write reviews for their teachers that include a written review and a star rating out of 5.

### Credit Transactions
Credit transactions keep track of student credits. Credits are used to create tutoring sessions and are reimbursed if cancelled. Credits are allotted by the admin.  

# Data Fields 
All members have fields for logging in and profile information. Students have access to teacher reviews and tutoring session creation. Teachers have access to openings creation and student comments. Admins have access to edit all entities openings, appointments, review, and comments. Admins can cancel or setup appointments, close or reopen openings, and delete student reviews or teacher comments. 

Openings keep track of availability including time, date, opening expiration, and reserved time slots. For example a math teacher could make an opening between January 2nd and January 23rd where they are available Tuesday's between 3:00pm and 7:00pm and a student could reserve January 12th from 1pm till 2pm until the last Tuesday between January 2nd and the 23rd. The opening when reserved would close.

Appointments keep track of the date, time, credits used, teacher, and student. If the appointment occurs normally the student's credits are expended. If the appointment is cancelled outside of 24hrs the opening is reopened and no credits are expended. I an admin cancels an appointment is cancelled by an admin within 24hrs the opening is not reopened and the credits may be expended.

Teacher reviews have a author name, review, teacher id and star rating out of five. They are public on the teacher's account.

# Stored and Retrieved Entities Over the Lifespan
This program will store any number of entities over its lifespan. For trying to guess the maximum number of entities the largest enrolled college was Texas A&M with about 70,000 enrolled as of 2017. The total entities at one time could be more than 3x that if every student is signed up for tutoring, is actively reviewing teachers, and there's at least 1 tutor for for every 7 students. 

# Entity Relationships
Members are the entity at the center of most relationships. Students interact with opening to make appointments and with teachers to make teacher reviews. Teachers make openings that interact with both them and students. And admins manage these various connections. Some of these relationships are tracked in object like appointments and teacher reviews.

# Entity Access
Entities need to be accessed for teacher reviews, student comments, appointments, openings, editing, etc. Any time any of these actions take place and entity is accessed.

# Entity Searching
Each entity is planned to have it's own table and will be searchable by a select attribute. Openings for example will hold the UID of the teacher so to search for an appointment of that teacher for say you'd search their UID. To find appointments you've scheduled the program would search the appointments table for your UID stored by that entity.

Notes:
- This is the key data entity for this program.  It will be retrieved, displayed and updated very frequently. 
 

### Unanswered Questions:

----
[Home](home)
