# Inventory Management

NoirHQ tracks tattoo studio consumables at the SKU level, alerts you when stock drops below a threshold, and keeps a full adjustment log — so you're never mid-session realising you're out of needles.

## What you can track

Any studio consumable:
- Needles (by gauge and configuration: round liner, magnum, curved mag, etc.)
- Inks (by brand and colour)
- Aftercare products (cream, wrap, film)
- Gloves (by size)
- Disposable equipment (caps, grips, tubes)
- Studio cleaning supplies

## How the threshold alert works

Every item in your inventory has a configurable **low-stock threshold**.

- Set the threshold at the level where you'd want to reorder — e.g. if you reorder needles when you have fewer than 50 left, set the threshold to 50
- When your stock count hits or drops below that number, the inventory module shows an alert badge in your dashboard
- If you've enabled email notifications, the studio owner also receives an email listing the item, current count, and threshold

The alert doesn't auto-order anything — it just makes sure the low-stock situation is visible before it becomes a problem mid-session.

## Stock adjustment

When you receive a restock or use supplies during a session:

1. Go to **Inventory** in your dashboard
2. Find the item
3. Click **Adjust Stock**
4. Enter the quantity change (positive for restock, negative for usage)
5. Add an optional note (e.g. "supplier delivery", "Friday flash session usage")

Every adjustment is logged with a timestamp and the note, giving you a running history of stock movement per item.

## Inventory log

The full adjustment history per item shows:
- Date and time
- Quantity change
- Running stock level after the adjustment
- Note

This is useful for understanding usage patterns — if a specific needle configuration is burning through stock faster than expected, you can see it in the log.

## Low-stock alert settings

In **Settings → Notifications**, you can configure:
- Whether to show the dashboard alert badge (on by default)
- Whether to send an email to the owner on threshold breach (off by default, opt-in)

Email alerts are sent once per item per threshold breach — you won't get repeated emails for the same item until the stock is adjusted back above the threshold and drops below it again.

## Related
- [Analytics](./analytics.md)
- [Studio Settings](./settings.md)
