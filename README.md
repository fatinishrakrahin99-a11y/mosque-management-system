Masjid Management System
A web-based application for managing mosque members, events and donations using PHP and PostgreSQL.

This project was developed for the course Database Management Systems Lab (CSE 2367) at Northern University Bangladesh.

Project Screenshot

Features
Add, view, edit and delete mosque members.
Manage Imam, Muazzin, Committee and Regular members.
Add, view, edit and delete mosque events.
Add, view and delete donations.
Connect donations with members and events.
Select members and events using drop-down lists.
Display donation records using SQL JOIN.
Use primary keys, foreign keys and CHECK constraints.
Use PDO prepared statements for database operations.
Database Design
The database contains three related tables.

Table	Columns	References
member	member_id (PK), name, phone, address, role	None
event	event_id (PK), event_name, event_date, location	None
donation	donation_id (PK), member_id (FK), event_id (FK), amount, donation_date	member, event
Database Relationships
Member (1) -------- (N) Donation
Event  (1) -------- (N) Donation
One member can make many donations.
One event can receive many donations.
Each donation is connected to a member and an event.
Donation amount must be greater than zero.
Member role must be Imam, Muazzin, Committee or Regular.
Tech Stack
Technology	Purpose
HTML	Website structure
CSS	Website design
PHP	Backend development
PostgreSQL	Database management
pgAdmin	Database administration
PDO	Database connection
XAMPP	Local PHP server
GitHub	Version control and project storage
Project Structure
Mosque_Management_System/
├── images/
│   ├── pic1.png
│   └── pic4.jpg
├── README.md
├── config.php
├── database.sql
├── donations.php
├── events.php
├── footer.php
├── header.php
├── index.php
├── members.php
└── style.css
File Description
File	Purpose
config.php	Database connection
database.sql	Creates tables and sample data
donations.php	Donation management
events.php	Event management
footer.php	Website footer
header.php	Website banner and navigation
index.php	Home page
members.php	Member management
style.css	Website styling
images	Background and project screenshot
README.md	Project documentation
How to Run
1. Create the Database
Open pgAdmin.
Right-click on Databases.
Select Create > Database.
Enter the database name mosque_db.
Open the Query Tool.
Open the database.sql file.
Copy and paste the SQL code into the Query Tool.
Press F5 to execute the code.
This creates the three database tables and inserts sample data.

Warning: Use a fresh database because the SQL script drops existing project tables before recreating them.

2. Configure Database Connection
Open config.php and configure the PostgreSQL connection according to your local database settings.

Example:

$host = "localhost";
$port = "5432";
$dbname = "mosque_db";
$user = "postgres";
$password = "YOUR_PASSWORD";
Set your local database password or use the MOSQUE_DB_PASSWORD environment variable if supported by your configuration.

Note: Never upload your real database password to GitHub.

3. Run PHP Using XAMPP
Install XAMPP.
Copy the project folder to:
C:\xampp\htdocs\mosque
Open the PHP configuration file:
C:\xampp\php\php.ini
Enable the following extensions:
extension=pdo_pgsql
extension=pgsql
Make sure PostgreSQL is running.
Start or restart Apache from the XAMPP Control Panel.
Open your browser and visit:
http://localhost/mosque/
Alternative: PHP Built-in Server
Open the terminal inside the project folder and run:

php -S localhost:8000
Then open:

http://localhost:8000
Sample SQL Queries
Display Donations with Member and Event Names
SELECT d.donation_id,
       m.name AS member_name,
       e.event_name,
       d.amount,
       d.donation_date
FROM donation d
JOIN member m
ON d.member_id = m.member_id
JOIN event e
ON d.event_id = e.event_id
ORDER BY d.donation_id;
Display All Members
SELECT * FROM member;
Display All Events
SELECT * FROM event;
Calculate Total Donations
SELECT SUM(amount) AS total_donations
FROM donation;
Calculate Donations for Each Event
SELECT e.event_name,
       SUM(d.amount) AS total_amount
FROM event e
JOIN donation d
ON e.event_id = d.event_id
GROUP BY e.event_id, e.event_name;
Benefits of the Project
Reduces manual paperwork.
Makes mosque management easier.
Helps manage members and events.
Organizes donation records.
Saves time and improves data management.
Limitations
No login or authentication system.
Designed for use on a trusted local computer.
No expense management system.
No duty-schedule management system.
Full database integration testing is required.
Future Improvements
Add admin login and authentication.
Add expense management.
Add monthly donation reports.
Add member duty schedules.
Improve website design and security.
Group Members
SL	Member Name
01	Md Sakibul Islam
02	Saimoon Ahmed Adnan
03	Md. Fatin Ishrak Rahin
Supervised By
A.S.M Sabiqul Hassan

Senior Lecturer
Department of Computer Science and Engineering
Northern University Bangladesh

Academic Information
Information	Details
University	Northern University Bangladesh
Department	Computer Science and Engineering (CSE)
Course Name	Database Management Systems Lab
Course Code	CSE 2367
Project Name	Masjid Management System
Project Type	Academic Group Project
Project Credits
This project was developed collaboratively by all three group members for academic purposes.

Original Group Repository:

https://github.com/saimoon-adnan/Mosque_Management_System
