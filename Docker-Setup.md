## 🎬 Tutorial

<table>
  <tr>
    <td align="center">
      <a href="https://www.youtube.com/watch?v=d7obn2h3GTI">
        <img src="https://img.youtube.com/vi/d7obn2h3GTI/hqdefault.jpg" width="400">
      </a>
    </td>
  </tr>
</table>

<br>
<br>

## 🐳 Prerequisites

Install **Docker Desktop** for your platform from [www.docker.com](https://www.docker.com/products/docker-desktop/)

After installing, open a terminal and verify it works:

```bash
docker --version
```

> 💡 **Windows users:** Docker Desktop requires virtualization to be enabled. If it fails to start, open **Task Manager → Performance → CPU** and check that "Virtualization" is **Enabled**. If it isn't, you'll need to enable it in your BIOS settings.

<br>

## 🚀 Running the Server

From the `server/` directory:

```bash
docker compose up --build
```

On first run, Docker will build the image and initialize the database automatically. Subsequent runs will start instantly.

This will start:

```txt
- API server on port 3001
- PostgreSQL database on port 5432
- Redis on port 6379
```

<br>

## 🛑 Stopping

```bash
docker compose down
```

<br>

## 📋 Viewing Logs

```bash
# All services
docker compose logs

# A specific service e.g. database
docker compose logs db
```

<br>

## 🔧 Troubleshooting

### ❌ Password authentication failed

This usually means you have an existing database volume initialized with a different password. Run a full reset:

```bash
docker compose down -v
docker compose up
```

> ⚠️ **`down -v` deletes all stored data.** Only use this if you want a completely fresh start.