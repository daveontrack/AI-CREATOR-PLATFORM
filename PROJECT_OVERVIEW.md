# AI Creator Platform (Creatr) - Project Overview

## 1. What is the AI Creator Platform?

The AI Creator Platform (brand name: Creatr) is a full-stack web app for content creators.
It helps a creator write, edit, publish, and manage blog posts.
It also helps the creator grow an audience through a public profile, a feed, comments, likes, and followers.
The app uses AI to write and improve content, and to transform images.

## 2. What problem does it solve?

Creating content takes a lot of time.
Creators must write, format, find images, publish, and track results by hand.
This platform puts these steps in one place.
It uses AI to draft and improve posts.
It handles image upload and editing.
It gives analytics so the creator knows what works.

## 3. Who are the target users?

- Bloggers and writers who publish articles.
- Newsletter creators who share updates with readers.
- Content strategists who plan and schedule posts.
- New creators who want a simple way to start publishing.
- Readers who want to discover content in a feed.

## 4. What makes it different?

- AI writing assistant drafts full posts from a title, category, and tags.
- AI content improvement: expand, simplify, or enhance existing text.
- Built-in image studio: upload, crop, remove background, add text overlays.
- One draft at a time with auto-save, so work is not lost.
- Public profiles and a discovery feed for audience growth.
- Dashboard with views, likes, comments, followers, and a 30-day chart.

## 5. Purpose

The purpose is to let one person do the work of a small content team.
The creator focuses on ideas.
The platform handles writing help, media, publishing, and analytics.

## 6. Implemented features

### Account and profile
- Sign up and sign in with Clerk.
- Set a unique username for a public profile.
- Public profile page with the user's published posts.

### Content creation and editing
- Rich text editor (React Quill) for writing posts.
- Create, edit, and delete posts.
- Draft system with one active draft per user.
- Auto-save every 30 seconds while writing.
- Add title, category, tags, and featured image.
- Publish now or schedule for later (date and time field).
- AI generate full blog content from a title.
- AI improve content: enhance, expand, simplify.

### Media
- Upload images to ImageKit.
- Transform images: resize, crop, smart crop, background removal, drop shadow, text overlay.
- Use transformed image as featured or inline image.

### Publishing and discovery
- Public feed of published posts.
- Trending posts (last 7 days by views and likes).
- Suggested users to follow.
- View count tracking per post.
- Daily view stats for charts.

### Engagement
- Comments on published posts (authenticated users).
- Likes on posts.
- Follow and unfollow users.
- Followers and following lists.

### Analytics
- Dashboard with total views, likes, comments, followers.
- Growth percentages.
- Recent posts list with status and counts.
- Recent activity feed (likes, comments, follows).
- Daily views chart for the last 30 days.

## 7. Future / planned features

These are mentioned in the UI or code but not yet implemented:

- Post duplication (button shows "coming soon").
- Scheduled publishing status (only draft and published exist; scheduledFor is stored but not used as a status).
- Email newsletter sending (testimonials mention it; not implemented).
- SEO recommendations and optimization (listed as a feature; not implemented).
- Plagiarism detection (listed as a feature; not implemented).
- Unsplash image search (env var exists; no search UI).
- Content discovery filters and search beyond title.
- Email notifications for new followers or comments.
- Role-based access or team workspaces.
- Monetization or paid content.

## 8. Tech stack

- Frontend: Next.js 15 (App Router), React 19, Tailwind CSS 4.
- UI: shadcn/ui, Radix UI, lucide-react, sonner.
- Forms: react-hook-form, zod.
- Editor: react-quill-new.
- Charts: react-chartjs-2.
- Auth: Clerk.
- Database and backend: Convex.
- AI: Google Gemini (gemini-1.5-flash).
- Media: ImageKit.
- Language: JavaScript.

## 9. Five-minute demo flow

1. Open the home page. Show the value proposition and features.
2. Sign in with Clerk.
3. Open the dashboard. Show analytics cards and the daily views chart.
4. Click "Create New Post". Show the editor and AI content generation.
5. Upload and transform an image. Insert it into the post.
6. Publish the post.
7. Open the public feed. Show the new post and trending section.
8. Open a public profile. Show followers and following.
9. Return to the dashboard. Show updated analytics and recent activity.

## 10. Notes

- Environment variables are listed in `.env` and `README.md`.
- The app needs Clerk, Convex, ImageKit, and Gemini keys to run.
- Vulnerabilities reported by npm were not fixed; run `npm audit` if needed.
