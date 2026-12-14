# SkillSwap — Peer Skill Exchange & Time-Credit Platform

**Submitted by:** Mohit Kumar  
**Roll Number:** 2601070108  
**Live link:** https://muse.ai/s/skillswap-yxu7lxqxsxq78xsk/JEmCz7MlwNZcwPLVxdsibf9y1EWU6bTabl4i3aydvE4

## What I built

SkillSwap is a responsive web app where students teach what they know, learn what they need, and pay each other in time credits instead of money. Every new member starts with 10 credits.

### Completed features

1. **Skill Marketplace** — 14 skill offers with title, mentor, category, level, duration, credit cost, average rating and open slots. Search by title/mentor, category and level filters, and sorting by credit cost or rating all work together. Offers with no open slots show "Fully Booked" and cannot be booked. A member cannot book their own offer.
2. **Credit Wallet** — Live balance plus a complete ledger of every booking, refund and earning, with date, amount and the related session. The balance always equals the 10 starting credits plus the sum of the ledger entries.
3. **Session Booking** — Time slots over the next 7 days, one learner per slot, credits deducted immediately, and a unique booking ID (for example SS-1006). All five invalid bookings are blocked with clear messages: not enough credits, slot taken or in the past, already holding 3 active bookings, overlapping session time, and booking your own offer.
4. **My Sessions** — Booking ID, skill, mentor, time, credits and status (Booked / Completed / Cancelled). Cancellation follows the 2-hour rule: full refund at least 2 hours before the session, otherwise 50% refund rounded down (a 3-credit session cancelled late refunds 1 credit). Cancelling frees the slot and records the refund in the ledger. A completed session can be rated 1–5 stars exactly once, and the offer's average rating updates.
5. **Mentor Desk** — Create an offer with title, category, level, duration, credit cost (1–5) and at least one time slot; empty or invalid entries are rejected. Mentors see bookings on their offers sorted by start time and can mark a session Completed only after its start time. Credits reach the mentor's wallet, with a ledger entry, only on completion — never at booking time. A cancelled session cannot be completed.

### Extra features

- Recommendations based on categories a member has booked before
- Top-mentors leaderboard
- Exportable wallet ledger as CSV
- Dark mode
- Reset-demo control that restores the starting data
- Demo guide in the footer with ready-made test scenarios

## Technology

- Plain HTML, CSS and JavaScript in a single `index.html` file — no build step
- Browser `localStorage` for persistence, so balances, bookings, ratings and offers survive a page refresh
- No backend, as allowed by the problem statement

## AI tools used

Muse (Meta AI) was used to build, test and deploy the app, working step by step: understanding the problem statement, building the five modules, testing every rule on a real device, fixing issues found during testing, and polishing the professional theme.

## How to run

Open `index.html` in any modern browser, or use the live link above. No sign-in is required.

As required by the problem statement, there is no login: use the "Acting as" demo-member switcher at the top to test both sides of a session. A note on the page explains this is demo mode for evaluation only; in a live version, members would sign in securely. All members and offers are fictional sample data.

## Quick demo guide

- **Book:** As Aarav Mehta, book a Guitar slot (3 credits) — balance goes 10 → 7 and the ledger shows -3.
- **Cancel:** Cancel that booking in My Sessions — full refund, balance back to 10.
- **Rate:** Switch to Rohan Verma and rate the completed Figma session once — a second rating is blocked.
- **Earn:** Switch to Kabir, mark the started Python session Completed in Mentor Desk — his wallet balance increases.
- **Blocked booking:** Switch to Ananya (4 credits) and try to book a 5-credit session — it is blocked.
- **Fully Booked:** The Excel offer in the Marketplace cannot be booked.
- **Refresh:** Reload the page — balances, bookings and ratings remain.

## Known issues / limitations

- Demo mode has no real authentication, by design for this assessment; a production version would add secure sign-in and a backend database.
- Data is stored per browser in localStorage, so it is not shared across different devices or browsers.
- Time slots and demo scenarios are seeded relative to the first visit; use the Reset-demo control to restore the starting state.
