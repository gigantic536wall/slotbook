# SlotBook: online booking for small businesses

**Online appointment booking for barbershops, salons, studios and clinics.**

**Live demo:** [slotbook-omega.vercel.app](https://slotbook-omega.vercel.app) · **Admin panel:**
[slotbook-omega.vercel.app/admin](https://slotbook-omega.vercel.app/admin) (the demo login is shown on the sign-in
page; the data resets every night)

## What it does

A customer opens the booking page, chooses a service, then a staff member or "anyone available", then a day and a
free time, and finally enters a name and contact details. The booking is confirmed on the spot and the customer gets
a private link to view, cancel or delete it later, so no customer account is needed.

The owner works in an admin panel. It shows the schedule of the day for every staff member with daily statistics,
and lets the owner manage services and prices, staff members and the services each of them offers, weekly working
hours with several intervals per day (for example a lunch break), days off and vacations.

## How it is built

**No double bookings, guaranteed by the database.** A PostgreSQL exclusion constraint (`EXCLUDE USING gist` on the
staff member and the time range) rejects overlapping bookings even when two customers book the same slot at the
same moment. The server also re-checks every slot before saving and never trusts the browser. When the customer
chose "anyone available" and someone else was faster, the booking moves to the next free staff member.

**Correct time zones.** Opening hours are stored in the business time zone, and the slot calculation handles the
daylight saving changes in spring and autumn. This logic is covered by unit tests.

**Stable history.** The price is stored with every booking, so changing a price never rewrites past revenue.

**Secure administration.** Passwords are hashed with scrypt, the session is a signed httpOnly cookie, sign-in is
rate-limited, and access is checked both in the route proxy (`proxy.ts`) and in every Server Action.

**English and German.** Pages live under `/en` and `/de`, the language is picked from the browser, and the
dictionaries are typed, so a missing translation fails the build.

**GDPR.** Every booking stores the time of the customer's consent. Customers can delete their own data from the
booking page, and bookings are anonymized automatically after 12 months (`npm run gdpr:cleanup`). The site has a
privacy policy and an Impressum in both languages, uses self-hosted fonts, makes no requests to Google and has no
tracking, so it needs no cookie banner.

**Modern Next.js.** Next.js 16 with Cache Components: the service catalogue is cached, while availability is always
computed fresh.

**Deployment.** The live demo runs on Vercel with a Neon PostgreSQL database in Frankfurt. A daily cron job resets
the demo data and runs the GDPR cleanup. Email confirmations are the next planned feature.

## Tech stack

Next.js 16 · TypeScript · PostgreSQL (Neon) · Prisma · Tailwind CSS · Vitest · Vercel

## Run locally

Requirements: Node.js 22+ and PostgreSQL 14+.

```bash
npm install
cp .env.example .env      # then put your PostgreSQL password into DATABASE_URL
npx prisma migrate deploy # creates tables and constraints
npm run db:seed           # demo barbershop data + admin account from ADMIN_EMAIL / ADMIN_PASSWORD
npm run dev               # http://localhost:3000 (admin: /admin)
npm test                  # unit tests
```
