_This is where detailed information about the Model goes.  All of the information that the Controller and View developers need to know about goes in here.  In addition, all of the details that the Server Administrators would need to know also goes in here._

## Technical Architecture

The Model layer is accessed by the Controller via a DAO layer that contains the basic CRUD APIs for the system.  During the initial phase of development, a Memory-based DAO will be used.  Once development is further along, we will switch to a SQL-based DAO.

We are using the MySQL database engine as our actual back-end.  

For the SQL-based DAO, JDBC calls will be used to communicate with the database.  The MariaDB JBDC driver will be used.  It provides better performance characteristics when used with MySQL running in AWS.

## Physical Architecture

Our website will be running inside the Oregon AWS region.

The database will run on an AWS-based server from Amazon's Relational Data Services (RDS) service.  It can be scaled up significantly if needed.  It can also be backed up automatically.  Because they are in the same AWS region, the database will have a very high bandwidth network connection to the server(s) running our Java servlet.

## Tools

We will use the AWS web console to create and monitor our database instance(s).  We will use the MySQLWorkbench to create and configure the databases running inside of the servers.

We will use AWS' RDS and CloudWatch services to monitor the database's performance over time.


# **Member Skeleton**

### Everybody

#### Variables
- **ID** - ( int )
- **Name** - ( String, 80 chars )
- **Password Hash** - ( String )
- **Login Email** - ( String )
- **Public Email** - ( String )
- **Phone Number** - ( String )
- **Password Reset Code** - ( Int )
- **Member Type** - ( Enumerator )
- **User Cookie** - ( Cookie )
#### Methods
- **Login** - void memberLogin(String name, String Password)
- **EditProfile** - void editMemberProfile()
- **Hash Password** - void hashPassword()

### Students

#### Variables
- **Degree Program** - ( String )
- **Payment Method** - ( String )
- **Past & Due Payments** - ( List )
- **Admin & Teacher Student Comments** - ( List )
- **Credits** - ( Int )
#### Methods
- **Get Degree Program** - String getDegreeProgram()
- **Get Payment Method** - String getPaymentMethod()
- **Get Payments** - ArrayList<DataMember> getPayments()
- **Get Admin & Teacher Student Comments** - ArrayList<DataMember> getComments()
- **requestTutoringSession** - TutoringSession classSignUp(Teacher teacher)
- **Write Teacher Review** - DataMember getTeacherReview(Teacher teacher)
- **Charge Credits** - void chargeCredits()

### Teachers

#### Variables
- **Associated Program** - ( String )
- **Reviews** - ( List )
- **Tutoring Sessions** - ( List )

#### Methods
- **Add Student Review** - DataMember createStudentReview()
- **Approve Tutoring Session** - Boolean approveSession()
- **Get Reviews** - ArrayList<DataMember> getReviews()

### Admins

#### Variables

#### Methods
- **Edit Target Profile** - void editMemberProfile()
- **Create Appointment** - TutoringSession createTutoringSession(Member student, Member teacher)
- **Promote to Admin** - void promoteMemberToAdmin()

# **Tutoring Session Skeleton** 

#### Variables
- **Teacher** - ( int )
- **Student** - ( int )
- **Teacher Approved** - ( Boolean )
- **Start Time** - ( DateTime )
- **Duration** - ( int )
- **Cancelled** - ( Boolean )
#### Methods
- **Get Day** - String getDay()
- **Get Time** - DateTime getTime()
- **Get Teacher** - Member getTeacher()
- **Change Teacher** - void setTeacher(Member teacher)
- **Get Student** - Member getStudent()
- **Cancel Appointment** - void cancelAppointment(Enum memberType)

# **Teacher Review Skeleton**

#### Variables
- **Teacher** - ( int )
- **Student** - ( int )
- **Review** - ( String )
- **Rating** - ( int )
#### Methods
- **Edit Review** - void setReview( String review)
- **Edit Rating** - void setRating ( int rating )
- **Get Review** - String getReview()
- **Get Rating** - int getRating()
- **Delete Review** - void deleteReview()

# **Teacher Opening Skeleton**

#### Variables
- **Start Date** - ( DateTime )
- **End Date** - ( DateTime )
- **Start Time** - ( int )
- **End Time** - ( int )
- **Teacher** - ( int )
- **Time Slots** - ( List )
#### Methods 
- **Edit Start Date** - void editStartDate()
- **Edit End Date** - void editEndDate()
- **Edit Start Time** - void editStartTime()
- **End Time** - void editEndTime()
- **Time Slot edit** - void editTimeSlots()
- **Delete Opening** - void deleteOpening()

# Credit Transactions

#### Variables
- **Transaction ID** - ( int )
- **Transaction Datetime** - ( date/time )
- **Operator ID** - ( int (uid) )
- **Text Message** - ( string ) - (Example: "Student John charged 1 credit class (2020/07/19 15:00-15:30) with Instructor Fred")
#### Methods
- **Post Transaction** - void postTransaction(recordId, date, operator, message)

# Entity Table Columns

## Members
- **int**
- **Name**
- **Password Hash**
- **Login Email**
- **Public Email**
- **Phone Number**
- **Password Reset Code**
- **Member Type**
- **User Cookie**
- **Degree Program**
- **Payment Method**
- **Past & Due Payments**
- **Admin & Teacher Student Comments**
- **Credits**
- **Associated Program**
- **Reviews**
- **Tutoring Sessions**
and more!

## Tutoring Sessions
- **Teacher**
- **Student**
- **Teacher Approved**
- **Start Time**
- **Duration**
- **Cancelled**

## Teacher Reviews
- **Teacher**
- **Student**
- **Review**
- **Rating**

## Teacher Openings
- **Start Date**
- **End Date**
- **Start Time**
- **End Time**
- **Teacher**
- **Time Slots** << This puts another table within a table which I've been told is VERY bad

## Credits Transactions
- **Student**
- **Credits Due**
- **Credits Payed**
and more!


(Optional link to an ER Diagram goes here...)

## DAO Layer APIs
Here is the DAO API we will use:
(List of the public DAO methods goes here...)

----
[Home](home)