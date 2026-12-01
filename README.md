# Make Invoice skills

Agent Skills (SKILL.md format) by Lejiend for issuing Lejiend Education and coaching invoices with Claude, from the first question to the payment confirmation.

| Skill | Description |
| --- | --- |
| make-invoice | `/make-invoice start` asks for the customer's name, email, program, price, free gift and WhatsApp, builds a one-page PDF invoice with bank transfer and DuitNow QR, files it in Google Drive, logs it in the invoice register, emails it from Outlook and sends it on WhatsApp. Also `/make-invoice void LJND-NNN` and `/make-invoice whatsapp LJND-NNN`. |
| invoice-paid | `/invoice-paid start` marks an invoice Paid in the register and emails the customer a branded payment confirmation with the invoice PDF. |

## How an invoice goes out

1. Read the register for the next `LJND-NNN` number, past programs and prices.
2. Ask the details in two pop-ups: name, email, program, price, free gift, WhatsApp.
3. Build the PDF (docx → PDF) and show it for approval.
4. Upload it to the Issued PDFs folder in Drive and add the register row.
5. Email it from Outlook on the web in Chrome, branded, with the PDF attached.
6. Send it on WhatsApp Business (WhatsApp Web in Chrome) with a short caption.

Nothing is filed, emailed or sent before the user approves it.

## What it needs

- Google Drive and Google Sheets connectors (the register and the Issued PDFs folder).
- Microsoft 365 connector (to check Sent Items).
- Claude in Chrome, signed in to Outlook on the web and WhatsApp Web.
- The Claude desktop app linked to the Mac, so the synced Drive PDF can be attached in Chrome.

The skills are written for Lejiend's own setup: the register, Drive folder, sending address, bank details and Mac paths are fixed in each SKILL.md under **Fixed places**. To use them for another business, change those first.

## Install

Claude Code:

```
/plugin marketplace add lejiend/make-invoice
/plugin install lejiend-invoice@make-invoice
```

Claude apps: zip a skill folder (for example `plugins/lejiend-invoice/skills/make-invoice`) and upload it as a skill.
