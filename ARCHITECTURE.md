# VYNZA System Architecture & API Specification

See [phase 0-4 updates](PHASES-0-4.md) for current authentication, streaming and history behavior.

## 1. System Overview

VYNZA is a scalable, modern music streaming ecosystem consisting of:
- **Backend**: Go-based high performance RESTful API with SQLite for local development or PostgreSQL via DATABASE_URL, JWT authentication, role-based access control (User & Admin), audio streaming endpoint with HTTP Range support, audio/cover file uploads and catalog management.
- **WebApp**: React + TypeScript + Vite web music player with modern dark/purple aesthetic, real-time audio playback bar, queue management, library/playlist support, discovery, and search.
- **AdminDashboard**: React + TypeScript + Vite administrative dashboard with statistics, song/album/artist catalog CRUD management, and user oversight.
- **AndroidApp**: Native Kotlin Android application architecture with Retrofit / OkHttp API clients, basic ExoPlayer integration and a starter activity.
- **LandingPage**: Official modern landing page showcasing VYNZA branding, download links, and features.

```
                  +----------------------------------------------+
                  |               Client Tier                    |
                  |                                              |
                  |   [ WebApp (React) ]    [ AndroidApp (Kotlin)]
                  |            \                  /              |
                  |             \                /               |
                  |     [ AdminDashboard (React) ]               |
                  +-----------------------+----------------------+
                                          |
                                          | HTTPS / REST & Audio Streaming (HTTP Range)
                                          v
                  +----------------------------------------------+
                  |               VYNZA Backend (Go)             |
                  |  - Router & CORS Middleware                  |
                  |  - JWT Auth & Role Middleware                |
                  |  - Music Streaming & Static Assets           |
                  |  - Catalog & Playlist Handlers               |
                  |  - Analytics & Admin Endpoints               |
                  +-----------------------+----------------------+
                                          |
                                          v
                  +----------------------------------------------+
                  |                 Data Tier                    |
                  |  - SQLite (vynza.db)                         |
                  |  - Audio Storage (/uploads/audio)            |
                  |  - Artwork Storage (/uploads/covers)         |
                  +----------------------------------------------+
```

## 2. API Contract Specification

Base URL: `http://localhost:8085/api/v1`

### Authentication & User
- `POST /auth/register` - Register a new listener `{ username, email, password }`
- `POST /auth/login` - Authenticate `{ email, password }` -> `{ token, user: { id, username, email, role } }`
- `GET /auth/me` - Get current authenticated user profile

- `PUT /profile` updates the signed-in user's username and HTTPS avatar URL. The role and email cannot be modified here.
- `GET /history` returns the 30 most recent distinct song IDs. `POST /history` accepts `{"song_id":1}`.
- `GET /playback` returns 204 for a new listener. `PUT /playback` accepts `{"song_id":1,"position":42.5,"queue":[2,3],"revision":0}`. Send revision 0 only on first save. Use the last returned revision for updates. A 409 indicates another client saved a newer revision.

### Catalog & Music Discovery
- `GET /discovery` returns trending and recommended song IDs. Trends rank distinct listeners over seven days, then plays. Authenticated recommendations weight favorite genres and listening history and exclude previously heard or liked tracks.

- `GET /songs` - List songs (supports `?search=`, `?genre=`, `?artist_id=`)
- `GET /songs/:id` - Song details
- `GET /songs/:id/stream` - Audio streaming endpoint (supports `Range: bytes=start-end`)
- `GET /artists` - List artists
- `GET /artists/:id` - Artist detail with albums and top songs
- `GET /albums` - List albums
- `GET /albums/:id` - Album detail with tracklist

### Playlists & Favorites (User)
- `GET /playlists` - User's playlists
- `POST /playlists` - Create playlist `{ title, description }`
- `GET /playlists/:id` - Get a playlist owned by the current account with its tracks
- `POST /playlists/:id/songs` - Add song to playlist `{ song_id }`
- `DELETE /playlists/:id/songs/:song_id` - Remove song from playlist
- `GET /favorites` - User favorite songs
- `POST /favorites/:song_id` - Add song to favorites
- `DELETE /favorites/:song_id` - Remove song from favorites

### Admin Endpoints (Requires Admin Role)
- `GET /admin/stats` - Total songs, artists, albums, users, total streams
- `POST /admin/songs` - Upload/create song (multipart/form-data: title, artist_id, album_id, duration, audio file, cover file)
- `PUT /admin/songs/:id` - Update title and genre with optional LRC lyrics in a JSON object
- `DELETE /admin/songs/:id` - Delete song
- `POST /admin/artists` - Create artist
- `POST /admin/albums` - Create album
- `GET /admin/users` - Manage users
