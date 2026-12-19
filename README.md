<div align="center">

<!-- Animated header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:2563eb,100:16a34a&height=200&section=header&text=AI%20Creator%20Platform&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Create.%20Publish.%20Grow.&descAlignY=58&descSize=22" width="100%" alt="header"/>

<!-- Typing animation -->
<a href="https://github.com/daveontrack/AI-CREATOR-PLATFORM">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=A855F7&center=true&vCenter=true&width=700&lines=AI-powered+content+creation+platform;Write+smarter+with+Gemini+AI;Upload+%26+transform+images+with+ImageKit;Grow+your+audience+with+analytics" alt="Typing SVG" />
</a>

<br/>

<!-- Badges -->
<p>
  <img src="https://img.shields.io/badge/Next.js-15.4.6-black?style=for-the-badge&logo=next.js" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Tailwind-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/Convex-Backend-FF6B6B?style=for-the-badge" alt="Convex"/>
  <img src="https://img.shields.io/badge/Clerk-Auth-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" alt="Clerk"/>
  <img src="https://img.shields.io/badge/Gemini-AI-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/ImageKit-Media-00A86B?style=for-the-badge" alt="ImageKit"/>
</p>

<p>
  <img src="https://img.shields.io/github/stars/daveontrack/AI-CREATOR-PLATFORM?style=social" alt="stars"/>
  <img src="https://img.shields.io/github/forks/daveontrack/AI-CREATOR-PLATFORM?style=social" alt="forks"/>
  <img src="https://img.shields.io/github/license/daveontrack/AI-CREATOR-PLATFORM?style=social" alt="license"/>
</p>

</div>

---

## ✨ What is this?

**AI Creator Platform** (brand: **Creatr**) is a full-stack web app that helps creators write, publish, and grow.

It brings writing, media, publishing, and analytics into one place.
AI drafts and improves your posts.
ImageKit handles upload and image editing.
Clerk handles sign-in.
Convex stores your data.

> 💡 Built with Next.js 15, React 19, Tailwind CSS 4, Convex, Clerk, Google Gemini, and ImageKit.

---

## 🚀 Features

<table>
<tr>
<td width="50%">

### 🤖 AI Writing
- Generate full blog posts from a title
- Improve content: enhance, expand, simplify
- Smart suggestions for titles and SEO

</td>
<td width="50%">

### 🖼️ Media Studio
- Upload images to ImageKit
- Crop, resize, smart crop
- Remove background, add drop shadow
- Text overlays with custom styling

</td>
</tr>
<tr>
<td width="50%">

### 📝 Content Management
- Rich text editor (React Quill)
- Draft system with auto-save
- Publish now or schedule
- Edit, delete, and organize posts

</td>
<td width="50%">

### 📊 Analytics
- Views, likes, comments, followers
- 30-day daily views chart
- Recent activity feed
- Growth percentages

</td>
</tr>
<tr>
<td width="50%">

### 🌍 Discovery
- Public feed of published posts
- Trending posts (last 7 days)
- Suggested users to follow
- Public creator profiles

</td>
<td width="50%">

### 💬 Engagement
- Comments on posts
- Likes and reactions
- Follow / unfollow users
- Followers and following lists

</td>
</tr>
</table>

---

## 🏗️ How it works

```mermaid
flowchart LR
    A[Creator] --> B[Next.js Frontend]
    B --> C[Clerk Auth]
    B --> D[Convex DB]
    B --> E[Gemini AI]
    B --> F[ImageKit Media]
    D --> G[Analytics & Feed]
    E --> H[AI Content]
    F --> I[Transformed Images]
```

---

## 📁 Project structure

```
ai-creator-platform/
├── app/
│   ├── (auth)/          # Sign in / sign up
│   ├── (public)/        # Feed and public profiles
│   ├── actions/         # Server actions (Gemini AI)
│   ├── api/             # API routes (ImageKit upload)
│   ├── dashboard/       # Creator dashboard
│   ├── layout.js        # Root layout
│   └── page.js          # Landing page
├── components/          # React components
├── convex/              # Convex backend + schema
├── hooks/               # Custom React hooks
├── lib/                 # Utilities and data
├── public/              # Static assets
└── .env                 # Environment variables
```

---

## ⚙️ Getting started

### 1. Clone the repo

```bash
git clone https://github.com/daveontrack/AI-CREATOR-PLATFORM.git
cd AI-CREATOR-PLATFORM
```

### 2. Install packages

```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the root folder. Fill in your keys:

```env
# Deployment used by `npx convex dev`
CONVEX_DEPLOYMENT=

NEXT_PUBLIC_CONVEX_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

CLERK_JWT_ISSUER_DOMAIN=

# Imagekit
NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY=
NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT=
IMAGEKIT_PRIVATE_KEY=

# Unsplash
NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=

# Gemini
GEMINI_API_KEY=
```

### 4. Run Convex

```bash
npx convex dev
```

### 5. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🔑 Services you need

| Service | Purpose | Get keys |
|---------|---------|----------|
| Clerk | Authentication | [clerk.com](https://clerk.com) |
| Convex | Database & backend | [convex.dev](https://convex.dev) |
| ImageKit | Media upload & transform | [imagekit.io](https://imagekit.io) |
| Google Gemini | AI content generation | [ai.google.dev](https://ai.google.dev) |
| Unsplash | Stock images (optional) | [unsplash.com/developers](https://unsplash.com/developers) |

---

## 🛠️ Tech stack

| Layer | Technology |
|-------|------------|
| Framework | Next.js 15 (App Router) |
| UI | React 19, Tailwind CSS 4, shadcn/ui, Radix UI |
| Forms | react-hook-form, zod |
| Editor | react-quill-new |
| Charts | react-chartjs-2 |
| Auth | Clerk |
| Backend | Convex |
| AI | Google Gemini (gemini-1.5-flash) |
| Media | ImageKit |
| Language | JavaScript |

---

## 🗺️ Roadmap

- [x] AI content generation
- [x] AI content improvement
- [x] Image upload and transform
- [x] Draft and publish workflow
- [x] Analytics dashboard
- [x] Public feed and profiles
- [x] Comments, likes, follows
- [ ] Post duplication
- [ ] Scheduled publishing status
- [ ] Email newsletter sending
- [ ] SEO recommendations
- [ ] Plagiarism detection
- [ ] Unsplash image search

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## 📄 License

This project is open source. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

<!-- Footer wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16a34a,50:2563eb,100:7c3aed&height=120&section=footer" width="100%" alt="footer"/>

Made with ❤️ by **RoadsideCoder** · Powered by AI

</div>
