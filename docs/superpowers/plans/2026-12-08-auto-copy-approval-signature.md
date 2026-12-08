# Auto-copy approval signatures into inspection columns Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Restore separate approval, before-work, during-work, and after-work columns, with completed approval signatures displayed automatically in the before/during columns on both review and print pages.

**Architecture:** Keep approval data as the only source of truth. Add small render helpers in the existing page modules that prefer an explicitly stored legacy inspection stamp and otherwise derive before/during display from the completed approval record; do not change the API or stored schema.

**Tech Stack:** Plain browser JavaScript, template-string HTML, Node.js test runner with source-contract assertions and Apps Script mocks.

**Spec:** `docs/superpowers/specs/2026-12-08-auto-copy-approval-signature-design.md`

## Global Constraints

- Do not change approval workflow, signature capture, timestamps, permissions, or backend/API payloads.
- Preserve explicitly stored legacy `before`/`during` stamps.
- Do not auto-fill the separate “หลังเสร็จงาน” inspection column.
- Keep output escaped through the existing `WP.esc` / `E` helpers.

## Review Focus

- A fully approved workflow row must show the approval signature/name/time in both before and during columns; pin in the page-source contract test.
- A pending approval must not show a future signature in before/during; pin in the renderer logic test/source assertion.
- A legacy stored before/during stamp must remain the displayed value rather than being overwritten; pin in the page-source/test fixture assertion.
- The printed FM-MR-58 table must have the same four signature columns as the review page; pin in the print source contract test.
- After-work remains independent and editable/self-signable; keep the existing after-column assertions and behavior.

### Task 1: Update regression tests for the four-column behavior

**Files:**
- Modify: `test/workdone.test.js:221-243`

**Interfaces:**
- Consumes: current `WP.inspLegacyLines` / `WP.inspLegacyHTML` helpers and source-contract test style.
- Produces: assertions that define the required view and print column behavior before production code changes.

- [ ] **Step 1: Write the failing assertions**

  Replace the merged-column expectation with assertions that `view.js` contains separate before/during headers and render paths, derives those cells from `permitCell` when no legacy stamp exists, and preserves explicit legacy stamps. Keep the existing legacy escaping assertions. Add a print assertion that checks separate approval/before/during/after headers and a derived approval fallback.

- [ ] **Step 2: Run the focused regression test to verify it fails**

  Run: `node test/run.js`

  Expected: the new source-contract assertions fail because `view.js` still uses `WP.INSP_MERGED_LABEL` and `mergedCell`, while unrelated baseline failures remain unchanged.

### Task 2: Implement the review-page rendering

**Files:**
- Modify: `docs/assets/js/pages/view.js:50-86,216-224`
- Test: `test/workdone.test.js:221-243`

**Interfaces:**
- Consumes: `permitCell(rk)`, `ins[rk]`, `WP.inspLegacyHTML`, `D.inspectStages`, and existing `stampCell` markup.
- Produces: separate table cells for approval, before, during, after, and notes; `before`/`during` display derives from the completed approval cell only when no stored stamp exists.

- [ ] **Step 1: Implement the minimal renderer change**

  Replace the merged inspection cell with an approval cell plus a helper that renders a requested inspection stage. For `before` and `during`, use `(ins[rk] || {})[stage]` first; if absent, use `permitCell(rk)` only when it has an approved name/time/signature. Keep pending cells as `รออนุมัติ`/blank and leave the existing after-cell behavior unchanged. Restore the table header and row to five data columns: approval, before, during, after, notes.

- [ ] **Step 2: Run tests to verify the review page assertions pass**

  Run: `node test/run.js`

  Expected: the new view assertions pass; the two baseline `track_list` failures remain unless unrelated output changes.

### Task 3: Implement the printable FM-MR-58 rendering

**Files:**
- Modify: `docs/assets/js/pages/print.js:87-101,133-140`
- Test: `test/workdone.test.js:221-243`

**Interfaces:**
- Consumes: `permitCell(rk)`, `ins[rk]`, `signCell`, and existing `D.inspectStages` data.
- Produces: printed approval/before/during/after cells with the same fallback and legacy-preservation rules as the review page.

- [ ] **Step 1: Implement the minimal print fallback**

  Add a print inspection-cell helper that returns the stored stage stamp when present, otherwise returns the completed approval record for `before`/`during`, and returns blank for `after` unless an after stamp exists. Use it in the existing four-column table without changing page sizing or other form sections.

- [ ] **Step 2: Run tests to verify the print assertions pass**

  Run: `node test/run.js`

  Expected: view and print source-contract assertions pass; no new failures are introduced.

### Task 4: Full verification and handoff

**Files:**
- Inspect: `docs/assets/js/pages/view.js`, `docs/assets/js/pages/print.js`, `test/workdone.test.js`

- [ ] **Step 1: Run the complete test suite**

  Run: `node test/run.js`

  Expected: all feature-related tests pass, frontend syntax checks pass, and only the two pre-existing `track_list` failures remain if they are unchanged.

- [ ] **Step 2: Review the diff and confirm scope**

  Run: `git diff --check; git diff --stat; git status --short`

  Confirm only the design/plan docs, the regression test, and the two renderers changed; no backend/API or signature-capture code changed.
