# Pixel River Financial – Sprint 2

Two apps, linked with Docker Compose:

- **studentportfolio** (frontend, static via Nginx) → http://localhost:8080  
  Links users to the banking app.
- **banking-backend** (Flask + MongoDB) → http://localhost:5000  
  Features: Register, Login, Dashboard (balance), Deposit, Withdraw, Logout.

## How to run

```powershell
docker compose up --build -d
```
