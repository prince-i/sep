# Suspended Employees Portal

SEP (Suspended Employees Portal) is a PHP and MariaDB/MySQL web application for managing retraining requests for employees subject to retraining. It provides requestor, approver, and RTS dashboards for submitting, approving, cancelling, and completing requests.

## Features

- Role-based requestor, approver, and RTS workflows
- Training request creation and search
- Pending, approved, cancelled, and completed request views
- Employee, position, section, training, and schedule data
- Materialize CSS, jQuery, and SweetAlert interface

## Requirements

- PHP 7.3 or later with PDO MySQL support
- MariaDB or MySQL
- Apache or another PHP-compatible web server
- Node.js and npm

## Setup

1. Start Apache and MariaDB/MySQL.
2. Import `sep_db.sql` into a database named `sep_db`.
3. Place the repository in the web server document root.
4. Confirm the database settings in `function/conn.php`:

   ```php
   $servername = 'localhost';
   $username = 'root';
   $password = '';
   ```

5. Install the frontend dependencies if they are not already present:

   ```bash
   npm install
   ```

6. Open `index.php` through the web server.

The SQL dump includes sample accounts for local testing. Change all sample credentials and database passwords before deploying the application.
