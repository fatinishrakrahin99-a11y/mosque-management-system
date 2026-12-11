# Mosque Management System

A DBMS group project for managing mosque members, events and donations using PHP and PostgreSQL.

## Features
- Member management: create, read, update and delete.
- Event management: create, read, update and delete.
- Donation management: add, list and delete donations.
- SQL JOIN queries, primary keys, foreign keys and CHECK constraints.

## Technologies
PHP, HTML, CSS, PostgreSQL, PDO (pdo_pgsql).

## Setup
1. Install PHP with the pdo_pgsql extension and PostgreSQL (pgAdmin is optional).
2. Create a new database named `mosque_db`.
3. Run `database.sql` in that database. Warning: the script drops the three existing project tables before recreating them. Use a fresh database.
4. Set the local PostgreSQL password in `config.php` (or the MOSQUE_DB_PASSWORD environment variable). Never commit real credentials.
5. From the project directory run `php -S localhost:8000` and open http://localhost:8000.
6. The original header image is included at `images/pic4.jpg`.

## Notes
The navigation includes Members, Events and Donations, matching the supplied screenshot. This is a local educational demo, not a production-ready application. Review sample data before public upload.

## Credits
Joint academic group project. Add all group members' names and IDs here before submission. Original group repository: https://github.com/saimoon-adnan/Mosque_Management_System

## Screenshot
![Project header](images/pic1.png)
