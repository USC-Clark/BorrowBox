# BorrowBox

BorrowBox is a student-to-student item lending system for the University of San Carlos Integrated Programming project.

## Project information

- **Institution:** University of San Carlos (Talamban Campus)
- **Course:** Integrated Programming
- **Group:** Final Project Group 2
- **Repository:** [BorrowBox](https://github.com/USC-Clark/BorrowBox.git)
- **Group members:** Al Phillippe Abrenzosa Garado, Desiree Anne Villaruel Godinez, Jay Niño Clark Bongo Basilgo, Maverick Moses Loon Alier, Sirach Ethan Malazarte Nemenzo

## 1.0 Project Overview

### 1.0 Background of the System

Students sometimes need an item temporarily but may not want to buy it for a short-term need. BorrowBox provides a shared place for students to post items they are willing to lend, find items posted by others, and manage borrowing and returns.

The system is intended for student borrowers and lenders, with an administrator responsible for monitoring accounts, listings, and borrowing activity. It supports scheduled borrowing periods, owner-controlled approvals, return confirmation, email notifications, and optional Google Calendar events.

### 1.1 Purpose and Main Features

- Create an account, sign in, and change or reset a password.
- Browse and search available listings; signed-in students can post items with optional images and scheduled availability.
- Submit borrowing requests. Item owners can approve or decline requests and confirm when a returned item is received.
- Track active borrowings, request decisions, returns, and unread activity notifications.
- Add an approved borrowing period to the borrower's primary Google Calendar when Calendar is connected and the item has a schedule.
- Send borrowing notifications and password-reset links using the administrator's authorized Gmail account.
- Let administrators monitor users, items, borrowing requests, and returns, and enable borrowing test mode.
- Automatically create the MySQL database and required tables at startup and seed initial demonstration records.

## 2.0 System Architecture and Technology Stack

### 2.0 Architecture Description

1. A browser loads the HTML, CSS, and JavaScript pages served by the BorrowBox Express server.
2. The frontend calls the server's JSON REST endpoints using `fetch`. Express middleware parses requests, manages the signed-in session, applies authentication and role checks, rate-limits selected routes, and handles image uploads and access logging.
3. The server reads and writes accounts, listings, borrowing requests, notifications, settings, and password-reset tokens in MySQL. Uploaded item images are stored in the project's local `uploads` directory.
4. Google OAuth 2.0 connects accounts and authorizes Google API access. The server stores Google refresh tokens encrypted in MySQL.
5. On approval, the server can create the borrowing event on the borrower's primary Google Calendar. BorrowBox sends email through Gmail API using the administrator's authorized Google account as the shared sender.

All application endpoints use the `/api` prefix.

### 2.1 Technology Stack

| Layer | Technology | Relevance to BorrowBox |
| --- | --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript | Renders the pages and submits API requests from the browser. No frontend framework or build step is required. |
| Backend and API | Node.js and Express | Serves the application pages and implements the JSON REST API and business rules. |
| Authentication | Express sessions, `express-session`, `bcryptjs` | Maintains signed-in sessions and stores passwords as bcrypt hashes. |
| Middleware and utilities | `express-rate-limit`, Multer, Morgan, dotenv | Limits selected requests, accepts listing images, writes access logs, and loads local configuration. |
| Database | MySQL, accessed with `mysql2` | Persists accounts, listings, requests, notifications, settings, and reset-token hashes. XAMPP is used to run MySQL locally. |
| Google authorization | Google OAuth 2.0 | Lets users authorize BorrowBox to access their Google services without sharing their Google password. |
| Calendar integration | Google Calendar API | Adds approved scheduled borrowing periods to the borrower's primary calendar. |
| Email integration | Gmail API | Sends borrowing notifications and password-reset links from the administrator's authorized Gmail account. |

BorrowBox currently does not use GPS, SMS, or a separate email provider.

## 3.0 API Endpoints

Endpoints marked **Yes** require a signed-in session. Role-specific entries require the named role or relationship to the resource. Requests and responses use JSON unless noted; listing creation uses `multipart/form-data` for its optional image. The session cookie is named `borrowbox.sid`.

| Method | Endpoint | Description | Auth Required? |
| --- | --- | --- | --- |
| GET | `/api/health` | Checks whether the application can reach MySQL. | No |
| GET | `/api/auth/me` | Returns the current session user, or `null`. | No |
| POST | `/api/auth/register` | Creates a borrower account and signs it in. | No |
| POST | `/api/auth/login` | Authenticates a user and returns their session user. | No |
| POST | `/api/users/login` | Alias for `/api/auth/login`. | No |
| POST | `/api/auth/forgot-password` | Requests a reset link; returns a generic response whether or not the account exists. | No |
| POST | `/api/auth/reset-password` | Sets a new password with a valid one-time reset token. | No |
| POST | `/api/auth/logout` | Ends the signed-in session. | Yes |
| PUT | `/api/auth/password` | Changes the signed-in user's password. | Yes |
| GET | `/api/users/me` | Fetches the signed-in user's profile. | Yes |
| PATCH | `/api/users/me/profile` | Updates the signed-in user's display name. | Yes |
| GET | `/api/items` | Lists available items. | Yes |
| GET | `/api/items/:id` | Fetches an item listing by ID. | Yes |
| GET | `/api/items/mine` | Lists the signed-in borrower's items and request counts. | Borrower |
| POST | `/api/items` | Creates a listing, optionally with an image. | Borrower |
| POST | `/api/items/:id/borrow` | Requests to borrow an item. Google Calendar connection is required unless test mode is enabled. | Borrower |
| GET | `/api/my/activity` | Fetches incoming requests and the signed-in user's borrowings. | Borrower |
| GET | `/api/borrow-requests` | Lists requests involving the user; supports direction and status filters. | Borrower |
| GET | `/api/borrow-requests/:id` | Fetches a request visible to its borrower or item owner. | Request participant |
| PATCH | `/api/owner/requests/:id` | Accepts or declines a request, or confirms a return. | Item owner |
| GET | `/api/borrowings` | Lists active and return-pending borrowings. | Borrower |
| GET | `/api/borrowings/history` | Lists returned and declined borrowing records. | Borrower |
| POST | `/api/borrowings/:id/return` | Reports that the borrower returned an item. | Borrower |
| GET | `/api/notifications` | Lists the signed-in user's latest notifications. | Borrower |
| GET | `/api/my/notifications/unread-count` | Returns the unread notification count. | Borrower |
| PATCH | `/api/notifications/:id/read` | Marks one of the user's notifications as read. | Borrower |
| GET | `/api/calendar/status` | Checks Google configuration and the signed-in account's connection; admins also see Gmail sender authorization status. | Yes |
| GET | `/api/calendar/connect` | Starts Google OAuth for Calendar; admins are also asked for Gmail send access. | Yes |
| GET | `/api/calendar/callback` | Completes the Google OAuth connection. | OAuth session |
| DELETE | `/api/calendar/connection` | Disconnects the signed-in account's Google connection. | Yes |
| GET | `/api/admin/overview` | Returns dashboard totals and borrowing activity. | Admin |
| GET | `/api/admin/settings/test-mode` | Gets the borrowing test-mode setting. | Admin |
| PATCH | `/api/admin/settings/test-mode` | Enables or disables test mode using `{"enabled":true}` or `{"enabled":false}`. | Admin |
| GET | `/api/admin/users` | Lists account details and request counts for monitoring. | Admin |
| GET | `/api/admin/items` | Lists items and their owners for monitoring. | Admin |
| GET | `/api/admin/borrow-requests` | Lists borrowing and return records for monitoring. | Admin |

**Borrower** means a signed-in student account. **Item owner** means the borrower account that owns the requested listing. The administrator dashboard is read-only except for the test-mode setting.

## 4.0 Local Setup Guide

### 4.1 Requirements

- Node.js 18 or newer
- XAMPP with MySQL
- Google Cloud project and OAuth client if using Calendar or Gmail integrations

Apache is not required; BorrowBox is served by Node.js.

### 4.2 Configure and Run

1. Start **MySQL** from the XAMPP Control Panel.
2. From the project directory, create a local environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Edit `.env` locally. Set passwords for `ADMIN_PASSWORD`, `DEMO_LENDER_PASSWORD`, and `DEMO_BORROWER_PASSWORD` (each must be 8–128 characters). Set account emails if needed. The `.env` file contains private settings and must not be committed.
4. Install dependencies and start the server:

   ```powershell
   npm install
   npm start
   ```

5. Open `http://localhost:3000`. Do not open the HTML files directly.

At startup, BorrowBox creates the configured database (default `borrowbox_db`), application tables, the managed administrator and sample accounts, and enough starter listings to reach five. If the starter listings exist and there are no borrowing requests yet, it also seeds demonstration request states. Existing user listings and requests are preserved.

Default database settings are `localhost:3306`, user `root`, and an empty password. Change `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, or `DB_NAME` in `.env` if your MySQL setup differs. The server requires the three configured account passwords before it starts.

The seeded account emails and passwords are controlled by `ADMIN_EMAIL` / `ADMIN_PASSWORD`, `DEMO_LENDER_EMAIL` / `DEMO_LENDER_PASSWORD`, and `DEMO_BORROWER_EMAIL` / `DEMO_BORROWER_PASSWORD`. The default demo email addresses end in `.local` and are not real inboxes. Use an account with a real registered email address to test password recovery.

### 4.3 Google Calendar and OAuth Setup

1. In [Google Cloud Console](https://console.cloud.google.com/), select or create a project and enable the **Google Calendar API**. Enable the **Gmail API** as well if email notifications and password-reset emails are required.
2. Configure **Google Auth Platform** and create a **Web application** OAuth client. Add this authorized redirect URI exactly:

   ```text
   http://localhost:3000/api/calendar/callback
   ```

3. Configure the OAuth audience. For an organization-only application, connect only Google accounts from that organization. To test with accounts outside it, use **External** audience with **Testing** status and add each administrator and borrower Google account as a test user.
4. Copy the OAuth client ID and secret into `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in `.env`. Set `GOOGLE_REDIRECT_URI` to the exact redirect URI registered with Google.
5. Generate session and token-encryption secrets in PowerShell:

   ```powershell
   node -e "console.log('SESSION_SECRET=' + require('crypto').randomBytes(32).toString('hex')); console.log('TOKEN_ENCRYPTION_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
   ```

   Put the values into `.env`. Keep `TOKEN_ENCRYPTION_KEY` stable: changing or losing it means connected Google accounts must reconnect.
6. Restart BorrowBox. Each borrower connects their Google account from **Account settings**. When the administrator connects Google, grant Gmail send access too.

External OAuth apps left in Testing are limited to listed test users; authorizations for scopes beyond basic identity can expire after seven days. Workspace administrators may also restrict external applications.

### 4.4 Gmail Notifications and Password Recovery

- The **administrator's** connected Google account is the shared sender for borrowing notifications and password-reset emails. Connecting only a borrower's Google account does not authorize email sending.
- Borrowing notifications go to the recipient's connected Google email when available, or their registered BorrowBox email otherwise. Password-reset links go to the account's registered email.
- Set `APP_BASE_URL` in `.env` to the address users can open from their email. It defaults to `http://localhost:3000`, which is suitable only when the recipient can access that same computer.
- For password recovery, enter the exact email registered to the account. The request response is intentionally generic. Check the server terminal for Gmail delivery errors and check the inbox's spam folder.

### 4.5 Borrowing Test Mode

Borrowing test mode is off by default and can be toggled by an administrator on the Admin dashboard. When enabled, requests and owner approvals do not require a borrower's Google Calendar connection or scheduled listing dates. If a borrower is connected and the item has scheduled dates, approval still attempts to add the Calendar event; if event creation fails, test-mode approval continues. Test mode does not configure or bypass Gmail email sending.

## 5.0 Data and Security Notes

The database includes:

- `users` — borrower and administrator accounts
- `item` — listings, owners, availability, and schedule
- `borrow_requests` — requests, decisions, and return status
- `notifications` — unread and read activity updates
- `password_reset_tokens` — hashed, one-time tokens that expire after one hour
- `app_settings` — persistent application settings, including test mode
- `managed_account_passwords` — hashes used to track configured seed-account passwords

Passwords are stored as bcrypt hashes. Google refresh tokens are encrypted using `TOKEN_ENCRYPTION_KEY`. Password-reset requests use a generic response to avoid confirming whether an email belongs to an account. The project uses Express's in-memory session store, which is suitable for local development but not for a public multi-instance deployment. A production deployment should use HTTPS, a persistent session store, a private stable `SESSION_SECRET`, and an externally reachable `APP_BASE_URL`.
