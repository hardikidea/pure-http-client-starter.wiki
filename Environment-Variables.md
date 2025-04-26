

```bash
# 🛠 Environment Variables

✅ Environment separated for Dev, Stage, Production.
```
---

## 🖥 Frontend (Vite App)

| File | Usage |
|:-----|:------|
| apps/frontend/.env.dev | Development API URL |
| apps/frontend/.env.stage | Staging API URL |
| apps/frontend/.env.prod | Production API URL |

✅ Always use `VITE_API_URL`

---

## 🖥 Backend (Express API Server)

| File | Usage |
|:-----|:------|
| apps/backend/.env.dev | Development port |
| apps/backend/.env.stage | Staging port |
| apps/backend/.env.prod | Production port |

✅ Always use `PORT`

---

## 🛡 Loading Variables

✅ Frontend: Vite auto-loads `.env.*`  
✅ Backend: dotenv loads `.env.*` manually

✅ No hard-coded values.

---
