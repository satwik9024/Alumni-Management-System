# Alumni-Management-System

This project is an **Alumni Management System** designed to facilitate interaction and information sharing among alumni, current students, and the institution. It serves as a centralized platform where past students can:

*   **Share Feedback:** Provide valuable insights on their past academic experiences.
*   **Showcase Placements:** Detail their current company placements and roles.
*   **Highlight Job Opportunities:** Post and discover job openings relevant to the alumni network.
*   **Announce Upcoming Events:** Stay informed about placement drives, alumni talks, and other institutional events.
*   **Share Work Experience:** Alumni can share their professional journeys, project handling abilities, and key concepts that helped them achieve their career goals.

This system aims to foster a strong alumni network, provide guidance to current students, and enhance the institution's connection with its graduates.

## Execution Details

```bash
# 1. Clone the repository
git clone https://github.com/your-username/Alumni-Management-System.git
cd Alumni-Management-System

# 2. Set up a local web server (e.g., Apache or Nginx) and PHP
# Ensure PHP is installed and configured with your web server.
# For XAMPP/WAMP/MAMP users, simply place the project in the htdocs/www directory.

# 3. Create a MySQL database
# Create a database named `alumni_db` (or your preferred name).
CREATE DATABASE alumni_db;

# 4. Import the database schema
# Assuming you have a database.sql file, import it into your database.
# You might need to adjust the path to your SQL file.
mysql -u your_username -p alumni_db < database.sql

# 5. Configure database connection
# Open the database connection file (e.g., `config.php` or `db_connect.php`)
# and update the database credentials (username, password, database name).

# 6. Access the application
# Open your web browser and navigate to the project's URL
# e.g., http://localhost/Alumni-Management-System/
```
