# Cozy Tower Stays

A premium apartment rental platform for **Cozy Tower** in Bonatéki, Douala, Cameroon. Guests can browse apartments, book a stay and manage their bookings, and the staff run everything from an admin dashboard.

🔗 **Live:** https://cozytower.vercel.app

## Features

**For guests**
- Browse apartments, each with its own detail page and image gallery
- Book a stay and choose a payment method (MTN MoMo or Orange Money)
- Sign up, log in, and see your bookings and profile in a personal dashboard
- About and contact pages (WhatsApp contacts), plus embedded TikTok posts

**For admins** (role-based, via `user_roles`)
- Manage apartments, bookings and users
- CMS for apartment images, flyers and site images
- Moderate reviews and manage social posts

> The payment step records the chosen method and confirms the booking. It doesn't charge through a payment gateway yet.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | React 19, TanStack Start & TanStack Router, TypeScript |
| UI | Tailwind CSS v4, shadcn/ui (Radix), lucide-react, Recharts |
| Data | Supabase (Postgres, Auth, Row Level Security), TanStack Query |
| Forms | react-hook-form + zod |
| Build / deploy | Vite, Cloudflare Workers config (`wrangler.jsonc`), Vercel |

## Getting started

```bash
npm install
```

Create a `.env` file with your Supabase project values:

```env
VITE_SUPABASE_URL=https://<project>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<publishable-anon-key>
```

Apply the database schema from `supabase/migrations/` (`supabase db push` with the Supabase CLI), then:

```bash
npm run dev      # start the dev server
npm run build    # production build
npm run lint     # ESLint
```

## Database

Tables (see `supabase/migrations/`): `apartments`, `apartment_images`, `bookings`, `reviews`, `favorites`, `messages`, `profiles`, `user_roles`, `flyers`, `site_images`, `social_posts`.

## Project structure

```
src/
├── routes/        file-based routes (public pages, dashboard, admin.*)
├── components/    Navbar, PageShell, shared UI (components/ui = shadcn)
├── integrations/  Supabase client and generated types
├── lib/           auth context, formatting helpers
supabase/
└── migrations/    SQL schema and RLS policies
```
