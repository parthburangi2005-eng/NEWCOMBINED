# Deployment Guide: Render (API + Database) + Vercel (Frontend)

This app has two parts:
- **Backend API** (Node/Express + Prisma + PostgreSQL) → deploy on **Render**
- **Frontend** (Vite/React) → deploy on **Vercel**

Deploy the **API first**, then the **frontend** (so you can set the API URL in Vercel).

---

## Part 1: Deploy API + Database on Render

### Step 1: Create a Render account and connect your repo

1. Go to [render.com](https://render.com) and sign up / log in.
2. Click **Dashboard** → **New** → **Blueprint** (or **Web Service** if you prefer manual setup).
3. Connect your Git provider (GitHub/GitLab) and select the repository that contains **NEWCOMBINED** (or the folder you merged into).
4. If the app is in a subfolder (e.g. `NEWCOMBINED`), set **Root Directory** to that folder. Otherwise leave blank.

### Step 2: Create the PostgreSQL database

1. In Render Dashboard → **New** → **PostgreSQL**.
2. **Name:** `asset-sync-db` (must match `render.yaml`: `fromDatabase.name`).
3. **Region:** Choose closest to your users.
4. **Plan:** Free (or paid if you prefer).
5. Click **Create Database**.
6. Wait until the DB is **Available**. Copy the **Internal Database URL** (you’ll use it only if you run seed from your machine).

### Step 3: Create the Web Service (API) from Blueprint or manually

**Option A – Using `render.yaml` (Blueprint)**  
1. **New** → **Blueprint**.
2. Connect the repo and select the repo (and **Root Directory** if the app is in a subfolder).
3. Render will read `render.yaml` and create:
   - 1 Web Service (`asset-sync-api`)
   - 1 PostgreSQL database (`asset-sync-db`) if not already created
4. Proceed to **Step 4** to add environment variables.

**Option B – Manual Web Service**  
1. **New** → **Web Service**.
2. Connect the repo, select the repo and **Root Directory** if needed.
3. **Name:** `asset-sync-api`.
4. **Environment:** Node.
5. **Build Command:** `npm install && npm run db:generate && npm run db:push`
6. **Start Command:** `npm run start:api`
7. **Instance Type:** Free (or paid).
8. Under **Environment**, add the variables from Step 4. Under **Database**, attach the PostgreSQL database you created so `DATABASE_URL` is set automatically.

### Step 4: Where to put keys on Render (Environment tab)

Open your **Web Service** → **Environment** tab. Add these variables:

| Key | Where to put it | Value / Notes |
|-----|------------------|----------------|
| `NODE_ENV` | Environment | `production` (often auto-set) |
| `API_PORT` | Environment | `4000` |
| `DATABASE_URL` | **From Database** (recommended) | Link the PostgreSQL database; Render fills this. Do **not** paste the URL manually if you use “Link Database”. |
| `CLERK_SECRET_KEY` | **Secret** (Environment) | From [Clerk Dashboard](https://dashboard.clerk.com) → API Keys → **Secret key** |
| `CLERK_PUBLISHABLE_KEY` | **Secret** (Environment) | From Clerk → API Keys → **Publishable key** |
| `FRONTEND_ORIGIN` | Environment | Your Vercel frontend URL, e.g. `https://your-app.vercel.app` (no trailing slash). Add multiple origins comma-separated if needed. |

**Checkboxes on Render (Environment):**

- For **CLERK_SECRET_KEY** and **CLERK_PUBLISHABLE_KEY**: use **“Secret”** (lock icon) so they are encrypted.
- You do **not** need to check “Expose to build” for these; the API only uses them at runtime.

### Step 5: Deploy and get the API URL

1. Click **Create Web Service** (or **Save** if editing).
2. Wait for the build to finish (build runs `db:generate` and `db:push`).
3. Once live, note the service URL, e.g. `https://asset-sync-api.onrender.com` (no trailing slash). This is your **API URL** for Vercel.

### Step 6: Load demo data (companies and labs) – one time

The app uses **db:push** (no migrations). To load demo data:

1. In Render Dashboard → your **PostgreSQL** database → **Info** → copy **Internal Database URL** (or External if you’re not on Render’s network).
2. On your **local machine** (in the project folder, e.g. `NEWCOMBINED`), create a `.env` with:
   - `DATABASE_URL=<paste the Render Internal or External URL>`
3. Run:
   ```bash
   npm run db:seed
   ```
4. Demo companies and labs will be created. You can delete the local `.env` or keep it for future seeds.

---

## Part 2: Deploy Frontend on Vercel

### Step 1: Create Vercel project and connect repo

1. Go to [vercel.com](https://vercel.com) and sign up / log in.
2. **Add New** → **Project** → import your Git repository.
3. If the app is in a subfolder (e.g. `NEWCOMBINED`), set **Root Directory** to that folder.

### Step 2: Configure build settings (check these)

In the project **Settings** or during import, set:

| Setting | Value | Checkbox / Note |
|--------|--------|------------------|
| **Framework Preset** | Vite | Select **Vite** (Vercel usually detects it). |
| **Build Command** | `npm run build` | Leave default or set explicitly. |
| **Output Directory** | `dist` | Leave default. |
| **Install Command** | `npm install` | Default. |

**Checkboxes:**

- **Override** (Build Command / Output Directory): only check if you need to override; default is fine.
- Do **not** disable “Build” unless you’re only hosting static files.

### Step 3: Where to put keys on Vercel (Environment Variables)

Go to **Project** → **Settings** → **Environment Variables**. Add:

| Key | Value | Environment | Expose to Build |
|-----|--------|-------------|------------------|
| `VITE_CLERK_PUBLISHABLE_KEY` | Your Clerk **Publishable key** (same as backend) | Production, Preview, Development (as needed) | **Yes** (must be checked so the frontend build can embed it). |
| `VITE_API_URL` | Your Render API URL, e.g. `https://asset-sync-api.onrender.com` (no trailing slash) | Production, Preview, Development (as needed) | **Yes** (required for the frontend to call the API). |

**Checkboxes on Vercel:**

- **Environment:** Check **Production** (and **Preview** / **Development** if you want the same keys for preview and local).
- **Expose to Build:** For **VITE_*** variables you **must** check **“Expose to Build”** (or “Available during Build”) so Vite can inject them at `npm run build`. Otherwise the app will use `undefined` or fallback.

### Step 4: Deploy

1. Click **Deploy** (or push to the connected branch).
2. Wait for the build. The frontend will be available at `https://your-project.vercel.app`.

### Step 5: Finish CORS (back on Render)

1. In Render → your **Web Service** → **Environment**.
2. Set **FRONTEND_ORIGIN** to your Vercel URL, e.g. `https://your-project.vercel.app` (comma-separated if you have multiple).
3. Save; Render will redeploy if needed. Now the browser can call your API from the Vercel frontend.

---

## Summary: Where to put each key

| Key | Render (API) | Vercel (Frontend) | Notes |
|-----|--------------|-------------------|--------|
| `CLERK_SECRET_KEY` | ✅ Environment (Secret) | ❌ | Backend only. |
| `CLERK_PUBLISHABLE_KEY` | ✅ Environment (Secret) | ❌ | Backend only (Clerk middleware). |
| `VITE_CLERK_PUBLISHABLE_KEY` | ❌ | ✅ Env var, **Expose to Build = Yes** | Frontend only. |
| `DATABASE_URL` | ✅ From linked DB (or env) | ❌ | Backend only. |
| `VITE_API_URL` | ❌ | ✅ Env var, **Expose to Build = Yes** | Must be your Render API URL. |
| `FRONTEND_ORIGIN` | ✅ Your Vercel URL | ❌ | CORS for the frontend. |

---

## Checklist before go-live

- [ ] Render: Web Service build succeeds (`db:generate` + `db:push`).
- [ ] Render: Environment variables set (Clerk keys, `FRONTEND_ORIGIN`); database linked so `DATABASE_URL` is set.
- [ ] Render: Health check passes (`/api/health` returns 200).
- [ ] Seed run once so demo companies and labs exist.
- [ ] Vercel: `VITE_CLERK_PUBLISHABLE_KEY` and `VITE_API_URL` set with **Expose to Build** checked.
- [ ] Vercel: Build succeeds and site loads.
- [ ] You can sign in (Clerk) and see labs/dashboard from the Vercel URL.

---

## Troubleshooting

- **CORS errors:** Ensure `FRONTEND_ORIGIN` on Render exactly matches your Vercel URL (protocol + domain, no trailing slash).
- **API 401 / auth errors:** Ensure Clerk keys match between Render and Vercel and that in Clerk Dashboard you added the Vercel domain to allowed origins.
- **Blank page or wrong API URL:** Ensure `VITE_API_URL` is set on Vercel and **Expose to Build** is checked, then redeploy.
- **Database connection failed on Render:** Ensure the PostgreSQL service is linked to the Web Service so `DATABASE_URL` is set automatically.
