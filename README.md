# UW HusKey Manager

A web-based team password manager built as a teaching tool for the UW INFO 310 cybersecurity course. The application intentionally contains common security vulnerabilities so students can identify, exploit, and remediate them over the course of the quarter.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Web server | Nginx (reverse proxy) |
| Backend | PHP 7.4 (vanilla, no framework) |
| Database | MySQL |
| Frontend | Bootstrap 4, jQuery 3 |
| Runtime | Docker / Docker Compose |
| Dependencies | Composer (Monolog, PHPUnit) |

---

## Features

- **Authentication** — cookie-based login with a 1-hour session lifetime
- **Role-based access control** — three roles per vault: Owner, Editor, Viewer
- **Vault management** — create, rename, and delete departmental password vaults
- **Password management** — store credentials (URL, username, password, notes) inside vaults, with optional file attachments
- **User management** — admin panel for approving new accounts and editing user roles
- **Self-service registration** — users can request an account (requires admin approval)

---

## Project Structure

```
passwordmanager/
├── docker-compose.yaml          # Orchestrates nginx, php-fpm, and mysql containers
├── nginx-default.conf           # Reverse proxy config, routes PHP requests to php-fpm:9000
├── certs/                       # Self-signed TLS certificates
├── database/
│   └── init.sql                 # Schema + seed data (users, vaults, passwords, permissions)
├── php/
│   └── Dockerfile               # php:7.4-fpm-alpine + mysqli + Composer
└── webapp/
    ├── composer.json
    └── public/                  # Document root served by Nginx
        ├── index.php
        ├── login.php
        ├── logout.php
        ├── components/          # Shared auth middleware and nav bar
        ├── users/               # User management pages (admin-only)
        └── vaults/              # Vault and password management pages
```

---

## Getting Started

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (no local PHP or MySQL needed)

### 1. Clone the repo

```bash
git clone <repo-url>
cd passwordmanager
```

### 2. Create the `.env` file

Create a `.env` file in the `passwordmanager/` directory:

```env
MYSQL_PORT=3306
MYSQL_PASSWORD=supersecretpw
MYSQL_DATABASE=password_manager
MYSQL_USER=user
BUILD_TARGET=backend-php-server
```

> The `.gitignore` excludes this file so credentials are not committed.

### 3. Start the application

```bash
docker-compose up --build
```

The first run pulls images and initialises the database. Subsequent starts are faster.

Open [http://localhost:80](http://localhost:80) in your browser.

### 4. Stop the application

```bash
# In the same terminal
Ctrl + C

# Or from another terminal
docker-compose down
```

---

## Default Credentials

| Username | Password | Role |
|----------|----------|------|
| `username` | `password!` | Viewer |
| `admin` | `password!` | Site Administrator |
| `johndoe` | `password!` | Editor |
| `janedoe` | `password!` | Viewer |

Additional seed users are defined in `database/init.sql`.

---

## Database Schema

| Table | Purpose |
|-------|---------|
| `roles` | Owner / Editor / Viewer enum |
| `users` | Accounts with approval status and default role |
| `vaults` | Named containers for passwords |
| `vault_passwords` | Credentials stored within a vault (supports file attachments) |
| `vault_permissions` | Maps users to vaults with a specific role |

---

## Access Control

Permissions are enforced per vault via the `vault_permissions` table. The `hasPermission()` helper in `components/authorization.php` checks the requested operation against the user's role:

| Operation | Owner | Editor | Viewer |
|-----------|-------|--------|--------|
| Read | Yes | Yes | Yes |
| Create / Edit | Yes | Yes | No |
| Delete | Yes | No | No |

Site administrators bypass all permission checks.

---

## Security Note

This application is **intentionally vulnerable** for educational use. Known issues include (but are not limited to):

- SQL injection in query parameters
- Passwords stored in plain text
- No CSRF protection
- Cookie-only authentication (no HTTPS enforcement)
- Directory-traversal risk in file download handler
- Hardcoded database credentials in PHP source
- Unrestricted file upload stored in a web-accessible directory

**Do not deploy this application on a public-facing server.**

---

## License

MIT © 2024 uw-areifers
