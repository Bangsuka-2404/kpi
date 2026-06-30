# KoBoToolbox Full-Stack Local Deployment & Developer Setup Guide

This repository contains an editable local deployment pipeline for KoBoToolbox (Frontend UI and Backend logic via `kpi`) configured on an Ubuntu/WSL environment.

This guide documents the complete setup process—from the initial installation, resolving Docker port conflicts, configuring developer mode, enabling live code synchronization, monitoring the PostgreSQL database using pgAdmin 4, and finally pushing the project to a personal GitHub repository.

---

# 🛠️ 1. System Prerequisites & Port Mitigation

KoBoToolbox uses Docker containers that include their own instances of **PostgreSQL** and **Redis**.

If PostgreSQL or Redis are already running on Ubuntu/WSL or Windows, Docker cannot bind to the required ports (`5432` and `6379`), causing startup failures such as:

```
Port is already allocated
bind: address already in use
```

## Stop PostgreSQL and Redis inside Ubuntu/WSL

```bash
sudo service postgresql stop
sudo service redis-server stop
```

## Prevent Ubuntu services from starting automatically (Optional)

```bash
sudo systemctl disable postgresql
sudo systemctl disable redis-server
```

## Windows Host Service Trap

If PostgreSQL or Redis are installed directly on Windows:

1. Press **Win + R**
2. Type:

```text
services.msc
```

3. Stop:

- PostgreSQL
- Redis

This ensures Docker containers can exclusively bind to ports:

- **5432** (PostgreSQL)
- **6379** (Redis)

---

# 📥 2. Repository Infrastructure

Your home directory should contain **two sibling repositories**.

Move to your home directory:

```bash
cd ~
```

Clone the installer:

```bash
git clone https://github.com/kobotoolbox/kobo-install.git
```

Clone the editable source repository:

```bash
git clone https://github.com/kobotoolbox/kpi.git
```

Final structure:

```
~
├── kobo-install
└── kpi
```

---

# ⚙️ 3. Interactive Installation Wizard Configuration

Navigate to the installer:

```bash
cd ~/kobo-install
```

Run:

```bash
python3 run.py
```

When prompted, use the following configuration.

| Prompt | Value |
|---------|-------|
| Install location | Press **Enter** (default) |
| Show advanced options | **Yes** |
| Installation type | **On your workstation** |
| Superuser username | `admin` |
| Superuser password | `password` |
| Developer mode | **Yes** |
| KPI files location | `../kpi` |
| npm execution | **Run inside container** |
| PostgreSQL username | `admin` |
| PostgreSQL password | `password` |
| Expose backend ports | **Yes** |

### Why `../kpi` is Important

Using:

```text
../kpi
```

links Docker directly to your editable repository.

Benefits:

- Live file synchronization
- No image rebuilds after every code change
- VS Code edits appear immediately inside the running containers

---

# 🔄 4. Environment Lifecycle Management

## ⚠️ Important

After the installation completes, **do not** repeatedly execute:

```bash
python3 run.py
```

Running the installer again may regenerate configuration files and allow host PostgreSQL or Redis services to reclaim ports.

Instead, always use lifecycle commands.

---

## Start the Environment

```bash
python3 run.py --start
```

Access KoBoToolbox at:

```
http://kf.kobo.local
```

---

## Stop the Environment

```bash
python3 run.py --stop
```

---

## Restart Only the KPI Container

If frontend changes stop updating:

```bash
./run.py -cf restart kpi
```

This clears stale Node/React build caches without restarting the entire stack.

---

# 💻 5. Development Workspace Structure

The `kpi` repository contains both the backend and frontend.

## Backend (Django)

Examples:

```
kobo/
hub/
```

Responsible for:

- Models
- APIs
- Authentication
- Business logic
- Database interactions

---

## Frontend (React)

Located inside:

```
jsapp/
```

Contains:

- React components
- Redux logic
- UI layouts
- Forms
- Styling

---

## Common Frontend Directories

### React Components

```
jsapp/js/components/
```

Examples:

- Dashboard
- Forms
- Buttons
- Layout components

---

### Styling

```
jsapp/scss/
```

Contains:

- SCSS themes
- Variables
- Responsive layouts
- UI styling

---

# 🖥️ 6. Opening the Project in Windows

Navigate to the repository:

```bash
cd ~/kpi
```

Open in Windows File Explorer:

```bash
explorer.exe .
```

Open in VS Code (WSL):

```bash
code .
```

Any file saved in VS Code is automatically synchronized into the Docker containers because developer mode maps the source directory directly.

---

# 🗄️ 7. Live Database Monitoring with pgAdmin 4

Because **Expose backend ports** was enabled during installation, PostgreSQL is accessible from Windows.

Launch **pgAdmin 4**.

Create a new server.

Use the following connection details.

| Setting | Value |
|---------|-------|
| Host | `127.0.0.1` |
| Port | `5432` |
| Database | `koboform` |
| Username | `admin` |
| Password | `password` |

Click **Save**.

---

## Browse Database Tables

Navigate through:

```
Databases
└── koboform
    └── Schemas
        └── public
            └── Tables
```

Useful tables include:

| Table | Purpose |
|--------|----------|
| `auth_user` | Registered users |
| `hub_asset` | Forms and projects |
| `django_migrations` | Migration history |
| `auth_group` | Permission groups |

To inspect data:

Right-click a table →

```
View/Edit Data
```

↓

```
All Rows
```

---

# 🔁 8. Live Development Workflow

Modify code inside:

```
~/kpi
```

Changes are automatically reflected because Docker mounts your local repository into the running containers.

Typical workflow:

1. Edit code
2. Save
3. Browser reload
4. Observe changes immediately

If updates stop appearing:

```bash
./run.py -cf restart kpi
```

---


# 📁 Final Project Structure

```
~
├── kobo-install
│   ├── run.py
│   ├── docker-compose.yml
│   └── ...
│
└── kpi
    ├── jsapp
    ├── hub
    ├── kobo
    ├── manage.py
    └── ...
```


# 🌐 Local URLs

| Service | URL |
|----------|-----|
| KoBoToolbox | http://kf.kobo.local |
| PostgreSQL | 127.0.0.1:5432 |
| Redis | 127.0.0.1:6379 |

---

# 📝 Notes

- Always edit code inside the `kpi` repository.
- Keep `kobo-install` and `kpi` as sibling directories.
- Use `python3 run.py --start` and `python3 run.py --stop` for normal operation.
- Avoid rerunning the installer after the initial setup unless you intentionally want to reconfigure the environment.
- Use pgAdmin 4 to inspect and monitor PostgreSQL tables in real time.
- Push your changes to your personal GitHub repository while keeping the original KoBoToolbox repository configured as the `upstream` remote.

---

## 📄 License

This documentation is intended for educational and development purposes while working with the KoBoToolbox open-source platform. Refer to the official KoBoToolbox repositories for licensing information and upstream project updates.
