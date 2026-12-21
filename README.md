# Travelog

A hotel price comparison website for New Zealand. You pick where you want to go and your dates, and it shows hotel prices from different booking sites side by side so you can see which one is cheapest.

<img width="1653" height="810" alt="Travelog screenshot" src="https://github.com/user-attachments/assets/1fb3d4b6-7b6b-4098-b713-92c1a6756f84" />

I built this to learn full-stack web development. It's a personal project for education, not a real booking service.

## What it does

- Search by destination, check-in and check-out dates, and number of guests
- Results page you can sort by price or rating, with the search saved in the URL so you can share it
- Each hotel shows its price on every booking site, with the cheapest one highlighted
- Sign up and log in with email and password
- Light and dark mode

Right now the hotels and prices come from sample data in `web/src/lib/hotels.ts`, and the booking site names are made up. Getting real prices is the next step (see below).

## Built with

- Next.js 16 (App Router) and React 19
- TypeScript
- Tailwind CSS v4
- Supabase for login and accounts
- GitHub Actions to check every pull request (build, type check and lint)

## How it started

The first version was a Vite frontend with an Express backend. I rebuilt it in Next.js so the frontend and backend live in one project, and moved everything over to TypeScript. Getting Supabase login to work on both the server and the browser side took the most time.

## Project layout

```
Travelog2.0/
└── web/
    └── src/
        ├── app/             pages: home, search, login, signup, profile, /api/health
        ├── components/      navbar, search bar, date picker, hotel cards, price comparison
        ├── lib/hotels.ts    sample hotel and price data
        ├── lib/supabase/    Supabase setup for the browser, server and middleware
        └── proxy.ts         keeps the login session fresh on each request
```

## Running it locally

You need Node.js 22 or newer and a free Supabase project.

```
git clone https://github.com/Wuuuuu5/Travelog2.0.git
cd Travelog2.0
npm run install:all
```

Make a file called `web/.env.local` with your Supabase details:

```
NEXT_PUBLIC_SUPABASE_URL=your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Then start it:

```
npm run dev
```

and open http://localhost:3000.

## Next steps

- [x] Search results page
- [ ] Real prices from booking sites. I'm learning web scraping for this in a separate project: [hotelscraper](https://github.com/Wuuuuu5/hotelscraper)
- [ ] Save hotels to your profile
- [ ] Map view of results
