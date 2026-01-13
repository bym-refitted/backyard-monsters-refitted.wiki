## 🎥 Tutorial

<a href="https://www.youtube.com/watch?v=DHnbft1AxIw">
  <img src="https://img.youtube.com/vi/DHnbft1AxIw/maxresdefault.jpg" alt="Watch the tutorial" width="600"/>
</a>

<br><br>

## 🔧 Prerequisites

Before proceeding with the setup, please ensure the following tools are installed:

| Tool | Download Link | Notes |
|------|---------------|-------|
| **Git** | [git-scm.com/downloads](https://git-scm.com/downloads) | Required for cloning the repository and version control |
| **PostgreSQL** | [postgresql.org/download](https://www.postgresql.org/download/) | Database server |
| **pgAdmin** | Usually bundled with PostgreSQL | Optional but recommended database management tool |
| **Redis** | [redis-windows releases](https://github.com/redis-windows/redis-windows/releases) | Choose the `cygwin.zip` version (not the service) |
| **Bun** | [bun.com](https://bun.com/docs/installation) | Latest version recommended |
| **Beekeeper Studio** | [beekeeperstudio.io](https://www.beekeeperstudio.io/) | Optional database management tool |


<br><br>

## 🗄️ Database Setup

We have adopted [PostgreSQL](https://www.postgresql.org/) with [MikroORM](https://mikro-orm.io/) due to its advanced transaction handling, JSONB support, and strong consistency guarantees—making it ideal for scalable, high-performance applications.

### ✅ Steps to Set Up PostgreSQL

1. **Download PostgreSQL**  
   [Install it here](https://www.postgresql.org/download/). We recommend allowing the installer to include **pgAdmin** (it should by default).

2. **Set the Password**  
   During installation, set the password for the `postgres` user to `dev12345` — this matches the default in our `.env` file. If you choose a different password, be sure to update `.env`.

3. **Create the Database**  
   Open **pgAdmin**, expand **Servers**, and create a new database called `bym`.

---
<br>

## ⚡ Redis Setup

We use **Redis** to store user tokens, providing fast and efficient in-memory read/writes.

### ✅ Steps to Set Up Redis (Windows)

- [Download Redis for Windows](https://github.com/redis-windows/redis-windows/releases)  
  > Choose the `cygwin.zip` version (not the service).

- Extract the ZIP to a folder (e.g., Desktop).

- Run `redis-server.exe` to launch Redis.

<img src="https://github.com/user-attachments/assets/5c27941f-dcc6-4935-9342-4a3ffe51072c" alt="Redis" width="600"/>

---

<br>

## 🌐 Server Setup

Our backend is a web server built with [Bun](https://bun.com/) and [Koa](https://koajs.com/) written in [TypeScript](https://www.youtube.com/watch?v=zQnBQ4tB3ZA).

### ✅ Getting Started

1. Open your terminal and navigate to the server directory:

   ```bash
   cd server
   ```
2. Install dependencies:
   ```bash
   bun install
   ```
3. Initialize the database tables:
   ```bash
   bun run db:init
   ```
4. Compile and run the server:
   ```bash
   bun run serve
   ```
> If successful, the admin dashboard will be available at http://localhost:3001/

> Configuration can be modified via the `.env` file.

---

<br>

## 🐝 Beekeeper Studio

For managing your database, we recommend using Beekeeper Studio.

## ✅ Connect to PostgreSQL

1. Open Beekeeper → **New Connection** → Select **PostgreSQL**
2. Use the following details:

```yaml
Connection Type:      PostgreSQL
Connection Mode:      Host & Port
Host:                 localhost
Port:                 5432
User:                 postgres
Password:             dev12345 (or your custom one)
Default Database:     bym
```

3. Give it a name and connect.

## Once Connected

- Your tables will appear on the left panel.
- Right-click a table → **View Data**.
- If you haven't run the game yet, tables will be empty.
- After starting the server and running the game, refresh to view populated data.