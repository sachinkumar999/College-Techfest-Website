# College Techfest Management Website

A web-based platform for managing a college technical festival. The proposed system uses **PHP**, **MySQL**, **HTML**, **CSS**, and **JavaScript**. It centralizes event publishing, participant registration, and administration.

> **Repository status:** The GitHub repository was empty when this documentation was prepared. This README describes a recommended project scope and implementation plan; it does not claim that these features are already implemented.

## 1. Project Overview

A college techfest may contain several technical and non-technical activities such as coding contests, quizzes, hackathons, workshops, robotics competitions, and project exhibitions. Managing registrations and participant details manually can be difficult.

The College Techfest Management Website provides one place where:
- Students can explore available events and register.
- Organizers can publish and manage events.
- Administrators can manage users, events, registrations, and announcements.
- Organizers can view participant lists and registration details.

## 2. Objectives

- Make event information available online.
- Reduce manual registration work.
- Maintain participant and event records in a database.
- Give administrators a central management interface.
- Make it easier to track registrations and event capacity.
- Provide a maintainable structure for future improvements.

## 3. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript | Pages, layout, browser-side interaction |
| Backend | PHP 8+ | Business logic, validation, sessions |
| Database | MySQL 8+ | Users, events, registrations and related data |
| Local server | Apache (XAMPP/WAMP/LAMP) | Runs PHP application |
| Database access | PDO | Prepared statements and database connectivity |

## 4. User Roles

### Student / Participant
- Create an account and sign in.
- Browse and search published events.
- View event details, date, venue, fee and available seats.
- Register for an event.
- View their registrations and registration status.
- Update basic profile details.

### Organizer
- Create and update events assigned to them (if organizer permissions are enabled).
- View registrations for their events.
- Review participant lists and registration status.
- Update event information where authorized.

### Administrator
- Sign in to the admin dashboard.
- Create, edit, publish, cancel, or archive events.
- Manage users and assign organizer access.
- View and manage all registrations.
- Publish announcements.
- View basic reports and registration counts.

## 5. Modules and Activities

### Module 1: Home Page
**Purpose:** Introduce the techfest and direct visitors to important sections.

Activities:
1. Display the techfest name, logo, theme, and dates.
2. Show featured or upcoming events.
3. Display announcements and important deadlines.
4. Provide navigation to Events, About, Contact, Login, and Register.
5. Display contact and footer information.

### Module 2: User Registration
**Purpose:** Create participant accounts.

Activities:
1. Collect name, email, phone, college, and password.
2. Validate required fields on the server.
3. Check that the email is not already registered.
4. Hash the password using PHP `password_hash()`.
5. Insert the user into the `users` table.
6. Show a success or validation message.

### Module 3: Login and Authentication
**Purpose:** Allow registered users and administrators to access authorized pages.

Activities:
1. Accept email and password.
2. Find the account using a prepared SQL statement.
3. Verify the password with `password_verify()`.
4. Regenerate the session ID after successful login.
5. Store the user's ID and role in the session.
6. Restrict pages according to the user's role.
7. Provide a logout action that clears the session.

### Module 4: Event Listing and Search
**Purpose:** Help participants discover events.

Activities:
1. Fetch published events from MySQL.
2. Display event name, category, date, venue, fee, and available capacity.
3. Filter events by category or status.
4. Search by event name.
5. Open a detailed event page.
6. Hide or label events that are full, cancelled, or closed.

### Module 5: Event Details
**Purpose:** Display complete information about one event.

Activities:
1. Show description, rules, eligibility, schedule, venue, fee, and capacity.
2. Display registration opening and closing dates.
3. Check whether registration is open.
4. Show the registration action only to eligible signed-in users.
5. Display a clear message if the event is full or closed.

### Module 6: Event Registration
**Purpose:** Record a participant's registration.

Activities:
1. Require the participant to sign in.
2. Verify that the event exists and is published.
3. Check registration opening and closing dates.
4. Check that capacity has not been reached.
5. Prevent duplicate registration for the same user and event.
6. Insert the registration using a database transaction.
7. Return a confirmation message and registration reference.

**Recommended registration rule:** A unique database constraint on `(event_id, user_id)` prevents duplicate registrations. Capacity should be checked and the registration inserted inside a transaction to reduce race conditions.

### Module 7: My Registrations
**Purpose:** Let participants track their registrations.

Activities:
1. Fetch registrations belonging to the logged-in user.
2. Display event name, registration date, and status.
3. Show confirmed, pending, cancelled, or waitlisted status.
4. Display event schedule and venue.
5. Allow cancellation only if the project rules permit it.

### Module 8: Admin Dashboard
**Purpose:** Give administrators an overview of the festival.

Activities:
1. Count total users, events, and registrations.
2. Display upcoming events.
3. Show recent registrations.
4. Provide shortcuts to event, user, and registration management.
5. Restrict dashboard access to administrator accounts.

### Module 9: Event Management
**Purpose:** Maintain event information.

Activities:
1. Add an event with name, category, description, date, venue, fee, and capacity.
2. Set registration opening and closing dates.
3. Edit event information.
4. Publish or unpublish an event.
5. Cancel or archive an event.
6. Validate date ranges and capacity before saving.
7. Record the administrator who created the event.

### Module 10: Registration Management
**Purpose:** Let authorized staff review participants.

Activities:
1. Filter registrations by event and status.
2. Search for a participant.
3. View participant contact details.
4. Change registration status when permitted.
5. Export participant lists in a future version.
6. Keep an audit trail for important changes in a future version.

### Module 11: Announcements
**Purpose:** Share festival updates.

Activities:
1. Create an announcement with a title and message.
2. Set publication status and publication date.
3. Display active announcements on the home page.
4. Edit or deactivate outdated announcements.

### Module 12: Contact and Feedback
**Purpose:** Allow visitors to contact the organizers.

Activities:
1. Collect sender name, email, subject, and message.
2. Validate and store the message.
3. Show a confirmation to the sender.
4. Allow administrators to review submitted messages.

## 6. Recommended Project Workflow

1. **Requirement analysis:** Confirm user roles, event types, registration rules, and admin permissions.
2. **Planning:** Prepare page layouts, use cases, database relationships, and milestones.
3. **Environment setup:** Install PHP, MySQL, and Apache using XAMPP or another local stack.
4. **Database setup:** Create the database and run `database/database.sql`.
5. **Backend foundation:** Configure PDO, sessions, authentication, authorization, and validation.
6. **Frontend development:** Build shared header, navigation, footer, and responsive pages.
7. **Event module:** Implement event creation, listing, details, search, and status handling.
8. **Registration module:** Implement duplicate checks, capacity checks, transactions, and registration history.
9. **Admin module:** Implement dashboard, event management, user management, and registration management.
10. **Testing:** Test valid and invalid inputs, permissions, duplicate registration, full events, and database failures.
11. **Deployment:** Configure production credentials, HTTPS, backups, and error logging.
12. **Maintenance:** Fix defects, update dependencies, monitor logs, and back up the database.

## 7. Suggested File Structure

```text
College-Techfest-Website/
│
├── index.php                    # Home page
├── events.php                   # List and search events
├── event-details.php            # Details of a selected event
├── register.php                 # Participant account registration
├── login.php                    # Login page
├── logout.php                   # Logout and session cleanup
├── my-registrations.php         # Logged-in participant's registrations
├── contact.php                  # Contact form
│
├── config/
│   └── database.php              # PDO database connection
│
├── database/
│   └── database.sql              # Database and table creation script
│
├── includes/
│   ├── header.php                # Common page header and navigation
│   ├── footer.php                # Common footer
│   ├── auth.php                  # Login and role-check helpers
│   └── functions.php             # Reusable validation/helper functions
│
├── actions/
│   ├── register-user.php         # Process participant registration
│   ├── login-user.php            # Process login
│   ├── register-event.php        # Process event registration
│   └── cancel-registration.php   # Process permitted cancellation
│
├── admin/
│   ├── index.php                 # Admin dashboard
│   ├── events.php                # List/manage events
│   ├── add-event.php             # Create event
│   ├── edit-event.php            # Update event
│   ├── registrations.php         # Manage event registrations
│   ├── users.php                 # Manage user accounts
│   └── announcements.php         # Manage announcements
│
├── assets/
│   ├── css/
│   │   └── style.css             # Main stylesheet
│   ├── js/
│   │   └── script.js             # Browser-side interactions
│   └── images/                   # Logos, banners, event images
│
└── README.md
```

This is a recommended structure. Create files as the corresponding modules are implemented; the structure is not a claim that all files already exist in the repository.

## 8. Database Design

The SQL script creates these main tables:

| Table | Purpose |
|---|---|
| `users` | Participant, organizer, and administrator accounts |
| `categories` | Event categories |
| `events` | Event details, schedule, fee, capacity, and status |
| `registrations` | User-to-event registration records |
| `announcements` | Festival announcements |
| `contact_messages` | Messages submitted through the contact form |

### Main relationships
- One category can contain many events.
- One user can register for many events.
- One event can have many registrations.
- The `registrations` table connects users and events.
- One administrator can create many events.

Run the SQL script in phpMyAdmin or the MySQL command line. See [`database/database.sql`](database/database.sql).

## 9. PHP Database Connection

The project uses PDO and prepared statements. The connection file is [`config/database.php`](config/database.php).

Set your own database host, database name, username, and password using environment variables or local configuration. Do not commit production credentials to GitHub.

Example usage:

```php
<?php
require_once __DIR__ . '/../config/database.php';

$stmt = $pdo->prepare(
    "SELECT id, name, event_date FROM events WHERE status = :status"
);
$stmt->execute(['status' => 'published']);

$events = $stmt->fetchAll();
```

## 10. Local Installation

1. Install XAMPP (or an equivalent PHP + MySQL + Apache environment).
2. Start Apache and MySQL.
3. Clone or download this repository into the web server's document root, such as `htdocs`.
4. Open phpMyAdmin at `http://localhost/phpmyadmin`.
5. Import `database/database.sql`.
6. Configure `config/database.php` with your local MySQL credentials.
7. Open `http://localhost/College-Techfest-Website/` in your browser.
8. Implement and test the modules described above.

The home page and other PHP pages must exist before their URLs can work. Create the initial files according to the structure above.

## 11. Testing Checklist

- [ ] User can register with valid details.
- [ ] Duplicate email registration is rejected.
- [ ] Password is stored as a hash, not plain text.
- [ ] Valid users can log in and log out.
- [ ] Participants cannot access admin pages.
- [ ] Published events appear in the event list.
- [ ] Search and category filtering work.
- [ ] Closed and full events reject new registrations.
- [ ] A participant cannot register twice for the same event.
- [ ] Event capacity is not exceeded under concurrent requests.
- [ ] Participants can see only their own registrations.
- [ ] Admin can create, edit, publish, and cancel events.
- [ ] Invalid form input is rejected on the server.
- [ ] Database errors do not expose credentials or sensitive details.

## 12. Security Guidelines

- Use `password_hash()` and `password_verify()` for passwords.
- Use PDO prepared statements for all user-supplied SQL values.
- Validate input on the server; browser validation alone is not sufficient.
- Escape displayed user content with `htmlspecialchars()`.
- Add CSRF tokens to state-changing forms.
- Regenerate session IDs after login and configure secure session cookies in production.
- Check authorization on every protected server-side action.
- Do not store database passwords in public source control.
- Use HTTPS in production.
- Apply upload type/size checks if event image uploads are added.

## 13. Future Enhancements

- Email registration confirmations and reminders.
- QR-code based event check-in.
- Online payment integration for paid events.
- Certificate generation and download.
- Attendance tracking.
- CSV/Excel participant export.
- Waitlists for events that reach capacity.
- Analytics for event participation.

## 14. Contribution Guidelines

1. Create a feature branch for each module.
2. Use clear names for files, functions, and database columns.
3. Keep database credentials out of commits.
4. Test changes locally before opening a pull request.
5. Describe the purpose and testing performed in each pull request.
6. Update this README when project functionality or setup steps change.

## 15. License

Add a license file before distributing or reusing this project. Until a license is selected, do not assume that the repository grants permission for reuse.
