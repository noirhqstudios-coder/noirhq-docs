# Design Approval Workflow

NoirHQ replaces DM-based design back-and-forth with a structured approval flow. Artists upload designs to the booking record, clients receive a unique approval link, and the status tracks automatically.

## The problem with DM approvals

Design approval over Instagram or WhatsApp:
- Messages get buried in DMs
- Multiple design versions lose track of which is current
- Clients ghost for days before responding
- No record of what was approved and when
- Disputes about "that's not what I approved" have no paper trail

NoirHQ gives every design its own approval thread, tied to the booking record, with a permanent history.

## How it works

### Artist side
1. Open the booking record
2. Go to the **Designs** tab
3. Upload the design (PNG, JPG, PDF — compressed automatically before upload)
4. Status is set to **Draft**
5. When ready to send, click **Send for Approval**
6. Client receives an email with a unique approval link

### Client side
1. Client opens the link in any browser — no account needed
2. Views the design
3. Clicks **Approve** or **Request Changes** (with a comment field)
4. Response is recorded instantly

### Artist side (response)
- **Approved** → status moves to Approved, booking proceeds
- **Revision Requested** → status moves to Revision, client's comment is visible, artist uploads a revised version and repeats the flow

## Kanban board

The Designs module in your dashboard shows all active designs across all bookings as a kanban board:

| Draft | Sent for Approval | Revision Requested | Approved |
|---|---|---|---|
| Designs being worked on | Awaiting client response | Client requested changes | Client confirmed |

You can see at a glance which designs are waiting on clients, which need revisions, and which are cleared.

## Design history

Every version uploaded to a booking is stored. If a client approves version 3 of a design, versions 1 and 2 are still accessible in the booking record. This creates a permanent paper trail of what was submitted, when, and what the client's response was.

## Storage and compression

Design files are compressed client-side before upload using canvas-level flattening — large reference images and high-resolution designs are converted to optimised WebP/AVIF format before they hit storage. This keeps the platform fast without requiring artists to manually compress files before uploading.

## Notifications

- Client receives an email when a design is sent for approval
- Artist receives an email when a client approves or requests changes
- Owner can see all pending approvals in the dashboard notification centre

## Related
- [Booking Engine](./booking.md)
- [Client CRM](./clients.md)
- [Staff & RBAC](./rbac.md)
