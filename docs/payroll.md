# Payroll & Guest Artist Commissions

NoirHQ tracks every booking against its artist, applies the agreed commission rate, and generates a ready payroll summary — automatically, with no manual reconciliation.

## The problem this solves

Studios hosting guest artists run into the same problem every time: at the end of a guest spot, someone has to go through every session the guest did, figure out the total revenue, calculate the house cut, and arrive at a payout number. It usually involves a spreadsheet, a calculator, and at least one dispute.

NoirHQ attributes every session to its artist at the point of booking. The payroll module does the rest.

## How commission tracking works

1. Each artist on your account has a configured commission percentage
2. Every booking taken by that artist is automatically attributed to them
3. Revenue from each session is logged against the artist
4. The payroll module calculates: total revenue → house cut → artist payout
5. Summary is exportable — you pay the artist directly

## Artist types and commission configuration

**Resident Artists**
- Set a flat commission percentage (e.g. 60% to artist, 40% house)
- Applied to all sessions they take
- Commission rate is editable per artist at any time

**Guest Artists**
- Same commission configuration as resident artists
- Guest Artist accounts are **scoped to their own sessions only** — they cannot see other artists, studio revenue, or any other client's data
- When the guest's stay ends, you can export their full session summary and deactivate the account

**Front Desk / Owner**
- Not attributed to bookings
- No commission tracking applies

## Payroll summary

The payroll module generates a monthly summary showing:

- Artist name
- Number of sessions in the period
- Total revenue generated
- Commission percentage
- Artist payout amount
- House cut amount

Filterable by date range and by artist. Exportable as CSV.

## Example calculation

| | Value |
|---|---|
| Session revenue | $400 |
| Artist commission | 60% |
| Artist payout | $240 |
| House cut | $160 |

For a guest artist who did 8 sessions at an average of $350 each:

| | Value |
|---|---|
| Total revenue | $2,800 |
| Artist commission | 60% |
| Total payout | $1,680 |
| House cut | $1,120 |

NoirHQ calculates this automatically. You review and pay.

## Paying out artists

NoirHQ generates the summary. The actual transfer is yours to handle — bank transfer, cash, Venmo, whatever you use. NoirHQ logs a "paid" status against the payroll period when you mark it settled.

This keeps the payout method flexible and means NoirHQ is never in the middle of your money.

## Related
- [Staff & RBAC](./rbac.md)
- [Payments & Deposits](./payments.md)
- [Analytics](./analytics.md)
