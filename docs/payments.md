# Deposits & Payments

NoirHQ collects client deposits through **Stripe** — deposits transfer directly to your studio's account with zero platform fee from NoirHQ.

## How the deposit flow works

1. Client completes the booking intake form
2. NoirHQ generates a Stripe payment link tied to the booking
3. Client pays the deposit amount you set
4. Funds transfer directly to your connected Stripe account
5. Booking status updates to **Deposit Paid** automatically
6. Client and studio receive confirmation

## Platform fee comparison

| Platform | Fee on a $200 deposit |
|---|---|
| **NoirHQ** | **$0** platform fee (Stripe processing only) |
| Some platforms | 3–10% charged to client or studio |
| Square | $6.10 (2.9% + $0.30) |

NoirHQ doesn't take a cut of your deposits. The only fee on a Stripe deposit is Stripe's own card processing rate (2.9% + $0.30 for online transactions) — not a NoirHQ surcharge.

## Stripe integration

NoirHQ uses Stripe for deposit collection. This means:

- The deposit goes directly to your studio's Stripe account
- NoirHQ never holds your money — it passes through directly
- You manage your own Stripe dashboard, payouts, and disputes
- Stripe's standard payout schedule applies (typically 2 business days)

## Manual payment verification

For studios using UPI, bank transfer, cash confirmation, or other non-card payment methods:

1. Generate a **manual verification link** from the booking record
2. Send the link to the client
3. Client submits proof of payment (screenshot, UTR number, reference)
4. You review the submission and approve or reject it
5. Booking confirms when you approve

This supports any payment method without requiring Stripe.

## Deposit policies

**Refund handling**
NoirHQ records deposit status and notes. Refund processing happens in your Stripe dashboard directly — NoirHQ logs the refund status against the booking.

**Partial deposits**
A booking can be marked as Partially Paid if a client pays a portion upfront. The remaining balance is tracked against the booking and visible in the client record.

**Waived deposits**
For returning clients or walk-ins you trust, you can waive the deposit requirement on a per-booking basis. The booking confirms without a payment step.

## Payment status tracking

Every booking has a payment status visible in the bookings list and client record:

- **Pending** — no deposit received yet
- **Deposit Paid** — full deposit amount received
- **Partial** — partial deposit received, balance outstanding
- **Waived** — deposit requirement manually waived
- **Refunded** — deposit returned to client

## Related
- [Booking Engine](./booking.md)
- [Payroll & Commissions](./payroll.md)
- [Analytics](./analytics.md)
