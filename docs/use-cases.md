# Use Cases

Real scenarios where NoirHQ solves the operational problem a tattoo studio is facing.

---

## "I'm losing money on deposits to my booking platform"

**The situation:** You charge $150 deposits on every booking. Your current platform takes 10% or a flat fee on every transaction. You're doing 40 bookings a month — that's $600/mo leaving the studio before you've done a single session.

**How NoirHQ handles it:** NoirHQ generates a Stripe payment link for each booking. The $150 goes straight to your Stripe account. NoirHQ takes $0. Stripe's processing fee (2.9% + $0.30) still applies — that's unavoidable on card payments — but you're paying Stripe's rate, not a platform markup on top of it.

At 40 bookings/month with a $150 deposit: switching from a 10% platform fee to Stripe-only saves roughly $540/month.

---

## "My front desk can see my revenue and I need that to stop"

**The situation:** You hired a front desk person to manage bookings. Your current software gives them the same dashboard you use. They can see monthly revenue, what each artist earns, and your payroll figures.

**How NoirHQ handles it:** Front Desk accounts in NoirHQ have access to bookings and the client list only. Analytics, payroll, and revenue dashboards are Owner-tier only — enforced at the data layer, not just hidden behind a menu. There's no way for a Front Desk account to access financial data.

---

## "I host guest artists every month and payroll is a nightmare"

**The situation:** A guest artist visits for a week, does 12 sessions at varying prices, on a 60/40 split. At the end of the week you're manually going through booking records, adding up totals, calculating the split, and hoping your math is right.

**How NoirHQ handles it:** You create a Guest Artist account before their visit and set their commission to 60%. Every booking they take is automatically attributed to them. At the end of the week, the payroll module shows: 12 sessions, total revenue, 60% payout, 40% house cut — broken down per session. Export it and pay them. The whole reconciliation takes 2 minutes.

---

## "Design approvals are happening over DMs and versions are getting lost"

**The situation:** You send a design over Instagram, the client responds three days later with "can you change the shading," you send a revised version, they go quiet again. By the time the session comes up you're not sure which version they actually approved or whether they approved it at all.

**How NoirHQ handles it:** You upload the design to the booking record and click Send for Approval. The client gets an email with a link — they view the design, click Approve or Request Changes (with a comments field). The response is logged instantly against the booking. If they request changes, you upload a revision and the flow repeats. The full version history — every upload, every response, with timestamps — lives permanently in the booking record.

---

## "Clients don't follow aftercare instructions and I'm getting complaints about heals"

**The situation:** You give clients a printed aftercare sheet. Most of them lose it or don't read it. You get messages three weeks later asking why their tattoo is peeling oddly, or blaming the heal quality on your work.

**How NoirHQ handles it:** When you mark a session complete, NoirHQ automatically starts a 30-day SMS sequence to the client from your Twilio number. Day 1 covers immediate aftercare. Day 3 covers peeling. Day 7, 14, and 30 cover the ongoing heal. Clients get the right information at the right time, in a medium they actually read. Heal complaints drop because clients are following instructions they received proactively.

---

## "I never know when I'm running low on supplies until I'm actually out"

**The situation:** Mid-session, you reach for a needle gauge you use constantly and the box is empty. You didn't notice because you were busy running the studio.

**How NoirHQ handles it:** You set a low-stock threshold for each supply item in the inventory module. When your needle stock drops to or below that number, the dashboard shows an alert. If you want an email, you can enable that in settings. You reorder before you run out, not when you're already out.

---

## "I need artists to manage their own clients without seeing each other's work"

**The situation:** You have three resident artists. Each of them has their own regulars. You don't want Artist A looking through Artist B's client list or seeing their notes.

**How NoirHQ handles it:** Resident Artist accounts are scoped to their own bookings and clients only. Artist A logs in and sees their calendar, their clients, their sessions. Artist B's records don't exist in their view. The scoping is enforced at the data layer.

---

[Start a free 7-day trial →](https://app.noirhq.com/register)
