# Booking Engine

NoirHQ gives every studio a public booking page at `/book/[your-slug]`. Clients book, pay a deposit, and fill out an intake form — in one flow, without a back-and-forth DM chain.

## How it works

1. Client visits your studio's booking page
2. Selects an available artist and time slot
3. Fills out the intake form (style, placement, size, reference images)
4. Pays the deposit via Stripe — slot is not confirmed until payment clears
5. Receives an automatic confirmation email
6. Receives a reminder email before the session

You get notified instantly. The appointment appears in your calendar with all intake details attached.

## Configuration options

**Deposit settings**
- Flat deposit amount (e.g. $100 fixed)
- Percentage-based deposit (e.g. 30% of quoted price)
- No deposit required (for walk-in or trusted returning clients)

**Intake form**
- Custom fields per studio
- Design reference image upload (compressed client-side before upload)
- Required vs optional field control

**Availability**
- Set working hours per artist
- Block dates for holidays or guest spots
- Buffer time between sessions

**Per-artist booking pages**
Each artist on your account gets their own isolated calendar. Clients booking Artist A cannot see Artist B's availability or take Artist B's slots.

## Multi-artist slot isolation

On multi-artist plans, the booking calendar enforces strict slot isolation. If Artist A is booked at 2pm, that slot is unavailable for Artist A only — Artist B's 2pm is unaffected. No double-booking across the studio for the same artist.

## Deposit payment flow

NoirHQ uses **Stripe** for deposit collection. The deposit goes directly to your studio's Stripe account — NoirHQ charges $0 platform fee on the transaction. Stripe's card processing fee (2.9% + $0.30) applies as standard.

For studios using UPI, bank transfer, or other manual methods, NoirHQ generates a **manual payment verification link**. The client submits proof of payment, you verify and approve it, and the booking confirms.

## Booking statuses

| Status | Meaning |
|---|---|
| Pending | Intake submitted, deposit not yet paid |
| Deposit Paid | Deposit received, session confirmed |
| Completed | Session marked done, aftercare sequence triggered |
| Cancelled | Booking cancelled, deposit handling per your policy |
| No Show | Client didn't attend, slot logged |

## Related
- [Deposits & Payments](./payments.md)
- [Client CRM](./clients.md)
