# Commit notes

## 2026-12-01 · Add make-invoice and invoice-paid skills

- Added the `lejiend-invoice` plugin with two skills:
  - `make-invoice`: issues a Lejiend B2C invoice (PDF, Drive, register, Outlook email) and now sends it on WhatsApp Business too, plus `/make-invoice whatsapp LJND-NNN` for invoices already filed.
  - `invoice-paid`: marks an invoice Paid and emails the payment confirmation.
- Added the README, `.claude-plugin/marketplace.json`, `plugin.json` and `.gitignore`.
- The `invoice-paid` examples use a made-up customer (Aisyah Binti Ahmad) in place of a real one.

Made with Claude (Claude Opus 5.5).
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01XsCYh7bkWrJtMDGj5ao5kD
