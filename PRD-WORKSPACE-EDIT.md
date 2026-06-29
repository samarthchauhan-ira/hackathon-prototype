# PRD — Workspace Edit (Right-Side Panel Inline Editing)

**Status:** Draft v1 · **Scope:** Hackathon demo + Internal alpha · **Last updated:** 2026-06-22

> How users make targeted changes to the query plan, assumptions, sources, and generated code — directly in the right-side workspace — without round-tripping through the chat composer for every tweak. Companion to [PRD-CHAT-EXPERIENCE.md](PRD-CHAT-EXPERIENCE.md).

---

## 1. Problem statement

Any change made in the right-side workspace today requires the user to **leave the artifact, context-switch to the chat composer, describe the change in natural language, wait for AI regeneration, and then verify the result back in the workspace**. This loop works well for complex, multi-faceted changes ("rethink the matching logic") but creates unnecessary friction for small, precise edits that the user can express faster by doing than by saying.

| Edit | Current flow | What's wrong |
|---|---|---|
| Change a date-range assumption from "Full FY26" to "Q3 FY26" | Click Edit → composer context mode → type "change date range to Q3 FY26" → wait for AI → verify | 4 steps + AI latency for a single value change the user already knows the answer to |
| Remove one column from a source | Click Pick → toggle checkbox → Apply → diff prompt sent to composer → AI validates → re-runs | Direct selection is good, but the mandatory AI round-trip after Apply adds latency when the user is confident |
| Fix a typo in generated SQL (`WHERE` clause has wrong table alias) | Click Edit → describe the typo in English → AI rewrites entire query → user re-reads to verify the typo is fixed and nothing else changed | Describing a 3-character typo fix in natural language is harder than just fixing it |
| Reorder plan steps (e.g. move dedup before matching) | Click Edit → type "move step 3 before step 2" → AI regenerates full plan | Drag-and-drop would take 1 second |
| Add a new assumption ("Exclude inter-company transactions") | Click Edit → describe the assumption → AI decides where to put it + how to phrase it | User knows exactly what to add; AI rephrasing adds uncertainty |

**The pattern:** for edits where the user already knows the exact target state, the current chat-mediated flow adds cognitive overhead (translating a known change into a prompt), latency (AI processing), and uncertainty (did the AI change only what I asked?). The workspace should let users make these edits directly, then let AI validate/propagate the downstream effects.

**Goal:** add inline editing to each workspace tab so users can make precise, low-ambiguity changes directly — while preserving the "AI owns the plan" contract for changes that have downstream dependencies.

### Design principle: Edit-then-reconcile, not edit-or-chat

This is **not** a replacement for the existing composer-context flow. It's a second path for a different class of edits:

| | Chat-mediated edit (keep as-is) | Inline edit (new) |
|---|---|---|
| **Best for** | Ambiguous, multi-step, or intent-level changes | Precise, single-field, known-target-state changes |
| **Example** | "Rethink the matching logic to be stricter" | Change tolerance from 5% to 2% |
| **Who decides the change?** | AI interprets user intent | User makes the change directly |
| **AI role** | Author | Validator + propagator |

Both paths converge: after an inline edit, AI reviews the change for downstream impact and either auto-applies (no conflict) or surfaces a reconciliation prompt ("Changing the date range affects steps 3 and 5 — want me to update them?").

---

## 2. Parts of the right-side workspace

### Plan tab
1. **Query Execution Plan** — ordered steps (1–N) with type badges, descriptions, and per-step file/column references
2. **Assumptions** — key-value pairs (e.g. "Date range → Full FY26", "Amount tolerance → ± 5%")
3. **References** — cited sources backing the plan

### Sources tab
1. **Source cards** — one per connected file/folder, showing name, type, date, and column usage summary
2. **Column picker** — popover with search, grouped sections (Selected / Available), and Apply/Cancel

### Code tab
1. **Generated SQL/Python** — read-only `<pre>` block with Copy and Download actions
2. **Execution stats** — KPI tiles (records scanned, query time, result count)

---

## 3. Editable surfaces & interactions

### 3.1 Plan tab — Assumptions (key-value pairs)

**Current state:** Read-only list. "Edit" button enters composer context mode.

**New: Inline edit**

| Interaction | Behavior |
|---|---|
| Click on a value cell | Cell becomes an editable input (text field), pre-filled with current value. Key cell stays read-only (keys are structural). |
| Press `Enter` or click away | Commits the edit. A subtle "pending" indicator (amber dot) appears on the row. |
| Press `Escape` | Discards the edit, reverts to previous value. |
| "Add assumption" row | Always-visible last row with placeholder "Add key… → Add value…". On commit, appends to the list. |
| "Delete" (hover action) | `X` icon appears on row hover. Click removes the row (with undo toast, 5s window). |
| Batch commit | After 2s of inactivity (debounced) or on explicit "Apply changes" click, all pending edits are sent to AI for validation. |

**AI reconciliation:** after commit, AI checks whether changed assumptions affect the execution plan steps. If yes → inline reconciliation chip: *"Date range changed — steps 3 and 5 reference this. Update them?"* with `Yes, update` / `Keep as-is` actions. If no downstream impact → silent accept, pending indicators clear.

### 3.2 Plan tab — Execution steps

**Current state:** Read-only numbered list. "Edit" button enters composer context mode.

**New: Drag-to-reorder + inline description edit**

| Interaction | Behavior |
|---|---|
| Drag handle (left of step number) | Drag-and-drop to reorder steps. Drop triggers AI reconciliation (step references may need updating). |
| Click step description | Inline text edit. `Enter` commits, `Escape` cancels. |
| "Add step" button (bottom of list) | Opens a single-line input with type selector dropdown (INGESTION, ANALYSIS, VALIDATION, SUMMARY, OUTPUT). On commit, AI fills in file/column references. |
| "Delete step" (hover action) | Trash icon on hover. Confirm inline ("Remove step 3? Steps below will renumber."). Triggers reconciliation. |
| Edit step type badge | Click badge → dropdown to change type. Cosmetic-only, no reconciliation needed. |

**AI reconciliation:** reordering or deleting steps triggers a lightweight check: *"Reordered: dedup now runs before matching. This changes the input to step 3. Want me to update the column references?"*

### 3.3 Sources tab — Column picker (enhance existing)

**Current state:** Checkbox popover with Apply → diff prompt to composer → AI validates.

**New: Direct apply with async validation**

| Interaction | Behavior |
|---|---|
| Toggle checkboxes | Same as today — immediate visual feedback. |
| "Apply" | Columns update **immediately** in the UI (optimistic). No composer round-trip. A background AI validation runs (~1–2s). |
| Validation passes | Silent. Green check briefly flashes on the source card. |
| Validation flags a conflict | Inline warning toast on the source card: *"Removed 'Approver' column — step 4 references it. Drop the step or re-add the column?"* with action buttons. |

### 3.4 Sources tab — Add / remove sources

**Current state:** Source cards are read-only. Adding sources requires going to Knowledge Hub.

**New: Quick-add and remove**

| Interaction | Behavior |
|---|---|
| "Add source" card (always last in grid) | Click opens a compact source picker (search across Knowledge Hub, filtered to compatible types). Select → source card appears with all columns pre-selected. AI re-evaluates plan. |
| "Remove" (hover action on source card) | `X` on card header. Confirm: *"Remove Invoices.csv? Steps 1, 3 reference it."* On confirm, AI removes dependent steps or flags them. |

### 3.5 Code tab — Inline code editor

**Current state:** Read-only `<pre>` block. "Edit" button enters composer context mode.

**New: Editable code block with syntax highlighting**

| Interaction | Behavior |
|---|---|
| Click "Edit" toggle (top-right of code section) | `<pre>` block becomes an editable code area with line numbers and basic syntax highlighting (SQL keywords, strings, comments). Monospace font preserved. |
| Edit + `Cmd+S` or click "Save" | Saves the edit. AI runs a **syntax check** (not execution) and surfaces errors inline (red underline + tooltip). If valid, the code is marked "User-modified" with a badge. |
| "Revert to AI version" | Appears only on user-modified code. One click restores the last AI-generated version. |
| "Run" button | Executes the modified code against the connected data source. Results update in the same workspace. Execution stats refresh. |

**Important constraint:** user-modified code is **pinned** — subsequent chat turns that would normally regenerate the code show a warning instead: *"You've manually edited the code. Want me to overwrite your changes or work from your version?"*

---

## 4. Reconciliation engine (AI-as-validator)

Every inline edit flows through a lightweight reconciliation step. This is the mechanism that preserves the "AI owns the plan" contract while allowing direct edits.

```
User makes inline edit
  → Optimistic UI update (instant)
  → Background: reconciliation check (~1-2s)
      → No downstream impact? → Silent accept. Clear pending indicator.
      → Downstream impact? → Surface inline reconciliation chip.
      → Conflict / invalid? → Surface inline warning with undo option.
```

### Reconciliation rules

| Edit type | What AI checks | Auto-resolve? |
|---|---|---|
| Assumption value change | Do any plan steps reference this assumption? | Yes, if referenced steps can absorb the change (e.g. date range narrows → step still valid). No, if it invalidates a step. |
| Step reorder | Do later steps depend on earlier steps' outputs? | No — always surface for confirmation (reordering can silently break logic). |
| Step delete | Do other steps reference deleted step's output? | No — always surface dependent steps. |
| Column remove | Do plan steps reference the removed column? | No — always surface. |
| Column add | Does the new column fit an existing step? | Yes — silently add to relevant step's column list. |
| Code edit (syntax valid) | Does edited code match the plan? | Yes — if the edit is cosmetic (formatting, aliases). No — if logic changed, flag plan/code drift. |
| Source add | Can existing plan absorb a new source? | Yes — AI suggests which steps could use it. |
| Source remove | Do plan steps depend on removed source? | No — always surface dependent steps. |

### Reconciliation UX

Reconciliation messages appear **inline in the workspace tab where the edit happened** — not in the chat thread. They are compact action chips, not full AI responses:

```
┌─────────────────────────────────────────────┐
│ ⚠ Date range changed to Q3 FY26.           │
│ Steps 3, 5 filter by date — update them?    │
│                                             │
│  [Yes, update]  [Keep as-is]  [Undo edit]   │
└─────────────────────────────────────────────┘
```

- Chips auto-dismiss after action (with 200ms fade).
- If the user ignores the chip and makes another edit, chips stack (max 3 visible, older ones collapse into a "2 more" link).
- "Undo edit" reverts the triggering change and clears the chip.

---

## 5. State management

### Edit state lifecycle

```
VIEWING → EDITING → PENDING → RECONCILING → COMMITTED
                                    ↓
                              CONFLICTED → (user resolves) → COMMITTED
                                    ↓
                              REVERTED → VIEWING
```

- **VIEWING**: default read-only state.
- **EDITING**: user has clicked into an editable field. No data sent yet.
- **PENDING**: user committed (Enter / blur / Save). Optimistic UI applied. Amber dot indicator.
- **RECONCILING**: AI validation in progress. Subtle pulse animation on pending indicator.
- **COMMITTED**: AI cleared the edit. Indicator removed. Change is canonical.
- **CONFLICTED**: AI flagged a downstream issue. Reconciliation chip visible.
- **REVERTED**: user (or undo) rolled back. Returns to VIEWING.

### Edit history (per session)

Each workspace tab maintains a local undo stack (max 20 entries). `Cmd+Z` / `Ctrl+Z` while focused in the workspace undoes the last edit (even after commit, up to the undo limit). Undo triggers reconciliation in reverse.

---

## 6. UI rules

- **Edit affordances appear on hover**, not by default. The workspace should look clean at rest. On hover: pencil icon on assumption values, drag handle on plan steps, edit toggle on code block.
- **Editable fields** use a 1px bottom-border underline (brand-200) instead of a full input box to preserve the artifact's visual density.
- **Pending edits** show an amber dot (8px, `bg-amber-400`) to the left of the changed value.
- **Reconciliation chips** use `bg-amber-50 border-amber-200 text-amber-800` (warning tone). Conflict chips use `bg-red-50 border-red-200 text-red-800`.
- **"User-modified" badge** on code tab: `Pill tone="slate" size="xs"` reading `Edited` next to the section title.
- **No inline editing on mobile** (< 768px) — edits fall back to the existing composer-context flow. The hover affordances and drag handles are touch-hostile.
- **Keyboard navigation**: `Tab` moves between editable fields within a section. `Shift+Tab` moves backward. `Escape` always cancels the current edit and returns focus to the section header.

---

## 7. Edge cases

| # | Scenario | Expected |
|---|---|---|
| E1 | User edits an assumption while AI is still streaming the initial plan | Block editing until streaming completes. Show disabled state with tooltip: "Plan is still generating…" |
| E2 | User makes an inline edit, then sends a chat message that regenerates the same artifact | Chat-mediated regeneration takes precedence. Inline pending edits are discarded with a toast: "Your pending edits were replaced by the new plan." |
| E3 | User edits code, then asks chat to "improve the query" | AI sees the user-modified code as the starting point (not its own last version). Prompt includes: "User has manually edited the code. Base your changes on their version." |
| E4 | User deletes all assumptions | Valid state. Assumptions section shows empty state: "No assumptions set. Add one, or let me infer from your next query." |
| E5 | User removes all columns from a source | Block at 1 minimum. Last checkbox is disabled with tooltip: "At least one column must remain selected. Remove the source instead." |
| E6 | User reorders steps in a way that creates a circular dependency | AI reconciliation flags: "Step 3 now depends on step 5, which depends on step 3. Revert or adjust?" Auto-reverts after 10s if no action. |
| E7 | User edits code to invalid SQL (syntax error) | Red underline on error token. Tooltip shows parse error. Code is still saveable (user might be mid-edit). "Run" button shows warning: "Syntax error on line 4 — run anyway?" |
| E8 | Reconciliation API times out (> 5s) | Clear pending state, commit the edit optimistically with an info chip: "Couldn't verify downstream impact — review the plan manually." |
| E9 | Two rapid edits to the same field (second edit before first reconciliation completes) | Cancel first reconciliation. Debounce: only reconcile the final value after 2s of inactivity. |
| E10 | User drags a step while reconciliation chip from a previous edit is visible | Dismiss the old chip, apply the drag, trigger new reconciliation that accounts for both changes. |

---

## 8. Acceptance criteria

- **A1.** Click an assumption value → inline input appears, pre-filled. `Enter` commits. `Escape` cancels. No composer round-trip.
- **A2.** Change "Date range" assumption from "Full FY26" to "Q3 FY26" → reconciliation chip appears referencing affected steps within 2s.
- **A3.** Drag plan step 3 above step 2 → steps renumber, reconciliation chip asks about dependency update.
- **A4.** Toggle columns in column picker → "Apply" updates UI immediately. Background validation runs. Conflict surfaced inline if column is referenced by a step.
- **A5.** Click "Edit" on code tab → editable code area with syntax highlighting. `Cmd+S` saves. "Edited" badge appears. Subsequent chat turns warn before overwriting.
- **A6.** "Revert to AI version" on user-modified code → restores last AI-generated code, removes "Edited" badge.
- **A7.** `Cmd+Z` in workspace → undoes last inline edit (even after commit).
- **A8.** Mobile (< 768px) → no inline editing; "Edit" buttons use existing composer-context flow.
- **A9.** Reconciliation chip with "Undo edit" → reverts the change, clears the chip, restores previous state.
- **A10.** User sends chat message while inline edits are pending → pending edits discarded with toast notification.

---

## 9. Dependencies (stubs for hackathon)

| Surface | Contract | Stub |
|---|---|---|
| Reconciliation engine | `reconcile(edit: InlineEdit, currentPlan: Plan)` → `{ impact: 'none' \| 'update' \| 'conflict', affectedSteps: number[], message: string }` | `mockApi.ts` — deterministic rules: assumption edits with keyword match to step descriptions → `update`; step reorder always → `update`; column remove if column name appears in any step → `conflict`; else → `none` |
| SQL syntax checker | `checkSql(code: string)` → `{ valid: boolean, errors: { line: number, col: number, message: string }[] }` | Regex-based bracket/keyword check (catches unmatched parens, missing FROM) |
| Source search (for quick-add) | `searchSources(query: string)` → `DataSource[]` | Filter over `DATA_SOURCE_SEED` from `sources.ts` |

---

## 10. Out of scope (v1)

- Real-time collaborative editing (multi-user) · version history beyond session undo stack · AI auto-suggest while typing in code editor · diff view between AI version and user version · inline editing in workflow mode (query mode only) · drag-and-drop columns between sources · custom keyboard shortcuts for workspace navigation · export edit history.

---

## 11. Success metrics

| Metric | Current baseline | Target |
|---|---|---|
| Avg. edits per session that go through composer context mode | 100% | < 40% (majority shift to inline) |
| Time to complete a single-field assumption change | ~18s (click Edit → type → wait for AI → verify) | < 4s (click → type → Enter) |
| User-modified code rate | 0% (code is read-only) | Track adoption; no target yet |
| Reconciliation chip resolution rate | N/A | > 80% resolved within 10s (not ignored) |
| Regression: complex edits still using composer | N/A | > 90% of multi-step/ambiguous edits still use composer (inline edit isn't cannibalizing the right flow) |
