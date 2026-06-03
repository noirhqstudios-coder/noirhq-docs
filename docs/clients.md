# Client CRM

Every client who books through NoirHQ gets a record that builds itself over time — session history, reference images, notes, payment history, and aftercare logs, all in one place.

## What's in a client record

**Session history**
Every completed session is logged with the date, artist, service, deposit paid, total amount, and session notes. The full history is visible at a glance — you can see whether a client is on their first piece or their fifteenth.

**Reference images**
Design references a client uploaded during intake are stored in their record. Over time this builds a library of their aesthetic preferences without anyone having to manually save images.

**Artist notes**
Free-text notes attached to the client: skin tone, how they take pain, placement preferences, allergies, reactions to specific inks. Visible to the artist at any booking.

**Aftercare log**
Which SMS messages have been sent, their delivery status, and when. If a client says they never got a reminder, you can check the log.

**Payment history**
All deposits paid and any additional payments recorded against the client, with dates and amounts.

## Searching and filtering

The client list is searchable by:
- Name
- Email
- Phone number
- Artist (filter by which artist they've seen)
- Last session date

Useful for finding clients who haven't been back in 6+ months, or filtering your client list down to one artist's regulars.

## Rebooking

From any client record, click **New Booking** to open a pre-filled booking form with the client's details already populated. Cuts the intake time for returning clients significantly.

## Data access by role

- **Owner** — full access to all clients across all artists
- **Front Desk** — full access to all clients across all artists
- **Resident Artist** — own clients only
- **Guest Artist** — own clients only

A Resident Artist cannot see another artist's client list or their session notes. The separation is enforced at the data layer.

## Client privacy

Client data is stored in Supabase with Row-Level Security (RLS) enforced on every table. Data is scoped to the studio that owns it — no cross-studio data access is possible.

## Related
- [Booking Engine](./booking.md)
- [Aftercare SMS](./aftercare.md)
- [Staff & RBAC](./rbac.md)
