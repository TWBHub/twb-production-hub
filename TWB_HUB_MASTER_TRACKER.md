# TWB Hub — Master Project Tracker

> **Single Source of Truth** for development progress, verified status, bugs, risks, architecture decisions, testing, cleanup, and launch readiness.
>
> **Last Updated:** 2026-12-24
> **Updated By:** Repository read-only audit (no application code, database, or Supabase settings were modified)
> **Workspace Path Inspected:** `/app/applet` (GitHub push/branch state: **UNKNOWN** — `.git` is not present in this workspace)
> **Live Database Inspected:** **No** (this environment has no live Supabase SQL/Dashboard access; all DB/RLS/SMTP/billing facts are marked as previously reported or `NEEDS VERIFICATION`).

---

## Status Legend

Use these exact labels so code existence is never confused with verified production readiness:

| Tag | Meaning |
|---|---|
| `[IMPLEMENTED]` | Code exists in the repository (inspected directly in this audit). Not automatically proven working against live Supabase. |
| `[UNIT-TESTED]` | Automated tests exist and were previously reported passing (or noted as needing re-run). Does **not** prove live DB/RLS behavior. |
| `[LIVE-VERIFIED]` | Verified end-to-end against the real Supabase project with concrete evidence. |
| `[PENDING]` | Not yet implemented or not yet completed. |
| `[BUG / RISK]` | Confirmed defect or reliability/security risk needing remediation. |
| `[NEEDS VERIFICATION]` | Reported earlier or partially implemented, but requires fresh verification against live app/DB/GitHub. |
| `[UNKNOWN]` | Cannot be confirmed from the current repository workspace. |

---

## 1. Quick-Start Context (For Any New Conversation)

- **Project:** TWB Hub — internal production management system for **The Wedding Booth (TWB)** and **Golden June Films (GJF)**.
- **Tech Stack:**
  - Frontend: React 19, TypeScript (~5.8), Vite 6, Tailwind CSS 4, `lucide-react`, `jspdf`, `motion`.
  - Backend / DB / Auth: Existing **Supabase** project (`@supabase/supabase-js` v2.116.0), region **Mumbai**.
  - Edge Functions in repo (`supabase/functions/`):
    - `manage-editor-account/index.ts` (actions: `invite_editor`, `account_status`, `set_account_active`, `resend_invite`, `complete_invite_password_setup`).
    - `twbhub-compatibility-check/index.ts` (diagnostic function calling `adminClient.rpc('twbhub_diag_db_role')`).
  - Development Environment: Google AI Studio Build.
  - Source Control: Existing private GitHub repository (remote state is **UNKNOWN** from this workspace).
  - Planned Production Hosting: Cloudflare Pages (Free tier, connected to GitHub).
- **Critical Constraint:** Existing Supabase database and user records **must be preserved** unless explicitly approved otherwise. Never rebuild from scratch. Never run destructive cleanup automatically.

### Current Checkpoint

- **Current Phase:** **Stabilisation and reliability audit**
- **Do NOT start new features** until the current stabilisation priority is addressed.
- **Immediate Next Task:** Inspect Supabase errors and application behaviour after the recent project restoration (from automatic free-tier pause). Verify whether any failed network/DB requests indicate real application problems, schema mismatches, missing tables, or RLS denials.

---

## 2. User Roles & Permissions Specification

| Role | Named User | Intended Access |
|---|---|---|
| **Admin** | Harsh | Full access across all modules, settings, accounts, and finance. |
| **Manager** | Swapnil | Same operational access as Admin, including managing Editor accounts. *(Note: inspect SettingsView shared catalogue note — see Section 6.)* |
| **Editor** | Invited Editors | Restricted access (listed below). |

### Mandatory Editor Requirements

- Can **view all Deliverables** (matching brand filter).
- Can **update only their own assigned deliverables** (matched strictly via `team_members.profile_id === currentUser.id`, never by email/name fallback).
- Can **update only workflow status and external review/delivery link** on those deliverables.
- Can **view Project Data** (`data` tab), **cannot modify** it.
- Can **view only their own card** on **Editors & Workload** (`editors` tab).
- **Cannot access:** Dashboard, Projects, Leads, Clients, Calendar, Team Availability, Team Members, Finance, Notifications, Settings.
- **Enforcement rule:** Restrictions **must be enforced by Supabase RLS and backend/Edge Function logic**, not merely hidden UI controls.

### Frontend Route Guard Audit (`src/lib/auth.ts` → `TAB_PERMISSIONS`)

Verified directly in repository code:
- `Admin` & `Manager`: `dashboard`, `projects`, `enquiries`, `clients`, `calendar`, `team-availability`, `team`, `team-members`, `editors`, `finance`, `data`, `deliverables`, `notifications`, `settings`.
- `Editor`: `editors`, `data`, `deliverables` only. Unknown tab IDs fail closed.
- Default landing tab: `deliverables` for `Editor`; `dashboard` for `Admin` / `Manager`.
- **Database RLS enforcement of these rules:** **NEEDS VERIFICATION** against live Supabase.

---

## 3. Repository Inventory Snapshot (Inspected 2026-12-24)

### Key Files & Folders
- `src/App.tsx`, `src/main.tsx`, `src/context/AppContext.tsx`
- `src/lib/auth.ts`, `src/lib/supabase.ts`
- `src/services/api.ts` (3,654 lines — central Supabase + localStorage data layer)
- `src/services/editorAccounts.ts`, `src/services/seedData.ts`
- `src/components/`:
  - `auth/LoginView.tsx`
  - `dashboard/DashboardView.tsx`
  - `projects/ProjectsView.tsx`, `ProjectDetailWorkspace.tsx`, `ProjectTermsEditor.tsx`
  - `enquiries/EnquiriesView.tsx`, `LeadFormModal.tsx`, `LeadDetailsModal.tsx`, `ConvertLeadModal.tsx`, `DeleteLeadModal.tsx`, `QuotationBuilderModal.tsx`, `LeadsRecoveryPreviewModal.tsx`
  - `clients/ClientsView.tsx`
  - `calendar/CalendarView.tsx`, `CalendarEntryModal.tsx`
  - `team/TeamAvailabilityView.tsx`, `TeamMembersView.tsx`, `EditorsWorkloadView.tsx`
  - `deliverables/DeliverablesView.tsx`, `DeliverableTypeSelector.tsx`
  - `data/DataManagementView.tsx`
  - `finance/FinanceView.tsx`
  - `notifications/NotificationsView.tsx`
  - `settings/SettingsView.tsx`
  - `layout/Navigation.tsx`, `common/ModuleErrorBanner.tsx`, `common/TWBHubLogo.tsx`
- `src/utils/` — 44 files including hardened persistence helpers (`phase1PersistenceUtils.ts`, `leadsPersistenceUtils.ts`, `deliverableCatalogueUtils.ts`), permission helpers (`deliverablePermissions.ts`, `editorsWorkloadVisibility.ts`), onboarding coordinator (`inviteOnboarding.ts`), PDF generator (`pdfGenerator.ts`), and unit tests.
- `supabase/functions/manage-editor-account/index.ts` (1,755 lines)
- `supabase/functions/twbhub-compatibility-check/index.ts` (278 lines)
- `supabase/migrations/` — **ABSENT** (no SQL migrations tracked in repository).
- `test/paymentMode.test.ts`, `test/pdfDownload.test.ts` — exist on disk, **not wired into `npm test`**.
- `public/manifest.json`, `public/favicon.svg`, `public/assets/signatures/README.md`, `public/assets/aistudio/` (contains a screenshot).
- `metadata.json` — name `"TWBHub - Wedding Studio Management"`.

### Supabase Tables Referenced in Frontend & Edge Functions
Directly found via repository search (`src/` + `supabase/`):
1. `companies` (`SELECT`, `UPSERT` — `id, code, name` only; other fields stored in `localStorage`)
2. `clients` (`SELECT`, `INSERT`, `UPDATE`, hardened via `phase1PersistenceUtils.ts`)
3. `enquiries` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, hardened via `leadsPersistenceUtils.ts`)
4. `quotations` (`SELECT`, `INSERT`, `UPDATE`, `DELETE` — silent `localStorage` fallback; table previously reported **absent** in live DB)
5. `deliverable_catalogue` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, via `deliverableCatalogueUtils.ts`)
6. `projects` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`)
7. `project_events` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, plus `localStorage` caching)
8. `team_members` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`; also accessed by `manage-editor-account`)
9. `project_team` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, via `phase1PersistenceUtils.ts`)
10. `project_data` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, via `phase1PersistenceUtils.ts`; packs extended fields into `notes` JSON)
11. `deliverables` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, via `phase1PersistenceUtils.ts` + `updateDeliverableAsEditor`)
12. `payments` (`SELECT`, `INSERT`, `UPDATE`, `DELETE` — 3-strategy insert for optional `company_id`)
13. `expenses` (`SELECT`, `INSERT`, `UPDATE`, `DELETE`)
14. `calendar_events` (`SELECT`, `INSERT`, `UPDATE`, `DELETE` — silent `localStorage` fallback, non-UUID `'evt-' + Date.now()` IDs)
15. `notifications` (`SELECT`, `INSERT`, `UPDATE` — silent `localStorage` fallback, omits `user_id`)
16. `profiles` (accessed by `src/lib/auth.ts`, `manage-editor-account`, `twbhub-compatibility-check`)
17. RPC: `twbhub_diag_db_role` (called by `twbhub-compatibility-check/index.ts` via `adminClient`)

---

## 4. Previously Reported Status & Verification Notes

| Item | Reported Status | Current Verification |
|---|---|---|
| Admin login & Dashboard | Working after resuming auto-paused Supabase project | `[NEEDS VERIFICATION]` — re-check console/network errors after restoration |
| Editors & Workload self-only visibility | Implemented & visually checked from Admin view | `[IMPLEMENTED]` `[UNIT-TESTED]` (`editorsWorkloadVisibility.test.ts` exists; **not** in `npm test`) — **live Editor view `[NEEDS VERIFICATION]`** |
| Editor invite OTP & password setup frontend flow | Implemented (`verifyInviteOtp`, `inviteOnboarding.ts`, `AppContext.tsx`, `LoginView.tsx`, `TeamMembersView.tsx`) | `[IMPLEMENTED]` `[UNIT-TESTED]` — **live end-to-end OTP email & setup `[PENDING]`** (blocked on SMTP/template) |
| Test suite results (previous turn) | Reported: `inviteOnboarding` 15/15, Edge Function 5/5, `editorAccounts` 7/7, `editorAccountUi` 7/7, `editorsWorkloadVisibility` 7/7 | `[NEEDS VERIFICATION]` — not re-run during this read-only documentation task |
| Lint (`tsc --noEmit`) & Build (`vite build`) | Reported: 0 errors, build succeeded | `[NEEDS VERIFICATION]` — not re-run during this read-only documentation task |
| Latest OTP implementation pushed to GitHub | Not confirmed | `[UNKNOWN]` — workspace has no `.git` directory |
| Real Editor invitation email | Previously failed: clickable link opened inaccessible AI Studio `ais-pre-*` URL (404) | `[BUG / RISK]` — replaced in code with OTP flow; live test blocked on custom SMTP & template |
| Custom SMTP & email template editing | Not configured; Supabase blocked template editing without custom SMTP. Resend/Brevo considered. | `[PENDING]` / `[UNKNOWN]` (no confirmed SMTP setup) |
| Supabase Free auto-pause | Paused due to inactivity; resumed successfully | `[BUG / RISK]` — launch-critical reliability blocker |
| Supabase CLI backup | CLI installed & project linked; backup failed because Docker/Podman unavailable | `[PENDING]` — **no successful database backup exists** |
| `quotations` table | Reported absent in Supabase | `[NEEDS VERIFICATION]` / `[BUG / RISK]` — code silently falls back to `localStorage`/seed |
| Calendar & Notifications persistence/RLS | Potential DB persistence & permission issues | `[BUG / RISK]` — silent `localStorage` fallback & schema issues confirmed in `src/services/api.ts` |
| Silent `localStorage` fallbacks | Present in several services | `[BUG / RISK]` — confirmed in `api.ts` (see Section 6) |
| Project Data Editor restrictions | Editing controls may not be restricted | `[BUG / RISK]` — **CONFIRMED in code**: `DataManagementView.tsx` never checks `canManageProjectData` |
| Database / RLS / Security Audit | Areas needing review | `[PENDING]` — do not alter RLS policies without dependency review |

---

## 5. Master Checklist

### 5.1 Core Functionality

- [ ] **Dashboard** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify all KPIs and charts load from live Supabase with no silent mock data or failed requests after project resume.
  - [ ] Verify TWB vs Golden June brand filtering accuracy.
  - [ ] Confirm Editors cannot access Dashboard (UI + data level).
- [ ] **Projects** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify project CRUD, `project_events` persistence, and `ProjectDetailWorkspace` against live Supabase.
  - [ ] Address `project_terms_*` currently persisted only in `localStorage` (`src/utils/termsLibrary.ts`, `src/services/api.ts`).
  - [ ] Address `project_events` load failure being only `console.warn` instead of surfaced error.
- [ ] **Leads and Enquiries** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify live `enquiries` CRUD via hardened `leadsPersistenceUtils.ts` (`enquiriesError` banner).
  - [ ] Verify lead conversion to Client + Project + optional booking retainer payment end-to-end.
  - [ ] Review `LeadsRecoveryPreviewModal.tsx` usage and whether legacy localStorage recovery is still needed.
- [ ] **Clients** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify live `clients` CRUD via `phase1PersistenceUtils.ts` (`moduleErrors.clients`).
  - [ ] Verify duplicate/search handling and foreign-key integrity with projects/enquiries.
- [ ] **Quotations (multiple versions per enquiry)** — `[IMPLEMENTED (UI)]` `[BUG / RISK]`
  - [ ] Confirm whether `public.quotations` exists in live Supabase (previously reported **absent**).
  - [ ] Design and apply `quotations` schema + RLS migration supporting multiple proposal versions/revisions per enquiry.
  - [ ] Remove silent `localStorage` / `INITIAL_QUOTATIONS` fallbacks and ignored `{ error }` responses in `api.ts` (`getQuotations`, `createQuotation`, `updateQuotation`, `deleteQuotation`).
  - [ ] Verify PDF proposal generation & revision workflow persist across devices/sessions.
- [ ] **Calendar** — `[IMPLEMENTED (UI)]` `[BUG / RISK]`
  - [ ] Fix non-UUID ID generation (`'evt-' + Date.now()`) in `api.ts:3511` if DB expects UUID.
  - [ ] Verify `calendar_events` schema, columns (`company_id`, `project_id`, `assigned_member_id`, etc.), and RLS policies in live Supabase.
  - [ ] Remove silent `localStorage` / `INITIAL_CALENDAR_EVENTS` fallbacks and check returned `{ error }` on insert/update/delete.
  - [ ] Add `calendarEvents` error surfacing to `AppContext.refreshAllData()`.
- [ ] **Team Availability** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify live `project_team` conflict detection and assignments via `phase1PersistenceUtils.ts`.
  - [ ] Confirm `canManageTeam` gating works as expected for Admin/Manager and Editors cannot access.
- [ ] **Team Members** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify live `team_members` CRUD and directory Active/Inactive independence from portal login active state.
  - [ ] Verify invite modal & account status actions against live `manage-editor-account` Edge Function.
  - [ ] Note: confirm copy in `TeamMembersView.tsx` matches final OTP invite email template.
- [ ] **Deliverables Pipeline** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify live `deliverables` CRUD, milestone timestamps, and `deliverable_catalogue` linkage.
  - [ ] Verify Editor view-all + edit-own-only (`status` & `external_link` only) works against live Supabase RLS.
- [ ] **Editors & Workload** — `[IMPLEMENTED]` `[UNIT-TESTED]` `[NEEDS VERIFICATION]`
  - [ ] Add `src/utils/editorsWorkloadVisibility.test.ts` to `package.json` `npm test` script.
  - [ ] Verify live Editor account sees **only** their own card, assigned deliverables, capacity, and metrics (no team summaries/unassigned alerts).
  - [ ] Verify empty state when an Editor account has no linked Team Member record.
  - [ ] Verify Admin/Manager views remain unchanged and read-only.
- [ ] **Project Data** — `[IMPLEMENTED]` `[BUG / RISK]`
  - [ ] **FIX CONFIRMED BUG:** Enforce `canManageProjectData` in `DataManagementView.tsx` to hide/disable Add Storage Location, per-project Add Storage, Client HDD/SSD `updateProject()` dropdown, Edit, Delete, and empty-state CTA for Editors.
  - [ ] Enforce read-only `project_data` and `projects` RLS policies in Supabase for Editors (UI gating is not sufficient).
  - [ ] Verify `project_data` JSON-in-`notes` mapping works reliably with zero data loss.
- [ ] **Finance (payments, expenses, receivables)** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify `payments` insert/update/delete against live schema and `payments_payment_mode_check` constraint; clean up 3-strategy `company_id` retry once live column structure is confirmed.
  - [ ] Verify `expenses` CRUD, brand assignment (`twb` / `golden_june` / `shared`), and error surfacing in `refreshAllData()`.
  - [ ] Verify payment receipt PDF generation and receivable totals accuracy.
- [ ] **Notifications** — `[IMPLEMENTED (UI)]` `[BUG / RISK]`
  - [ ] Inspect live `notifications` table schema (especially `user_id` column / NOT NULL / RLS policies).
  - [ ] Update `api.ts:createNotification` to supply required `user_id` (or match intended schema) and check `{ error }`.
  - [ ] Remove silent `localStorage` / `INITIAL_NOTIFICATIONS` fallbacks and optimistic-before-DB writes in `markNotificationRead` / `markAllNotificationsRead`.
  - [ ] Add `notifications` error surfacing in `refreshAllData()`.
- [ ] **Settings and Account Management** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify `companies` metadata gap: live table only stores `id, code, name, created_at`; bank details, terms, address, contact info, and `studio_signature_*` live in `localStorage` (not synced across browsers/devices).
  - [ ] Decide whether company settings/terms/signatures should move to Supabase before launch.
  - [ ] Verify Shared Deliverables Catalogue permissions (note: `SettingsView.tsx` line 451 restricts catalogue edit/reorder/deactivate/delete to Admin only — confirm whether Swapnil/Manager should also have these rights).
  - [ ] Verify Supabase Config modal / `localStorage` credential override (`twbhub_supabase_url`, `twbhub_supabase_anon_key`) cannot accidentally point an office machine to the wrong project.

---

### 5.2 Authentication and Permissions

- [ ] **Admin access** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]` (Harsh — verify live login & full access post-resume)
- [ ] **Manager access** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]` (Swapnil — verify live login, Editor management, and catalogue permission nuance)
- [ ] **Editor invitation and OTP verification** — `[IMPLEMENTED]` `[UNIT-TESTED]` `[PENDING (Live)]`
  - [ ] Verify `verifyInviteOtp` (`type: 'invite'`) end-to-end once SMTP and `{{ .Token }}` email template are configured.
  - [ ] Confirm `manage-editor-account` `resend_invite` behavior (currently blocks resend without custom SMTP — verify exact requirement once SMTP is active).
  - [ ] Confirm old clickable-link `ais-pre-*` 404 issue is no longer hit by invited Editors.
- [ ] **Password setup and recovery** — `[IMPLEMENTED]` `[UNIT-TESTED]` `[NEEDS VERIFICATION]`
  - [ ] Verify mandatory View 2B password setup gate clears only after authoritative `app_metadata.password_setup_required === false`.
  - [ ] Verify retry flow when backend succeeds but `refreshSession()` fails transiently.
  - [ ] Verify OTP password recovery flow (`requestPasswordReset`, `verifyPasswordRecoveryOtp`, `completePasswordRecovery`) with live email.
- [ ] **Editor account activation/deactivation** — `[IMPLEMENTED]` `[UNIT-TESTED]` `[NEEDS VERIFICATION]`
  - [ ] Test live `set_account_active` disable/re-enable via Edge Function and confirm disabled Editor is blocked immediately.
  - [ ] Confirm directory `is_active`/`status` stays independent from portal login `profiles.is_active`.
- [ ] **Team member/profile linking** — `[IMPLEMENTED]` `[NEEDS VERIFICATION]`
  - [ ] Audit existing `profiles` ↔ `team_members.profile_id` links for uniqueness and accuracy (exact ID match only).
- [ ] **Role-based access across every page** — `[IMPLEMENTED (UI)]` `[NEEDS VERIFICATION (DB/RLS)]`
  - [ ] Verify Editors are blocked from all 10 restricted tabs at both UI level and Supabase RLS/query level.
  - [ ] Fix `DataManagementView.tsx` missing `canManageProjectData` enforcement.
- [ ] **Editor deliverable restrictions** — `[IMPLEMENTED]` `[UNIT-TESTED]` `[NEEDS VERIFICATION (DB/RLS)]`
  - [ ] Confirm live Supabase rejects Editor attempts to edit another Editor's deliverable or protected fields (`assigned_editor_id`, `due_date`, `name`, `project_id`, `notes`, etc.).
- [ ] **Real Editor account testing** — `[PENDING]`
  - [ ] Complete onboarding with a real/secondary Editor test account (no premature invites until SMTP + email template are ready).
  - [ ] Test all allowed & disallowed actions directly as that Editor.

---

### 5.3 Database and Security

- [ ] **Full RLS audit** — `[PENDING]` *(Do not modify policies without dependency review!)*
  - [ ] Export and inspect all live RLS policies across all 16 tables in Supabase.
  - [ ] Verify RLS is enabled on every table containing business or user data.
- [ ] **Editor data isolation** — `[PENDING]` / `[NEEDS VERIFICATION]`
  - [ ] Verify Editors cannot query sensitive tables (`payments`, `expenses`, `clients`, `enquiries`, `quotations`, `notifications`, `calendar_events`) directly via Supabase API/anon key + Editor JWT.
  - [ ] Verify Editors cannot read other Editors' personal contact/rate details if restricted.
- [ ] **Project Data read-only enforcement** — `[PENDING]` (Both UI fix in `DataManagementView.tsx` + live RLS check on `project_data` and `projects`)
- [ ] **Calendar database permissions and UUID handling** — `[PENDING]` (Confirm `calendar_events.id` type, fix `'evt-' + Date.now()`, verify RLS)
- [ ] **Notifications `user_id` and permissions** — `[PENDING]` (Confirm `notifications` columns, `user_id` requirement, and RLS)
- [ ] **Quotations schema and persistence** — `[PENDING]` (Confirm absence/presence in live DB, create migration, wire real Supabase CRUD)
- [ ] **Payment-mode constraint investigation** — `[NEEDS VERIFICATION]`
  - [ ] Verify live `payments_payment_mode_check` constraint matches `api.ts` (`'cash' | 'upi' | 'bank_transfer' | 'card' | 'cheque' | 'other'`) and remove unnecessary fallback retry strategies once `company_id` presence is verified.
- [ ] **Eliminate silent `localStorage` fallbacks** — `[PENDING]` / `[BUG / RISK]`
  - [ ] `quotations` (`api.ts:1268-1344`)
  - [ ] `calendar_events` (`api.ts:3494-3582`)
  - [ ] `notifications` (`api.ts:3585-3652`)
  - [ ] `companies` extended fields (`api.ts:549-588`)
  - [ ] `project_terms_*` (`src/utils/termsLibrary.ts`, `api.ts:1353, 1475, 1742`)
  - [ ] `studio_signature_*` (`src/utils/pdfGenerator.ts:1137`)
  - [ ] Audit `projects` / `project_events` / `expenses` / `team_members` caches so errors never masquerade as success or empty/seed data.
- [ ] **Verify actual database success/failure for every critical operation** — `[PENDING]`
  - [ ] Ensure every Supabase call inspects `{ error }`, throws cleanly on failure, and surfaces errors in UI (`moduleErrors` currently omits `companies`, `projects`, `teamMembers`, `editors`, `expenses`, `calendarEvents`, `notifications`, `quotations`).
- [ ] **Review `SECURITY DEFINER` functions and grants** — `[PENDING]`
  - [ ] Inspect all Postgres functions (including `twbhub_diag_db_role` referenced by `twbhub-compatibility-check/index.ts`), `search_path`, ownership, and `EXECUTE` grants.
- [ ] **Database migrations / schema version tracking** — `[PENDING]`
  - [ ] Currently **zero** SQL migrations exist in the repository (`supabase/migrations/` is absent). Establish baseline schema export + tracked migrations in GitHub.
- [ ] **Deployed Edge Function parity check** — `[NEEDS VERIFICATION]`
  - [ ] Confirm live deployed `manage-editor-account` matches `supabase/functions/manage-editor-account/index.ts` in this repository.
  - [ ] Check whether `twbhub-compatibility-check` is still deployed and whether it should remain or be restricted/removed.

---

### 5.4 Infrastructure and Reliability

- [ ] **Supabase production plan before launch** — `[PENDING]` *(Launch-critical)*
  - [ ] Free tier auto-pauses after inactivity (already occurred once and was resumed). Plan upgrade to **Supabase Pro** before live business launch to eliminate auto-pause and enable managed backups.
- [ ] **SMTP provider and invitation email template** — `[PENDING]` *(Blocks live Editor OTP onboarding & password recovery)*
  - [ ] Select & configure custom SMTP provider (Resend / Brevo previously considered; none confirmed).
  - [ ] Verify sending domain DNS (SPF/DKIM/DMARC).
  - [ ] Update **Invite user** email template in Supabase Dashboard to display `{{ .Token }}` (6-digit code) instead of relying on `{{ .ConfirmationURL }}`.
  - [ ] Check **Mailer OTP Expiration** setting (default 3600s / 1 hour).
  - [ ] Verify password recovery email template also includes `{{ .Token }}`.
- [ ] **Production deployment through Cloudflare Pages** — `[PENDING]`
  - [ ] Connect existing private GitHub repo to Cloudflare Pages (Free tier).
  - [ ] Configure build command (`npm run build`), output directory (`dist`), and SPA redirect handling (`_redirects` or Cloudflare Pages default).
- [ ] **Production environment variables and authentication redirects** — `[PENDING]`
  - [ ] Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Cloudflare Pages (never expose service-role/secret keys in frontend env).
  - [ ] Update Supabase Auth Site URL & Redirect URLs to production domain (remove reliance on AI Studio `ais-dev-*` / `ais-pre-*` preview URLs).
- [ ] **Automated independent database backups** — `[PENDING]` *(Launch-critical)*
  - [ ] Previous Supabase CLI backup failed because Docker/Podman was unavailable. Resolve backup method (e.g., `pg_dump` over direct/pooler connection, GitHub Actions scheduled backup, or Docker/Pro backups).
- [ ] **Offline backup copy on external SSD** — `[PENDING]`
  - [ ] Document and perform periodic encrypted backup copy to external SSD.
- [ ] **Restore testing** — `[PENDING]`
  - [ ] Verify a backup can actually be restored into a disposable/staging database without errors.
- [ ] **Uptime and database monitoring** — `[PENDING]`
- [ ] **Outage / failure alerts** — `[PENDING]`
- [ ] **Graceful handling of network failures** — `[PENDING]`
  - [ ] Verify consistent banners/retry options when Supabase is slow, paused, or offline across all 15 `refreshAllData()` queries.
- [ ] **No false success messages when saves fail** — `[PENDING]`
  - [ ] Audit every create/update/delete UI handler so modals do not close or toast success unless Supabase confirms write success.
- [ ] **Documented recovery procedure** — `[PENDING]`
  - [ ] Step-by-step runbook for paused DB, failed migration, bad deploy, leaked key, or accidental deletion.

---

### 5.5 Testing and QA

- [ ] **Admin, Manager and Editor testing** (live Supabase) — `[PENDING]`
- [ ] **Two simultaneous users** (conflict/stale-data behavior, e.g. Harsh + Swapnil or Manager + Editor) — `[PENDING]`
- [ ] **TWB and Golden June brand separation** across Dashboard, Projects, Leads, Clients, Deliverables, Finance, Calendar, Project Data — `[PENDING]`
- [ ] **Data persistence after logout/login** (and across a second browser/incognito window to catch `localStorage`-only writes!) — `[PENDING]`
- [ ] **Session expiry and refresh** (`TOKEN_REFRESHED`, background tab wake-up, transient `getUser()` failure) — `[UNIT-TESTED]` `[NEEDS VERIFICATION (Live)]`
- [ ] **Invitation / password recovery expiry** (expired/invalid/already-used OTP codes) — `[UNIT-TESTED]` `[PENDING (Live)]`
- [ ] **Failed network / interrupted saves** (simulate offline/500/403 and confirm honest error + no fake local save) — `[PENDING]`
- [ ] **Full enquiry-to-project-to-deliverable-to-payment workflow** — `[PENDING]`
- [ ] **Desktop and mobile testing** (responsive sidebar drawer, tables, modals, PDF downloads, Safari & Chrome) — `[PENDING]`
- [ ] **TypeScript checks, lint and production build** — `[NEEDS VERIFICATION]`
  - [ ] Run `npm run lint` (`tsc --noEmit`)
  - [ ] Run `npm run build` (`vite build`)
  - [ ] Run `npm test` **plus** add missing test files (`editorsWorkloadVisibility.test.ts`, `test/paymentMode.test.ts`, `test/pdfDownload.test.ts`) to `package.json` or verify explicitly.
- [ ] **Final security review** (exposed secrets check, RLS check, Edge Function auth check, CORS check, `localStorage` credential override review) — `[PENDING]`

---

### 5.6 Test-Data Cleanup *(NEVER Perform Automatically)*

- [ ] **Identify fake/test wedding records** across all live Supabase tables (and compare against `src/services/seedData.ts`).
- [ ] **Preserve genuine Admin and Manager accounts** (Harsh, Swapnil — verify exact `auth.users` & `public.profiles` IDs before any deletion).
- [ ] **Preserve genuine team members and required `profile_id` links.**
- [ ] **Take and verify a complete database backup BEFORE any cleanup.**
- [ ] **Safely remove approved test records** (clients, enquiries, projects, payments, expenses, deliverables, calendar entries, notifications) only after explicit written approval.
- [ ] **Verify foreign-key relationships and remaining data** after cleanup.
- [ ] **Never perform cleanup automatically.**

---

### 5.7 Launch

- [ ] **Production URL** live on Cloudflare Pages
- [ ] **Production database and email configuration** (Supabase Pro + custom SMTP + verified templates)
- [ ] **SSL and authentication redirects** configured and tested
- [ ] **Admin and Manager access** verified on production URL
- [ ] **Real team onboarding** (directory records populated accurately)
- [ ] **Editor onboarding** (live OTP invite → password setup → restricted workspace verified)
- [ ] **Controlled real-project test** (one real wedding end-to-end before migrating all active weddings)
- [ ] **Backup and monitoring verification** (automated backup + offline SSD copy + restore tested + alerts active)
- [ ] **Final operational readiness** sign-off by Harsh & Swapnil

---

## 6. Known Bugs & Open Findings Log

| ID | Severity | Area | Finding & Evidence | Status |
|---|---|---|---|---|
| `BUG-01` | **High** | Security / Permissions | `src/components/data/DataManagementView.tsx` never imports or checks `canManageProjectData` (defined in `AppContext.tsx:1085`). Editors can see/click Add Storage Location, per-project Add Storage, Client HDD/SSD `updateProject()` dropdown (line 375), Edit (line 481), Delete (line 489), and empty-state CTA. | Open `[PENDING]` |
| `BUG-02` | **High** | Infrastructure / Auth | Custom SMTP is not configured; Supabase blocks editing invite/recovery email templates until SMTP is set up. Blocks live testing of the new OTP invite flow. | Open `[PENDING]` |
| `BUG-03` | **High** | Infrastructure / Reliability | Supabase Free tier auto-paused due to inactivity (already happened once). Launch-critical risk until upgraded to Supabase Pro. | Open `[PENDING]` |
| `BUG-04` | **High** | Data Safety | No successful database backup exists yet (CLI backup failed without Docker/Podman). | Open `[PENDING]` |
| `BUG-05` | **High** | Persistence / Schema | `quotations` table previously reported absent in live Supabase; `src/services/api.ts:1268-1344` swallows errors, ignores returned `{ error }`, and silently falls back to `localStorage` / `INITIAL_QUOTATIONS`. | Open `[PENDING]` |
| `BUG-06` | **Medium** | Persistence / Schema | `calendar_events` (`api.ts:3494-3582`) generates non-UUID IDs (`'evt-' + Date.now()`), ignores returned `{ error }`, and silently falls back to `localStorage` / `INITIAL_CALENDAR_EVENTS` on error or 0 rows. | Open `[PENDING]` |
| `BUG-07` | **Medium** | Persistence / Schema | `notifications` (`api.ts:3585-3652`) omits `user_id` on insert, ignores returned `{ error }`, mutates `localStorage` before DB update on read actions, and falls back to `INITIAL_NOTIFICATIONS` on error or 0 rows. | Open `[PENDING]` |
| `BUG-08` | **Medium** | Persistence / Multi-device | `companies` extended fields (bank details, terms, contact info, address) are not stored in Supabase (table holds only `id, code, name, created_at`) and fall back to `localStorage`. `project_terms_*` and `studio_signature_*` are also `localStorage`-only. | Open `[PENDING]` |
| `BUG-09` | **Medium** | Error Visibility | `AppContext.refreshAllData()` isolates failures via `Promise.allSettled`, but `moduleErrors` only covers `clients`, `projectTeam`, `projectData`, `deliverables`, `deliverableCatalogue`, and `payments` (`enquiriesError` separate). Failures in `companies`, `projects`, `teamMembers`, `editors`, `expenses`, `calendarEvents`, `notifications`, and `quotations` only log to `console.error`. | Open `[PENDING]` |
| `BUG-10` | **Low** | Testing Coverage | `src/utils/editorsWorkloadVisibility.test.ts`, `test/paymentMode.test.ts`, and `test/pdfDownload.test.ts` exist on disk but are **not** included in `package.json` `npm test`. | Open `[PENDING]` |
| `BUG-11` | **Low** | Permissions Clarity | `src/components/settings/SettingsView.tsx:451` states Shared Deliverables Catalogue edit/reorder/deactivate/delete require **Admin** permissions. Confirm whether Manager (Swapnil) should have the same rights as Admin here. | Open `[NEEDS DECISION]` |
| `BUG-12` | **Medium** | Schema Hygiene | No `supabase/migrations/` directory exists in the repo; database schema changes are not version-controlled alongside code. | Open `[PENDING]` |
| `BUG-13` | **Low** | Repo Sync | Workspace has no `.git` folder; cannot confirm whether latest OTP invite flow or `EditorsWorkloadView` changes are pushed to GitHub. | Open `[UNKNOWN]` |

---

## 7. Preserved Technical & Product Decisions

1. **Continue developing the existing application.** Do not rebuild from scratch.
2. **Keep the existing Supabase project (Mumbai) and existing data** (Admin, Manager, genuine team members, profile links).
3. **GitHub is the permanent source-code repository.**
4. **Supabase remains the single source of truth for application data.**
5. **`localStorage` must not silently replace failed database operations** (UI prefs like `twbhub_brand_filter` are acceptable; business records are not).
6. **Avoid unnecessary paid services during development.**
7. **Deployment direction:** Cloudflare Pages Free, connected to the existing private GitHub repository.
8. **Consider Supabase Pro before real business launch** due to Free-tier inactivity pauses and backup limitations.
9. **No Wix migration is required.**
10. **Do not introduce a second live database or parallel spreadsheet system.**
11. **Invite acceptance architecture:** OTP-code flow (`supabase.auth.verifyOtp` with `type: 'invite'`) replaces clickable AI Studio preview links, preserving `manage-editor-account` and mandatory `app_metadata.password_setup_required` password setup gating.

---

## 8. Development Rules (Mandatory)

1. Work on **one task at a time**.
2. **Never mark a task complete without verification** (distinguish implemented vs unit-tested vs live-verified).
3. **Never silently drop an existing checklist item** — even if difficult or currently deferred.
4. **Add newly discovered bugs and requirements** directly to this tracker.
5. **Do not let minor new issues derail the current priority** unless urgent/security-critical.
6. **At the end of each development session, update this tracker** (status, evidence, bugs found, session log).
7. **Always record the exact next task** in Section 1 (*Current Checkpoint*).

---

## 9. Session Log

| Date | Summary of Work | Files Changed | Verified / Pending | Next Task |
|---|---|---|---|---|
| 2026-12-24 | Created `TWB_HUB_MASTER_TRACKER.md` after read-only inspection of repository structure, `src/services/api.ts`, `src/context/AppContext.tsx`, `src/components/data/DataManagementView.tsx`, `src/components/layout/Navigation.tsx`, `src/lib/auth.ts`, `src/lib/supabase.ts`, `supabase/functions/`, and `package.json`. | `TWB_HUB_MASTER_TRACKER.md` (new only) | Repo contents inspected. Live Supabase, GitHub push state, and tests/build were **not** executed in this turn. | Inspect Supabase errors and application behaviour after the recent project restoration; verify whether any failed requests indicate real application problems. |
