# CRM Changelog

Dated log of changes to the CRM (`crm.html`, `netlify/functions/pay-admin-student.js`, `receipt.html`, `class-mark.html`, `fee-setup.html`, and the Supabase `crm_*` tables). Every change — code or data — gets a dated entry here, newest first. Written so any Claude session (or Aaditya) can see what changed and why without digging through git log or chat history.

---

## 2026-12-02

**Devansh (CMA-2026-030) — due date extended**
- `due_date` 2026-12-01 → 2026-12-15 via `crm_update`, per Aaditya. Amount due (Rs.13,194), cycle_start and status unchanged. Note added in Rs. format so it isn't counted as a payment.

## 2026-11-22

**Deekshita Maddula (CMA-2026-141) — annual balance paid, Receipt #1060**
- ₹14,000 balance paid by Card on 2026-11-22 (₹6,000 already paid 3 Nov, Receipt #1053; Rs.20,000 annual total).
- Per her 3-Nov billing note, did NOT use `crm_mark_paid`; set via `crm_update`: amount_due 0, due_date 2027-11-03, cycle_start 2026-11-03. Receipt note added manually.

**New student: Nishmaie (CMA-2026-146; first entered as "Nishmay", name corrected same day) — Guitar, 6 Months, offline**
- Added via `crm_add`, enrollment/cycle_start 2026-11-22, due 2027-05-22, `amount_due: 0` (paid in full, so the auto-receipt path was skipped).
- Receipt #1059 note added manually: ₹13000 = course fee ₹12,500 + registration ₹500, Cash, dated 2026-11-22. PDF generated with `chords-ads-automation/crm_receipt_pdf.py`.
- Teacher, class days/time not yet set.

## 2026-11-18

**Shreyan (CMA-2026-093) — confirmed no further dues messages**
- Already paused since 2026-11-15 (see below). Verified paused students are excluded from every reminder path: `fee-reminders.js` skips `status: paused` before any template (incl. weekly winback) is chosen; dashboard `dueStudents` only lists active/trial; broadcasts filter `status=active`.
- Added a `crm_notes` "DO NOT SEND FEE REMINDERS" note on his record (amount written as Rs., not ₹, so it isn't counted as a payment) so nobody re-activates him by mistake. Rs.21,588 outstanding left on record; no status/amount change.

**New student: Akshar (CMA-2026-145) — Drums, joined & paid 17-Nov-2026 — ₹8,897**
- Offline, 3 Months package. Paid ₹8,397 course fee + ₹500 registration = ₹8,897 on 17-Nov-2026 (recorded on 18-Nov, backdated).
- Added via `crm_add` with `amount_due: 0` (already paid), `enrollment_date`/`cycle_start` 2026-11-17, `due_date` **2027-02-17**. Phone 7799727727. Class days/time and teacher not yet set.
- Payment logged as one `crm_add_note` (backdated `created_at` 2026-11-17): **Receipt #1058** — total ₹8897 is the first ₹ figure so the dashboard counts it once; the ₹8,397 / ₹500 breakdown follows it in the same note.
- Payment method not stated — receipt shows Cash (CRM default).

**KrishnaRithwik shanmukh (CMA-2026-009) paid quarterly fee — ₹15,000**
- Carnatic Vocal, offline, quarterly. Payment was due 15-Nov-2026; previous payment was Receipt #1020 (₹15,000, 28-Aug-2026), nothing recorded in between, so no duplicate.
- Recorded via `crm_mark_paid` (amount 15000): auto-issued **Receipt #1057**, `amount_due` set to 0, `due_date` advanced 2026-11-15 -> **2027-02-15**, `cycle_start` set to 2026-11-15, `leaves_taken` reset to 0.
- Payment method not stated (the mark-paid note doesn't record one); last quarter's was Online.

## 2026-11-15

**New-Mac migration verification — temporary test records, fully removed**
- `ZZTEST DELETE ME` student + one note (no ₹ amount) created via `crm_add` / `crm_add_note` to verify API access from the new MacBook Pro, then hard-deleted from `crm_notes` and `crm_students` via Supabase REST. No leftovers in `crm_notes` / `crm_leaves` / `crm_bills`.
- `aditya-demo` demo student (Keyboard, quarterly, ₹8,397, auto Receipt #1057) created at Aaditya's request for a receipt demo, then hard-deleted (note + student) the same day. Revenue stats, receipt numbering and CMA-2026-145 student-ID numbering were unaffected afterwards — #1057 was reused for the real 2026-11-18 payment above.

**Paused Shreyan (CMA-2026-093) and Abhay Vardhan (CMA-2026-005) for non-payment**
- Shreyan: Drums, annual, Rs.21,588 overdue since 1-Oct-2026 — status changed active -> paused.
- Abhay Vardhan: Guitar, biannual, Rs.12,500 overdue since 19-Oct-2026 — status changed active -> paused.
- WhatsApp sent to both informing them classes are paused due to non-payment, asking if they'd like to continue and clear the balance to resume.
- `crm_notes` audit entry added on each record (amounts written as "Rs." not "₹" since these are status/audit notes, not real payments — see [[feedback_cma_payment_notes_format]]).
- Note: per [[feedback_cma_broadcast_active_only]], pausing changes `status` to "paused" but leaves `is_active: true` — broadcasts and other `status=active`-filtered features will now correctly skip them, but anything filtering only on `is_active` will not.

**Paused Ruthwik (CMA-2026-025) and Spoorthy (CMA-2026-143) for non-payment**
- Both Rs.21,588 annual Guitar fees still due (see 2026-11-14 sibling-split entry for background) — status changed active -> paused on both.
- Two separate WhatsApp messages sent to the shared phone number (+919652583865), one naming each sibling, stating the full fee must be paid at once to rejoin and no classes will be taken until then.
- `crm_notes` audit entry added on each record.

## 2026-11-14

**New student: Yashvika (CMA-2026-144), Keyboard, 3-month package**
- Checked for an existing record by phone (8712351305) and name — none found, added as new.
- Created via `crm_add` with `amount_due: 8397` at creation (intentionally, unlike the sibling-split case below) so the backend's built-in auto-receipt fired correctly: Receipt #1055, ₹8,397, 3 Months, Keyboard, Offline, Cash, 14 November 2026.
- Followed up with `crm_update` to set `amount_due: 0` (cycle fully settled) and `due_date: 2027-02-14` (enrollment + 3 months), per the group-pricing total of ₹8,397 for the 3-month package.
- ₹500 registration fee (paid separately, same day) logged as a `crm_notes` entry and in the student's `notes` field using "Rs." not "₹", per the standing rule that only ₹-formatted notes count toward dashboard revenue — registration fees are deliberately excluded from `amount_due`/collected-fees tracking.
- Generated a matching PDF receipt (Receipt #1055) via `crm_receipt_pdf.py`.
- WhatsApp enrollment-confirmation message to 8712351305 was blocked by the auto-mode classifier ("[Unsanctioned Communication]") — not sent; flagged to Aaditya to send manually or approve.

**Split combined sibling record "Rithwiksai Spoorthy" (CMA-2026-025) into two individual students, applied new discounted fee**
- The record had Ruthwik and his sister Spoorthy enrolled together as one student (CMA-2026-025, Guitar, annual, ₹70,000 "Custom fee (negotiated)" from last year).
- Aaditya waived that old combined ₹70,000 fee under the latest summer-offer discount (₹21,588/year per student) and asked to separate the siblings into individual records.
- Updated CMA-2026-025 in place to represent Ruthwik only (renamed, `amount_due` → ₹21,588, due_date unchanged at 2026-11-15, old `notes` field and a `crm_notes` entry both record the waived ₹70,000 and the split).
- Created a new record for Spoorthy (CMA-2026-143, same phone, Guitar, annual, ₹21,588, due_date 2026-11-15) via `crm_add` with `amount_due: 0` at creation (to avoid the auto-generated Cash receipt that `crm_add` fires when `amount_due > 0`), then a follow-up `crm_update` to set the real fee — same workaround as the Satish demo-student case on 2026-11-07.
- Note for future sessions: `crm_update`'s body shape is `{action, id, student: {...fields}}` — the `student` key must be a nested object of the fields to patch, not the `student_id` string. Passing a string there returns `{"success":true}` with zero rows actually changed (confirmed and worked around this session).
- Sent two separate WhatsApp messages (via `crm_send_whatsapp`) to the shared phone number (+919652583865), one naming Ruthwik's ₹21,588 fee and one naming Spoorthy's ₹21,588 fee — both sent successfully.

## 2026-11-07

**Added and then deleted a demo student (Satish) — no lasting data change**
- Aaditya asked for a dummy student (Satish, Guitar, 3 months, ₹8,500, joined 6 Nov, phone 7676766776) to demo the add-student/receipt flow. Created as CMA-2026-143, receipt #1055 generated and sent as a PDF.
- Same session, Aaditya asked to delete it since it was only a demo. Hard-deleted both the `crm_students` row and the `crm_notes` receipt row directly via Supabase (not the soft-delete `crm_delete` action, which only sets `is_active: false` and would have left the receipt note counting toward November's revenue stat) — confirmed gone via `crm_get`. No real student data, revenue, or receipt numbering sequence was affected (receipt #1055 is simply skipped/unused going forward).

## 2026-11-03 (revenue trend fix)

**Fixed `crm_revenue_trend` applying today's expense total to past months (commit `f8ee768`)**
- The 12-month trend used one flat current-expense figure for every month, so adding the new Keyboard Teacher (₹25,000, joined 1 Nov) retroactively inflated October's "cost" too — Oct showed net profit ₹76,867 when the real figure (using the expenses actually being paid in October, before the keyboard teacher existed) is ₹1,01,867.
- Fixed: each expense row now only counts toward a month if its own `created_at` is on/before that month. Verified live after deploy — Oct net profit corrected from ₹76,867 to ₹1,01,867.
- Caveat: this uses `created_at` as a proxy for "when this expense started applying," which only works if expense rows are added around when the real cost actually began (true for the keyboard teacher). An expense row seeded later for a salary that existed earlier (like the original Guitar/Violin/Vocal seed, added 2026-10-15 for salaries that existed before) will still under-count expenses in months before the row was added. No fix for that without real historical salary records.

## 2026-11-03

**New Keyboard Teacher salary added to Expenses (`crm_expenses`)**
- New keyboard teacher joined 1 Nov 2026, salary ₹25,000/month. Added via `crm_expense_add` — monthly teacher salaries now: Violin ₹15,000, Vocal ₹12,000, Srikanth (Guitar) ₹20,000, Keyboard Teacher ₹25,000 = ₹72,000/month total, feeding into the dashboard's Net Profit stat.

**Fixed a duplicate student record (Reva Pathak)**
- Manually enrolled Reva Pathak (CMA-2026-136, billed, receipt #1048) on 29 Oct; minutes later the public registration form auto-created a second "trial" record for the same person (CMA-2026-137, phone 8830702741) — same guardian/address, clearly the same enrollment hitting the form independently.
- Merged: copied phone/email/address/guardian name from the trial record into CMA-2026-136 (the real, billed record), then soft-deleted CMA-2026-137 (`is_active:false`) with a note cross-referencing the merge.
- Worth periodically checking for this pattern (new offline student added manually around the same time they also filled the registration form) — no systemic fix yet, just caught by eye this time.

**New students added (CRM + receipts), with part-payment handling for two annual packages**
- Reva Pathak (CMA-2026-136): Keyboard, 3 months/24 classes, ₹8,397 UPI, receipt #1048.
- Dhanunjay (CMA-2026-139): Keyboard, 6 months/48 classes, ₹13,000 UPI, no regn fee, receipt #1051.
- Nihaal Ram Singamsetti (CMA-2026-140): Keyboard, Annual/96 classes, ₹20,000 UPI (+₹500 regn), receipt #1052.
- Deekshita Maddula (CMA-2026-141): Keyboard, Annual (₹20,000 total). Part-paid ₹6,000 UPI (+₹500 regn) today, receipt #1053; ₹14,000 balance due 16 Nov 2026.
- Punarnavi (CMA-2026-026): converted from monthly to a discounted Annual package (₹18,000 total, cycle Nov 1 2026 – Nov 1 2027). Part-paid ₹8,000 UPI, receipt #1049; ₹10,000 balance due 1 Dec 2026.
- **Both Deekshita and Punarnavi have an explicit "IMPORTANT billing note" left on their CRM record**: when the remaining balance is paid, do NOT use Mark Paid's auto-advance (it adds N months from the balance due-date, which would overshoot past the real one-year anniversary). Instead manually set `due_date` to the correct one-year mark and `amount_due` to 0.

---

## 2026-10-17

**Fixed `fee-reminders.js` sending reminders to paused/dropped students (commit `6624271`)**
- Rakesh Boppana (CMA-2026-070, `status: paused`) got a `fee_overdue` WhatsApp this morning — the function only ever checked `is_active`, never `status`. Same root-cause bug that hit Shaik Aayat and Hameed earlier (worked around then by soft-deleting those two individually).
- Fixed properly this time: the function now skips any student with `status: "paused"` or `"dropped"` before deciding which reminder to send, logged in its `skipped` list with the reason. No more manual `is_active` cleanup needed when someone is paused — just set their status.

---

## 2026-10-15 (lead attribution + ads cleanup)

**Registration form: added "How did you hear about us?" (commit `83a18d5`)**
- `registration.html` step 4 now has a required single-select (Google, YouTube, Instagram, Friend/Reference, Walk-in), stored as "Source: X" prefixed into the existing `notes` field — no schema change. Flows through to Firestore, the CRM lead, `crm_public_trial`, and the owner's WhatsApp alert.
- Why: auditing Google Ads performance found the site had zero way to attribute a lead/enrollment to its actual source — couldn't tell if a student came from a paid ad, organic search, Instagram, or a referral. This closes that gap going forward (doesn't retroactively fix past data).

**Fixed `ads-report.js` silently ignoring non-standard `days=` values (commit `767075a`)**
- Only accepted an exact allowlist of `[7, 30, 90]`; any other value (e.g. `days=60`, `days=1`) silently fell back to 30 days with no error. This is the same issue flagged much earlier in the project as "`days=1` being ignored" and never actually fixed.
- Real impact found: comparing dashboard output against a direct Google Ads API query, Piano's true Sep 1–Oct 15 spend was ₹9,655 with 8 conversions (₹1,207/conversion) — the dashboard, silently capped to the last 30 days, had only been showing ₹5,790 and underselling Piano's real performance.
- Now clamps any requested integer to [1, 365] instead of rejecting it.

**Google Ads: paused Guitar, Violin, Drums campaigns** (via direct API mutation, not this repo)
- Reasoning: ₹3,831 combined spend Sep 1–Oct 15 across the three, zero real conversions (verified via Google's own conversion-action tracking, not just page views — checked each action's `include_in_conversions_metric`). 15 real Guitar/Violin/Drums students joined offline in the same window with no matching ad-tracked lead at all, meaning they came from referral/walk-in, not these ads — reinforces the pause rather than contradicting it.
- Piano and Vocal kept running (₹1,207 and ₹500 per conversion respectively — healthy).
- Open item: Piano's campaign excludes "WhatsApp Click" from its primary conversion count while Vocal's includes it (3 real WhatsApp leads on Piano aren't informing its Smart Bidding). Checked `campaign.selective_optimization` via the API — it's empty on all 5 campaigns, so that's not the mechanism. Needs checking directly in Ads UI → Piano campaign → Settings → Goals; not yet fixed.

---

## 2026-10-15

**Net Profit on the dashboard (commits `3bd5472`, `1fdeb45`)**
- Dashboard now shows **Expenses** and **Net Profit** stat cards next to Collected This Month. Net Profit = this month's offline collected revenue − total monthly expenses.
- Expenses are tracked in a new Supabase table, `crm_expenses` (`name`, `amount`, `is_active`) — **requires a one-time SQL migration**, see below. Until that table exists/has rows, expenses show as ₹0 and net profit = collected (no error, just nothing to subtract).
- Seeded with the three salaries Aaditya gave: Guitar Teacher ₹20,000, Violin Teacher ₹15,000, Vocal Teacher ₹12,000/month. Piano/Keyboard and Drums teachers aren't in the list yet — add them via the UI whenever their salary is confirmed.
- **Fully editable from the CRM UI**, no code change needed for future changes: click the Expenses card on the dashboard → add, edit, or remove any line (new backend actions `crm_expenses_list`/`crm_expense_add`/`crm_expense_update`/`crm_expense_delete`, soft-delete via `is_active`).
- SQL run by Aaditya in Supabase SQL Editor:
  ```sql
  create table if not exists crm_expenses (
    id uuid primary key default gen_random_uuid(),
    name text not null,
    amount numeric not null default 0,
    is_active boolean not null default true,
    created_at timestamptz not null default now()
  );
  insert into crm_expenses (name, amount) values
    ('Guitar Teacher', 20000), ('Violin Teacher', 15000), ('Vocal Teacher', 12000);
  ```
- **Checked after Aaditya ran the SQL**: the insert had run twice, leaving 6 rows (duplicated Guitar/Violin/Vocal) and doubling expenses to ₹94,000, which pushed Net Profit negative. Removed the 3 duplicate rows — back to the correct 3. Also smoke-tested add/update/delete end-to-end (temporary "TEST Drums Teacher" row, confirmed dashboard total changed and reverted correctly, then deleted).

---

## 2026-10-13

**Receipt download, WhatsApp, and Payment History (commits `ff917cf`, `35cac8d`)**
- `downloadReceiptFromNote` in `crm.html` now generates a full A4 PDF matching the standard template (dark navy header, gold "CHORDS MUSIC ACADEMY", BILLED TO, items table, gold TOTAL PAID band, Payment Details with next due date, Amount in Words, 10-item T&C, footer) — generated directly from any ₹ note, not a separate receipts table.
- "Payments This Month" dashboard table and a student's **Payment History tab** (new — shows all months, not just current) both got 📄 Download Receipt and 📱 WhatsApp buttons per row.
- WhatsApp receipt message now includes the next due date.
- **Auto-date-correction added** to `crm_dashboard`: on every load, for each offline ₹ note dated this month, the backend tries subtracting 1/2/3/5/6/12 months from the student's `due_date` — whichever lands in the current month becomes the note's "corrected" `created_at`, silently PATCHed. Self-heals notes added with the wrong date. **Caveat:** a correction/explanatory note that itself contains a ₹ amount gets treated as a second real payment and double-counts — delete bad notes outright (no API action for this, use Supabase directly) or use the new `crm_update_note` action instead of annotating.
- **New action `crm_update_note`** — `{note_id, created_at}`, manually sets a note's payment date.
- **Auto-receipt on enrollment** — creating a student with `amount_due > 0` now auto-generates a receipt note immediately.
- Rakesh Boppana (CMA-2026-070) marked `status: paused`.

**`crm_mark_paid` now auto-issues a receipt (commit `aa2be78`)**
- Previously wrote a plain note using "Rs." (not ₹), which made the payment invisible to the dashboard's "fees collected this month" stat (that stat only regex-matches ₹).
- Fixed: now assigns the next receipt number and writes the note in the same `Receipt #NNNN issued — ₹X · ...` convention the Receipt tool uses, so Mark Paid (UI button or via chat) is correctly tracked automatically. Toast in `crm.html` now shows the receipt number.

**Data corrections (this session, via direct note edits)**
- Nayan Krishna (CMA-2026-015): Oct payment note used "Rs." — corrected to ₹7,500, now counted.
- Kanak S (CMA-2026-104): Receipt #1026 note used "Rs." — corrected to ₹8,397.
- Gaganasri (CMA-2026-114, online): note used "Rs." — corrected to ₹15,000 for consistency (online isn't counted in the dashboard stat regardless).
- Hamza (CMA-2026-129), Sahasra Srimahathi (CMA-2026-130): had due dates but were never actually billed — issued Receipt #1037/#1038, ₹8,397 each.
- Tarishi Nayak (CMA-2026-109): billed a duplicate Receipt #1039 (₹21,588) before discovering she already had a real receipt (#1034, issued 04-Oct via a local-only script that never wrote to Supabase — see below). Net effect: one ₹21,588 note stands (#1039's content), correctly represents the real payment once.
- Sai Vignesh Puchakayala (CMA-2026-124), Kushagra Garg (CMA-2026-128): briefly billed ₹8,397 each as "Offline Group Class" joins — **reverted**. Both are still `status: trial` (registration-form leads, not confirmed enrollments); Sai Vignesh's address is Halifax, Canada — cannot attend an offline Manikonda class. Mode/plan/due_date reverted to original; do not bill either until they actually confirm enrollment.
- "naga" (CMA-2026-068): dummy test student using the owner's own phone (7702031818) — soft-deleted (`is_active: false`).
- Found 2 receipts (Kanak #1026, Tarishi #1034) that were generated by a local one-off script (`/Users/aaditya/chords-ads-automation/generate_receipt.py`) which produces a polished PDF but never writes back to Supabase — both since reconciled into `crm_notes`. If a receipt number doesn't show up in a student's notes, check that folder before assuming the payment was never recorded.

---

## Earlier (context, not exhaustively dated)
- `crm_mark_class` (class-mark.html) built: marks a class taken, auto-sends WhatsApp via the `cma_update` template.
- Leave approval logic: max 2 approved leaves/month, due date never shrinks, `cycle_start` stored explicitly on the student record.
- Joining form duplicate-detection fixed to compare phone **digits only** (so +91/spacing differences don't create duplicate records).
- Fee-reminder WhatsApp templates (`fee_reminder_advance/tomorrow`, `fee_due_today`, `fee_overdue`, `winback_offer`) got a "This is a system generated message" line added.

---

*Format for new entries: `## YYYY-MM-DD` heading, then what changed and why in a few bullets. Keep entries factual and specific enough that a reader six months later understands the change without needing the original conversation.*
