# Auto-copy approval signatures into pre/during inspection cells

## Intent

When a work permit is approved, show the approving signature and signer/time automatically in both the paper-form columns “การตรวจสอบก่อนเริ่มงาน” and “การตรวจสอบระหว่างทำงาน”, matching the approval table shown in the supplied reference image. The approval signature remains the single source of truth.

## Scope

- Update the authenticated review page (`docs/assets/js/pages/view.js`) to render separate approval, before-work, and during-work columns. For workflow approvals, the before/during cells derive their display from the same approval record used by `permitCell`.
- Update the printable FM-MR-58 page (`docs/assets/js/pages/print.js`) with the same derivation so screen and print agree.
- Preserve explicitly stored legacy `before`/`during` inspection stamps when they exist; they must not be overwritten or duplicated.
- Keep the existing API/database shape unchanged. No migration or approval-write duplication is needed.

## Non-goals

- Changing who can approve or inspect a permit.
- Changing the approval workflow, signature capture, timestamps, or backend validation.
- Automatically filling “หลังเสร็จงาน”; that remains a separate inspection.

## Approaches

1. **Presentation derivation (chosen):** derive the before/during display from the approval cell at render time, while preserving legacy stored stamps. This avoids duplicate source data and keeps the change in the two renderers.
2. **Persist duplicate stamps:** write copies into `inspections.before` and `inspections.during` during approval. This would require backend/API changes and could leave duplicated records out of sync.

## Implementation details

- Restore the three inspection columns in the review table: approval, before, during, after, plus notes.
- Add a shared renderer/helper in each page that prefers a stored legacy stamp for before/during, otherwise uses the corresponding approval signature/name/time when the approval is complete.
- For pending approvals, keep the before/during cells visibly pending/blank rather than showing a future signature.
- Add regression assertions covering workflow-approved rows, pending rows, legacy stamps, and printed output.

## Verification baseline

`node test/run.js` currently reports 1,127 passed and 2 pre-existing failures in unrelated `track_list` workflow cases. The implementation must not add failures; the existing failures will be reported separately unless they change during verification.
