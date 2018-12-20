Platform: PHP 7.3.0, Wordpress 5.0.2 Divi Theme

We would develop all tasks on a local computer.

Build a Development Environment

1. Install XAMPP: [How to Install XAMPP for Windows](https://www.wikihow.com/Install-XAMPP-for-Windows)
   * You have to select at least Apache, MySQL, PHP and phpMyAdmin on Select Component
   * Always running Apache and MySQL

2. Create a database and database user on MySQL
   * Click Admin button of MySQL on XAMPP
   * Click SQL tab and then run below query
     `
     CREATE DATABASE IF NOT EXISTS u853737423_web CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
	USE u853737423_web;
	CREATE USER IF NOT EXISTS 'u853737423_root'@'localhost' IDENTIFIED BY 'YouOwnPassword';
	GRANT ALL PRIVILEGES ON u853737423_web.* TO 'u853737423_root'@'localhost' WITH GRANT OPTION;
     `
	
	
	USE u853737423_web;
	DROP USER 'u853737423_root'@'localhost';
DROP DATABASE IF EXISTS u853737423_web;

3. Cloning
4. Set up Wordpress
