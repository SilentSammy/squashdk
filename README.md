# squashdk

PHP/MySQL management system for Squash DK: contacts, bookings (actividades), and
related administrative tools.

## Cloning

This is a private repository, so you'll need push/pull access and to be
authenticated with GitHub (e.g. via `gh auth login` or an SSH key) before cloning.

### Linux / macOS

```bash
git clone https://github.com/SilentSammy/squashdk.git
```

### Windows (PowerShell / Git Bash)

```powershell
git clone https://github.com/SilentSammy/squashdk.git
```

## Setup

1. Copy the `.example` config files and fill in real credentials:
   ```bash
   cp incl/connect.incl.example incl/connect.incl
   cp incl/connect_trucks.incl.example incl/connect_trucks.incl
   cp python/db.py.example python/db.py
   ```
2. Edit each copied file and replace `YOUR_DB_PASSWORD_HERE` with the real database password.
3. Point your web server's document root at this directory (PHP 8 + MySQL/MariaDB with the `mysqli` extension).

**Never commit `incl/connect.incl`, `incl/connect_trucks.incl`, or `python/db.py`** —
they're gitignored on purpose since they hold real credentials.
