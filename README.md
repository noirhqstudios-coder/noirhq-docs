# NoirHQ — Tattoo Studio Management Software

**The studio management platform built for how tattoo shops actually run.**

Online booking, deposit collection with zero platform fees, design approvals, client CRM, inventory alerts, automated guest artist commission splits, and 30-day SMS aftercare — in one dashboard.

[Start Free Trial](https://app.noirhq.com/register) · [Live Demo](https://app.noirhq.com/register) · [Pricing](https://app.noirhq.com/home#pricing)

---

## Why tattoo studios switch to NoirHQ

Most booking software was built for salons. It handles appointments fine but falls apart the moment you need anything tattoo-specific: chasing deposits through DMs, manually splitting a guest artist's cut at the end of the week, or watching your front desk staff pull up revenue numbers they shouldn't see.

NoirHQ is built around the four problems that actually cost tattoo studios money:

**1. Platform fees on deposits**
Venue Ink charges clients 10% on every deposit. Square charges 2.9% + $0.30 per transaction. On a $200 deposit, that's $6–$20 gone before the session even happens. NoirHQ generates direct payment verification links — clients pay straight to your studio via Stripe Connect. NoirHQ's platform fee on deposits: $0.

**2. No staff access control**
Generic booking tools give everyone the same login. Your front desk doesn't need to see your monthly revenue, your payroll, or what any individual artist earns. NoirHQ runs full role-based access control (RBAC) — Front Desk accounts see bookings and clients only. Financial dashboards are Owner-tier only.

**3. Guest artist payroll is a manual nightmare**
Studios hosting guest artists manually track how many sessions they did, what the agreed split was, and calculate the payout at the end of their stay. NoirHQ logs every booking against the artist, applies the commission rate, and generates a ready payroll summary automatically.

**4. No client follow-up after the session**
Most clients never hear from a studio again after their tattoo. NoirHQ runs an automated 30-day SMS aftercare sequence via Twilio — triggered the moment you mark a session complete. Day 1, day 3, day 7, day 14, day 30. Clients come back because you stayed in contact.

---

## Features

### Booking & Calendar
- Public booking page per studio at `yourstudio.noirhq.com/book/[slug]`
- Multi-artist calendar with per-artist slot isolation — no overlap, no double-booking
- Custom intake form with design reference image upload
- Configurable deposit requirement (flat amount or percentage)
- Booking confirmation and reminder emails sent automatically

### Deposits & Payments — Zero Platform Fees
- Direct Stripe Connect payment links — deposits go straight to your studio account
- NoirHQ charges **$0** platform transaction fee on client deposits
- Manual payment gateway support (UPI, bank transfer) via custom verification links
- Booking-level payment status: pending / paid / partial / waived
- Stripe Connect Standard — you own the relationship with Stripe directly

### Role-Based Access Control (RBAC)
| Role | Bookings | Clients | Designs | Inventory | Payroll | Analytics |
|------|----------|---------|---------|-----------|---------|-----------|
| Owner | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Front Desk | ✓ | ✓ | View | — | — | — |
| Resident Artist | Own only | Own only | Own only | — | — | — |
| Guest Artist | Own only | Own only | — | — | — | — |

Front desk staff cannot access payroll, analytics, or financial data. Owner-tier is the only role with full visibility across all modules.

### Guest Artist Commission Tracking
- Assign a commission percentage per artist (resident or guest)
- Every booking is attributed to the booking artist automatically
- Payroll summary calculates house cut and artist payout per session
- Monthly payroll view — exportable, no manual reconciliation
- Guest artist accounts are isolated: they see only their own bookings and sessions

### Inventory Management
- SKU-level stock ledger for consumables: needles, inks, aftercare products, gloves, wrap
- Set a low-stock threshold per item
- Dashboard alert surfaces when any item hits or falls below threshold
- Optional email notification to studio owner on threshold breach
- Manual stock adjustment log with timestamp

### Design Approval Workflow
- Artist uploads design references directly to the booking record
- Client receives a unique link to approve or request changes
- Kanban board showing designs at each stage: Draft → Sent → Approved / Revision
- Approved designs stored permanently in client record
- No back-and-forth via DM or email — the whole conversation lives in the platform

### Client CRM
- Full session history per client: dates, artists, designs, amounts paid
- Reference image library tied to each client
- Notes, skin tone, placement preferences, allergies
- Aftercare delivery log showing which SMS messages were sent and when
- Rebooking shortcut from client profile

### 30-Day SMS Aftercare Sequences
- Triggered automatically when a session is marked complete
- Sequence: Day 1, Day 3, Day 7, Day 14, Day 30
- Fully customizable message content per studio
- Powered by Twilio — messages send from your studio's number
- Sequence tracker: view delivery status per client per message

### Analytics
- Revenue by month and by artist
- Booking count and conversion rate (enquiries → confirmed)
- No-show and cancellation tracking
- Deposit collection rate
- Inventory cost over time

---

## Pricing

| Plan | Price | Artists | Bookings/month |
|------|-------|---------|----------------|
| Trial | Free, 7 days | 1 | 20 |
| Starter | $29/mo | 2 | 80 |
| Studio | $79/mo | 8 | Unlimited |
| Empire | $149/mo | Unlimited | Unlimited |

No booking commissions. No platform deposit fees. No per-SMS charges.  
[Start free — no credit card required](https://app.noirhq.com/register)

---

## How NoirHQ compares

| Feature | NoirHQ | Venue Ink | Porter | Keep The Fees | Square |
|---------|--------|-----------|--------|----------------|--------|
| Deposit platform fee | **$0** | 10% | varies | $0 | 2.9% + $0.30 |
| RBAC (staff access control) | **✓ Full** | — | Partial | Partial | — |
| Guest artist commission splits | **✓ Native** | — | ✓ | ✓ | — |
| Design approval workflow | **✓ Kanban** | — | — | — | — |
| 30-day SMS aftercare | **✓ Automated** | — | — | — | — |
| Inventory low-stock alerts | **✓ Threshold** | — | — | ✓ | — |
| Tattoo-specific (not salon/spa) | **✓** | ✓ | ✓ | ✓ | — |
| Free trial | 7 days | ✓ | ✓ | 14 days | Free tier |

---

## Who NoirHQ is built for

**Solo artists moving off DMs**  
You're booking through Instagram, chasing deposits on Venmo, and manually following up with clients after sessions. NoirHQ replaces all three with a single booking link, automatic deposit collection, and SMS aftercare that runs without you touching it.

**Studios with 2–8 resident artists**  
You need per-artist calendars, a booking flow clients actually use, and a way to pay out your artists at the end of each week without pulling out a spreadsheet. The Studio plan handles all of it.

**Studios hosting regular guest artists**  
Guest spots are great revenue but a payroll nightmare. NoirHQ creates isolated guest artist accounts, attributes every session correctly, and produces a ready-to-pay summary for every guest's stay.

**Owners who need staff access control**  
If you have a front desk managing bookings, they don't need to see what your studio earns or what each artist gets paid. RBAC on the Studio and Empire plans gives you that separation.

---

## Frequently asked questions

**Do clients pay extra for deposits?**  
No. With Stripe Connect, clients pay the deposit amount you set. NoirHQ doesn't add a surcharge. Your client pays exactly what you charge.

**Can my front desk book appointments without seeing my revenue?**  
Yes. Front Desk accounts have full access to the bookings and calendar modules and no access to analytics, payroll, or financial dashboards.

**How does the guest artist payroll work?**  
When a guest artist is set up on your account, you assign their commission percentage. Every booking they take is automatically tracked against them. At the end of their visit, the payroll module shows each session, the total revenue, your house cut, and their payout. You can export the summary and pay them directly.

**What happens when inventory hits the threshold?**  
The dashboard shows an alert badge on the inventory module. If you've enabled email notifications, the studio owner also receives an email listing the item, current stock, and the threshold it breached.

**Can I use my own SMS number for aftercare messages?**  
Yes. You connect your own Twilio number in settings. Aftercare messages go out from that number — not a generic NoirHQ number — so clients recognize the sender.

**What if I don't want to use Stripe?**  
NoirHQ supports manual payment verification links for studios using UPI, bank transfer, or other local payment methods. You generate a link, the client submits proof of payment, you mark it verified. The booking is confirmed when you approve it.

---

## Start free

Seven-day trial. All features. No credit card.

[Create your studio →](https://app.noirhq.com/register)
