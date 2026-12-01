---
name: "make-invoice"
description: "Issue a Lejiend B2C invoice with \"/make-invoice start\": asks for name, email, program, price, free gift and WhatsApp, builds the PDF, files it in Drive, logs it, emails it from Outlook and sends it on WhatsApp."
---

# Lejiend B2C invoice

`/make-invoice start` issues the next invoice for a Lejiend Education or coaching customer. Claude asks for the customer's name, email, program, price, any optional free gift (like a free ebook) and WhatsApp number or username, in that order (showing the programs and prices already in the register), builds the PDF, shows it for approval, uploads it to the Issued PDFs folder, logs it in the register and, if the user wants, emails it to the customer from Outlook and sends it on WhatsApp, both with the PDF attached. When the customer pays, `/invoice-paid start` marks it paid and sends the payment confirmation.

## Fixed places

- **Register:** Google Sheet "Lejiend Invoice Register 2026", id `1ahODn0qlTeNaWgEXDXlDk1R3eBydh1ZoWXtd_xTUnXo`, tab `Invoices`. Columns A to K: Invoice No. | Invoice Date | Customer | Program | Amount (RM) | Payment Status | Date Paid | PDF | Notes | Customer Email | Customer Phone. Columns J and K were added in December 2026, so older rows leave them blank. Column K holds the customer's WhatsApp: a number or a WhatsApp username, written exactly as the user typed it. The summary block sits in L:M, and cell `M1` is a formula giving the next invoice no.
- **Issued PDFs folder:** Google Drive (bathulahmahir@gmail.com), folder id `19G-O6hkP8IHaK1yg2M3yGsnCJIsrHCft`. On the user's Mac it syncs to `~/Library/CloudStorage/GoogleDrive-bathulahmahir@gmail.com/My Drive/Business/Lejiend Technology Services/02_Account_and_Finance/Invoices/2026/Issued PDFs`.
- **Tools:** the Google Drive and Google Sheets connectors. Load them in one call: `ToolSearch select:mcp__Google_Sheets__get_values,mcp__Google_Sheets__update_formulas,mcp__Google_Drive__search_files,mcp__Google_Drive__create_file,mcp__Google_Drive__update_file`. If either connector is missing, say which one to turn on and stop.
- **Emailing (step 6):** Outlook on the web in the user's Chrome (Claude in Chrome), signed in as bathulah@lejiend.com, which is the sending address (tech@lejiend.com isn't available there). The PDF reaches Chrome through the Mac's synced Issued PDFs folder (`mcp__remote-devices__*` tools). The Microsoft 365 connector is only for checking Sent Items: it can't attach files, strips images and can only send as bathulah@lejiend.com.
- **WhatsApp (step 7):** WhatsApp Business on WhatsApp Web (`https://web.whatsapp.com/`) in the user's Chrome (Claude in Chrome), already linked. The Claude app's built-in browser can't be used: WhatsApp Web refuses it ("works with Google Chrome 100+"). The PDF reaches Chrome the same way as for the email.
- **Numbering:** `LJND-NNN`, strictly sequential, never reused. Past mistakes: LJND-011 and LJND-013 were each issued twice, and the LJND-022 PDF shows LJND-021 inside. Don't repeat them.
- **SSM registration expires 7 December 2026.** Warn the user if the invoice date is after that.

## `/make-invoice start`

### 1. Read the register (no need to narrate)

In parallel:
- `get_values` on `Invoices!A:K` and on `Invoices!M1`.
- `search_files` with `parentId = '19G-O6hkP8IHaK1yg2M3yGsnCJIsrHCft'`, `excludeContentSnippets: true` and `pageSize: 100` (follow `nextPageToken` until none) to see which `LJND-` numbers already have a PDF. Leaving out the snippets keeps this call fast. If the user stops it, use `M1` for now and run the folder check again just before the upload in step 5.

Next number = `M1`. If a PDF in the folder already uses that number or a higher one, use the highest number found + 1 and tell the user the register is behind.

Build two lists from the register rows:
- **Programs:** distinct values of column D, most recently used first, each with the price(s) charged and how many times.
- **Prices:** distinct values of column E, most used first, with counts.

### 2. Ask in two pop-ups, in a fixed order

Ask for six things, always in this order: **name, email, program, price, free gift (optional), WhatsApp**. One `AskUserQuestion` call holds at most 4 questions, so they go in two pop-ups back to back:

- **Pop-up 1:** Name, Email, Program, Price.
- **Pop-up 2**, right after pop-up 1 is answered: Free gift, then WhatsApp. Any follow-up from pop-up 1 (a `Repeat customer` pick, or an answer to ask again) goes at the top of pop-up 2, so it still holds at most 4 questions. Only if that doesn't fit, add one more pop-up before it.

If the user already gave some details after `start` (e.g. `/make-invoice start Aisyah Binti Ahmad, aisyah@example.com, Claude coaching, 200`), use them and ask only for what's missing, in the same order.

Every question goes in a pop-up. Never ask in a chat message while `AskUserQuestion` is available, not even for the name. A question can have 2 to 4 options, and the dialog always adds an "Other" box for typing. The dialog may be all the user sees, so each question has to make sense by itself and must name the invoice number. Below, `<No.>` is the next invoice number, `<Date>` is today's date written like `1 December 2026`, and `<Customer>` is the name from pop-up 1.

**Never use a real customer's details as an example in a question.** Examples in question text are always made up: name `Aisyah Binti Ahmad`, email `aisyah@example.com`, WhatsApp `012-345 6789` or `@username`. Never list past customers' names, emails or numbers in pop-up 1: B2C customers are almost always new. Past customers appear only in the `Repeat customer` pick, and only when the user picks it.

**Pop-up 1** (one `AskUserQuestion` call, these four questions in this order):
- **Name** (header `Name`): "Next invoice <No.>, dated <Date>. Customer's full name? Type it under Other (e.g. Aisyah Binti Ahmad)." Options: `Repeat customer` (description "Pick from recent customers next") and `Hold for now` (description "Stop here; nothing is made").
- **Email** (header `Email`): "Customer's email for <No.>? Type it under Other (e.g. aisyah@example.com)." Options: `Remind me before filing` (description "Build and preview the PDF now; ask for the email again before it's filed") and `Same as before` (description "Repeat customer only: use the email already in the register").
- **Program** (header `Program`): "Which program is <No.> for?" Options: the 4 most recently used distinct programs in column D. Label = a short name of 5 words or fewer (e.g. `Linux & AWS (Package A)`); description = the full name exactly as it is in the register, then `· RM700 · used 16x`. For an older or new program, the user types it under Other.
- **Price** (header `Price`): "Price for <No.>?" Options: distinct prices from column E, most used first (up to 4). Label `RM700`; description `Used 24x`.

**After pop-up 1:**
- Name: the Name answer, each word capitalised. If the user also typed an email in the Name box (the part with an @), take it as the email.
- Email: trimmed, lowercase; it must look like an address (exactly one @, a dot after it, no spaces). `Remind me before filing` means build and preview without it, and step 4 asks for it again. A skipped or bad email, or `Same as before` without `Repeat customer`, is asked again at the top of pop-up 2 (header `Email`, "Customer's email for <No.> (<Customer>)? Type it under Other (e.g. aisyah@example.com).", options `Remind me before filing` and `Hold until I have it`).
- `Repeat customer`: at the top of pop-up 2, ask which customer (header `Customer`) with the 4 most recent distinct customers from column C (label = name, description = their last invoice no.). Use that name, and their email from column J if the user picked `Same as before`.
- Map the picked program label back to the full program name from the register. A program typed under Other is used exactly as written.
- A skipped or unclear answer, or one that doesn't fit (e.g. a coaching program at RM700), is asked again at the top of pop-up 2, only about that answer. Never guess.
- `Hold for now`, or "stop" / "hold" typed under Other: stop and wait; don't open pop-up 2.

**Pop-up 2** (one call, right after pop-up 1): any follow-ups from pop-up 1 first, then these two. If the customer is being picked in this same pop-up, write "the customer picked above" in place of <Customer>.
- **Free gift** (header `Free gift`): "Any optional free gift with <No.> (<Customer>)? It shows as a grey line under the program." Options: `No free gift` (description "No extra line on the invoice") and `Free ebook` (description "Grey line: Includes a free ebook"). Any other gift is typed under Other.
- **WhatsApp** (header `WhatsApp`), last: "WhatsApp for <No.> (<Customer>)? Type the number (e.g. 012-345 6789) or the WhatsApp username (e.g. @username) under Other." Options: `Not given` (description "Leave WhatsApp blank in the register") and `Hold until I have it` (description "Stop here for now"). For a `Repeat customer`, add `Same as before` as the first option (description "Use the WhatsApp already in the register for that customer").

**After pop-up 2:**
- The free gift goes into `extras`: `No free gift` means `extras` is empty; `Free ebook` means `Includes a free ebook`; a gift typed under Other becomes `Includes a free <gift>` (e.g. `Includes a free template pack`), unless the user typed a full line, which is used as written.
- WhatsApp: keep the answer exactly as typed: a number with its spaces and dashes (e.g. `012-345 6789`), a username with or without its @. Mostly digits (with spaces, dashes or +) means a number, and it should have 9 to 13 digits; anything else is a username. If a number has too few or too many digits, or the answer is an email address, ask again in a pop-up. `Same as before` takes column K from that customer's latest row; if it's blank, treat it as `Not given` and say so in step 4.
- `Hold until I have it`, or "stop" / "hold" typed under Other: stop and wait.
- A skipped question is asked again in a pop-up instead of guessing.

If `AskUserQuestion` isn't available (a scheduled or headless run), ask for name, email, program, price, any free gift and WhatsApp number or username, in that order, in one plain-text message instead. Use only made-up examples, never a real customer's details. Number the programs and letter the prices, and accept free-form replies ("same as last one", "RM250").

### 3. Build the PDF

Work in `/home/claude/lejiend-invoice` (it must be under `/home/claude` so Drive can upload the file by reference).

1. **logo.png**, first route that works:
   - The Claude project "Invoice Generation" has the logo: `Projects` `project_read` on `lejiend-profile-transparent-for-light-1200.png` gives a `local_file`. Flatten and crop it:
     `python3 -c "from PIL import Image,ImageOps;import sys;im=Image.open(sys.argv[1]).convert('RGBA');bg=Image.new('RGBA',im.size,'white');bg.alpha_composite(im);r=bg.convert('RGB');r.crop(ImageOps.invert(r).getbbox()).save('logo.png')" <local_file>`
   - Or take it from the lejiend-quotation-invoice skill on disk:
     `F=$(find / -path '*lejiend-quotation-invoice/SKILL.md' 2>/dev/null | head -1); sed -n "/<<'B64'/,/^B64$/p" "$F" | sed '1d;$d' | base64 -d > logo.png`
   - Otherwise ask the user to attach the Lejiend logo.
2. **qr.png:** write `make_qr.py` (below) and run it (`pip install --break-system-packages qrcode` if missing). It redraws Lejiend's Bank Islam DuitNow QR card from its exact payload. Check it: `python3 -c "import cv2;print(cv2.QRCodeDetector().detectAndDecode(cv2.imread('qr.png'))[0])"` must print a payload containing `12298010025203`.
3. Write `b2c_invoice.js` (below) and `invoice.json`:
   ```json
   {"number":"LJND-025","date":"2 December 2026","customer":"Aisyah Binti Ahmad","email":"aisyah@example.com",
    "program":"Claude and Vibe Coding (Private One-on-One Coaching)","price":200,
    "extras":"","output":"LJND-025_Aisyah Binti Ahmad.docx"}
   ```
   - `date`: today in Asia/Kuala_Lumpur, written like `2 December 2026`.
   - `email`: the customer's email, printed in grey under the name in Bill To.
   - `extras`: the free gift line from step 2 (e.g. `Includes a free ebook`), printed in grey under the program; leave it empty if there's no gift.
   - Notes and terms are built in. A program with "Coaching" in its name gets the coaching wording; anything else gets the Lejiend Education wording. Add `"kind":"coaching"` or `"kind":"education"` only if the user says the default is wrong.
   - Both versions include Option 1 Bank Transfer, Option 2 DuitNow QR and the navy strip: "After payment (either option), message @lejiend with your payment receipt and invoice no. … for verification and onboarding."
4. `node b2c_invoice.js invoice.json` (the `docx` npm package is preinstalled; `npm i docx` if not), then `soffice --headless --convert-to pdf "<file>.docx"`.
5. Check: `pdfinfo` says `Pages: 1`; render with `pdftoppm -png -r 80` and look at it; `pdftotext` shows the right number, name, email, program and amount.

File name: `LJND-NNN_<Customer Name>.pdf`.

### 4. Preview and confirm

If the email is still missing, first ask for it with step 2's Email pop-up, then rebuild. Nothing is filed without an email. Send the PDF with `SendUserFile`, then ask in a pop-up with `AskUserQuestion` (header `File it?`): "LJND-024 for <Customer> (<email>, WhatsApp <number or username, or 'not given'>), RM<amount>: file it to Drive and the register?" Options: `Yes, file it` (description "Upload to Issued PDFs and add the register row") and `Not yet` (description "Keep it as a draft for now"). An answer typed under Other is a change request: rebuild, preview again and ask with the same pop-up. Nothing is uploaded until the user picks `Yes, file it`, so a correction leaves no stray files. In the same `AskUserQuestion` call, add a second question (header `Email it?`): "After filing, email LJND-024 to <email> from Outlook with the PDF attached?" Options: `Yes, email it` (description "Send the branded invoice email from bathulah@lejiend.com") and `Not now`. If the invoice has a WhatsApp (not `Not given`), add a third question (header `WhatsApp it?`): "After filing, send LJND-024 on WhatsApp to <WhatsApp> with the PDF and this caption?" Options: `Yes, send on WhatsApp` (description "Send the PDF from WhatsApp Business with the caption shown"; its `preview` is the step 7 caption written out in full) and `Not now`. A caption typed under Other replaces the drafted one. The drafted caption says it was also emailed; if the user picks `Not now` for the email, drop that sentence. If `AskUserQuestion` isn't available, ask the same things in plain text, showing the caption.

### 5. File it (after yes)

1. `sha256sum` the PDF, then Drive `create_file`: `title` = the file name, `parentId` = `19G-O6hkP8IHaK1yg2M3yGsnCJIsrHCft`, `contentMimeType` = `application/pdf`, `disableConversionToGoogleType` = true, `base64Content` = `sha256:<hex>:<absolute path under /home/claude>` (files under /mnt/user-data/outputs can't be sent by reference). Check the returned `fileSize` matches.
2. Re-read `Invoices!A:A` to find the first empty row `r`, then `update_formulas` on `Invoices!A{r}:K{r}`. Column K is the WhatsApp from step 2, written exactly as the user typed it (e.g. `012-345 6789` or `@username`); leave it empty if they picked `Not given`:
   `[["LJND-024", "2026-12-02", "<Customer>", "<Program>", 200, "Unpaid", "", "=HYPERLINK(\"https://drive.google.com/file/d/<fileId>/view\",\"Open PDF\")", "<extras or empty>", "<email>", "<WhatsApp or empty>"]]`
   The date goes in as `YYYY-MM-DD` (the column shows it as `2 Dec 2026`); the amount is a number.
3. Verify with `get_values` on that row and on `M1` (it should now show the following number).
4. If the user picked `Yes, email it`, go on to step 6. If they picked `Yes, send on WhatsApp`, go on to step 7 (after step 6, or straight away if not emailing). Otherwise reply in two or three lines: invoice no. and amount, a link to the PDF and to the register, and the next number.

### 6. Email the invoice (if the user picked `Yes, email it`)

The email goes out from Outlook on the web in the user's Chrome, so it keeps the design (logos, colours) and carries the PDF. Load the `chrome-browser` skill before the first Chrome step.

1. **Body:** in the work folder write `invoice_email.py` (below) and run `python3 invoice_email.py invoice.json`. It writes `email.html` and `subject.txt` (`Invoice LJND-024 · LEJIEND Education`). Print the body as a JS string with `python3 -c "import json;print(json.dumps(open('email.html').read()))"`.
2. **PDF for Chrome:** Chrome's `file_upload` only takes a file staged from a folder the user shared. If `get_device_info` doesn't list the Issued PDFs folder in `connectedFolders`, call `device_request_folder_access` for it once (`/Users/lejiend/Library/CloudStorage/GoogleDrive-bathulahmahir@gmail.com/My Drive/Business/Lejiend Technology Services/02_Account_and_Finance/Invoices/2026/Issued PDFs`). Then `device_list_dir` it until the new PDF shows with the same size as the upload (Drive sync can take a minute) and `device_stage_files` it. Upload the returned `stagedPath` (`/mnt/user-data/uploads/Issued PDFs/<file>`). Paths under /home/claude or /mnt/user-data/outputs, and the Mac path itself, are refused.
3. **Compose:** load the Chrome tools in one ToolSearch (`tabs_context_mcp`, `tabs_create_mcp`, `navigate`, `find`, `computer`, `javascript_tool`, `file_upload`, `tabs_close_mcp`). Call `tabs_context_mcp`, open a new tab and go to `https://outlook.cloud.microsoft/mail/`. Click **New mail**. Click the To field, type the customer's email and press Enter. Click the subject line and type the subject.
4. **Paste the body** with `javascript_tool`:
   ```js
   const html = /* the JSON string from 1 */;
   const el = document.querySelector('[contenteditable="true"][aria-label="Message body"]');
   el.focus(); const r = document.createRange(); r.selectNodeContents(el);
   const s = getSelection(); s.removeAllRanges(); s.addRange(r);
   const dt = new DataTransfer(); dt.setData('text/html', html); dt.setData('text/plain', 'LEJIEND Education');
   el.dispatchEvent(new ClipboardEvent('paste', { clipboardData: dt, bubbles: true, cancelable: true }));
   el.querySelectorAll('img').length   // 2 means both logos went in
   ```
5. **Attach the PDF:** never click Attach (it opens a native file picker). Label the hidden file inputs with `javascript_tool`: `[...document.querySelectorAll('input[type=file]')].map((e, i) => (e.setAttribute('aria-label', 'claude-file-input-' + i), i + ':' + e.accept))`. Take the first one whose accept is empty (not `image/*`), `find` "file input labelled claude-file-input-N" for its ref, then `file_upload` with origin `https://outlook.cloud.microsoft`, that ref and the staged path.
6. **Check and send:** take a screenshot with `save_to_disk` and check the To address, the subject, the attachment chip (`LJND-NNN_….pdf`) and that the design pasted. Send the screenshot to the user with `SendUserFile`. The user already approved sending in step 4, so click **Send**, unless something is wrong; then stop and say what.
7. **Verify:** Microsoft 365 `outlook_email_search` with `recipient` = the customer's email: the newest result has the subject and `hasAttachments: true`. Add ` Emailed <YYYY-MM-DD>.` to the row's Notes. Close the tab; if closing asks to leave the page, leave it open and tell the user.
8. If the user picked `Yes, send on WhatsApp`, go on to step 7 (reuse the staged PDF). Otherwise reply in two or three lines: invoice no. and amount, who it was sent to, links to the PDF and the register, and the next number.

If Chrome isn't connected, say so. The only fallback is the Microsoft 365 connector's `outlook_send_mail`: a plain email from bathulah@lejiend.com with no logo, colours, QR or PDF. Use it only if the user agrees.

### 7. Send on WhatsApp (if the user picked `Yes, send on WhatsApp`)

The invoice goes from WhatsApp Business on WhatsApp Web in the user's Chrome, as the PDF with a short caption. Load the `chrome-browser` skill before the first Chrome step if step 6 didn't.

1. **Caption:** two paragraphs, Malay-English, in this shape:
   ```
   Hi <first name>, ni invoice <No.> untuk <Program>, RM<amount>[ (dah include free <gift>)]. Saya dah email juga ke <email>.

   Boleh bayar guna bank transfer atau scan DuitNow QR dalam invoice. Lepas bayar, share resit kat sini dengan invoice no. <No.> ye. Tq!
   ```
   - `<first name>`: the name before Bin / Binti / Bt / A/L / A/P, as in `invoice_email.py`.
   - `RM<amount>`: no decimals for a whole amount (`RM500`, `RM1,200`).
   - The gift part comes from `extras`: `Includes a free ebook` gives ` (dah include free ebook)`; any other extras line gives ` (<extras>)`; nothing when `extras` is empty.
   - Leave out "Saya dah email juga ke <email>." if the email wasn't sent.
   - Send exactly the text approved in step 4; anything different needs asking again.
2. **PDF for Chrome:** reuse the `stagedPath` from step 6.2; if step 6 didn't run, stage it the same way.
3. **Open the chat:** load the Chrome tools in one ToolSearch (as in 6.3). Call `tabs_context_mcp` with `createIfEmpty: true` and use that tab.
   - Username (column K isn't mostly digits): go to `https://web.whatsapp.com/`, wait about 5 s, click the search box ("Search or start a new chat"), type the username as stored (with its @), wait about 3 s and click the result under **Chats**.
   - Number: keep only the digits; a leading `0` becomes `60` (`012-345 6789` gives `60123456789`), and a number already starting with `60` stays. Go to `https://web.whatsapp.com/send?phone=<digits>` and wait for the chat to open.
   - If the page shows a QR code to link a device, WhatsApp Web isn't linked in this Chrome: stop and ask the user to link it (WhatsApp Business on their phone, Linked devices), then carry on.
   - **Check it's the customer:** the chat header, the search result or the recent messages should show the customer's name, email or number. If nothing ties the chat to the customer, stop and ask before sending.
4. **Attach the PDF:** WhatsApp's **Document** item opens the system file picker, which the Chrome tools can't use, and its file input only exists once clicked. So catch it:
   - Click the **Attach** (paperclip) button left of "Type a message" to open the menu.
   - With `javascript_tool`, patch the picker so the input is kept instead of opening:
     ```js
     window.__claudeCaught = [];
     if (!window.__claudeOrigClick) window.__claudeOrigClick = HTMLInputElement.prototype.click;
     HTMLInputElement.prototype.click = function () {
       if (this.type === 'file') {
         this.setAttribute('aria-label', 'claude-doc-input');
         if (!this.isConnected) { this.style.display = 'none'; document.body.appendChild(this); }
         window.__claudeCaught.push(this.accept || '(any)'); return;
       }
       return window.__claudeOrigClick.call(this);
     };
     if (HTMLInputElement.prototype.showPicker) {
       if (!window.__claudeOrigPicker) window.__claudeOrigPicker = HTMLInputElement.prototype.showPicker;
       HTMLInputElement.prototype.showPicker = function () {
         if (this.type === 'file') { this.setAttribute('aria-label', 'claude-doc-input'); if (!this.isConnected) { this.style.display = 'none'; document.body.appendChild(this); } window.__claudeCaught.push('picker'); return; }
         return window.__claudeOrigPicker.call(this);
       };
     }
     'patched'
     ```
   - `find` "Document item in the attach menu" and click it by ref. `window.__claudeCaught` should now hold `*`.
   - `find` "file input labelled claude-doc-input" for its ref, then `file_upload` with origin `https://web.whatsapp.com`, that ref and the staged path.
   - Restore the page straight away: `HTMLInputElement.prototype.click = window.__claudeOrigClick; if (window.__claudeOrigPicker) HTMLInputElement.prototype.showPicker = window.__claudeOrigPicker;`
   - The document preview opens with the file name and "Add a caption".
5. **Caption:** click "Add a caption", type paragraph 1, press `shift+Return shift+Return` (Enter alone sends), then type paragraph 2.
6. **Check and send:** take a screenshot and check the file name (`LJND-NNN_….pdf`), the caption and the chat header. The user approved sending in step 4, so click the round green send button at the bottom right, unless something is wrong; then stop and say what.
7. **Verify:** after a few seconds, take a screenshot: the chat should end with the PDF bubble, the caption and a tick. Add ` WhatsApp sent <YYYY-MM-DD>.` to the row's Notes and close the tab.
8. Reply in two or three lines: invoice no. and amount, where it was emailed and sent on WhatsApp, links to the PDF and the register, and the next number.

If Chrome isn't connected or WhatsApp Web can't be linked, say so and leave the WhatsApp step undone; there's no other route.

### Changes after filing

Drive can't overwrite a PDF's contents. Rebuild, upload the corrected PDF under the same name, rename the old one with `update_file` to `SUPERSEDED - <old name> (<reason>).pdf`, and update the same register row (program, amount, email, PDF link). Never add a second row for the same number, and never trash a file unless the user asks.

## Other commands

- Payment received: use `/invoice-paid start`.
- `/make-invoice void LJND-NNN`: set column F to `Void`, add the reason to Notes, and rename its PDF with `update_file` to `VOID - <old name> (<reason>).pdf`. The number stays used; never delete the row or trash the file unless the user asks.
- A WhatsApp number or username given later: write it, as typed, in column K of that invoice's row, then offer to send the invoice on WhatsApp.
- `/make-invoice whatsapp LJND-NNN`: send an invoice that's already filed on WhatsApp. Read its row (customer, program, amount, Notes, email, column K, PDF), stage the PDF as in step 6.2, show the step 7 caption in a pop-up for approval (include the email sentence only if its Notes say it was emailed), then run step 7.

## make_qr.py

```python
# Redraws Lejiend's Bank Islam DuitNow QR card as qr.png (pip install qrcode if missing).
import glob, qrcode
from PIL import Image, ImageDraw, ImageFont
P = ('00020201021126850014A000000615000101066033460214122980100252030320LEJIEND TECHNOLOGY S'
     '0411011294687195204000053034585802MY5925LEJIEND TECHNOLOGY SERVIC6002MY62140510BIMBMOBILE630486D1')
PINK = (238, 46, 103)
q = qrcode.QRCode(error_correction=qrcode.constants.ERROR_CORRECT_M, box_size=10, border=0)
q.add_data(P); q.make(fit=True)
code = q.make_image(fill_color=PINK, back_color='white').convert('RGB')
n = code.size[0]; pad, frame, band = 60, 28, 90
W = n + 2 * pad + 2 * frame; H = n + 2 * pad + frame + band
card = Image.new('RGB', (W, H), 'white'); d = ImageDraw.Draw(card)
d.rounded_rectangle((0, 0, W - 1, H - 1), radius=22, fill=PINK)
d.rounded_rectangle((frame, frame, W - 1 - frame, H - band), radius=18, fill='white')
card.paste(code, (frame + pad, frame + pad))
fonts = glob.glob('/usr/share/fonts/**/Montserrat*wght*.ttf', recursive=True) + glob.glob('/usr/share/fonts/**/*Sans-Bold.ttf', recursive=True)
try:
    f = ImageFont.truetype([x for x in fonts if 'Italic' not in x][0], 34)
    try: f.set_variation_by_name('Bold')
    except Exception: pass
except Exception:
    f = ImageFont.load_default()
txt = 'MALAYSIA NATIONAL QR'; tw = d.textlength(txt, font=f)
d.text(((W - tw) / 2, H - band + (band - 34) / 2 - 4), txt, font=f, fill='white')
card.save('qr.png', optimize=True)
print('qr.png', card.size, 'ratio', round(H / W, 4))
```

## b2c_invoice.js

```javascript
// Lejiend B2C invoice. Usage: node b2c_invoice.js invoice.json  (logo.png and qr.png beside it)
// invoice.json: {"number","date","customer","email","program","price","extras"?,"kind":"education"|"coaching","output"}
const fs = require('fs'), path = require('path');
const { Document, Packer, Paragraph, TextRun, ImageRun, Table, TableRow, TableCell, WidthType,
  AlignmentType, BorderStyle, ShadingType, VerticalAlign } = require('docx');
const cfgPath = process.argv[2]; const C = JSON.parse(fs.readFileSync(cfgPath, 'utf8'));
const dir = path.dirname(path.resolve(cfgPath));
const NAVY = '0B1A2C', GOLD = 'F5CF6E', GREY = '5B6573', LIGHT = 'F3F4F6', FONT = 'Arial', W = 9638;
const png = f => { const b = fs.readFileSync(path.resolve(dir, f)); return { b, ratio: b.readUInt32BE(20) / b.readUInt32BE(16) }; };
const logo = png('logo.png'), qr = png('qr.png');
const none = { style: BorderStyle.NONE, size: 0, color: 'FFFFFF' };
const noBorders = { top: none, bottom: none, left: none, right: none };
const thin = { style: BorderStyle.SINGLE, size: 4, color: 'D9DCE1' };
const t = (text, o = {}) => new TextRun({ text, font: FONT, size: o.size || 19, bold: o.bold, color: o.color || '1F2937', italics: o.italics });
const p = (runs, o = {}) => new Paragraph({ children: Array.isArray(runs) ? runs : [runs], alignment: o.align, spacing: { before: o.before || 0, after: o.after ?? 40 }, border: o.border });
const cell = (children, width, o = {}) => new TableCell({ children, width: { size: width, type: WidthType.DXA }, borders: o.borders || noBorders,
  shading: o.fill ? { type: ShadingType.CLEAR, color: 'auto', fill: o.fill } : undefined,
  margins: { top: o.m ?? 80, bottom: o.m ?? 80, left: o.ml ?? 120, right: 120 }, verticalAlign: o.v || VerticalAlign.TOP });
const rm = n => 'RM ' + Number(n).toLocaleString('en-MY', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
const gap = n => p(t(''), { after: n });
const label = s => p(t(s, { bold: true, size: 16, color: '9A7B1E' }), { after: 60 });
const block = ls => ls.map(([s, b]) => p(t(s, { bold: b, size: b ? 20 : 18, color: b ? NAVY : GREY }), { after: 20 }));
const section = s => p(t(s, { bold: true, size: 20, color: NAVY }), { before: 220, after: 80, border: { bottom: { style: BorderStyle.SINGLE, size: 8, color: GOLD, space: 4 } } });
const note = s => p(t(s, { size: 18, color: '374151' }), { after: 50 });
const nb = s => s.replace(/One-on-One/g, 'One‑on‑One');   // keep "One-on-One" on one line

const N = C.number, coaching = (C.kind || (/coaching/i.test(C.program) ? 'coaching' : 'education')) === 'coaching';
const NOTES = coaching
  ? ["Thank you for choosing Lejiend's private one-on-one coaching. Payment is due upon receipt to secure your slot.",
     `Please use ${N} as the payment reference for either payment option.`,
     'Your coaching schedule and session details will be shared after payment is confirmed.']
  : ['Thank you for enrolling in Lejiend Education. Payment is due upon receipt to secure your slot.',
     `Please use ${N} as the payment reference for either payment option.`,
     'Onboarding details, learning access and educational materials will be shared after payment is confirmed.'];
const TERMS = coaching
  ? ['Coaching sessions and materials will be provided after payment verification.',
     'Coaching materials are intended for personal use only.',
     'Fees are non-refundable once coaching has started or access to the materials has been provided.']
  : ['Access to the education program will be granted after payment verification.',
     'Educational materials are intended for personal learning use only.',
     'Fees are non-refundable once onboarding or access has been provided.'];

const FROM = [['LEJIEND TECHNOLOGY SERVICES', true], ['Reg. No. 202503332475 (RA0130777-X)'], ['A-07-10, DK Impian, Jalan Uranus U5/125'],
  ['Subang Pelangi, 40150 Shah Alam, Selangor'], ['bathulah@lejiend.com']];
const BANK = [['Bank', 'Bank Islam Malaysia Berhad'], ['Account Name', 'Lejiend Technology Services'], ['Account No.', '12298010025203'], ['Payment Reference', N]];

const meta = [['Invoice No.', N], ['Invoice Date', C.date], ['Payment Terms', 'Due Upon Receipt']].map(([k, v]) => new TableRow({ children: [
  cell([p(t(k, { size: 18, color: GREY }), { after: 0 })], 1700, { m: 30 }),
  cell([p(t(v, { size: 18, bold: true, color: NAVY }), { align: AlignmentType.RIGHT, after: 0 })], 2300, { m: 30 })] }));
const header = new Table({ width: { size: W, type: WidthType.DXA }, columnWidths: [5638, 4000], rows: [new TableRow({ children: [
  cell([p(new ImageRun({ type: 'png', data: logo.b, transformation: { width: 210, height: Math.round(210 * logo.ratio) } }), { after: 0, before: 120 })], 5638, { v: VerticalAlign.CENTER }),
  cell([p(t('INVOICE', { size: 40, bold: true, color: NAVY }), { align: AlignmentType.RIGHT, after: 120 }),
    new Table({ width: { size: 4000, type: WidthType.DXA }, columnWidths: [1700, 2300], rows: meta })], 4000, { m: 0 })] })] });
const parties = new Table({ width: { size: W, type: WidthType.DXA }, columnWidths: [4819, 4819], rows: [new TableRow({ children: [
  cell([label('FROM'), ...block(FROM)], 4819, { fill: LIGHT, m: 160 }),
  cell([label('BILL TO'), ...block([[C.customer.toUpperCase(), true], ...(C.email ? [[C.email]] : [])])], 4819, { fill: LIGHT, m: 160 })] })] });
const COLS = [600, 5238, 700, 1550, 1550], al = [AlignmentType.CENTER, AlignmentType.LEFT, AlignmentType.CENTER, AlignmentType.RIGHT, AlignmentType.RIGHT];
const desc = [p(t(nb(C.program), { bold: true, color: NAVY }), { after: 40 }), ...(C.extras ? [p(t(C.extras, { size: 17, color: GREY }), { after: 20 })] : [])];
const items = new Table({ width: { size: W, type: WidthType.DXA }, columnWidths: COLS, rows: [
  new TableRow({ tableHeader: true, children: ['No.', 'Description', 'Qty', 'Unit Price', 'Amount'].map((h, i) =>
    cell([p(t(h, { bold: true, color: 'FFFFFF', size: 18 }), { align: al[i], after: 0 })], COLS[i], { fill: NAVY })) }),
  new TableRow({ children: ['1', null, '1', rm(C.price), rm(C.price)].map((v, i) => cell(i === 1 ? desc : [p(t(v), { align: al[i], after: 0 })], COLS[i],
    { borders: { top: none, left: none, right: none, bottom: thin }, m: 120 })) })] });
const due = new Table({ width: { size: W, type: WidthType.DXA }, columnWidths: [5238, 2400, 2000], rows: [new TableRow({ children: [
  cell([p(t(''), { after: 0 })], 5238, { m: 40 }),
  cell([p(t('AMOUNT DUE', { bold: true, color: 'FFFFFF', size: 20 }), { after: 0 })], 2400, { fill: NAVY, m: 110 }),
  cell([p(t(rm(C.price), { bold: true, color: GOLD, size: 22 }), { align: AlignmentType.RIGHT, after: 0 })], 2000, { fill: NAVY, m: 110 })] })] });
const L = 6038, R = W - L, k = 1800, kw = L - 320;
const bank = new Table({ width: { size: kw, type: WidthType.DXA }, columnWidths: [k, kw - k], rows: BANK.map(([a, b]) => new TableRow({ children: [
  cell([p(t(a, { size: 18, color: GREY }), { after: 0 })], k, { m: 40, ml: 0 }), cell([p(t(b, { size: 18, bold: true, color: NAVY }), { after: 0 })], kw - k, { m: 40 })] })) });
const payment = new Table({ width: { size: W, type: WidthType.DXA }, columnWidths: [L, R], rows: [new TableRow({ children: [
  cell([label('OPTION 1  ·  BANK TRANSFER'), bank], L, { fill: LIGHT, m: 160 }),
  cell([label('OPTION 2  ·  DUITNOW QR'),
    p(new ImageRun({ type: 'png', data: qr.b, transformation: { width: 150, height: Math.round(150 * qr.ratio) } }), { align: AlignmentType.CENTER, after: 60 }),
    p(t('Scan with any banking or e-wallet app', { size: 16, color: GREY }), { align: AlignmentType.CENTER, after: 0 })],
    R, { fill: LIGHT, m: 160, borders: { top: none, bottom: none, right: none, left: { style: BorderStyle.SINGLE, size: 12, color: 'FFFFFF' } } })] })] });
const strip = new Table({ width: { size: W, type: WidthType.DXA }, columnWidths: [W], rows: [new TableRow({ children: [cell([p([
  t('After payment (either option), message ', { color: 'FFFFFF', size: 18 }), t('@lejiend', { bold: true, color: GOLD, size: 18 }),
  t(` with your payment receipt and invoice no. ${N} for verification and onboarding.`, { color: 'FFFFFF', size: 18 })], { after: 0 })], W, { fill: NAVY, m: 110 })] })] });

const body = [header, gap(150), parties, gap(150), items, gap(80), due,
  section('Payment Details'), payment, gap(60), strip,
  section('Notes'), ...NOTES.map((s, i) => note(`${i + 1}.  ${s}`)),
  section('Terms & Conditions'), ...TERMS.map((s, i) => note(`${i + 1}.  ${s}`)), gap(400),
  p(t('This is a computer-generated invoice. No signature is required.', { size: 16, italics: true, color: GREY }), { align: AlignmentType.CENTER }),
  p(t('Thank you for choosing Lejiend.  |  Lejiend Technology Services  |  202503332475 (RA0130777-X)', { size: 15, color: '9CA3AF' }), { align: AlignmentType.CENTER, before: 200 })];
const doc = new Document({ styles: { default: { document: { run: { font: FONT } } } },
  sections: [{ properties: { page: { size: { width: 11906, height: 16838 }, margin: { top: 800, bottom: 700, left: 1134, right: 1134 } } }, children: body }] });
Packer.toBuffer(doc).then(b => { fs.writeFileSync(path.resolve(dir, C.output), b); console.log('wrote', C.output); });
```

## invoice_email.py

```python
# Branded LEJIEND Education invoice email, pasted into Outlook on the web.
# Usage: python3 invoice_email.py invoice.json   -> email.html + subject.txt
# Logos load from meet.lejiend.com; the DuitNow QR is on the attached PDF (Outlook paste is not trusted with embedded images).
import html, json, re, sys
C = json.load(open(sys.argv[1])); e = html.escape
NAVY, GOLD, BTN, MUTED, CARD, PANEL, LINE = '#162937', '#8a6a32', '#ddbf87', '#586b74', '#fffdf7', '#f5f1e7', '#ded9cb'
LOGO = 'https://meet.lejiend.com/brand/certificates/lejiend-main-logo-trim.png'
EMBLEM = 'https://meet.lejiend.com/brand/certificates/lejiend-education-logo-trim.png'
N = C['number']; amount = f"RM {float(C['price']):,.2f}"
coaching = (C.get('kind') or ('coaching' if re.search('coaching', C['program'], re.I) else 'education')) == 'coaching'
first = re.split(r'\s+(?:bin|binti|bt\.?|bte|b\.|a/l|a/p)\s+', C['customer'], maxsplit=1, flags=re.I)[0].strip()
intro = ("Thank you for choosing Lejiend's private one-on-one coaching." if coaching else
         "Thank you for enrolling in Lejiend Education.") + " Your invoice is attached as a PDF. Payment is due upon receipt to secure your slot."
after = ("Your coaching schedule and session details will be shared after payment is confirmed." if coaching else
         "Onboarding details, learning access and materials will be shared after payment is confirmed.")
def row(k, v, last=False):
    b = '' if last else f'border-bottom:1px solid {LINE};'
    return (f'<tr><td style="padding:10px 0;{b}color:{MUTED};font-size:13px;width:120px;vertical-align:top">{k}</td>'
            f'<td style="padding:10px 0;{b}color:{NAVY};font-size:14px;font-weight:bold;vertical-align:top">{v}</td></tr>')
def kv(k, v):
    return (f'<p style="margin:0 0 8px;line-height:1.4"><span style="color:{MUTED};font-size:12px">{k}</span><br>'
            f'<strong style="color:{NAVY};font-size:14px">{v}</strong></p>')
prog = e(C['program']) + (f'<br><span style="font-weight:normal;color:{MUTED};font-size:13px">{e(C["extras"])}</span>' if C.get('extras') else '')
label = lambda s: f'<p style="margin:0 0 10px;color:{GOLD};font-size:11px;letter-spacing:1.5px;font-weight:bold">{s}</p>'
H = f'''<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background:#f2eee4"><tr><td align="center" style="padding:28px 12px">
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="max-width:600px;background:{CARD};border:1px solid {LINE};border-radius:16px;font-family:Arial,Helvetica,sans-serif;color:{NAVY}">
<tr><td style="padding:22px 28px;border-bottom:1px solid {LINE}"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr>
 <td style="vertical-align:middle"><img src="{LOGO}" width="170" alt="LEJIEND" style="display:block;border:0;width:170px;height:auto">
  <div style="margin-top:8px;font-size:11px;letter-spacing:3px;color:{GOLD};font-weight:bold">EDUCATION</div></td>
 <td align="right" style="vertical-align:middle;width:72px"><img src="{EMBLEM}" width="64" alt="LEJIEND Education" style="display:block;border:0;width:64px;height:auto"></td>
</tr></table></td></tr>
<tr><td style="padding:30px 28px 8px">
 {label('INVOICE · ' + N)}
 <h1 style="margin:0 0 18px;font-size:26px;line-height:1.3;color:{NAVY}">Your invoice is ready.</h1>
 <p style="margin:0 0 12px;font-size:16px;line-height:1.7">Hi {e(first)},</p>
 <p style="margin:0 0 24px;font-size:16px;line-height:1.7">{intro}</p>
 <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background:{PANEL};border-radius:12px">
  <tr><td style="padding:8px 20px 4px"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
   {row('Invoice no.', N)}{row('Invoice date', e(C['date']))}{row('Billed to', e(C['customer'].upper()))}{row('Program', prog)}{row('Payment terms', 'Due upon receipt', last=True)}
  </table></td></tr>
  <tr><td style="background:{NAVY};border-radius:0 0 12px 12px;padding:16px 20px"><table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr>
   <td style="color:#ffffff;font-size:13px;letter-spacing:1.5px;font-weight:bold">AMOUNT DUE</td>
   <td align="right" style="color:{BTN};font-size:24px;font-weight:bold">{amount}</td></tr></table></td></tr>
 </table>
 <p style="margin:30px 0 12px;font-size:18px;font-weight:bold">How to pay</p>
 <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="border:1px solid {LINE};border-radius:12px"><tr>
  <td width="58%" style="padding:18px 18px 10px;vertical-align:top;border-right:1px solid {LINE}">{label('OPTION 1 · BANK TRANSFER')}
   {kv('Bank', 'Bank Islam Malaysia Berhad')}{kv('Account name', 'Lejiend Technology Services')}{kv('Account no.', '12298010025203')}{kv('Reference', N)}</td>
  <td width="42%" style="padding:18px 16px 10px;vertical-align:top">{label('OPTION 2 · DUITNOW QR')}
   <p style="margin:0;font-size:14px;line-height:1.6;color:{NAVY}">Scan the DuitNow QR code on the attached invoice with any banking or e-wallet app.</p></td>
 </tr></table>
 <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="margin-top:16px"><tr>
  <td style="background:{BTN};border-radius:10px;padding:16px 20px;color:{NAVY};font-size:15px;line-height:1.6"><strong>After paying:</strong> message <strong>@lejiend</strong> with your payment receipt and invoice no. <strong>{N}</strong> for verification and onboarding.</td></tr></table>
 <p style="margin:18px 0 26px;font-size:13px;line-height:1.7;color:{MUTED}">{after} Please use <strong>{N}</strong> as the payment reference for either option.</p>
</td></tr>
<tr><td style="border-top:1px solid {LINE};padding:22px 28px;color:{MUTED};font-size:12px;line-height:1.7">
 LEJIEND Education · Learn · Grow · Inspire. Questions? Just reply to this email.<br>
 <span style="color:#9aa5ab">Lejiend Technology Services · 202503332475 (RA0130777-X) · Shah Alam, Selangor</span></td></tr>
</table></td></tr></table>'''
open('email.html', 'w').write(H)
open('subject.txt', 'w').write(f'Invoice {N} · LEJIEND Education\n')
print('wrote email.html and subject.txt:', f'Invoice {N} · LEJIEND Education')
```