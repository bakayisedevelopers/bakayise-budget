# Ndarama rebuild guide

This is a **web-only** rebuild guide for Ndarama. A responsive browser application and optional installable PWA are in scope; native iOS/Android applications and mobile binaries are out of scope. Ndarama is the monies app for household and business budgeting. Keep the existing Ndarama logo assets in `public/`. Firebase data and the Central account relationship must remain available to the replacement web app.

This feature inventory was checked against the current app entry point, URL/tab synchronization, navigation and page components, Firestore services, billing/notification services, and Functions/API handlers. Older README or Markdown descriptions were not used as the product specification.

## Product and user experience

Ndarama gives a person or team a workspace-scoped budget. The home view presents metrics and the daily expenditure timeline. The budget view manages pay cycles, expected/received income, envelopes/categories, and budget allocations. Transactions combines money in and money out with search, filters, export, and deletion. Other screens cover accounts, workspaces and members, notifications, AI insights, financial plans, Baby Steps (restricted legacy allowlist), payoff/debt tracking, calendar, and profile/billing.

### Core user tasks

- Sign in with Bakayise Central, then create a personal or business workspace or join/copy an eligible workspace.
- Choose the active workspace and pay cycle. Workspace selection is contextual and must come from the user’s selected workspace, never a hard-coded ID.
- Budget income and categories per cycle, log/scan/upload expenses, track accounts and debts, and see transaction-derived balances and analysis.
- Share a workspace with role-based members. Workspace feature access follows the workspace owner’s active plan; members inherit workspace entitlement where the feature is workspace-scoped.
- Generate a guest expense link for a helper to submit a purchase without an account. Guest submissions are held for owner review. Approval sends the entry through the standard transaction logic so linked account/debt balances are updated exactly once.
- Use financial plans (Pro), debt payoff and Baby Steps, receipt/statement text reconstruction, exports, and notifications subject to plan and user preferences.

## Complete web feature inventory

- **Access and shell:** Central sign-in/sign-up handoff and callback, product-session recovery, route-preserving refresh/back navigation, workspace switching, cycle switching, profile identity from Central, system/light/dark theme, collapsed desktop sidebar, mobile drawer and loading/error state.
- **Home and budget:** Home metrics, filters, daily expenditure timeline, spend/burn/peak/category cards, cycle selector/settings, create/edit/archive pay cycles, pay-cycle dates/calendar and South African holidays; budget rows for income and categories, manual and drag reordering, inline budget edits, budgeted/base/used/allocated display, unassigned/account envelope badges, carry-forward display, cycle setup state, and archive/restore worksheet.
- **Income and transaction operations:** Add/edit/delete expected or received income, designate destination accounts, record internal transfers and debt deposits, reconcile income-to-account ledger effects, and reverse linked operations on deletion. Transactions has All/Out/In, active-cycle default plus all-cycle selection, date/search/type/account filters, visible-row selection, CSV/Excel/PDF export and matching account-balance display. Expense entry supports manual form, camera photos, text, image/PDF upload, single or bulk statement parsing, receipt/statement text recreation, line items, duplicate detection, account/category selection, cash deposits, payment method, debt installment/direct-principal link, cross-workspace transfers and reviewed guest submissions.
- **Accounts, debt and planning:** Account types include cash, cheque, savings, tax-free, investment, card, personal/vehicle/home loan and other; account settings include current/opening balance and applicable fees, rate, payment, term, credit-limit, contribution, investment, vehicle and bond fields. Support account transfers including cross-workspace transfers; debt list/order/status, payoff calculation and linked-account synchronization; debt payoff and emergency-fund logs; Baby Steps only for the legacy allowlist; create/edit/pause/complete financial plans and ordered steps linked to accounts/debts.
- **Workspace and subscription:** Create personal/business workspaces, invite by email and assign owner/co-owner/editor/viewer/tax-practitioner/bookkeeper roles, copy a workspace/account/debt data, guest expense link creation and revoke/rotation, pending submission review, delete workspace with all associated records, and selected-workspace isolation. Free/Plus/Pro plan screens, Paystack checkout/verification, upgrade/downgrade/cancel/renewal recovery, owner-level workspace entitlements and account/workspace usage limits.
- **Notifications, AI and install:** FCM browser permission onboarding, in-app notification inbox/preferences, bill/subscription notices, budget usage thresholds (50/80/100/over), and Pro midnight AI insight delivery plus chat. Preserve receipt/statement scanning, expense extraction, faithful document-text recreation, line-item extraction and usage reservation. The inspected Functions currently call OpenAI's Responses API first when configured, then Gemini through the Vertex AI REST API using the Functions service identity; they do not use Firebase AI Logic. This no-API-key fallback still requires Vertex IAM access, project and location configuration. Preserve this actual behavior in the guide and confirm the intended provider before rebuilding; do not silently label it AI Logic. Preserve the five-scan Free limit and Plus/Pro entitlement behavior as enforced, and reconcile the feature-map mismatch above. PWA install prompt, Android browser install trigger, iOS visual instructions and browser-only camera/voice capture fallback.
- **AI insight details:** the Pro workspace insight runs on a scheduled daily boundary, compares current-day and weekly spend against workspace financial-plan and authorized Baby Steps goals, and returns a direction check with practical suggestions. Chat reads the selected workspace context and respects plan access, member entitlement and privacy. Do not add background AI calls for users who disabled insights.
- **Small but user-visible features:** profile and notification preferences, last-edited tags, amount expression calculator, bank-charge calculations, duplicate flags and selection, print/export formatting, quick actions, pay-cycle creation from selector, cycle reset confirmation, tag/category analysis, support/empty/error prompts, document text viewer and plan gates. Keep these tied to the same workspace and financial mutation path, not as duplicate accounting logic.

## Firestore project and paths

- Product Firebase project ID: `bakayise-ndarama` (Central broker product ID remains `bakayise-budget`); shared Central project ID: `bakayise-company`. Firestore is the default database unless an explicit `VITE_FIRESTORE_DATABASE_ID` selects another database. Firebase Hosting uses the project's default site (expected site ID `bakayise-ndarama`; confirm the exact site in Firebase Console before a rebuild). Functions run in `us-central1` through the `/api/**` Hosting rewrite.

## Firebase project and Hosting identifiers

| Firebase project/repo label | Firebase project ID | Hosting site ID |
| --- | --- | --- |
| Ndarama | `bakayise-ndarama` | `bakayise-ndarama` (expected default; verify in Console) |
| Bakayise Central | `bakayise-company` | `bakayise-company` (expected default; verify in Console) |

Central's product registration ID for Ndarama is `bakayise-budget`; it is not a Firebase project ID. The repository records project IDs, not Firebase Console display names. Verify the exact Console display names and Hosting sites before rebuild/deployment.
- Budget records use **workspace-root collections**: `workspaces/{workspaceId}/{collection}/{documentId}`. They do not use a legacy `apps/{appId}` wrapper.
- Every workspace query/write must use the selected `workspaceId` and include/validate that scope where the existing record model does. The `workspaceId` field on workspace data remains useful for integrity and collection queries.

| Path | Purpose / representative fields |
| --- | --- |
| `users/{uid}` | Product profile, Central-linked identity, default/active workspace IDs, workspace ID list, profile preferences and timestamps. Central name/email/photo are the source for shared identity presentation; product-specific preferences and workspace links remain local. |
| `workspaces/{workspaceId}` | Workspace name/description, `ownerId`, owner email, `memberIds`, `memberEmails`, `memberRolesByEmail`, finance type (`personal` or `business`), visibility, audit fields, creation/update times. Workspace identity and ownership must not be inferred from a stale legacy household ID. |
| `workspaces/{workspaceId}/members/{uid}` | Explicit member record and role where present; invite membership is also represented by normalized invited email/role metadata. Owner remains the workspace owner. |
| `workspaces/{workspaceId}/budget_periods/{periodId}` | Pay-cycle name/date range/setup due date/status, planned income/expense totals, optional carryover display fields, notes and audit fields. |
| `.../incomes/{incomeId}` | `periodId`, title, budgeted/base/available amounts, income type/status, destination/source account, external vs transfer classification, date, notes, ordering, and transfer/debt linkage. |
| `.../budget_categories/{categoryId}` | `periodId`, category name/group/tag(s), allocated amount, default account, essential/recurring metadata, display order, color/icon and audit fields. |
| `.../expenses/{expenseId}` | `periodId`, `categoryId`, amount/title/date, logged-by identity, expense classification, paid-from account, notes/payment method, receipt/statement source text, account/debt/transfer linkage and balance snapshots. |
| `.../financial_accounts/{accountId}` | Name/type/institution, opening/current balance, currency, masked number, account-specific finance fields (card/debt/loan/investment/bond), Baby Step assignments, notes, timestamps and workspace ID. |
| `.../debts/{debtId}` | Debt name/lender/category, balance/original balance, minimum payment, rate/fees, linked account, status, order and payoff dates. Some debt records are synchronized from eligible financial accounts. |
| `.../baby_steps_state/{documentId}` | Workspace’s current Baby Steps progress and target/balance inputs. `BabyStepsTracker` is available only to the existing authorized legacy allowlist. |
| `.../emergency_fund_logs/{logId}` | Step 1/3 deposit, withdrawal, or adjustment entry, amount/date/description and audit fields. |
| `.../financial_plans/{planId}` | User-defined plan metadata/status and ordered steps. Step types include emergency savings, savings goal, debt payoff, investment, and custom; steps link account/debt IDs and target/current amounts and dates. |
| `.../archived_worksheets/{archiveId}` | Explicit archive snapshot of periods, income, categories, expenses, debts, accounts, Baby Steps state, emergency logs and notes. |
| `.../usage_records/{recordId}` | Workspace-scoped usage counters such as monthly receipt/statement scans and other gated features. |
| `workspaces/{workspaceId}/billing_accounts/default` | Workspace subscription source of truth: plan/status/owner/current period/cancel or pending downgrade details and feature/limit metadata. Members inherit workspace-level entitlements. |
| `account_subscriptions/{uid}` | Owner account subscription and workspace ownership/plan limits. Workspace-specific entitlement is separately stored at `workspaces/{workspaceId}/billing_accounts/default`; do not create a second subscription ledger. |
| `workspaces/{workspaceId}/guest_expense_submissions/{submissionId}` | Pending guest submission envelope includes workspace/cycle, status, count, submission time, and entries. Each entry carries amount/title/category/account/date and optional debt/transfer/receipt/statement text. Approval/rejection is performed through the authenticated review API. |
| `notification_preferences/{uid}` | User-level browser notification preferences: global enabled state, daily insights flag, per-category toggles, threshold toggles, verified email when available, and update time. |
| `notification_inbox/{uid}/items/{sha256EventId}` | Idempotent in-app notification row with category/title/body/URL/read state and creation/read timestamps. |
| `notification_devices/{uid}/tokens/{sha256Token}` | Private active FCM browser token and user-agent/registration timestamps. Raw token is server-side data; never put in a public profile or logs. |
| `notification_identity_index/{sha256Identity}` | Server-side lookup from product UID, Central UID or verified email alias to product UID for notification routing. |
| `workspaces/{workspaceId}/ai_insights/{insightId}` | Pro workspace AI insight history generated from the workspace’s budget and plan goals. Keep it workspace-scoped and gate reads/generation by the owner’s plan. |

Amounts are numeric ZAR values. Dates are date strings or Firestore timestamps depending on the record generation. Preserve legacy optional fields during reads; new writes should use the current typed contract and explicit workspace ID.

The current typed client expects each record's `id` to match its Firestore document ID. Current client timestamps are ISO strings (`createdAt`, `updatedAt`, and audit `lastEditedAt`); cycle and expense dates are `YYYY-MM-DD` strings. Older Firestore records can contain Timestamp or alternate legacy forms, so readers must preserve/normalize only at the UI boundary and must not rewrite old documents just by opening them. Amounts and balances are numeric ZAR values, not formatted currency strings. Array order is persisted with each row's `order` field; a drag reorder updates that field on the same document IDs.

For the financial core, preserve these distinctions: an income's `amount` is the current budgeted amount, `baseAmount` is the expected/base amount, and `availableBudgetAmount` tracks its working amount after transfer/allocation operations; its `status` is `expected` or `received`. An expense's `accountId` is the paid-from/source account, while `targetAccountId` may identify a transfer/payoff destination; `linkedDebtId`, `debtPaymentType`, `transferId`, `sourceIncomeId`, and `transferDeductedAmount` carry distinct effects and must not be collapsed. Account `openingBalance`, `currentBalance`, and debt `balance` are not interchangeable. The existing calculator/mutation path owns the snapshot fields `balanceBefore`, `balanceAfter`, `accountBalanceAtTransactionTime`, `principalReduction`, `interestCharged`, and `feesCharged`; retain them and the inverse-delete semantics exactly. Workspace owner and member IDs are product Firebase UIDs, while invited membership/role lookup is also represented by normalized email fields because Central handoff sessions may not carry an email claim in product Auth.

Do not infer a document’s type from its display name. `periodId`, `accountId`, `categoryId`, `linkedDebtId`, `transferId`, `sourceWorkspaceId` and `destinationWorkspaceId` are relationship fields; retain their values and verify referenced documents in the intended workspace. Preserve Firestore `Timestamp`, ISO timestamp, `YYYY-MM-DD` and numeric representations as they currently occur. Finance records have optional fields for different account types and earlier migrations: new readers must tolerate absent optional fields, while new writers use the current shape. Recursive backup/inventory must include each workspace subcollection, especially guest submissions, billing and usage records.

## Financial rules that must remain consistent

- Unassigned budget is the sum of income **budgeted/expected amounts** for the selected pay cycle minus all category budget entries. It excludes carryover, current account balances, credit-card balances, and income actual/base values that are not the budgeted amount.
- An account badge is the budgeted income amount attributed to that account minus budget allocations belonging to that account; it must reconcile with the unassigned amount across accounts under the existing allocation rules.
- An expense is not merely a row: it can decrement the paid-from account, alter a debt, apply loan installment interest/fees/principal math, represent a direct principal deposit, or form one side of an internal/cross-workspace transfer. Preserve existing financial calculators and deletion reversal behavior; mutations must be atomic/idempotent enough to avoid double-changing balances.
- Editing a budget amount or reordering a row must update the existing selected workspace/cycle record and must not delete/recreate it with a stale workspace ID.
- Keep existing document IDs on edit, reorder, transfer, archive and restore. New copied records get fresh IDs and must rewrite all internal references consistently; do not derive IDs from display names or insert the word `copy` into generated IDs.
- Transaction exports calculate account balance using the same account ledger/current balance contract used on the Accounts screen; do not compute an alternate export-only balance.
- Guest entries are pending until approved. Approval runs the same standard save logic and marks the submission decision so retry cannot create duplicate expenses or apply account/debt effects twice.
- Receipt/statement reconstruction stores source text and metadata for the renderer; the AI path does not create a PDF/image or upload source documents to Cloud Storage. Keep scanned attachment processing temporary and preserve user-edited transcript text when saved.

## Plans and feature gates

Current plan copy advertises Free as one workspace, up to five accounts, no invited team members and five monthly receipt/statement scans; Plus is one personal plus one business workspace, up to fifteen accounts per workspace, unlimited members, analysis/scans/exports/debt tools; Pro is unlimited workspaces, accounts and members, all-time metrics, financial planning and Pro features. The current code prices Plus at R59/month and Pro at R99/month. **There is a current implementation mismatch to resolve deliberately during rebuild:** the Free billing feature map sets `aiExpenseCapture` to false, while the UI and scan route advertise/enforce a five-scan Free allowance. Do not infer access from plan marketing copy; inspect and preserve the actual server-side usage reservation/limit contract, then make UI, feature map and enforcement agree. Billing is via Paystack; browser redirects are not proof of payment. Verify payment server-side and reconcile callbacks/webhooks idempotently. Keep Meta/Paystack secrets out of client configuration and documents.

## Backend boundary

Keep functions/API routes only for work that requires trusted billing/payment verification, the guest public-link submission and authenticated review boundary, owner/admin operations with privileged cross-workspace writes, scheduled midnight Pro AI insights/notification delivery, and operations requiring a private provider secret. Ordinary selected-workspace Firestore reads and permitted transactions should remain direct Firebase SDK operations under rules. Do not add a server proxy around every CRUD call. Preserve user-facing authentication via Central and product-local entitlement/profile data.

## Bakayise Central sign-in

- Shared identity project: `bakayise-company`.
- Central product integration ID: `bakayise-budget` (historical product label in Central; display name is Ndarama).
- Ndarama project: `bakayise-ndarama`; callback: `/auth/bakayise/callback`; public product domain: `https://ndarama.bakayise.com`.
- Central authenticates the person and returns a short-lived one-use handoff/custom product token. Ndarama still owns its Firebase session, profile/workspace membership, billing, and data authorization. Central name/email/photo may populate the profile display; Central identity does not grant workspace owner/member roles.
- Preserve random state verification, exact origin/product allowlists, UID mapping, recovery behavior, and local post-callback session completion. Keep Central UI/gateway contract unchanged for other products.

## Shared visual design and stack

Ndarama is one of the reference implementations for the shared design system used by Konnector and all other Bakayise web applications. Keep Ndarama and Konnector visually aligned; use this same system for Examifying, Uncedo and Central. Product logos and route labels stay product-specific.

- **Palette:** lime `#a3e635` is the shared action/selection/focus accent. Use page backgrounds `#fafaf9` (light) and `#09090b` (dark); main surfaces `#ffffff` and `#18181b`; raised surfaces `#f8fafc` and `#27272a`; primary text `#0f172a` and `#f1f5f9`; muted text in slate neutrals. Active navigation uses lime with dark text. Match semantic success, warning, error and disabled treatments, with accessible contrast in both themes.
- **Typography and components:** Plus Jakarta Sans for headings, DM Sans for body and controls, JetBrains Mono for code or dense numeric values. Match Konnector's control heights, border weights, radii, card spacing, table density, focus rings and hover/selected states. Use semantic, horizontally scrollable tables on narrow screens rather than spreadsheet-like styling.
- **Application shell:** at desktop `lg` (1024px) and above, use a full-height shell with a 64px top bar, fixed left navigation and independently scrolling main content. Sidebar width is 256px expanded and 72px collapsed; header and centered content follow the collapsed width without a stale gutter. Center content in the remaining area with the shared `max-w-7xl` (1280px) limit and Konnector content gutters. Below `lg`, hide the persistent sidebar, keep the top bar and open the same left slide-in drawer (288px wide, capped at 85vw) and overlay as Konnector. Keep header and drawer stable while content scrolls.
- **Navigation behavior:** share the icon-and-label row style, active lime state, compact spacing, drawer structure, breadcrumbs/page title, account context and theme control. Ndarama's workspace and pay-cycle selectors remain in the top bar in the same compact control style; the pay-cycle settings action stays beside its selector. Use the Ndarama labels below and preserve direct URL routes across refresh.
- **Logo:** preserve `public/ndarama-icon.png`, `ndarama-192.png` and `ndarama-512.png` exactly as approved. Use the Ndarama mark in the shared brand slot; do not recolor, redraw or replace it with another product's logo.
- **Theme:** preserve `system`, `light` and `dark` modes, default to system, and keep the selected preference when changed. Use the matching shared palette in each mode.
- Current stack: React 19, TypeScript, Vite, Tailwind CSS v4, Firebase JS SDK, Recharts, Lucide, and a small Express server entry.
- Main navigation labels: Home, Budget, Transactions, Accounts, Workspaces, Notifications, AI Insights, Financial Planning, Baby Steps, Payoff, Calendar, Profile.
- Canonical routes are `/home`, `/budget`, `/transactions`, `/accounts`, `/workspaces`, `/notifications`, `/insights`, `/financial-planning`, `/baby-steps`, `/payoff`, `/calendar` and `/profile`. Unauthenticated entry paths `/login`, `/auth`, `/signin` and `/signup` render the Central sign-in screen; preserve `/auth/bakayise/callback` and the public `/guest-expense#<token>` link flow. Retain supported legacy route redirects (`/`, `/overview`, `/expenses`, `/planning`, `/subscription`, `/plans-and-billing`) without sending refreshed deep links back to Home.

## Rebuild sequence

1. Implement Central callback and product Firebase session without changing user UIDs.
2. Load users/workspaces and active workspace state, then implement workspace creation/membership and personal/business classification.
3. Build pay cycles, incomes, categories, accounts and ledger-derived totals.
4. Rebuild expense/income/transfer mutations and inverse deletes using the existing arithmetic contract; validate account/debt balances before adding UI conveniences.
5. Add transaction list, exports, analytics, plans, financial planning, guest expense review and notifications.
6. Validate legacy data reads, owner/member roles, one/multiple workspace boundaries, monthly/loan/debt behavior, cross-workspace transfers, PWA, and light/dark/system modes.

## Feature parity gate before retiring the current client

Create a route-and-action matrix from the current UI and services. For each page and control, record its source handler, selected workspace/pay-cycle scope, role and plan gate, Firestore/API path, balance or debt side effects, duplicate/retry behavior, and visible success/error/loading states. Include separate rows for expense, income, transfer, payoff, delete/reversal, inline budget edits, guest submission/review, export, billing and notification paths. Map each to its rebuilt equivalent and verify with synthetic data before comparing read-only results with live records. Keep the current app and rollback path until all rows pass; only then layer new features on top of parity.

## Required live-data preservation before removing the old client

1. Confirm `bakayise-ndarama`, the active Firestore database ID, Functions region, Hosting domain, Storage bucket (if initialized), and Central project/product ID. Verify these against Firebase Console/deployed config, not a sample environment file.
2. Create an owner-controlled restorable Firestore backup outside Git. Make a recursive inventory of every root collection, each workspace document, nested collections, document IDs, field names/types, counts, and cross-record relationships. Never place real household/business financial documents in this repo.
3. Record deployed Firestore rules/indexes and Functions/API routes. Before a rebuild writes, use the correct database in read-only mode and prove workspaces, pay cycles, income, categories, expenses, debts, accounts, billing, guest reviews, AI insights and notification records load with existing IDs.
4. Keep the active structure at `workspaces/{workspaceId}/...`; do not revive the old `apps` nesting or move records back to root. The earlier required login-time data-structure migration is complete; do not recreate its blocking migration prompt. If residual legacy root-level records are found, record their exact source collection/count and do not merge/delete them until a separately tested, idempotent reconciliation plan exists.
5. For any migration, document source/destination paths, stable ID policy, duplicate handling, marker/status, count and financial-total reconciliation, resume behavior, and restore path. Do not test migration by writing into live workspaces.

Before implementation, verify exact live document variants, the account subscription document path, guest submission collection name, notification path, indexes/rules, and any pending Paystack state. The inspected source uses Vertex AI for receipt fallback and scheduled/chat insights; confirm whether that is the intended current backend before implementing the older request for Firebase AI Logic Developer API. No credentials or customer records belong in this guide.

## Local rebuild configuration archive

This workspace has a root `.env` and `REBUILD_ENV_VALUES.pdf`, both Git-ignored. They preserve labels and values found in existing repo-local environment files; some fields were blank in their source. Treat the PDF as an unencrypted private file. Cloud Secret Manager values that were not present in the checkout are not included.
