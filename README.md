# PR & Design module: Angels NPO Management System

**Working prototype, version 2 (after Marketing's feedback)**
For: Brent (Head of Operations and Systems) and Jules Semple (HOD Marketing)
Prepared by: Annemarie Mostert, QMS Administrator
Date: 1 December 2026
Status: Prototype with sample data. Not connected to Supabase, email or SharePoint yet. Planned to go live with the other modules in early 2027.

**Live prototype:** `https://<github-account>.github.io/Angels_PR_Design/` (see *Publishing on GitHub Pages*)

---

## 1. Why this module

| Today | With the module |
|---|---|
| PR requests come in as Teams chat messages. There is no form, no reference number and no record of who asked for what. | Every request starts from one form in the NPO System and gets a reference number, e.g. **PR-2026-0127**. |
| Bev has to chase people for dates, sizes, copy and logos. | Required fields mean a brief can't be submitted half done. |
| Approvals are a thumbs-up in a chat that scrolls away. | Every decision is logged with a name, a date and the draft round. |
| Files land wherever there's space. | Each request gets one folder, `[Ref]_[Title]`, in the right library. Only final design work is kept. |
| The CEO can't find anything. | **Find files** searches all finished work by client, programme, title or reference. |

The module follows the same ticket pattern as **Asset Management**: tabs, a request table, a pop-up with a trail, and roles in Settings.

**Scope:** PR focuses on design work and marketing only.
- Recruitment forms and their QR codes belong to **HR** (staff, interns) and **Operations** (programme participants). Each runs its own recruitment forms and QR generation per recruitment.
- RFQs belong to the **RFQ Hub**.
- For recruitment and RFQ adverts, PR designs the advert only. The requester uploads the QR code for the designer to place.

---

## 2. Changes in version 2 (from Jules's feedback, 1 December 2026)

| # | Change |
|---|---|
| 1 | **Marketing sign-off** for all public-facing work, both at brief stage and at final approval. |
| 2 | **Client review:** a client review link lets a client view a draft and comment without a login. A version the client approved outside the system can be uploaded. |
| 3 | **8-week brief lead time:** briefs are due with Marketing 8 weeks before they're needed. Late briefs are flagged, not blocked. The designer's 5 working days still applies to drafts. |
| 4 | **Priorities:** requests are handled in the order received, and Marketing decides priorities case by case. |
| 5 | **Formats:** LinkedIn and Other added. Sizes are now tick boxes, so several sizes can be chosen. |
| 6 | **Notes and instructions** box added. The system enforces no brand rules. Client CI will come from the separate Media Management module. |
| 7 | **Consent section removed:** consent is captured at onboarding for every programme participant and stored in the system. |
| 8 | **Recruitment form section removed:** applications belong to HR and Operations. There is now a QR code upload instead of an auto-generated code. |
| 9 | **Stories merged:** the good news story (GNS) and entrepreneur story request are now one **Story request**. Marketing sends it, the HOD approves it, the PCO or CLO gathers the stories, and Marketing approves them. |
| 10 | **Client quarterly reports (GNS):** these are now a design brief kind. |
| 11 | **Reports tab:** requested, in progress, completed and overdue work for the month. |
| 12 | **Access:** Jules and Bev have full access, junior marketing staff can view only, and anyone can request. |
| 13 | **No posting schedule:** each request carries its own deadline, and only the final design work is kept. |
| 14 | **POPIA check stage removed** from the workflow. |

---

## 3. Two kinds of request

1. **Design brief.** This covers adverts, flyers, posters, social media and LinkedIn posts, newsletters, client quarterly reports (GNS), recruitment and RFQ adverts, and Angels collateral. Every advert comes with a matching **header design image**.
2. **Story request (Marketing only).** Marketing asks a programme's PCO or CLO for ED stories and photos, two EDs a month per programme, for the GNS, the newsletter and social media. The PCO or CLO uses Marketing's Q&A template.

---

## 4. The workflow

**Design brief**
```
Submitted → HOD approval → Marketing sign-off → In design → Draft review ⇄ Changes requested
          → Marketing final approval → Final art → Delivered → Closed
```

**Story request**
```
Marketing request → HOD approval → PCO/CLO gathers and uploads → Marketing final approval → Delivered
```

| Stage | Who acts |
|---|---|
| HOD approval | HOD of the requester's department (approve, or return for more information) |
| Marketing sign-off | HOD Marketing |
| In design / Changes requested | Designer (Bev Mallows, B-Inspired) |
| Draft review | Requester or HOD. The client can comment through the review link. |
| Final approval | HOD Marketing. The folder is created at this point. |
| Final art → Delivered | Designer uploads the final files and marks the request delivered |
| Closed | Requester or Marketing |

Every step is added to the request's **trail**, and the next person is emailed.

---

## 5. Trying the prototype

Use **Viewing as** (top right) to switch roles:

1. **Abongile (PCO):** *+ New PR request* → *Design brief*. Set the kind to *Recruitment advert* or *RFQ advert* to see the QR upload. Pick a needed-by date less than 8 weeks away to see the late-brief warning.
2. **HOD Training & Development:** *My tasks* → **Approve**.
3. **Jules Semple (Marketing):** **Sign off brief**. Then, as **Bev Mallows**: **Upload draft 1**.
4. **Abongile:** **Send client review link**, **Request changes** (a comment is required) or **Approve draft**.
5. **Jules:** **Final approval**. Then **Bev:** **Mark delivered**.
6. **Jules:** *+ New PR request* → **Story request**. Then check the **Reports** tab.
7. **Junior marketing:** view only, with no buttons.

*Settings → Reset demo data* restores the sample requests. Data is kept only in your own browser.

---

## 6. Files view (added 1 December 2026)

The **Files** tab shows the current PR libraries in Teams as a folder tree: All-Briefs, Angels, Angels CSI, Annual Report (AGM), Clients (with Seriti G in full), Media, Newsletters, Social-Media and Website_OnlineShop. It shows folders only. The files themselves stay in Teams/SharePoint, and folders named after individual people are summarised, not listed.

**Filing pattern:** Bev already files Seriti G work as *client › programme › job › Drafts / FIN ART* (see Bootcamp). The module uses the same pattern:

```
Clients / [Client] / [Programme] / [Ref]_[Title] / Drafts + FIN ART
```

Newsletters and the Annual Report are filed by financial year (March to February).

**Found in the current folders:**
- *Seriti Green - Jet Power Point Pack* holds ED bios and photos, not a PowerPoint pack.
- There are folders named after individual EDs, which puts personal information outside the ED records.
- SGLOR is empty.
- All-Briefs files briefs by person as well as by client.
- *Website_OnlineShop / DOCUMENTS* holds staff lists and staff structure spreadsheets (HR data) and the website T's & C's, terms of use and cookies report (legal documents) in a web library.
- *Online Store* appears in Social-Media and twice in Website_OnlineShop.

## 7. Still open

1. **Automatic brief reminders:** reminders sent 6 to 8 weeks ahead from programme timelines (e.g. an RFQ brief 8 weeks before the RFQ opens). This needs programme timelines in the NPO System first.
2. **Automatic monthly story requests:** one per programme, generated from the timeline.
3. **Media Management module:** client CI and media library. Jules is drafting the outline.
4. **Bev's own feedback:** still to come.
5. **Folder routing:** client work goes to `Clients / [Client] / [Programme] / [Ref]_[Title]`, following Bev's own pattern (see section 6). Angels still has no *Campaigns* folder.
6. **POPIA operator agreement with B-Inspired (s21):** to be confirmed.
7. **Cut-over date:** chat requests stop when the system goes live in early 2027.

---

## 8. Build notes for the NPO System

**Suggested tables (Supabase)**

| Table | Key fields |
|---|---|
| `pr_requests` | ref, type (design / story), kind, title, client_code, programme, requester_id, department, needed_by, draft_by, late_flag, status, round, formats[], sizes[], notes, qr_file, qr_link, close_date, assignee_id (stories), eds_count, uses[], folder_path, created_at |
| `pr_trail` | request_ref, at, by_user, action, note (append-only) |
| `pr_comments` | request_ref, at, by_user, text |
| `pr_guest_links` | request_ref, token, expires_at, client_comments |
| `clients` | client_code, client_name, active |
| `pr_settings` | brief_lead_weeks (8), designer_lead_days (5), stories_per_programme_month (2), review_reminder_days (2) |

**Roles:** Marketing (full access), Designer (full access), Junior marketing (view only), Requester (all staff), Department HOD (approves their department's briefs), PCO/CLO (story gathering).

**Notifications (Resend):** HOD on submission; Marketing after HOD approval; designer after sign-off; requester on each draft; designer on changes requested; Marketing for final approval; requester on delivery; a reminder after 2 working days at draft review.

**Folder routing:** a client is set → `Clients / [Client] / [Programme] / [Ref]_[Title]`, with Drafts and FIN ART subfolders. Otherwise the kind decides: CSI → `Angels CSI / [School]`, events → `Angels / Events`, newsletter → `Newsletters`, annual report → `Annual Report (AGM)`, brand assets → `Angels / CI Documents`, everything else → `Angels / Campaigns`. **See open item 5.**

---

## 9. Publishing on GitHub Pages

1. In the **Angels_PR_Design** repository, upload the new `index.html` and `README.md` (replace the old files).
2. GitHub Pages updates on its own within about a minute.

## Files

| File | What it is |
|---|---|
| `index.html` | The working prototype |
| `README.md` | This document |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
