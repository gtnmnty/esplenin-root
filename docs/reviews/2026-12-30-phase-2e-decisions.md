# Review, the owner's decisions on phase 2e, 2026-12-30

**Reviewed by**: Claude Sonnet 5.6 (author: another model)
**Scope**: backend `feature/24-refuse-outdated-changes`, `fix/25-refund-limit-and-paid-label` and `fix/26-booked-tax-on-added-nights`, frontend `feature/24-refuse-outdated-changes`; Spec 11 AC-33 to AC-40
**Verdict**: Ready after fixes

## Summary

All eight criteria hold in the code, and each has a test. No money or permission bug was found on the server. The three backend branches merge without a conflict. The review is by reading the code; no tests, lint or build were run.

## Findings

1. **High.** `change-dialog.tsx`: while a refund waits at the desk and the new stay costs more, the dialog told staff to return the money, and saving then canceled that refund. A guest could get the money and have the night shown as paid.
2. **Medium.** `staff.json`, `refundKept`: "What is still to return has its own line" is not true when the whole refund was kept.
3. **Medium.** The tracker, the test cases and the architecture rules did not name the new criteria yet.
4. **Low.** Spec AC-40 said "after the end" of a tax rule; the code also covers a night before its start.
5. **Low.** Spec AC-38 said the status is `PARTIALLY_PAID`; with a finished refund it is `PARTIALLY_REFUNDED`.
6. **Low.** The frontend needs the backend branches first.
7. **Low.** The audit reason `BILL_GREW` can be wrong for a change that does not raise the bill.
8. **Low.** Some test names carry the numbers of older criteria.
9. **Low.** No server test had only the old check-out date outdated, and a missing `seen` was tested for Modify only.
10. **Nit.** The grammar of `REFUND_NOT_REPEATABLE`.

## After the review

- 1: fixed, with a test. An end to end run in the browser found the same.
- 2, 3, 4, 5, 9 and 10: fixed.
- 6: the pull requests say so.
- 7: the reason is `BALANCE_DUE` now.
- 8: not changed. `context/test-cases.md` names the test classes of each criterion.
