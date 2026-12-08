# Parabaik Education Centre Platform

A full-stack web application for an education centre in Myanmar. Students browse courses and articles, enrol in a class, and upload payment receipts. Administrators verify payments, place students into classes, manage teachers, and publish articles.

Built with **PHP, MySQL, HTML5, CSS3 and vanilla JavaScript** on XAMPP. No frameworks and no build step.

> **Status:** Portfolio / learning project. Payment details in the config are placeholders, and the site has not been deployed to production.

---

## Features

### Public visitors
- Responsive home page with hero, latest articles and featured courses
- Course catalogue with search, and course pages showing fees (MMK), duration, class sections, timetable and live seats left
- Article blog with search, pagination, read-time estimate and related articles
- Branded 404 page

### Students
- Registration and login with a show/hide password toggle
- Redirect back to the page the student came from after login
- 4-step enrolment wizard: choose course, choose section, review payment instructions, upload receipt
- Payment via KBZPay, WavePay or bank transfer (receipt upload, jpg/png up to 2 MB)
- "My Enrollments" page with enrolment and payment status badges
- Profile page

### Administrators
- Dashboard with live counts and quick links
- **Payments:** review uploaded receipts and approve or reject them
- **Enrollments:** place students into classes, with a per-class student list
- **Classes:** create and edit sections (dates, seats, open/closed, Zoom or classroom details)
- **Students:** tabbed view of pending and active students
- **Teachers:** add and edit teachers (IDs such as `PT-000001`) and assign them to classes
- **Articles:** create, edit, publish/unpublish and delete articles with cover photos
- Admin-only receipt viewer, so uploaded files are not publicly browsable

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Backend | PHP 8 (PDO, sessions) |
| Database | MySQL / MariaDB (phpMyAdmin) |
| Frontend | HTML5, CSS3 (custom design system, CSS variables, flexbox and grid), vanilla JavaScript |
| Local server | XAMPP (Apache + MySQL) |

---

## Security measures

- PDO prepared statements for all database access
- Output escaping with `htmlspecialchars` (`ENT_QUOTES | ENT_HTML5`)
- CSRF tokens on every form, verified with `hash_equals`
- Password hashing with `password_hash` / `password_verify`
- `HttpOnly` + `SameSite=Lax` session cookies, with `session_regenerate_id` on login
- Login throttling: 5 failed attempts per email + IP, then a 15-minute lock
- Role-based access control (student / admin)
- Open-redirect protection: `?redirect=` accepts local paths only
- Upload validation: MIME check with `finfo`, jpg/png only, 2 MB limit, random file names, PHP execution blocked in `uploads/` via `.htaccess`
- Duplicate active enrolments blocked on the server
- Admin actions written to an activity log

---

## Project structure

```
parabaik/
├── Admin/              # Admin portal (dashboard, payments, classes, teachers, articles...)
├── public/             # Public and auth pages (home, courses, enrol, login, register...)
├── student/            # Student dashboard and profile
├── includes/           # Auth, helpers, shared header/footer, admin and teacher helpers
├── config/             # App configuration and PDO connection
├── assets/             # CSS, JavaScript, images, logos
├── sql/                # Base database schema (parabaik.sql)
├── database/           # Additive seed data (additions.sql)
├── scripts/            # One-time first-admin seeder
├── uploads/            # Payment receipts (git-ignored)
├── TEST_CHECKLIST.md   # Manual test checklist
└── index.php           # Root entry point
```

---

## Getting started (XAMPP)

1. **Install XAMPP** from <https://www.apachefriends.org/> and start **Apache** and **MySQL**.
2. **Clone or copy** the project into `htdocs`:
   ```bash
   cd C:\xampp\htdocs        # Windows
   git clone https://github.com/<your-username>/<repo-name>.git parabaik
   ```
   The folder must be named `parabaik` to match the default `APP_URL`.
3. **Import the database** in phpMyAdmin (<http://localhost/phpmyadmin>):
   1. Import `sql/parabaik.sql`
   2. Import `database/additions.sql`. This adds the `login_attempts` table and sample data: 8 articles, 6 courses, 7 class sections and 12 timetable slots.
4. **Check `config/config.php`.** The defaults match a stock XAMPP install:
   ```php
   const DB_HOST = '127.0.0.1';
   const DB_NAME = 'parabaik';
   const DB_USER = 'root';
   const DB_PASS = '';
   const APP_URL = 'http://localhost/parabaik';
   ```
5. **Create the first admin** by opening <http://localhost/parabaik/scripts/create_first_admin.php>, or from the command line:
   ```bash
   php scripts/create_first_admin.php "Full Name" admin@example.com "StrongPassword"
   ```
   Then **delete `scripts/create_first_admin.php`**.
6. **Open the site:** <http://localhost/parabaik/public/index.php>

> **Linux / macOS note:** the admin folder is named `Admin/`, while links use `admin/`. On case-sensitive file systems, rename the folder to `admin/` first.

---

## Configuration

Edit `config/config.php`:

| Setting | Purpose |
|---------|---------|
| `DB_*` | MySQL credentials |
| `APP_URL` | URL used to open the project |
| `PAYMENT_INSTRUCTIONS` | Placeholder merchant and bank details. Replace before any real use. |
| `GUEST_ENROLL_NOTICE` | Message shown to guests who try to enrol |

Never commit real credentials. For anything beyond local use, move secrets into environment variables.

---

## Testing

There is no automated test suite. Follow the manual steps in [`TEST_CHECKLIST.md`](TEST_CHECKLIST.md), which cover setup, branding, login and redirects, articles, courses, enrolment and responsive layout.

---

## Known limitations

- Local XAMPP deployment only. No production hosting configuration.
- No automated tests.
- Online payments are not integrated. Students pay externally and upload a receipt, which an admin verifies manually.
- All data shown is sample data.

## Possible next steps

- Email notifications for enrolment and payment status
- Environment-based configuration and Docker setup
- Automated tests (PHPUnit)
- Myanmar-language (Burmese) interface

---

## Author

**<Your Name>**
[LinkedIn](https://linkedin.com/in/<your-profile>) · [Email](mailto:<your-email>)

## License

Released under the [MIT License](LICENSE). Add a `LICENSE` file, or change this line to the licence you prefer.
