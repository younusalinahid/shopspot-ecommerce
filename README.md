# ShopSpot E-commerce

React (frontend) + Spring Boot (backend) + MySQL 8, all run together with Docker.

| Service  | URL                     |
|----------|-------------------------|
| Frontend | http://localhost:3000   |
| Backend  | http://localhost:8080   |
| MySQL    | localhost:3306 (user `root`, password `root`, database `ecommerce`) |

---

## 1. Prerequisites

- **Docker Desktop** (Windows/Mac) or Docker Engine with the Compose plugin (Linux)
  - Download: https://www.docker.com/products/docker-desktop/
  - On Windows, WSL 2 must be enabled (the Docker Desktop installer offers to set it up).
- **Git**
- Free ports: `3000`, `8080`, `3306`. Stop any local XAMPP/MySQL first.
- At least 4 GB of RAM allocated to Docker.

Check that Docker works:

```bash
docker --version
docker compose version
```

> If `docker` is not recognized on Windows, open Docker Desktop once, then close and reopen your terminal.

---

## 2. Get the project

```bash
git clone <repo-url>
cd shopspot-ecommerce
```

---

## 3. Create the `.env` file (required)

`.env` is not committed to git, so you have to create it. A template, `.env.example`, is provided. Copy it:

```bash
# Mac / Linux / Git Bash
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

Then open `.env` and fill in the **secret fields** (the empty ones). Every field is explained in comments inside `.env.example`.

**Required:** `JWT_SECRET`. The backend will not start without it. Generate one with:

```bash
openssl rand -base64 48
```

**Optional** (the project runs without them, but the related feature will not work):

| Field | Purpose |
|---|---|
| `ADMIN_PASSWORD` | If set, a default admin account (`ADMIN_EMAIL`) is created on first start |
| `MAIL_PASSWORD` | Gmail App Password, used to send order emails |
| `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `REACT_APP_STRIPE_PUBLISHABLE_KEY` | Stripe payments |
| `GOOGLE_CLIENT_ID/SECRET`, `FACEBOOK_CLIENT_ID/SECRET` | Social login |
| `GROQ_API_KEY`, `OPENROUTER_API_KEY` | AI chatbot, recommendations, image search |

---

## 4. First run

From the project root:

```bash
docker compose up -d --build
```

What happens:

1. The MySQL container starts and, **on first run only**, imports `shopspot-database.sql` (products, banners, users, orders). This can take a few minutes.
2. Once MySQL is healthy, the backend starts.
3. Then the frontend starts.

Follow progress:

```bash
docker compose ps                 # status of all services
docker compose logs -f mysql      # DB import log (Ctrl+C to exit)
docker compose logs -f backend    # ready when you see "Started EcommerceBackendApplication"
docker compose logs -f frontend
```

When everything is `Up`, open **http://localhost:3000**.

> The first build can take 5-10 minutes because dependencies are downloaded. Later runs are much faster.

To log in to the admin panel, use an account with the `ADMIN` role from the `users` table in `shopspot-database.sql` (email: `admin@gmail.com`). Ask the maintainer for the password.

---

## 5. Everyday commands

```bash
docker compose up -d          # start (no rebuild)
docker compose stop           # stop, data is kept
docker compose start          # start stopped containers again
docker compose restart backend
docker compose down           # remove containers, DB data is kept
docker compose ps             # show what is running
```

When you change code:

- **Frontend** (`ecommerce-frontend/src`) is mounted into the container, so saving a file reloads the browser automatically.
- **Backend** changes need a rebuild:

```bash
docker compose up -d --build backend
```

---

## 6. Resetting the database / loading a new SQL file

`shopspot-database.sql` is imported **only when the database volume is empty**. If you change that file, or want a completely fresh database, remove the volume:

```bash
docker compose down -v
docker compose up -d --build
```

> **Warning:** `-v` permanently deletes all data in the Docker database, including products and orders added through the admin panel. Back up first if you need to (below).

### Back up

```bash
docker exec shopspot-ecommerce-mysql-1 mysqldump -uroot -proot ecommerce > backup.sql
```

### Restore

```bash
docker exec -i shopspot-ecommerce-mysql-1 mysql -uroot -proot ecommerce < backup.sql
```

### Open a MySQL shell

```bash
docker exec -it shopspot-ecommerce-mysql-1 mysql -uroot -proot ecommerce
```

Or connect with MySQL Workbench / DBeaver to `localhost:3306`, user `root`, password `root`.

---

## 7. Troubleshooting

| Problem | Fix |
|---|---|
| `docker: command not found` | Install/open Docker Desktop and restart your terminal |
| `port is already allocated` (3306/8080/3000) | Stop whatever uses that port (XAMPP MySQL, an old container). Check with `docker ps` |
| Backend won't start, `JWT_SECRET` error | Make sure `.env` exists in the project root and `JWT_SECRET` is set |
| Backend keeps restarting | MySQL isn't ready yet. Check `docker compose logs mysql` and wait a few minutes |
| No products / empty database | The MySQL import failed. Look for `ERROR` in `docker compose logs mysql`, then run `docker compose down -v` and `docker compose up -d --build` |
| All products show "Out of stock" | Stock is 0. Increase stock in the admin panel |
| Old banners/data still showing | Hard reload the browser: `Ctrl + Shift + R` |
| Very slow first start | Normal: SQL import and builds take time. Watch `docker compose logs -f` |
| Start completely from scratch | `docker compose down -v --rmi local`, then `docker compose up -d --build` |

---

## 8. Project structure

```
shopspot-ecommerce/
├── docker-compose.yml        # MySQL + backend + frontend
├── shopspot-database.sql     # initial DB data (imported on first run)
├── .env.example              # template for .env
├── .env                      # your secrets (create it yourself, not in git)
├── ecommerce-backend/        # Spring Boot API (port 8080)
└── ecommerce-frontend/       # React app (port 3000)
```
