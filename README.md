# EventHive

A website for finding events and booking seats. Organizers publish events, visitors book and get QR code tickets, and the organizer scans them at the door.

**[Open the live website](https://eventhive-web-kappa.vercel.app)** or read the **[API documentation](https://eventhive-pro-api.onrender.com/api/docs)**.

> The API runs on a free server that sleeps when nobody uses it. The first visit in a while can take up to a minute.

![The home page, with four tickets that show the dates of the next events](images/home.jpg)

This repository presents the project. The source code is private.

## What it does

### Find an event

Visitors search by name or place, filter by category and date, and see how many seats are left.

![A list of four events with search and filters above it](images/events.jpg)

### Book seats

Up to 10 seats per booking. Free events are confirmed at once, and paid events go through Stripe Checkout. Payments are not switched on for the live website yet, so only free events can be booked there.

![An event page with the date, place and booking form](images/event.jpg)

### Get tickets

Every seat has its own QR code, so the people in a group can arrive separately.

![A confirmed booking with two QR codes](images/tickets.jpg)

### Manage events

Organizers write drafts, publish them, see who booked, and check in tickets with their phone's camera. A ticket works only once.

![An organizer's view of an event and its bookings](images/dashboard.jpg)

### Run the site

Admins manage categories and user roles, and see all events and bookings.

![The admin page with a list of users and their roles](images/admin.jpg)

The screenshots show sample data.

## How it is built

```mermaid
flowchart TD
    Browser --> Website["Website: Next.js on Vercel"]
    Website --> API["API: Express on Render"]
    API --> Database[("PostgreSQL on Neon")]
    API <--> Stripe["Stripe payments"]
```

| Part | Technologies |
| :-- | :-- |
| **Website** | Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query, React Hook Form |
| **API** | Node.js 24, Express 5, TypeScript, Prisma 7, Zod |
| **Database** | PostgreSQL |
| **Tests** | 121 API tests with Vitest and Supertest, run by GitHub Actions on every push |

## Problems it solves

**Two people want the last seat.** Taking a seat is a single database update that works only if enough seats are left. The database itself also refuses a negative number of seats.

**Someone closes the browser while paying.** A booking is confirmed by a signed message from Stripe, never by the browser. Unpaid seats become free again after a while.

**A refund fails.** The API saves what it owes before it contacts Stripe, and tries again every minute until the refund succeeds.

**A login is stolen.** Access tokens last 15 minutes, and each refresh token works once. If an old one is used again, that login ends.

**Someone guesses passwords.** Each visitor gets 5 login attempts in 15 minutes. The website proves to the API which visitor is asking, so nobody can avoid the limit by faking an address.

## Author

Built by [mahmudratul](https://github.com/mahmudratul). Contact me there to see the source code.
