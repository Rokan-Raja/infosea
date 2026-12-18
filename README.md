# Infosea

Infosea is a PHP and MySQL college event management application created by Rokan Raja. It provides a central web interface for registrations, judge assignments, mark sheets, prize lists, event content, and participant information.

## Features

- Participant registration and record management
- Judge details and event judging data
- Mark sheet entry and score viewing
- Prize list generation
- College event presentations and poster content
- Quiz and general event screens
- Administrative inline editing and save workflows
- Bootstrap-based responsive interface

## Technology stack

- PHP
- MySQL
- HTML, CSS, JavaScript
- Bootstrap
- jQuery and AJAX
- DOMPDF

## Project structure

- `index.php`, `home.php` - public entry and event pages
- `register/` - participant and registration workflows
- `detail/` - event and participant detail views
- `db/` - database-related project files
- `marksheet.php` - mark sheet management
- `prizelist.php` - prize list management
- `quiz*.php` - quiz event pages
- `dompdf/`, `datatable/`, `bootstrap/` - supporting libraries

## Requirements

- PHP 7.4 or newer
- MySQL or MariaDB
- Apache or Nginx with PHP support
- A browser with JavaScript enabled

## Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Rokan-Raja/infosea.git
   cd infosea
   ```

2. Create a MySQL database and import the provided database files from `db/` or `database/`, if available.
3. Configure the database connection in the application's PHP database files.
4. Serve the project with Apache or PHP's built-in server:

   ```bash
   php -S localhost:8000
   ```

5. Open `http://localhost:8000` in a browser.

## Notes

Database credentials should be kept out of source control. Use a separate development database and do not upload real participant or judge information to public repositories.

## Author

Built by [Rokan Raja](https://github.com/Rokan-Raja).
