# Frequently Asked Questions

---

## Pricing & Trial

**Is there a free trial?**
Yes. NoirHQ offers a 7-day free trial on all plans — no credit card required. You get 1 artist account, up to 20 bookings, and access to all features including the booking engine, deposits, design approvals, client CRM, inventory, and SMS aftercare.
[Start your trial →](https://app.noirhq.com/register)

**What happens when the trial ends?**
Your account is paused until you select a plan. Your data — clients, bookings, designs — is retained. Nothing is deleted when a trial expires.

**Can I switch plans?**
Yes. You can upgrade or downgrade at any time. Upgrades apply immediately. Downgrades apply at the next billing cycle.

**Is there a contract or minimum term?**
No. All plans are month-to-month. Cancel any time.

---

## Deposits & Payments

**Does NoirHQ charge a fee on client deposits?**
No. NoirHQ's platform fee on client deposits is $0. Deposits transfer directly from the client to your Stripe account. Stripe's standard card processing rate (2.9% + $0.30 for online transactions) applies — this is Stripe's fee, not NoirHQ's.

**What if I don't use Stripe?**
NoirHQ supports manual payment verification for studios using UPI, bank transfer, cash confirmation, or any other payment method. You generate a manual verification link, the client submits proof of payment, you approve it, and the booking confirms.

**Do I need to set up Stripe before I can use NoirHQ?**
No. You can use the platform and take bookings without Stripe. Deposit collection via Stripe requires a connected Stripe account, but everything else — the booking page, CRM, designs, aftercare, inventory — works without it.

---

## Staff & Access Control

**Can I stop my front desk from seeing my revenue?**
Yes. Front Desk accounts in NoirHQ cannot access the analytics dashboard, payroll module, or any financial summary. The restriction is enforced at the data layer — it's not a hidden menu item, it's a permission boundary. A Front Desk account cannot fetch financial data under any circumstance.

**How many staff accounts can I add?**
As many as your plan supports. The Starter plan supports 2 artists. The Studio plan supports 8. The Empire plan supports unlimited artists and staff.

**What can a Front Desk account do?**
View and manage all bookings, view and edit client records, view design approval statuses, and communicate with clients. They cannot access inventory, payroll, analytics, billing, or studio settings.

**Can artists see each other's clients?**
No. Resident and Guest Artist accounts are scoped to their own bookings and clients only. Artist A's client list is not visible to Artist B.

---

## Guest Artists

**How do I set up a guest artist account?**
Go to Settings → Staff → Invite Staff Member. Select the Guest Artist role and set their commission percentage. They receive an invite link and create their own login. Their account is scoped to their own sessions only.

**How is the commission calculated?**
You set a commission percentage per artist (e.g. 60% to artist, 40% house). Every booking attributed to that artist has the split applied automatically. The payroll module generates the summary.

**Can I deactivate a guest artist account after their visit?**
Yes. Deactivating an account removes their login access but preserves all their session records and the payroll history associated with their visit.

---

## Design Approvals

**Does the client need a NoirHQ account to approve a design?**
No. The client receives a unique approval link by email. They open it in any browser, view the design, and click Approve or Request Changes. No account, no login.

**Is there a version history of uploaded designs?**
Yes. Every version uploaded to a booking is stored permanently. If a client approved version 3 after requesting changes to versions 1 and 2, all three versions — with their timestamps and client responses — are accessible in the booking record.

---

## Aftercare

**Does aftercare SMS work internationally?**
Yes, if your Twilio number supports international SMS. Twilio's international rates vary by country. NoirHQ sends the messages — Twilio handles delivery and charges their per-message rate.

**Can I customise the aftercare messages?**
Yes. In Settings → Aftercare Templates, you can edit the message content for each of the five sequence messages. Available variables: client name, artist name, studio name, session date.

**What if a client asks to stop receiving messages?**
Open their client record, go to the Aftercare tab, and cancel their active sequence. All pending messages are cancelled immediately.

---

## Inventory

**What items can I track in inventory?**
Any consumable — needles, inks, aftercare products, gloves, caps, grips, cleaning supplies. There's no fixed list; you add items manually with whatever names make sense for your studio.

**How does the low-stock alert work?**
You set a threshold per item (e.g. alert when needle stock drops below 50). When your count hits or goes below that number, the inventory module shows a dashboard alert badge. Optionally, an email is sent to the studio owner. The alert fires once per threshold breach — it won't repeat until the stock goes back above the threshold and drops again.

---

[Back to docs index](./README.md) · [Start free trial →](https://app.noirhq.com/register)
