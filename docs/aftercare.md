# Aftercare SMS Automation

NoirHQ automatically sends a 30-day SMS aftercare sequence to every client after their session — triggered the moment you mark the session complete. No manual follow-up, no forgotten clients.

## Why aftercare sequences matter

Most tattoo studios do zero client follow-up after a session. The client walks out and never hears from you again unless they rebook.

A 30-day aftercare sequence does two things:
1. Keeps the client informed during the critical healing period (reducing complaints about subpar heals caused by poor aftercare)
2. Keeps your studio's name in front of the client at the exact time they're thinking about their new tattoo — the most likely window for a rebook or referral

## The default sequence

| Day | Message focus |
|---|---|
| Day 1 | Immediate aftercare: keep it clean, leave the wrap on, no soaking |
| Day 3 | Peeling is normal: don't pick, keep moisturising |
| Day 7 | Healing check: itching is normal, avoid sun exposure |
| Day 14 | Mid-heal: the surface is healed but deeper layers still need time |
| Day 30 | Fully healed: now is the right time to assess the result, plan the next piece |

All messages are customisable — you write the content, the timing is fixed.

## How to enable

1. Connect a Twilio number in **Settings → Integrations**
2. Customise your message content in **Settings → Aftercare Templates**
3. Mark any session as **Completed** in the bookings dashboard
4. The sequence fires automatically from that point

Messages send from your connected Twilio number — not a NoirHQ number — so clients see your studio name or number in their messages.

## Customising message content

In **Settings → Aftercare Templates**, you can edit each message in the sequence. Available variables:

- `{{client_name}}` — client's first name
- `{{artist_name}}` — the artist who did the session
- `{{studio_name}}` — your studio name
- `{{session_date}}` — date of the session

Example Day 1 message:
```
Hey {{client_name}}, thanks for coming in today. 
Keep the wrap on for 2–4 hours, then wash gently 
with unscented soap and pat dry. Any questions, 
reply here. — {{studio_name}}
```

## Tracking delivery

In the client record, an **Aftercare** tab shows the full sequence status for that client:

| Message | Scheduled | Status |
|---|---|---|
| Day 1 | [date] | Delivered |
| Day 3 | [date] | Delivered |
| Day 7 | [date] | Pending |
| Day 14 | [date] | Pending |
| Day 30 | [date] | Pending |

Failed deliveries (invalid number, carrier block) are flagged so you can follow up manually.

## Cancelling a sequence

If a client asks to be removed from messages, you can cancel their active sequence from the Aftercare tab in their client record. All pending messages are cancelled immediately.

## Twilio requirement

Aftercare SMS requires a connected Twilio account and phone number. Twilio charges per message sent (typically $0.0079/SMS in the US). NoirHQ does not mark up Twilio's messaging costs.

If you don't have a Twilio account, you can create one at [twilio.com](https://www.twilio.com) — the free trial includes enough credits to test the full sequence.

## Related
- [Client CRM](./clients.md)
- [Booking Engine](./booking.md)
- [Studio Settings](./settings.md)
