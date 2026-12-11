# Suspended Employees Portal

SEP (Suspended Employees Portal) is a PHP and MariaDB/MySQL web application for managing employee retraining requests. It provides separate workflows for requestors, approvers, and Receiving and Training Services (RTS) staff.

## Overview

SEP helps organizations track suspended or retraining employees from request submission through approval and completion.

### Core features

- Role-based requestor, approver, and RTS workflows
- Employee retraining request creation and search
- Pending, approved, cancelled, and completed request views
- Employee, position, section, training, and schedule records
- Printable/exportable request information
- Materialize CSS, jQuery, and SweetAlert user interface

### Technology stack

- PHP
- MariaDB or MySQL
- Apache or another PHP-compatible web server
- HTML, CSS, and JavaScript
- Materialize CSS
- jQuery
- SweetAlert
- npm

## Getting started

### Prerequisites

- PHP 7.3 or later with PDO MySQL support
- MariaDB or MySQL
- Apache or another PHP-compatible web server
- Node.js and npm
- A web server document root configured for local development

## Setup

1. Clone or copy the repository into your local web server document root.
2. Start Apache and MariaDB/MySQL.
3. Import `sep_db.sql` using phpMyAdmin or the MariaDB/MySQL command-line client.
4. Configure `function/conn.php` locally with the database connection values for your environment.
5. Install the frontend dependencies:

   ```bash
   npm install
   ```

6. Open `index.php` through your local web server.

## Configuration and privacy

- Keep database hostnames, usernames, passwords, and connection strings private.
- Do not commit real credentials or environment-specific configuration to Git.
- The SQL dump contains sample data intended only for local testing. Replace or remove it before public, shared, or production use.
- Replace all sample accounts and credentials before deployment.
- Avoid storing real employee names, employee identifiers, or other personal data in a public repository or demo environment.
- Back up and restrict access to databases containing employee or training records.

## Project structure

| Path | Purpose |
| --- | --- |
| `index.php` | Login entry point |
| `function/` | Database, authentication, and request controllers |
| `page/` | Requestor, approver, and RTS dashboards |
| `modal/` | Reusable request and logout dialogs |
| `assets/` | Application images and logos |
| `sep_db.sql` | Database structure and sample data |

## Development notes

- Frontend dependencies are stored in `node_modules/`.
- Run the application through a PHP-compatible web server rather than opening PHP files directly in a browser.
- For a public deployment, review authentication, database access, password handling, access controls, and the SQL dump for sensitive information.

## License

No license has been specified for this project. Usage, copying, modification, or distribution may therefore be restricted. Confirm the owner's permission before reusing the source.
