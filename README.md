# HK Music

A full-stack MERN music streaming application with a Spotify-inspired glassmorphism dark UI, JWT authentication, role-based admin dashboard, Cloudinary-powered song uploads, playlists, favorites, recently played history, and PWA support.

## Tech Stack

**Frontend:** React (Vite), Tailwind CSS, React Router, Axios, Context API, React Icons
**Backend:** Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs, Multer, Cloudinary

## Folder Structure

```
hk-music/
├── backend/
│   ├── config/          # db.js, cloudinary.js
│   ├── middleware/       # auth.js, admin.js, upload.js
│   ├── models/           # User.js, Song.js, Playlist.js
│   ├── controllers/      # authController, songController, playlistController, userController
│   ├── routes/           # authRoutes, songRoutes, playlistRoutes, userRoutes
│   ├── server.js
│   ├── package.json
│   └── .env.example
└── frontend/
    ├── public/            # manifest.json, service-worker.js, icon.svg
    └── src/
        ├── api/axios.js
        ├── context/       # AuthContext.jsx, PlayerContext.jsx
        ├── components/    # Sidebar, BottomNav, Navbar, MusicPlayer, SongCard, ProtectedRoute, AdminRoute
        ├── layouts/       # MainLayout.jsx
        ├── pages/         # Home, Search, Albums, Artists, Playlists, PlaylistDetail, Favorites, RecentlyPlayed, Profile, Login, Register
        ├── pages/admin/   # AdminDashboard, UploadSong, ManageSongs, ViewUsers
        ├── App.jsx
        └── main.jsx
```

## Features

- **Authentication:** Register, Login, Logout, JWT, Protected Routes, Profile editing, role-based Admin access via `ADMIN_EMAIL` in `.env`
- **User:** Home, Search, Albums, Artists, Playlists, Favorites, Recently Played, Music Player (play/pause/next/previous/seek/volume)
- **Admin:** Dashboard with stats, Upload/Edit/Delete songs, View users, Song play statistics
- **Songs:** Cloudinary audio + cover image upload, full CRUD
- **Playlists:** Create, Rename, Delete, Add song, Remove song
- **PWA:** Installable, manifest, service worker with offline caching for static assets

## Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)
- Cloudinary account (free tier works)

## Installation

### 1. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
```

Edit `backend/.env` with your values:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/hkmusic
JWT_SECRET=your_jwt_secret_key_here
ADMIN_EMAIL=admin@hkmusic.com
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
CLIENT_URL=http://localhost:5173
```

> The account that registers with the email matching `ADMIN_EMAIL` automatically becomes an admin and can access `/admin`.

### 2. Frontend Setup

```bash
cd frontend
npm install
cp .env.example .env
```

Edit `frontend/.env` if your backend runs on a different URL:

```
VITE_API_URL=http://localhost:5000/api
```

## Run Commands

### Development

Backend:
```bash
cd backend
npm run dev
```

Frontend:
```bash
cd frontend
npm run dev
```

Visit `http://localhost:5173`.

### Production Build (Frontend)

```bash
cd frontend
npm run build
npm run preview
```

### Production Start (Backend)

```bash
cd backend
npm start
```

## Usage Flow

1. Register a normal account, or register using the email set as `ADMIN_EMAIL` to get admin access.
2. Log in as admin, go to **Admin Dashboard → Upload Song**, fill in title/artist/album/genre, and select a cover image + audio file. Files are uploaded directly to Cloudinary.
3. Browse Home/Search/Albums/Artists as any user, play songs with the bottom music player, favorite songs, and create playlists.
4. Admin can edit or delete songs and view/delete registered users from the dashboard.

## Notes

- All backend files were verified to load and start without syntax errors.
- The frontend was verified with a successful production `vite build`.
- Keep `.env` files out of version control — they're already excluded via `.gitignore`.
