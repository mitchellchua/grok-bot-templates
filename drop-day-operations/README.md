# Drop-day operations

A reusable Grok Bot setup for a specialty food retailer that runs periodic "drops": a batch of pre-orders, invoices, WhatsApp confirmations, and pickup or delivery lists for a set fulfilment day.

This is the workflow used for Norgesfoods drop days, written so another small business can adapt it. It contains no real customer names, phone numbers, order details, spreadsheet IDs or account credentials.

Run it only when the owner says to start a drop-day batch. "Stop" means stop at once. Give the owner short text updates, and say what is still open.

## Files

- [getting-started.md](getting-started.md) — questions to ask before the first drop.
- [runbook.md](runbook.md) — the ordered steps for a drop day.

## What you need

- An order workbook for the current drop (who ordered what, pickup or delivery, paid or not)
- A shop that can create invoices (for example WooCommerce)
- WhatsApp Web, linked to the number customers already write to
- Named contacts for deliveries and for office or store pickups
- A private packing or family chat, if the owner wants a separate list for home pickups
- Bank details and confirmation message templates, kept in a private handbook

## Safety

- Confirm the delivery and pickup contacts are available before messaging any customer.
- Message existing chats only; do not start new chats unless the owner says so.
- Space customer messages out (about 20–60 seconds). A burst of identical texts can get a number banned.
- Never put prices, payment status, order numbers or email addresses on the packing lists unless the owner has said to.
