# ⚡ Setup Guide

---

## 1. Clone Repository

```bash
git clone https://github.com/<your-username>/pure-http-client-starter.git
cd pure-http-client-starter

```

## 2. Install Dependencies
```bash

pnpm install

```

## 3. Setup Environment Variables
```bash

Environment files are pre-created:

apps/frontend/.env.dev

apps/backend/.env.dev

✅ Frontend uses VITE_API_URL
✅ Backend uses PORT

```


## 4. Verify Health
```bash

bash check-project-health.sh

✅ Lint
✅ Format
✅ Test
✅ Terraform validate

```

## 5. Start Local Development
```bash

make dev

✅ Frontend at http://localhost:5173
✅ Backend at http://localhost:5000

```bash