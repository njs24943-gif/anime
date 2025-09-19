KeyAnimeListApps - Full Stack Project Summary

📋 Project Overview

KeyAnimeListApps adalah platform streaming anime modern dengan fitur sosial yang dibangun menggunakan Next.js 14 dan Supabase. Aplikasi ini menggabungkan fitur-fitur MyAnimeList, Facebook, Discord, dan Netflix Party.

🏗️ Technology Stack

Frontend

· Next.js 14 dengan App Router
· TypeScript untuk type safety
· TailwindCSS untuk styling
· shadcn/ui untuk komponen UI
· Framer Motion untuk animasi

Backend & Database

· Supabase untuk:
  · Authentication
  · PostgreSQL Database
  · Realtime functionality
  · Storage

Additional Libraries

· date-fns untuk manipulasi tanggal
· recharts untuk chart di dashboard admin
· web-push untuk notifications
· lucide-react untuk icons

📁 Project Structure

```
key-anime-list-app/
├── app/
│   ├── (auth)/                 # Authentication pages
│   │   ├── login/
│   │   │   └── page.tsx
│   │   └── register/
│   │       └── page.tsx
│   ├── admin/                  # Admin dashboard
│   │   ├── page.tsx
│   │   └── layout.tsx
│   ├── anime/                  # Anime pages
│   │   ├── page.tsx           # Anime list
│   │   ├── [slug]/            # Dynamic anime detail
│   │   │   └── page.tsx
│   │   └── [slug]/
│   │       └── [episode]/     # Dynamic episode pages
│   │           └── page.tsx
│   ├── chat/                   # Chat feature
│   │   └── page.tsx
│   ├── friends/                # Friends feature
│   │   └── page.tsx
│   ├── profile/                # User profile
│   │   └── page.tsx
│   ├── watch/                  # Watch party feature
│   │   └── [slug]/
│   │       └── [episode]/
│   │           └── page.tsx
│   ├── globals.css            # Global styles
│   ├── layout.tsx             # Root layout
│   ├── page.tsx               # Homepage
│   └── api/                   # API routes
│       ├── anime/
│       │   └── route.ts
│       ├── chat/
│       │   └── route.ts
│       ├── friends/
│       │   └── route.ts
│       ├── notifications/
│       │   └── route.ts
│       └── webpush/
│           └── register/
│               └── route.ts
├── components/
│   ├── ui/                    # UI components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── label.tsx
│   │   ├── dialog.tsx
│   │   ├── toast.tsx
│   │   ├── toaster.tsx
│   │   ├── select.tsx
│   │   ├── skeleton.tsx
│   │   └── ...
│   ├── anime/                 # Anime-specific components
│   │   ├── anime-grid.tsx
│   │   ├── anime-card.tsx
│   │   ├── search-anime.tsx
│   │   ├── episode-list.tsx
│   │   └── ...
│   ├── chat/                  # Chat components
│   │   ├── chat-window.tsx
│   │   ├── message-list.tsx
│   │   ├── message-input.tsx
│   │   └── ...
│   ├── friends/               # Friends components
│   │   ├── friends-list.tsx
│   │   ├── friend-request.tsx
│   │   └── ...
│   ├── admin/                 # Admin components
│   │   ├── admin-stats.tsx
│   │   ├── manage-ads.tsx
│   │   ├── manage-users.tsx
│   │   └── ...
│   ├── watch/                 # Watch party components
│   │   ├── watch-player.tsx
│   │   ├── watch-chat.tsx
│   │   ├── watch-users.tsx
│   │   └── ...
│   ├── theme-provider.tsx     # Theme provider
│   ├── navbar.tsx             # Navigation bar
│   └── ...
├── lib/
│   ├── supabase/              # Supabase clients
│   │   ├── client.ts
│   │   └── server.ts
│   ├── api/                   # API functions
│   │   └── otakudesu.ts
│   ├── utils.ts               # Utility functions
│   └── ...
├── types/
│   └── index.ts               # TypeScript types
├── public/
│   ├── sw.js                  # Service worker
│   ├── hero-banner.jpg        # Hero image
│   └── placeholder-anime.jpg  # Fallback image
├── tailwind.config.js         # Tailwind config
├── postcss.config.js          # PostCSS config
├── next.config.js             # Next.js config
└── package.json               # Dependencies
```

🗄️ Database Schema (Supabase)

Tables

1. profiles
   · id (uuid, primary key, references auth.users)
   · username (text, unique)
   · avatar (text)
   · bio (text)
   · role (text, default 'pengunjung')
   · banned (boolean, default false)
   · created_at (timestamp)
   · updated_at (timestamp)
2. ads
   · id (uuid, primary key)
   · title (text)
   · image (text)
   · url (text)
   · created_at (timestamp)
   · updated_at (timestamp)
3. friends
   · id (uuid, primary key)
   · requester (uuid, references profiles)
   · receiver (uuid, references profiles)
   · status (text, enum: pending, accepted, rejected)
   · created_at (timestamp)
   · updated_at (timestamp)
4. messages
   · id (uuid, primary key)
   · sender_id (uuid, references profiles)
   · receiver_id (uuid, references profiles)
   · message (text)
   · created_at (timestamp)
5. watch_chat
   · id (uuid, primary key)
   · room_id (text)
   · user_id (uuid, references profiles)
   · message (text)
   · created_at (timestamp)
6. notifications
   · id (uuid, primary key)
   · user_id (uuid, references profiles)
   · title (text)
   · message (text)
   · type (text)
   · read (boolean, default false)
   · created_at (timestamp)

🌐 API Integration

External API (Ryzumi API)

Base URL: https://api.ryzumi.vip/api/otakudesu

Endpoints:

· GET /genre - Get all genres
· GET /jadwal - Get schedule
· GET /anime - Search anime (params: search, page, genre, type)
· GET /anime-info - Get anime details (param: slug)
· GET /anime/episode - Get episode data (params: slug, episode)
· GET /download/batch - Get batch download links (param: slug)

Rate Limit: 3 requests per second

Internal API Routes

· GET /api/anime - Proxy to Ryzumi API with caching
· POST /api/chat - Handle chat messages
· POST /api/friends - Handle friend requests
· POST /api/notifications - Send notifications
· POST /api/webpush/register - Register for web push notifications

🔐 Authentication & Authorization

· Supabase Auth untuk authentication
· Role-based access control:
  · pengunjung - User biasa
  · admin - Akses ke dashboard admin
· Protected routes dengan middleware
· Auto-create profile pada registrasi

✨ Key Features

1. Authentication & User Management

· Login/register dengan Supabase Auth
· Profile management (username, avatar, bio)
· Role-based access control
· User banning system

2. Anime Streaming

· Integrasi dengan Ryzumi API
· Pencarian anime dengan filter
· Detail anime dengan informasi lengkap
· Player iframe untuk streaming
· Download links

3. Social Features

· Sistem pertemanan (kirim/terima request)
· Chat privat real-time
· Notifikasi untuk pesan dan aktivitas teman

4. Watch Party

· Nonton bareng dengan live chat
· Presence tracking (siapa yang online)
· Room berdasarkan anime dan episode
· Real-time messaging dengan Supabase Realtime

5. Admin Dashboard

· Kelola iklan (CRUD operations)
· Kelola user (ban/unban, role management)
· Statistik penggunaan aplikasi

6. Notifications

· Web push notifications
· Notifikasi untuk pesan, pertemanan, dan aktivitas
· Admin notifications untuk promosi

7. SEO Optimization

· Dynamic metadata untuk halaman anime
· OG tags untuk social sharing
· Structured data untuk improve SEO

🚀 Deployment

Prerequisites

· Node.js 18+
· Supabase account
· Vercel account (optional)

Environment Variables

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Next.js
NEXTAUTH_SECRET=your_nextauth_secret
NEXTAUTH_URL=http://localhost:3000

# Web Push (Optional)
VAPID_PUBLIC_KEY=your_vapid_public_key
VAPID_PRIVATE_KEY=your_vapid_private_key
```

Setup Instructions

1. Clone repository
   ```bash
   git clone <repository-url>
   cd key-anime-list-app
   ```
2. Install dependencies
   ```bash
   npm install
   ```
3. Setup environment variables
   · Copy .env.example to .env.local
   · Isi nilai yang sesuai
4. Setup database
   · Jalankan skrip SQL di Supabase SQL Editor
   · Enable Realtime untuk tables yang diperlukan
5. Run development server
   ```bash
   npm run dev
   ```
6. Build for production
   ```bash
   npm run build
   npm start
   ```

Deployment Options

1. Vercel (Recommended)
   · Connect repository to Vercel
   · Configure environment variables
   · Automatic deployments on push
2. Other platforms
   · Adapt build settings as needed
   · Ensure Node.js 18+ is supported

📊 Performance Optimization

· Image optimization dengan Next.js Image component
· Incremental Static Regeneration untuk halaman anime
· API response caching untuk reduce external API calls
· Code splitting dengan dynamic imports
· Supabase Realtime untuk efficient real-time updates

🔧 Customization

Theming

· Dark/light mode support
· Customizable color scheme di tailwind.config.js
· shadcn/ui components untuk consistent design

Adding New Features

· Extend database schema sesuai kebutuhan
· Tambah API routes di folder app/api/
· Buat components baru di folder components/

🐛 Troubleshooting

Common Issues

1. API rate limiting
   · Implement caching untuk reduce external API calls
   · Add retry logic dengan exponential backoff
2. Realtime connection issues
   · Check Supabase project configuration
   · Verify Realtime is enabled untuk required tables
3. Authentication problems
   · Verify Supabase URL and anon key
   · Check Row Level Security policies
4. Build errors
   · Ensure all environment variables are set
   · Check TypeScript types and imports

Getting Help

1. Check Supabase documentation untuk authentication and Realtime
2. Refer to Next.js documentation untuk App Router
3. Check issues di GitHub repository
4. Create new issue dengan detailed description

📝 License

MIT License - feel free to use this project for learning and development purposes.

🔄 Future Enhancements

1. Mobile app dengan React Native
2. Advanced analytics untuk user behavior tracking
3. Payment integration untuk premium features
4. Multi-language support
5. Advanced search filters dan recommendation engine
6. User-generated content (reviews, ratings)
7. Social features (groups, events, forums)

---

This summary provides a comprehensive overview of the KeyAnimeListApps project. For detailed implementation, refer to the actual code files in the repository.


respon api
https://api.ryzumi.vip

GET
/api/otakudesu/genre
Genre List

Get all Genre list.

Parameters
Try it out
No parameters

Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
[
{
"judul": "string",
"slug": "string"
}
]
500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/jadwal
Jadwal List

Get all schedule list.

Parameters
Try it out
No parameters

Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
[
{
"hari": "string",
"anime": [
{
"judul": "string",
"slug": "string"
}
]
}
]
500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/anime
Anime Search

Get info from any params.

Parameters
Try it out
Name	Description
type
string
(query)
Available values : ongoing, complete

--
genre
string
(query)
Available values : action, adventure, comedy, demons, drama, ecchi, fantasy, game, harem, historical, horror, josei, magic, martial-arts, mecha, military, music, mystery, psychological, parody, police, romance, samurai, school, sci-fi, seinen, shoujo, shoujo-ai, shounen, slice-of-life, sports, space, super-power, supernatural, thriller, vampire

--
search
string
(query)
search
page
integer
(query)
page
Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
[
{
"gambar": "string",
"judul": "string",
"slug": "string",
"eps": [
"string"
],
"rate": [
"string"
]
}
]
400	
Parameter tidak diberikan atau tidak valid

500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/anime/episode
Anime Episode

Get per episode anime.

Parameters
Try it out
Name	Description
slug *
string
(query)
slug
Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
{
"judul": "string",
"iframe": "string",
"mirror": {
"m360p": [
{
"nama": "string",
"content": "string"
}
],
"m480p": [
{
"nama": "string",
"content": "string"
}
],
"m720p": [
{
"nama": "string",
"content": "string"
}
],
"additionalProp1": [
{
"nama": "string",
"content": "string"
}
],
"additionalProp2": [
{
"nama": "string",
"content": "string"
}
],
"additionalProp3": [
{
"nama": "string",
"content": "string"
}
]
},
"download": {
"d360pmp4": [
{
"nama": "string",
"href": "string"
}
],
"d480pmp4": [
{
"nama": "string",
"href": "string"
}
],
"d720pmp4": [
{
"nama": "string",
"href": "string"
}
],
"d1080pmp4": [
{
"nama": "string",
"href": "string"
}
],
"d480pmkv": [
{
"nama": "string",
"href": "string"
}
],
"d720pmkv": [
{
"nama": "string",
"href": "string"
}
],
"d1080pmkv": [
{
"nama": "string",
"href": "string"
}
]
}
}
400	
Parameter tidak diberikan atau tidak valid

500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/anime-info
Anime Info

Get detail of anime info.

Parameters
Try it out
Name	Description
slug *
string
(query)
slug
Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
{
"gambar": "string",
"judul": "string",
"nama": "string",
"namaJapan": "string",
"skor": "string",
"produser": "string",
"tipe": "string",
"status": "string",
"totalEpisode": "string",
"durasi": "string",
"rilis": "string",
"studio": "string",
"genre": "string",
"episodes": [
{
"judul": "string",
"slug": "string",
"tanggal": "string"
}
],
"batch": {
"judul": "string",
"slug": "string",
"tanggal": "string"
},
"lengkap": {
"judul": "string",
"slug": "string",
"tanggal": "string"
}
}
400	
Parameter tidak diberikan atau tidak valid

500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/download/batch
DL Batch Link

Get batch link.

Parameters
Try it out
Name	Description
slug *
string
(query)
slug
Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
[
{
"judul": "Charlotte Episode 1 Subtitle Indonesia",
"download": {
"d360pmp4": [
{
"nama": "string",
"href": "string"
}
],
"d480pmp4": [
{
"nama": "string",
"href": "string"
}
],
"d720pmp4": [
{
"nama": "string",
"href": "string"
}
]
}
}
]
400	
Parameter tidak diberikan atau tidak valid

500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/nonce
Nonce Action

For streaming action.

Parameters
Try it out
No parameters

Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
{
"data": "string"
}
500	
Terjadi kesalahan saat memproses permintaan

GET
/api/otakudesu/get-iframe
Iframe Grabber

Get Iframe URL.

Parameters
Try it out
Name	Description
content *
string
(query)
content
nonce *
string
(query)
nonce
Responses
Code	Description
200	
Success

Media type

application/json
Controls Accept header.
Example Value
Schema
{
"iframe": "string"
}
400	
Parameter tidak diberikan atau tidak valid

500	
Terjadi kesalahan saat memproses permintaan


