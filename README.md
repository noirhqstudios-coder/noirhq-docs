# NoirHQ — Tattoo Studio Management Software

> Online booking · Zero-fee deposits · Design approvals · Guest artist payroll · SMS aftercare · Inventory alerts · Full RBAC

**[Start Free Trial](https://noirhq.netlify.app/register)** · **[Live Demo](https://noirhq.netlify.app/register)** · **[Pricing](https://https://noirhq.netlify.app/home#pricing)**

---

## What is NoirHQ?

NoirHQ is a studio management platform built specifically for tattoo artists and shop owners. It replaces the patchwork of Instagram DMs, Venmo deposit chasing, spreadsheet payroll splits, and zero post-session follow-up that most studios still run on.

Everything runs from one dashboard: booking intake, deposit collection, design approvals, client records, inventory stock levels, artist payroll, and automated aftercare — without paying a percentage of every transaction to a platform that wasn't built for tattoo studios.

---

## The problems it solves

### 1. Deposit platform fees
Most booking platforms charge clients a fee on every deposit — anywhere from 3–10% per transaction. On a $300 session deposit, that's up to $30 gone before the client sits down.

NoirHQ generates **direct payment links via Stripe** — deposits transfer straight to your studio's account. NoirHQ's platform fee on client deposits: **$0**.

### 2. Staff seeing things they shouldn't
Generic booking tools give your front desk the same dashboard you use. NoirHQ runs full **Role-Based Access Control (RBAC)** across four tiers:

| Role | Bookings | Clients | Designs | Inventory | Payroll | Analytics |
|---|---|---|---|---|---|---|
| Owner | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Front Desk | ✓ | ✓ | View | — | — | — |
| Resident Artist | Own | Own | Own | — | — | — |
| Guest Artist | Own | Own | — | — | — | — |

### 3. Guest artist payroll is manual
Studios hosting guest artists manually track sessions, calculate the house cut, and figure out the payout. NoirHQ **attributes every booking to its artist automatically**, applies the agreed commission rate, and generates a ready payroll summary — no spreadsheet, no reconciliation.

### 4. Clients never hear from you after their session
NoirHQ triggers an **automated 30-day SMS aftercare sequence** (via Twilio) the moment you mark a session complete. Day 1, 3, 7, 14, 30 — clients get care reminders from your studio's number, not a generic platform.

### 5. Design approvals happen in DMs
Artists send designs over Instagram or WhatsApp, clients respond days later, versions get lost. NoirHQ has a **kanban-style design approval workflow** — artists upload to the booking, clients get a unique approval link, status tracks through Draft → Sent → Approved automatically.

---

## Feature overview

### Booking engine
- Public booking page per studio at `/book/[your-slug]`
- Multi-artist calendar with per-artist slot isolation
- Custom intake form with design reference image upload
- Configurable deposit requirement (flat or percentage)
- Automatic confirmation and reminder emails

### Payments & deposits
- Stripe integration — direct payment links to your studio account
- Zero NoirHQ platform fee on client deposits
- Manual payment support (UPI, bank transfer) with verification flow
- Per-booking payment status tracking: pending / paid / partial / waived

### RBAC — role-based access control
- Four distinct permission tiers with hard financial data isolation
- Front Desk cannot access payroll, analytics, or revenue data
- Guest Artist accounts are scoped to their own sessions only
- Owner-tier required for all financial and settings access

### Guest artist commission & payroll
- Per-artist configurable commission percentage
- Automatic session-level attribution on every booking
- Monthly payroll summary with line-item breakdown per artist
- Exportable — no manual reconciliation needed

### Inventory management
- SKU-level stock ledger: needles, inks, gloves, aftercare products, consumables
- Configurable low-stock threshold per item
- Dashboard alert when any item hits or drops below threshold
- Email notification to studio owner on threshold breach
- Manual stock adjustment log with timestamps

### Design approval workflow
- Artist uploads designs to the booking record
- Client receives a unique approval link via email
- Kanban board: Draft → Sent → Approved / Revision Requested
- Full approval history stored permanently in client record

### Client CRM
- Full session history: dates, artists, designs, amounts
- Reference image library per client
- Notes, placement preferences, skin tone, allergy flags
- Aftercare delivery log per client
- One-click rebooking from client profile

### 30-day SMS aftercare
- Auto-triggered on session completion
- Customizable message content per studio
- Powered by Twilio — sends from your studio's number
- Per-client sequence tracker with delivery status

### Analytics
- Revenue by month and by artist
- Booking conversion rate
- No-show and cancellation tracking
- Deposit collection rate
- Inventory cost over time

---

## How NoirHQ compares

| | NoirHQ | Porter | Keep The Fees | TattooStudioPro | Square |
|---|---|---|---|---|---|
| Deposit platform fee | **$0** | varies | $0 | varies | 2.9%+$0.30 |
| Design approval workflow | **✓ Kanban** | — | — | — | — |
| Full RBAC (4 tiers) | **✓** | Partial | Partial | — | — |
| Guest artist commission | **✓ Native** | ✓ | ✓ | — | — |
| 30-day SMS aftercare | **✓ Automated** | — | — | — | — |
| Inventory threshold alerts | **✓** | — | ✓ | — | — |
| Tattoo-specific (not salon) | **✓** | ✓ | ✓ | ✓ | — |
| Free trial | 7 days | ✓ | 14 days | ✓ | Free tier |

---

## Pricing

| Plan | Price | Artists | Bookings/mo |
|---|---|---|---|
| Trial | Free · 7 days | 1 | 20 |
| Starter | $29/mo | 2 | 80 |
| Studio | $79/mo | 8 | Unlimited |
| Empire | $149/mo | Unlimited | Unlimited |

No booking commissions. No platform deposit fees. No per-SMS charges. All features on every paid plan.

---

## Who uses NoirHQ

**Solo artists** booking through Instagram, chasing deposits manually, doing zero follow-up after sessions. NoirHQ handles all three with a single booking link.

**Studios with 2–8 resident artists** who need per-artist calendars, clean payroll splits, and a booking flow that doesn't embarrass them in front of clients.

**Studios with regular guest artists** where weekly payroll calculation is currently a manual nightmare. NoirHQ attributes and calculates automatically.

**Owners with front desk staff** who need financial data locked away from staff with no technical way to do it in their current software.

---

## FAQ

**Does NoirHQ add fees to client deposits?**
No. Clients pay the exact deposit amount you set via Stripe. NoirHQ takes nothing from deposit transactions.

**Can I restrict my front desk from seeing revenue data?**
Yes. Front Desk accounts have full access to bookings and the client list, and zero access to analytics, payroll, or financial dashboards. The separation is enforced at the data layer, not just the UI.

**How does guest artist payroll work?**
You create a Guest Artist account, set their commission percentage, and they book sessions normally. At the end of their stay, the payroll module shows every session, total revenue, your cut, and their payout. Export it and pay them directly — NoirHQ doesn't touch the transfer.

**What triggers the aftercare SMS sequence?**
When you mark a session as complete in the dashboard. The sequence fires automatically from that point — Day 1, 3, 7, 14, 30 — from your connected Twilio number.

**What if my clients pay via UPI or bank transfer?**
NoirHQ supports manual payment verification links. You generate a link, the client submits proof of payment (screenshot, reference number), you review and approve it. The booking confirms when you mark it verified.

**Can artists manage their own bookings independently?**
Yes. Resident Artist accounts see their own calendar, their own clients, and their own upcoming sessions. They cannot see other artists' bookings, studio-wide revenue, or any other artist's client list.

**Is there a free trial?**
Yes — 7 days, all features, no credit card required.
[Start here →](https://noirhq.netlify.app/register)

---

## Links

- **App:** https://noirhq.netlify.app/home
- **Register:** https://noirhq.netlify.app/register
- **Login:** https://noirhq.netlify.app/login
- **AI/LLM spec:** https://noirhq.netlify.app/llms.txt
