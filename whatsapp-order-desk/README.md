# WhatsApp order desk

A reusable Grok Bot setup for a small food business that takes orders on WhatsApp and on an online shop.

The bot replies to customers as the owner: briefly, warmly, and only from facts in your handbook. It can take an order from first message through to the shop invoice, the customer confirmation, and a packing summary for your team. It can also match incoming bank payments to unpaid rows.

This is the workflow used around Norgesfoods' WhatsApp order desk, written so another small business can adapt it. It contains no real customer names, phone numbers, order details or account credentials.

## Files

- [getting-started.md](getting-started.md) — questions to ask the owner, then how to write the handbook and do a first supervised run.
- [runbook.md](runbook.md) — the rules to follow on every run.

## What you need

- A WhatsApp Business (or personal) account you can link in WhatsApp Web
- An online shop that can issue invoices (for example WooCommerce)
- An order spreadsheet (Google Sheets works well)
- A short handbook: prices, delivery and pickup rules, payment details, and message templates
- A private packing-summary chat for the people who pack or deliver, not for customers

## Safety

- Only message customers about enquiries and orders they started. Campaigns, bulk messages and anyone who did not write in need the owner's explicit OK.
- Keep bank details, payment QR codes and login credentials in a private handbook, not in this public repo.
- Never enter card details in the shop on the owner's behalf.
