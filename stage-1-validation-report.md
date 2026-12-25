# Zentra Stage 1: Validation Report (25 December 2026)

## Status: COMPLETE (not yet approved by the product owner)
Validated against the discovery reconciled on 24 December 2026. No application or database work was done. Stage 2 has not started.

## 1. Files inspected
- Requirements: v0.2 (two identical copies) and v0.1
- Discovery: the reconciled version (`discovery_2`, 24 December) and three earlier drafts (two identical)
- `Zentra Engineering Rulebook.md` and your task instructions

## 2-3. Canonical document and duplicates
Canonical: `merchant-order-management-and-batch-delivery-requirements.md`, v0.4. It supersedes v0.1, v0.2 and v0.3. The earlier discovery drafts are history only.

## 4. Corrections (v0.3 and v0.4)
- **Fee timing (error):** v0.2 and v0.3 gave no fee for any location change before arrival. The discovery confirms no fee only before the rider travels there; en route is undecided (OD-030).
- **Missing decision:** who keeps the ₦500 (discovery section 17, item 22) is now OD-074.
- OD-009 now includes how the rider's closing authority relates to Start Delivery and the window.
- The claim that OD numbers match discovery section 17 was wrong for this file (40 items) and is corrected.
- Permissions: coordinator financial cells require the role permission; marketplace customers also see their address on the unreachable link.
- Wording: replacement compatibility (section 14), initial assignment vs reassignment, window enforcement, AT-13, AT-27.

## 5-8. Validation results (reading review)
| Area | Result |
|---|---|
| Confirmed decisions | Represented; errors above corrected |
| Permissions | Consistent with discovery sections 8.1, 11.2, 12.2 to 12.7 |
| Notifications | Match discovery section 7.4. Initial assignment and whole-batch cancellation notices to riders are not stated there |
| Financial rules | Expected, reported, handed over, confirmed and fees are kept distinct |

## 9-10. Traceability and open decisions
- Section 12.10 maps to AUD-003 only. This is right: it concerns financial history. AUD-001 and AUD-002 come from sections 6.3, 11.2 and 11.5.
- SEC-003 maps to section 12.7: correct.
- Every item of discovery section 17 is covered. OD-058 and OD-073 go beyond it and stay open.

## Issue A in your instructions
The discovery does not support a ₦500 fee for a rider who has arrived at the merchant but not collected. That is a cancellation fee with no amount set (section 6.6, OD-018). The ₦500 applies at the customer's location (section 12.1). The requirements follow the discovery.

## 11. Counts
94 functional, 9 non-functional, 28 scenarios, 74 open decisions (54 blocking, 20 not), 8 proposals. A = 54, B = 10, E = 30. Provisional: DLV-006, REP-003, SEC-004. 36 requirements have no dedicated scenario. Changes from your baseline: +1 decision, +1 blocking (OD-074).

## 12. Unresolved
All 74 decisions in section 16 and the unnumbered gaps in section 20.

## 13. Limitations
- Scripts check IDs, counts and links, not meaning. The reading review was mine, not independent.
- v0.2 mentions a 25 December audit of discovery section 17. No supplied file shows it. If your repository holds that version, compare it.
- Requirements carry no evidence labels (Rulebook section 2.2).
