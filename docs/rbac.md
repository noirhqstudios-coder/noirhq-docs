# Staff Access Control (RBAC)

NoirHQ uses Role-Based Access Control (RBAC) to give every staff member exactly the access they need — and nothing more.

## Why this matters

Most booking software has one login level. Your front desk, your artists, and you are all looking at the same dashboard. That means your front desk can see your monthly revenue, what each artist earns, your payroll figures, and your full analytics.

NoirHQ enforces hard permission boundaries at the data layer. Financial data isn't just hidden in the UI — Front Desk accounts cannot fetch it at all.

## The four roles

### Owner
Full access to everything. The only role that can:
- View analytics and revenue dashboards
- Access payroll and commission summaries
- Manage billing and subscription
- Create, edit, or deactivate staff accounts
- Configure studio-wide settings

### Front Desk
Manages day-to-day bookings and client interactions. Can:
- View and manage all bookings
- View and edit client records
- View design approval status
- Send messages to clients

Cannot access:
- Analytics or revenue data
- Payroll or commission information
- Billing or subscription settings
- Staff management

### Resident Artist
Manages their own work only. Can:
- View and manage their own bookings
- View their own client records
- Upload designs and manage their design approvals
- View their own session history

Cannot access:
- Other artists' bookings or clients
- Studio-wide analytics
- Payroll (their own commission summary is visible on request in their profile)
- Any other artist's data

### Guest Artist
Scoped to the duration of their stay. Same access level as Resident Artist, but:
- Account is typically created for a fixed visit period
- Easy to deactivate after the guest spot ends
- Payroll summary for their sessions is generated on the Owner side

## Permission matrix

| Module | Owner | Front Desk | Resident Artist | Guest Artist |
|---|---|---|---|---|
| All bookings | ✓ | ✓ | Own only | Own only |
| All clients | ✓ | ✓ | Own only | Own only |
| Design approvals | ✓ | View | Own only | — |
| Inventory | ✓ | — | — | — |
| Payroll & commissions | ✓ | — | — | — |
| Analytics & revenue | ✓ | — | — | — |
| Staff management | ✓ | — | — | — |
| Billing | ✓ | — | — | — |
| Studio settings | ✓ | — | — | — |

## Inviting staff

1. Go to **Settings → Staff**
2. Click **Invite Staff Member**
3. Enter their email and select their role
4. They receive an invite link and set their own password
5. They log in with access scoped to their assigned role

Roles can be changed at any time by the Owner. Staff accounts can be deactivated without deleting their associated booking and client history.

## Related
- [Payroll & Commissions](./payroll.md)
- [Booking Engine](./booking.md)
- [Studio Settings](./settings.md)
