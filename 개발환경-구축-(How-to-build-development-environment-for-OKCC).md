Platform: PHP 7.3.0, Wordpress 5.0.2 Divi Theme

We would develop all tasks on a local computer.

Build a Development Environment

1. Install XAMPP: [How to Install XAMPP for Windows](https://www.wikihow.com/Install-XAMPP-for-Windows)
   * You have to select at least Apache, MySQL, PHP and phpMyAdmin on Select Component
   * Start XAMPP and click start button of Apache and MySQL
   * Should be able to test that your local server is working by going to http://localhost/ in your web browser of choice

2. Create a database and database user on MySQL
   * Create a MySQL database for your WordPress install: To do that, launch PHPMyAdmin from your XAMPP control panelClick Admin button of MySQL on XAMPP
   * Click SQL tab and then run below query
```sql  
CREATE DATABASE IF NOT EXISTS u853737423_web CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE u853737423_web;
CREATE USER IF NOT EXISTS 'u853737423_root'@'localhost' IDENTIFIED BY 'YouOwnPassword';
GRANT ALL PRIVILEGES ON u853737423_web.* TO 'u853737423_root'@'localhost' WITH GRANT OPTION; 
```

3. Cloning
   * Install Git: [git for windows](https://gitforwindows.org/)
   * [Navigate to the main page of the repository on OKCC.ca GitHub](https://github.com/lifeisox/okcc.ca)
   * Under the repository name, click Clone or download.
   * In the Clone with HTTPs section, click to copy the clone URL for the repository.
   * Open Git Bash and change the current working directory to the location where you want the cloned directory to be made (C:\xampp\htdocs)
   * Type ` git clone https://github.com/lifeisox/okcc.ca.git okcc `, and then your local clone will be created in okcc folder (C:\xampp\htdocs\okcc) under the current directory (C:\xampp\htdocs).
   * Should be able to test that your local server is working by going to http://localhost/okcc in your web browser of choice

4. Set up Wordpress
   * Run the WordPress installer: [http://localhost/okcc](http://localhost/okcc) in your web browser of choice, and select a language
   * Enter your database connection details: reference by database creating information
