---
name: "invoice-paid"
description: "Confirm a Lejiend B2C payment with \"/invoice-paid start\": marks the invoice Paid in the register and emails a branded payment confirmation with the invoice PDF from Outlook."
---

# Lejiend payment confirmation

`/invoice-paid start` marks a Lejiend Education or coaching invoice as paid in the register and emails the customer a LEJIEND Education payment confirmation from Outlook, with the invoice PDF attached. Invoices themselves are made with `/make-invoice start`.

## Fixed places

- **Register:** Google Sheet "Lejiend Invoice Register 2026", id `1ahODn0qlTeNaWgEXDXlDk1R3eBydh1ZoWXtd_xTUnXo`, tab `Invoices`. Columns A to K: Invoice No. | Invoice Date | Customer | Program | Amount (RM) | Payment Status | Date Paid | PDF | Notes | Customer Email | Customer Phone. Payment Status is blank, `Unpaid`, `Paid` or `Void`. Dates go in as `YYYY-MM-DD` and show as `1 Dec 2026`. The summary block (Paid / Unpaid totals) sits in L:M and updates by itself.
- **Issued PDFs folder:** Google Drive (bathulahmahir@gmail.com), folder id `19G-O6hkP8IHaK1yg2M3yGsnCJIsrHCft`. On the user's Mac: `/Users/lejiend/Library/CloudStorage/GoogleDrive-bathulahmahir@gmail.com/My Drive/Business/Lejiend Technology Services/02_Account_and_Finance/Invoices/2026/Issued PDFs`.
- **Sending:** Outlook on the web in the user's Chrome (Claude in Chrome), signed in as bathulah@lejiend.com, which is the sending address. The Microsoft 365 connector is only for checking Sent Items: it can't attach files, strips images and can only send as bathulah@lejiend.com.
- **Tools:** load the connectors in one call: `ToolSearch select:mcp__Google_Sheets__get_values,mcp__Google_Sheets__update_formulas,mcp__Google_Drive__search_files,mcp__Microsoft_365__outlook_email_search`. The PDF reaches Chrome through the `mcp__remote-devices__*` tools. If a connector is missing, say which one to turn on and stop.

## `/invoice-paid start`

### 1. Read the register (no need to narrate)

`get_values` on `Invoices!A:K`. Candidates are rows whose Payment Status is not `Paid` or `Void`, most recent first.

### 2. Ask in one pop-up

If the user gave the invoice no. (and date) after `start` (e.g. `/invoice-paid start LJND-024`), use them and ask only for what's missing. Otherwise make **one `AskUserQuestion` call** and wait. Each question must make sense by itself:

- **Invoice** (header `Invoice`): "Which invoice has been paid?" Options: the 4 most recent candidates. Label `LJND-024 · Aisyah` (number and given name); description `<program> · RM200 · <invoice date>`. An older one is typed under Other.
- **Date paid** (header `Paid on`): options `Today` and `Yesterday`, each with the date in the description (Asia/Kuala_Lumpur). Another date is typed under Other.
- **Email it?** (header `Email it?`): "Email the customer a payment confirmation with the invoice PDF attached?" Options: `Yes, email it` (description "From bathulah@lejiend.com, branded, PDF attached") and `Just mark it paid`.

After the answer:
- A `Void` invoice: say so and stop. Already `Paid`: say when, and ask whether to only resend the confirmation.
- If the user wants the email and the row's Customer Email (J) is empty, ask for it in a pop-up (header `Email`, "Customer email for LJND-024 (<Customer>)? Type it under Other.", options `Skip the email` and `Hold until I have it`), check it looks like an address, and write it to column J.
- If `AskUserQuestion` isn't available, ask the same things in one plain-text message.

### 3. Mark it paid

`update_formulas` on `Invoices!F{r}:G{r}` with `[["Paid", "YYYY-MM-DD"]]`, then `get_values` on that row to check. If the user picked `Just mark it paid`, reply in one line and stop.

### 4. Build the confirmation email

Work in `/home/claude/invoice-paid`. Write `paid_email.py` (below) and `paid.json` from the row:

```json
{"number":"LJND-024","date":"1 December 2026","customer":"Aisyah Binti Ahmad",
 "program":"Claude and Vibe Coding (Private One-on-One Coaching)","price":200,
 "extras":"Includes a free ebook","paid":"1 December 2026"}
```

- `date` and `paid` are written out in full (`1 December 2026`), not as the sheet shows them.
- `extras`: if the Notes start with an "Includes …" sentence, use that sentence; otherwise leave it empty.
- A program with "Coaching" in its name gets the coaching "What's next" line; anything else gets the Lejiend Education line. Add `"kind":"coaching"` or `"kind":"education"` only if the default is wrong.

Run `python3 paid_email.py paid.json`. It writes `email.html` and `subject.txt` (`Payment received · Invoice LJND-024 · LEJIEND Education`). Print the body as a JS string with `python3 -c "import json;print(json.dumps(open('email.html').read()))"`.

### 5. Get the PDF to Chrome

1. Drive `search_files` with `parentId = '19G-O6hkP8IHaK1yg2M3yGsnCJIsrHCft' and title contains 'LJND-024'`. Use the file whose title doesn't start with `SUPERSEDED` or `VOID`.
2. Chrome's `file_upload` only takes a file staged from a folder the user shared. If `get_device_info` doesn't list the Issued PDFs folder in `connectedFolders`, call `device_request_folder_access` for its Mac path (above) once. Then `device_list_dir` it to find the same file name and size, and `device_stage_files` it. Upload the returned `stagedPath` (`/mnt/user-data/uploads/Issued PDFs/<file>`). Paths under /home/claude or /mnt/user-data/outputs, and the Mac path itself, are refused.

### 6. Compose and send in Outlook (Chrome)

Load the `chrome-browser` skill before the first Chrome step, then the Chrome tools in one ToolSearch (`tabs_context_mcp`, `tabs_create_mcp`, `navigate`, `find`, `computer`, `javascript_tool`, `file_upload`, `tabs_close_mcp`).

1. Call `tabs_context_mcp`, open a new tab and go to `https://outlook.cloud.microsoft/mail/`. Click **New mail**. Click the To field, type the customer's email and press Enter. Click the subject line and type the subject.
2. Paste the body with `javascript_tool`:
   ```js
   const html = /* the JSON string from step 4 */;
   const el = document.querySelector('[contenteditable="true"][aria-label="Message body"]');
   el.focus(); const r = document.createRange(); r.selectNodeContents(el);
   const s = getSelection(); s.removeAllRanges(); s.addRange(r);
   const dt = new DataTransfer(); dt.setData('text/html', html); dt.setData('text/plain', 'LEJIEND Education');
   el.dispatchEvent(new ClipboardEvent('paste', { clipboardData: dt, bubbles: true, cancelable: true }));
   el.querySelectorAll('img').length   // 2 means both logos went in
   ```
3. Attach the PDF. Never click Attach (it opens a native file picker). Label the hidden file inputs with `javascript_tool`: `[...document.querySelectorAll('input[type=file]')].map((e, i) => (e.setAttribute('aria-label', 'claude-file-input-' + i), i + ':' + e.accept))`. Take the first one whose accept is empty (not `image/*`), `find` "file input labelled claude-file-input-N" for its ref, then `file_upload` with origin `https://outlook.cloud.microsoft`, that ref and the staged path.
4. Take a screenshot with `save_to_disk` and check the To address, the subject, the attachment chip (`LJND-NNN_….pdf`) and that the design pasted. Send the screenshot to the user with `SendUserFile`. The user already approved sending in step 2, so click **Send**, unless something is wrong; then stop and say what.
5. Verify with Microsoft 365 `outlook_email_search` (`recipient` = the customer's email): the newest result has the subject and `hasAttachments: true`. Add ` Payment confirmation emailed <YYYY-MM-DD>.` to the row's Notes. Close the tab; if closing asks to leave the page, leave it open and tell the user.

If Chrome isn't connected, say so. The only fallback is the Microsoft 365 connector's `outlook_send_mail`: a plain email from bathulah@lejiend.com with no logo, colours or PDF. Use it only if the user agrees.

### 7. Reply

Two lines: the invoice marked paid (number, amount, date paid) and who the confirmation went to.

## paid_email.py

```python
# Branded LEJIEND Education payment confirmation, pasted into Outlook on the web.
# Usage: python3 paid_email.py paid.json   -> email.html + subject.txt
# paid.json: {"number","date","customer","program","price","extras"?,"paid","kind"?}   dates written like "1 December 2026"
import html, json, re, sys
C = json.load(open(sys.argv[1])); e = html.escape
NAVY, GOLD, BTN, MUTED, CARD, PANEL, LINE = '#162937', '#8a6a32', '#ddbf87', '#586b74', '#fffdf7', '#f5f1e7', '#ded9cb'
LOGO = 'https://meet.lejiend.com/brand/certificates/lejiend-main-logo-trim.png'
EMBLEM = 'https://meet.lejiend.com/brand/certificates/lejiend-education-logo-trim.png'
N = C['number']; amount = f"RM {float(C['price']):,.2f}"
coaching = (C.get('kind') or ('coaching' if re.search('coaching', C['program'], re.I) else 'education')) == 'coaching'
first = re.split(r'\s+(?:bin|binti|bt\.?|bte|b\.|a/l|a/p)\s+', C['customer'], maxsplit=1, flags=re.I)[0].strip()
nxt = ("your coaching schedule and session details will be shared with you." if coaching else
       "onboarding details, learning access and materials will be shared with you.")
def row(k, v, last=False):
    b = '' if last else f'border-bottom:1px solid {LINE};'
    return (f'<tr><td style="padding:10px 0;{b}color:{MUTED};font-size:13px;width:120px;vertical-align:top">{k}</td>'
            f'<td style="padding:10px 0;{b}color:{NAVY};font-size:14px;font-weight:bold;vertical-align:top">{v}</td></tr>')
prog = e(C['program']) + (f'<br><span style="font-weight:normal;color:{MUTED};font-size:13px">{e(C["extras"])}</span>' if C.get('extras') else '')
H = f'''<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background:#f2eee4"><tr><td align="center" style="padding:28px 12px">
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="max-width:600px;background:{CARD};border:1px solid {LINE};border-radius:16px;font-family:Arial,Helvetica,sans-serif;color:{NAVY}">
<tr><td style="padding:22px 28px;border-bottom:1px solid {LINE}"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr>
 <td style="vertical-align:middle"><img src="{LOGO}" width="170" alt="LEJIEND" style="display:block;border:0;width:170px;height:auto">
  <div style="margin-top:8px;font-size:11px;letter-spacing:3px;color:{GOLD};font-weight:bold">EDUCATION</div></td>
 <td align="right" style="vertical-align:middle;width:72px"><img src="{EMBLEM}" width="64" alt="LEJIEND Education" style="display:block;border:0;width:64px;height:auto"></td>
</tr></table></td></tr>
<tr><td style="padding:30px 28px 8px">
 <p style="margin:0 0 10px;color:{GOLD};font-size:12px;letter-spacing:1.5px;font-weight:bold">PAYMENT RECEIVED · {N}</p>
 <h1 style="margin:0 0 18px;font-size:26px;line-height:1.3;color:{NAVY}">Thank you, your payment is confirmed.</h1>
 <p style="margin:0 0 12px;font-size:16px;line-height:1.7">Hi {e(first)},</p>
 <p style="margin:0 0 24px;font-size:16px;line-height:1.7">We've received your payment of <strong>{amount}</strong> for {e(C['program'])}. Your invoice {N} is attached for your records.</p>
 <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background:{PANEL};border-radius:12px">
  <tr><td style="padding:8px 20px 4px"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
   {row('Invoice no.', N)}{row('Invoice date', e(C['date']))}{row('Billed to', e(C['customer'].upper()))}{row('Program', prog)}{row('Status', 'Paid')}{row('Date paid', e(C['paid']), last=True)}
  </table></td></tr>
  <tr><td style="background:{NAVY};border-radius:0 0 12px 12px;padding:16px 20px"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr>
   <td style="color:#ffffff;font-size:13px;letter-spacing:1.5px;font-weight:bold">AMOUNT PAID</td>
   <td align="right" style="color:{BTN};font-size:24px;font-weight:bold">{amount}</td></tr></table></td></tr>
 </table>
 <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="margin-top:20px"><tr>
  <td style="background:{BTN};border-radius:10px;padding:16px 20px;color:{NAVY};font-size:15px;line-height:1.6"><strong>What's next:</strong> {nxt}</td></tr></table>
 <p style="margin:18px 0 26px;font-size:13px;line-height:1.7;color:{MUTED}">Please disregard any earlier payment request for {N}. No further action is needed.</p>
</td></tr>
<tr><td style="border-top:1px solid {LINE};padding:22px 28px;color:{MUTED};font-size:12px;line-height:1.7">
 LEJIEND Education · Learn · Grow · Inspire. Questions? Just reply to this email.<br>
 <span style="color:#9aa5ab">Lejiend Technology Services · 202503332475 (RA0130777-X) · Shah Alam, Selangor</span></td></tr>
</table></td></tr></table>'''
open('email.html', 'w').write(H)
subject = f'Payment received · Invoice {N} · LEJIEND Education'
open('subject.txt', 'w').write(subject + '\n')
print('wrote email.html and subject.txt:', subject)
```