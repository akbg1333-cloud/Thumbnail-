# Video Editor's

Freelancer video showcase: editors sign up, post work (video upload or YouTube link), get star ratings, like videos, browse editors and message them.

- **Frontend:** `frontend/index.html` (plain HTML/CSS/JS, no build step)
- **Backend:** `backend/server.js` (Node.js + Express + SQLite, JWT login, video uploads)

## Run locally
```bash
npm install
cp .env.example .env      # then set JWT_SECRET
npm start                 # http://localhost:3000
```
The backend also serves the frontend, so one command runs everything.

## Push to GitHub
```bash
git init
git add .
git commit -m "Video Editor's: first version"
git branch -M main
git remote add origin https://github.com/<your-username>/video-editors.git
git push -u origin main
```
(Create the empty repo on github.com first. `.env` and the database are in `.gitignore`, so secrets are not uploaded.)

## Deploy (GitHub can't run a backend, so use a host)
**Render.com (easy):**
1. New > Web Service > connect your GitHub repo.
2. Build command: `npm install`  |  Start command: `npm start`
3. Environment variables: `JWT_SECRET` (long random string), `DATA_DIR=/var/data`
4. Add a **Disk** mounted at `/var/data` so the database and uploaded videos survive restarts (the free tier without a disk loses them).

Railway and Fly.io work the same way: build `npm install`, start `npm start`, and mount a persistent volume for `DATA_DIR`.

### Frontend on GitHub Pages (optional)
Put the frontend on Pages and the backend on Render: in `frontend/index.html` set `const API = "https://your-app.onrender.com";`, and on the backend set `CORS_ORIGIN=https://<your-username>.github.io`.

## API summary
| Method | Path | Notes |
|---|---|---|
| POST | /api/auth/register, /api/auth/login | returns token |
| GET/PUT | /api/me | profile |
| GET | /api/works?category=&sort=new\|top&mine=1 | list |
| POST | /api/works | multipart: title, category, youtube, video, description, grad |
| DELETE | /api/works/:id | owner only |
| POST | /api/works/:id/rate | `{stars: 1-5}`, not your own work |
| POST | /api/works/:id/like | toggle |
| GET | /api/editors, /api/stats | public |
| GET/POST | /api/messages | signed in |

Uploads are limited to 200 MB (`MAX_UPLOAD_MB` to change). For a large site, move videos to object storage (S3/Cloudinary) instead of local disk.
