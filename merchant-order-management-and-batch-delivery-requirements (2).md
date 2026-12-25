# Zentra — Formal Requirements: Merchant Order Management and Batch Delivery

## 1. Document Control

| Field | Value |
|---|---|
| Project | Zentra |
| Title | Merchant Order Management and Batch Delivery Requirements |
| Type | Formal Requirements Document (Stage 1) |
| Version | 0.4 (canonical; validated against the discovery on 25 December 2026; supersedes 0.1 to 0.3). Not approved |
| Created | 25 December 2026 |
| Sources | `merchant-order-management-and-batch-delivery-discovery.md` (decisions reconciled 24 December 2026); `Zentra Engineering Rulebook.md` |
| Status | Draft for review |
| Approval | Not approved. Derived from the approved operational discovery; it has not received final requirements approval. |
| Audience | Product owner, technical lead and development agents |
| Scope restriction | Documentation only. This document does not authorise implementation, a codebase or database audit, or any change to the application. |

**Reading conventions.** "Discovery §" refers to the discovery document and "Rulebook §" to the Engineering Rulebook. OD-nnn is an open decision in section 16. OD-001 to OD-072 break the 40 items of discovery section 17 into single questions; their numbers are not the discovery item numbers. "(inferred)" marks a statement that follows from the sources but is not stated by them. "Zentra operations" and "coordinator" mean the same responsibility here.

## 2. Product Overview

Zentra gives merchants one place to manage customer orders and connects those orders to a coordinated delivery operation (Discovery §1, §2).

**Problem.** Orders arriving through WhatsApp and similar channels are scattered and easily forgotten, quantities and products get miscommunicated, several people may hand over packages, and riders must gather addresses at pickup (Discovery §3.1, §9).

- **Merchant:** records and controls orders, prepares packages, marks readiness, creates batches and decides which customer receives which package.
- **Coordinator:** monitors orders and batches, plans and confirms rider allocation, handles reconciliation and, with permission, sees full batch finances.
- **Rider:** verifies and collects packages, delivers them, collects money and records what happens.
- **Customer:** orders through the marketplace or another channel, receives the delivery and pays any outstanding amount.

Marketplace orders and externally received orders are two entry mechanisms into the same central order environment, not two systems (Discovery §3.1).

## 3. Scope

### 3.1 In scope

- Central order management and catalog-based order entry.
- Merchant-created batches, order replacement, package allocation, reserve stock and cancellation.
- Rider allocation, delivery recommendations, collection verification and rider handovers.
- Delivery, tracking, exceptions, notifications and redelivery.
- Collections, rider handovers, fees, payouts, expenses, reporting, completion, closure and audit history.

### 3.2 Explicitly out of scope

- Implementation, technical design and audit work in this stage.
- Separate order lifecycles or databases for external and marketplace orders.
- In-app calling.
- Live rider GPS or a live rider map for merchants.
- A mandatory customer delivery date or a scheduling engine.
- Showing riders individual product prices.
- A new payment verification workflow.
- Automatic expiry or automatic return of undelivered packages.

### 3.3 Deferred

- Delivery proof: photo, signature and customer confirmation are not required at this stage and may be considered later.
- Tighter merchant editing permissions, to be decided after observing real use.

### 3.4 Proposals awaiting approval

| ID | Proposal | Discovery § |
|---|---|---|
| PR-01 | Order-entry steps (the entry screens and their order) | 4.1 |
| PR-02 | External customers confirm their location in limited tracking | 11.3 |
| PR-03 | External customers are prompted to register | 11.3 |
| PR-04 | Unregistered customers rely on SMS for tracking updates | 11.3 |
| PR-05 | Substitution steps as written | 6.3 |
| PR-06 | "Select Orders → Create Batch" wording | 6.1 |
| PR-07 | H3 as a possible analysis technique | 8.2 |
| PR-08 | An "order organizer" role (illustrative only) | 7 |

The confirmed delivery SMS and unreachable SMS link are not proposals.

### 3.5 Dependencies on unresolved decisions

54 of the 74 open decisions are marked as blocking approval of the requirements they affect. The largest clusters are package quantities (OD-073), money flows (OD-042 to OD-052), closure (OD-061 to OD-067) and custody exceptions (OD-007, OD-022, OD-025).

## 4. Actors and Responsibilities

| Actor | Confirmed responsibilities | Not decided |
|---|---|---|
| Merchant | Orders, readiness, batches, replacement, package allocation, cancellation, edits, outstanding balance, refusal and no-response decisions | Final permission limits (OD-036) |
| Coordinator | Monitoring, confirming and changing rider allocation, reconciliation, handover confirmation, payouts, financial reporting | How the role and permissions are built (OD-036); closing authority (OD-065) |
| Rider | Verification, collection, Start Delivery, delivery, handovers, event and fee recording, disputes | Behaviour during an open discrepancy (OD-024) |
| Marketplace customer | Orders from the catalog; full tracking with an account | Tracking contents (OD-033) |
| External customer | Receives delivery; answers an unreachable link; limited tracking | Permissions and registration (OD-034, OD-035) |

"System" as a primary actor means behaviour that happens without a person triggering it. No new account type is created by this document. The "order organizer" was illustrative only.

## 5. Domain Concepts and Definitions

A concept here does not imply a database table (Discovery §14).

| Concept | Definition |
|---|---|
| Order | A customer's request for products |
| Product | An item in the merchant's catalog |
| Order item and quantity | A product on an order and the number of units of it |
| Package | The physical item or package prepared for delivery; its count need not equal product quantity (OD-073) |
| Batch | Merchant-selected group of orders for coordinated collection and delivery |
| Order readiness | Merchant's declaration that an order is ready |
| Batch membership | Whether an order belongs to a particular batch |
| Package allocation | Which order a physical package is for, set by the merchant |
| Unallocated package | A physical package not currently assigned to an order |
| Rider assignment | Which rider is responsible for an order |
| Physical collection | The rider has actually received the package |
| Physical custody | Who physically holds the package now |
| Physical handover | A package moves between people, confirmed as required |
| Delivery recommendation | Suggested next destination |
| Delivery progress | Current operational state of the delivery |
| Customer collection | Money the rider is to collect, and what is reported collected |
| Rider handover to Zentra | Cash or transfer passed from a rider to Zentra |
| Rider earnings and payouts | What Zentra owes a rider for deliveries and what it has paid |
| Merchant-facing completion | Delivery operations are finished, as shown to the merchant |
| Internal financial closure | Zentra's close once customer collection obligations are resolved |

## 6. Functional Requirements

All requirements describe intended behaviour, not existing behaviour. The application has not been audited. "Dependencies" are marked confirmed, inferred or undecided.

### 6.1 ORD: Order management

#### ORD-001 One central order environment

- **Statement:** The system shall hold external and marketplace orders in one central order management environment with one core order lifecycle.
- **Rationale:** Scattered orders are missed and miscommunicated.
- **Primary actor:** Merchant
- **Preconditions:** Merchant has orders from any channel.
- **Expected behaviour:** Both entry mechanisms produce orders in the same list; origin may be recorded as metadata.
- **States:** Recorded
- **Exceptions and failures:** No separate lifecycle or duplicate order store per origin.
- **Acceptance criteria:** (1) An external and a marketplace order appear in the same list. (2) Both can be made Ready and batched the same way.
- **Dependencies:** None
- **Classification:** A, Necessary
- **Source:** Discovery §3.1; Rulebook §4, 13
- **Open questions:** OD-001, OD-068

#### ORD-002 External order entry

- **Statement:** The system shall allow the merchant to add an order received outside Zentra.
- **Rationale:** WhatsApp orders must be organised before physical delivery.
- **Primary actor:** Merchant
- **Preconditions:** Merchant received an external order.
- **Expected behaviour:** Merchant chooses Add Order, records it, and it appears in her order list.
- **States:** Recorded
- **Exceptions and failures:** Where customer name and package information are entered is undecided.
- **Acceptance criteria:** (1) A saved external order appears in the central list.
- **Dependencies:** CAT-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §3.1 A, 4.1; Rulebook §2, 6
- **Open questions:** OD-003

#### ORD-003 Marketplace order intake

- **Statement:** The system shall place an order submitted from the merchant's catalog into the same central list for the merchant to review and manage.
- **Rationale:** Marketplace orders must not form a second system.
- **Primary actor:** Marketplace customer
- **Preconditions:** Customer selected catalog products.
- **Expected behaviour:** Customer submits; merchant receives, reviews and manages the order.
- **States:** Recorded
- **Exceptions and failures:** How the outstanding balance is recorded is undecided.
- **Acceptance criteria:** (1) A submitted marketplace order appears in the merchant's central list.
- **Dependencies:** ORD-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §3.1 B; Rulebook §4, 5.2
- **Open questions:** OD-004

#### ORD-004 Customer and delivery information

- **Statement:** The system shall hold, for each order, the customer phone number, delivery address and customer name.
- **Rationale:** Riders need them to find and call the customer.
- **Primary actor:** Merchant
- **Preconditions:** An order is being recorded.
- **Expected behaviour:** Phone and address are entered at order entry. The name must be carried because riders see it (inferred).
- **States:** Any
- **Exceptions and failures:** Entry point for the name is undecided; address accuracy representation is undecided.
- **Acceptance criteria:** (1) The assigned rider can see name, phone and full address.
- **Dependencies:** ORD-002 (inferred)
- **Classification:** A, Necessary
- **Source:** Discovery §4.1, 8.1; Rulebook §10
- **Open questions:** OD-003, OD-038

#### ORD-005 Merchant authority and visibility of own orders

- **Statement:** The system shall allow the merchant to view all her orders and manage customer, product and quantity information.
- **Rationale:** The merchant owns her orders.
- **Primary actor:** Merchant
- **Preconditions:** Orders exist.
- **Expected behaviour:** Merchant views and edits; no unnecessary permission limits initially.
- **States:** Any
- **Exceptions and failures:** Editing must not destroy history or silently invalidate an active delivery.
- **Acceptance criteria:** (1) Merchant sees all her orders. (2) An edit keeps the previous value in history.
- **Dependencies:** AUD-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §3.2; Rulebook §7, 10
- **Open questions:** OD-036

#### ORD-006 Multiple products per order

- **Statement:** The system shall allow one order to contain several products, each with its own quantity.
- **Rationale:** Customers buy more than one product.
- **Primary actor:** Merchant
- **Preconditions:** Products exist in the catalog.
- **Expected behaviour:** Each product line keeps its own quantity.
- **States:** Any
- **Exceptions and failures:** Package quantity is not derived from product quantity.
- **Acceptance criteria:** (1) An order holds Product A x 2, Product B x 1 and Product C x 3 as separate quantities.
- **Dependencies:** CAT-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §3.4; Rulebook §10
- **Open questions:** OD-073

#### ORD-007 Independent order readiness

- **Statement:** The system shall allow the merchant to mark each order Ready individually.
- **Rationale:** Packages are prepared in stages.
- **Primary actor:** Merchant
- **Preconditions:** An order is recorded.
- **Expected behaviour:** Only the marked order becomes Ready; others are unchanged.
- **States:** Recorded, Ready
- **Exceptions and failures:** Creating an order never makes it Ready; historical preparation times do not.
- **Acceptance criteria:** (1) With 20 orders and 12 marked, exactly 12 are Ready and 8 are not.
- **Dependencies:** ORD-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §5; Rulebook §10
- **Open questions:** OD-001

#### ORD-008 Order date independent of delivery date

- **Statement:** The system shall not require delivery on the day an order is created or require a customer delivery date.
- **Rationale:** Stock and production limits delay delivery.
- **Primary actor:** Merchant
- **Preconditions:** An order is recorded.
- **Expected behaviour:** The order stays available until the merchant marks it Ready.
- **States:** Recorded
- **Exceptions and failures:** No scheduling engine at this stage.
- **Acceptance criteria:** (1) An order made today can be made Ready and batched on a later day.
- **Dependencies:** ORD-007 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §3.3; Rulebook §4
- **Open questions:** None

#### ORD-009 Expected pickup time

- **Statement:** The system shall allow the merchant to provide an expected pickup time visible to the coordinator.
- **Rationale:** The coordinator plans workload ahead.
- **Primary actor:** Merchant
- **Preconditions:** Orders are accumulating.
- **Expected behaviour:** Coordinator sees the time beside incoming and Ready orders.
- **States:** Before collection
- **Exceptions and failures:** The time does not set readiness.
- **Acceptance criteria:** (1) The coordinator sees the entered time. (2) No order becomes Ready because the time passes.
- **Dependencies:** COA-001 (confirmed)
- **Classification:** B, Valuable
- **Source:** Discovery §5.1; Rulebook §6
- **Open questions:** None

### 6.2 CAT: Product catalog

#### CAT-001 Reuse of the existing catalog

- **Statement:** The system shall create order lines from the merchant's existing product catalog.
- **Rationale:** Avoids re-entering product details.
- **Primary actor:** Merchant
- **Preconditions:** Catalog has products.
- **Expected behaviour:** Merchant selects products; details come from the catalog.
- **States:** Order entry
- **Exceptions and failures:** Existing catalog suitability is unverified until audit.
- **Acceptance criteria:** (1) A selected product carries its catalog identity and image without retyping.
- **Dependencies:** None
- **Classification:** A, Necessary
- **Source:** Discovery §4, 4.1; Rulebook §5, 5.2
- **Open questions:** None

#### CAT-002 Product selection and quantity

- **Statement:** The system shall let the merchant select one or more products and enter the quantity of each.
- **Rationale:** Orders must state what was bought.
- **Primary actor:** Merchant
- **Preconditions:** Add Order is open.
- **Expected behaviour:** Each selected product takes a quantity.
- **States:** Order entry
- **Exceptions and failures:** Detailed entry steps remain a proposal.
- **Acceptance criteria:** (1) Each selected product is saved with its quantity.
- **Dependencies:** CAT-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §4.1; Rulebook §4
- **Open questions:** None

#### CAT-003 Product information and images for riders

- **Statement:** The system shall show riders, for assigned deliveries, product names, quantities and catalog images.
- **Rationale:** Riders match physical packages to digital orders.
- **Primary actor:** Rider
- **Preconditions:** Order is assigned.
- **Expected behaviour:** Images and quantities appear in the rider's list.
- **States:** Collection, delivery
- **Exceptions and failures:** Behaviour when a product has no image is not stated.
- **Acceptance criteria:** (1) Rider sees name, quantity and image for each product in an assigned order.
- **Dependencies:** CAT-001 (confirmed); COA-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §4.2, 8.1, 9.1; Rulebook §9
- **Open questions:** None

### 6.3 BAT: Batch management

#### BAT-001 Merchant-created batches

- **Statement:** The system shall allow only the merchant to create a batch from orders she selects.
- **Rationale:** The merchant decides what goes out together.
- **Primary actor:** Merchant
- **Preconditions:** Merchant has orders.
- **Expected behaviour:** Selected orders form the batch; unselected orders stay out; several batches may follow.
- **States:** Open batch
- **Exceptions and failures:** Operations does not create batches. Composition limits are undecided.
- **Acceptance criteria:** (1) Selecting 12 of 30 orders creates a batch of those 12. (2) A later selection creates a second batch.
- **Dependencies:** ORD-007 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.1; Rulebook §7
- **Open questions:** OD-005

#### BAT-002 Add, remove and replace while open

- **Statement:** The system shall allow the merchant to add, remove and replace batch orders while collection is open.
- **Rationale:** Plans change before riders leave.
- **Primary actor:** Merchant
- **Preconditions:** Collection is not closed.
- **Expected behaviour:** Changes are visible to coordinator and riders; riders reconcile physically.
- **States:** Open, collection in progress
- **Exceptions and failures:** A digital change does not move a package.
- **Acceptance criteria:** (1) Each of add, remove and replace succeeds before closure and is visible to the assigned rider.
- **Dependencies:** NOT-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.2 A-B; Rulebook §10, 12
- **Open questions:** OD-016

#### BAT-003 Start Delivery as departure

- **Statement:** The system shall record the rider's Start Delivery action as the official departure confirmation and timestamp.
- **Rationale:** Departure drives the window and cancellation rules.
- **Primary actor:** Rider
- **Preconditions:** Rider has collected and verified available assigned packages.
- **Expected behaviour:** A timestamp is recorded; there is no separate Departed action.
- **States:** Departed
- **Exceptions and failures:** Exceptional cases and per-rider or per-batch effect are undecided.
- **Acceptance criteria:** (1) Start Delivery stores a timestamp. (2) No coordinator approval is requested.
- **Dependencies:** COL-005 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.2 C; Rulebook §10
- **Open questions:** OD-010, OD-014

#### BAT-004 Five-minute modification window and closure

- **Statement:** The system shall provide a five-minute modification window after departure and treat collection as closed when it ends.
- **Rationale:** Allows last changes without open-ended edits.
- **Primary actor:** System
- **Preconditions:** Start Delivery has been recorded.
- **Expected behaviour:** Start Delivery starts a five-minute window; the system treats collection as closed when the window expires. The rider, not the merchant, has authority to close collection; the rider's precise closing action is not defined.
- **States:** Departed, closed
- **Exceptions and failures:** Technical enforcement and exceptional cases are undecided. No manual override or additional departure action is defined. GPS distance does not decide closure.
- **Acceptance criteria:** (1) Within five minutes collection is not yet closed. (2) After five minutes ordinary additions are refused. (3) The merchant has no close-collection control.
- **Dependencies:** BAT-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.2 C; Rulebook §10, 12
- **Open questions:** OD-009, OD-010, OD-014

#### BAT-005 No ordinary additions after closure

- **Statement:** The system shall not permit ordinary additions to a batch after collection closes.
- **Rationale:** Riders' workload must not change silently.
- **Primary actor:** System
- **Preconditions:** Collection is closed.
- **Expected behaviour:** An addition is refused.
- **States:** Closed
- **Exceptions and failures:** Exceptional additions and quantity-raising edits are undecided.
- **Acceptance criteria:** (1) An attempt to add a new order after closure does not change the batch.
- **Dependencies:** BAT-004 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.2 D; Rulebook §10
- **Open questions:** OD-011, OD-012

#### BAT-006 Order replacement

- **Statement:** The system shall allow the merchant to replace a batch order with another order that is already Ready and compatible in package quantity and type, including after closure.
- **Rationale:** Lets another customer receive delivery without an unrelated delete and add.
- **Primary actor:** Merchant
- **Preconditions:** Replacement order is Ready and compatible.
- **Expected behaviour:** The replacement enters the batch and the original returns to the merchant's order list, not deleted.
- **States:** Open, closed
- **Exceptions and failures:** Pending orders cannot be chosen. Both orders must not remain in the batch and neither may disappear. How a new package reaches a departed rider is undecided. Replacement changes digital records only: it does not allocate a physical package, hand one to a rider or transfer custody.
- **Acceptance criteria:** (1) A Pending order cannot be selected. (2) A large package cannot replace a medium one. (3) After replacement only the new order is in the batch and the old one still exists.
- **Dependencies:** ORD-007 (confirmed); PAK-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.3; Rulebook §10, 12
- **Open questions:** OD-006, OD-007, OD-013, OD-073

#### BAT-007 Replacement updates delivery and cash instructions

- **Statement:** The system shall update the rider's delivery information and collection amount to those of the replacement order.
- **Rationale:** The old customer's amount must never be collected from the new one.
- **Primary actor:** System
- **Preconditions:** A replacement occurred.
- **Expected behaviour:** The rider's delivery instructions, customer information and collection amount change to those of the replacement order. No package allocation or physical handover results from this.
- **States:** Open, closed
- **Exceptions and failures:** A digital replacement does not prove custody changed.
- **Acceptance criteria:** (1) Replacing a ₦4,000 order with a ₦0 order shows ₦0 and the new customer.
- **Dependencies:** BAT-006 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.2, 6.3; Rulebook §10, 11
- **Open questions:** OD-007

#### BAT-008 Removal and physical custody

- **Statement:** The system shall remove a removed delivery from the rider's active list, inform the rider and keep the package recorded in the rider's custody if collected.
- **Rationale:** Removal is not a physical return.
- **Primary actor:** Merchant
- **Preconditions:** Order is in a batch.
- **Expected behaviour:** Active list updates; custody is unchanged. Removal does not itself cancel the order or show a return.
- **States:** Open, closed
- **Exceptions and failures:** Return process and difference from cancellation are undecided.
- **Acceptance criteria:** (1) After removing a collected order it leaves the active list but custody still shows the rider.
- **Dependencies:** PAK-006 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.2; Rulebook §10
- **Open questions:** OD-007, OD-008

#### BAT-009 Batch cancellation by stage

- **Statement:** The system shall apply the confirmed cancellation rule for the operational stage at which the merchant cancels a batch.
- **Rationale:** Cancellation costs grow with work done.
- **Primary actor:** Merchant
- **Preconditions:** A batch exists.
- **Expected behaviour:** Before arrival: free. Arrived, not collected: cancellation fee. Collected, not departed: return fee only. Departed, none delivered: cancellation plus return fee. Departed, some delivered: cancellation fee, normal delivery fees for completed orders and return fees for the rest.
- **States:** Any pre-completion stage
- **Exceptions and failures:** Amounts, partial collection and per-rider staging are undecided. Departure means Start Delivery.
- **Acceptance criteria:** (1) Each of the five stages yields exactly its listed fee types.
- **Dependencies:** BAT-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.6; Rulebook §11
- **Open questions:** OD-015, OD-018, OD-019

#### BAT-010 Cancellation after departure

- **Statement:** The system shall notify the coordinator of a batch cancellation after departure so the coordinator can handle reconciliation.
- **Rationale:** Goods are on the road.
- **Primary actor:** Coordinator
- **Preconditions:** Rider has departed.
- **Expected behaviour:** Coordinator is notified; physical returns are verified before full closure.
- **States:** Departed
- **Exceptions and failures:** Rider notification for batch cancellation is not stated (source gap).
- **Acceptance criteria:** (1) Coordinator receives the notification. (2) The batch cannot be fully closed with unverified returns.
- **Dependencies:** FIN-014 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.6, 12.9; Rulebook §10, 12
- **Open questions:** OD-025

### 6.4 PAK: Package management

#### PAK-001 Package records and type compatibility

- **Statement:** The system shall record physical packages with type and quantity and treat different types, such as large and medium, as not interchangeable.
- **Rationale:** Wrong package sizes cannot be swapped.
- **Primary actor:** Merchant
- **Preconditions:** Packages are physically available.
- **Expected behaviour:** Allocation and replacement check type.
- **States:** Any
- **Exceptions and failures:** Type list and how quantities are determined are undecided.
- **Acceptance criteria:** (1) A large package is not accepted where a medium is required.
- **Dependencies:** None
- **Classification:** A, Necessary
- **Source:** Discovery §6.4; Rulebook §10
- **Open questions:** OD-002, OD-073

#### PAK-002 Merchant-controlled allocation

- **Statement:** The system shall let only the merchant decide which customer order a physical package is allocated to.
- **Rationale:** The merchant owns the goods and customers.
- **Primary actor:** Merchant
- **Preconditions:** Package is available and compatible.
- **Expected behaviour:** Merchant allocates or moves packages between orders.
- **States:** Any
- **Exceptions and failures:** Coordinator and rider cannot choose the recipient order.
- **Acceptance criteria:** (1) Merchant can move a package between two orders. (2) Coordinator and rider have no such control.
- **Dependencies:** PAK-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.4, 7.3; Rulebook §7
- **Open questions:** OD-073

#### PAK-003 Only available packages allocatable

- **Statement:** The system shall allow allocation only of physically available packages.
- **Rationale:** Records must not invent stock.
- **Primary actor:** System
- **Preconditions:** An allocation is requested.
- **Expected behaviour:** Unavailable or non-existent packages cannot be allocated.
- **States:** Any
- **Exceptions and failures:** How availability is established is not specified beyond records and verification.
- **Acceptance criteria:** (1) Allocating more packages than exist is refused.
- **Dependencies:** PAK-001 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.4; Rulebook §10
- **Open questions:** OD-073

#### PAK-004 Unallocated packages

- **Statement:** The system shall list to the merchant the packages not currently allocated to any order.
- **Rationale:** Spare packages must stay visible and usable.
- **Primary actor:** Merchant
- **Preconditions:** Unallocated packages exist.
- **Expected behaviour:** Merchant may allocate one to another customer or mark it for return after delivery operations. The label is open.
- **States:** Unallocated
- **Exceptions and failures:** A list label is not fixed.
- **Acceptance criteria:** (1) An unallocated package appears in the list and can be allocated.
- **Dependencies:** PAK-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.4; Rulebook §10
- **Open questions:** OD-069

#### PAK-005 Reserve stock

- **Statement:** The system shall record extra packages given to riders as reserve, require physical verification and keep them unallocated and traceable until the merchant assigns them.
- **Rationale:** Intentional spares must not look like errors.
- **Primary actor:** Merchant
- **Preconditions:** Merchant hands over extras.
- **Expected behaviour:** Recorded, verified, traceable in rider custody, assignable later.
- **States:** Unallocated, in custody
- **Exceptions and failures:** Unrecorded extras remain discrepancies.
- **Acceptance criteria:** (1) A verified reserve package shows in custody and unallocated. (2) Assigning it keeps its history.
- **Dependencies:** PAK-004 (confirmed); COL-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §6.5; Rulebook §10
- **Open questions:** OD-073

#### PAK-006 Return instruction and custody

- **Statement:** The system shall keep a package in rider custody after a return instruction until a physical handover is confirmed.
- **Rationale:** An instruction does not prove return.
- **Primary actor:** Rider
- **Preconditions:** Package is marked for return.
- **Expected behaviour:** Custody stays with the rider until confirmed.
- **States:** In custody
- **Exceptions and failures:** How and when returns are verified is undecided.
- **Acceptance criteria:** (1) Marking for return does not show the package as returned.
- **Dependencies:** AUD-002 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.4, 11.6; Rulebook §10
- **Open questions:** OD-025

#### PAK-007 Reconciliation after removal or replacement

- **Statement:** The system shall keep removed or replaced orders' packages reconcilable to their physical custody.
- **Rationale:** Digital changes can diverge from reality.
- **Primary actor:** Merchant
- **Preconditions:** A collected order was removed or replaced.
- **Expected behaviour:** Custody history is preserved for reconciliation.
- **States:** In custody
- **Exceptions and failures:** The exact reconciliation process is undecided.
- **Acceptance criteria:** (1) After replacement the package's holder and history are still recorded.
- **Dependencies:** BAT-006 (confirmed); BAT-008 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.2, 6.3; Rulebook §10
- **Open questions:** OD-007, OD-013, OD-073

### 6.5 COA: Coordination and rider allocation

#### COA-001 Coordinator operational visibility

- **Statement:** The system shall let the coordinator monitor incoming, accumulating and Ready orders, expected pickup time, addresses, available location information and merchant batches.
- **Rationale:** Planning must start before packages arrive.
- **Primary actor:** Coordinator
- **Preconditions:** Orders exist.
- **Expected behaviour:** Visible on a dashboard without taking ownership of merchant decisions.
- **States:** Before and after collection
- **Exceptions and failures:** Further permissions and location-data visibility are undecided.
- **Acceptance criteria:** (1) Coordinator sees a Ready order and its address before any rider arrives.
- **Dependencies:** NOT-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §7.1, 5.1; Rulebook §6, 9
- **Open questions:** OD-036, OD-037

#### COA-002 Recommended rider allocation and confirmation

- **Statement:** The system shall recommend rider allocation from the delivery workload and require coordinator review and confirmation.
- **Rationale:** The system recommends; the coordinator decides.
- **Primary actor:** Coordinator
- **Preconditions:** Orders with addresses exist.
- **Expected behaviour:** Coordinator reviews and confirms the proposal.
- **States:** Proposed, confirmed
- **Exceptions and failures:** Algorithm, capacity and thresholds are undecided.
- **Acceptance criteria:** (1) A recommendation has no effect as an assignment until confirmed.
- **Dependencies:** ROU-001 (inferred)
- **Classification:** A, Necessary
- **Source:** Discovery §7.2; Rulebook §7
- **Open questions:** OD-072

#### COA-003 Changing assignments

- **Statement:** The system shall let the coordinator change riders, move or reallocate deliveries and edit the distribution before or after confirmation.
- **Rationale:** Operations adapts to conditions.
- **Primary actor:** Coordinator
- **Preconditions:** A distribution exists.
- **Expected behaviour:** Assignment changes are recorded and visible to the coordinator.
- **States:** Proposed, confirmed, active
- **Exceptions and failures:** Assignment change does not move custody or choose customer packages.
- **Acceptance criteria:** (1) Coordinator can move an order before and after confirmation. (2) Custody is unchanged by the move.
- **Dependencies:** HAN-001 (confirmed); NOT-004 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §7.2, 10.3; Rulebook §10
- **Open questions:** None

### 6.6 ROU: Routing and recommendations

#### ROU-001 Accessibility-aware next-delivery recommendation

- **Statement:** The system shall recommend the next delivery and sequence using geographical accessibility, using road-network routing where available, not straight-line distance alone.
- **Rationale:** A nearer point may be harder to reach.
- **Primary actor:** Rider
- **Preconditions:** Rider has pending deliveries with usable locations.
- **Expected behaviour:** A recommended next delivery is shown.
- **States:** Delivering
- **Exceptions and failures:** H3 is only an illustrative technique. Provider and algorithm are undecided.
- **Acceptance criteria:** (1) Where the road route to A is longer than to B, straight-line nearness alone does not rank A first.
- **Dependencies:** Usable location data (inferred)
- **Classification:** B, Valuable
- **Source:** Discovery §8.1, 8.2; Rulebook §4
- **Open questions:** OD-038, OD-070, OD-071

#### ROU-002 Rider freedom of choice

- **Statement:** The system shall let the rider start with and select any assigned pending delivery.
- **Rationale:** The rider knows road conditions.
- **Primary actor:** Rider
- **Preconditions:** Assigned deliveries are pending.
- **Expected behaviour:** Rider picks a delivery other than the recommendation.
- **States:** Delivering
- **Exceptions and failures:** A recommendation is not an accepted or completed delivery.
- **Acceptance criteria:** (1) Rider can choose the third recommendation first.
- **Dependencies:** ROU-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §8.3; Rulebook §9
- **Open questions:** None

#### ROU-003 Recommendation updates

- **Statement:** The system shall update recommendations from the rider's updated location and remaining deliveries.
- **Rationale:** Advice goes stale after movement.
- **Primary actor:** System
- **Preconditions:** Rider moved or a delivery changed.
- **Expected behaviour:** Recommendations recalculate.
- **States:** Delivering
- **Exceptions and failures:** Refresh frequency is not specified.
- **Acceptance criteria:** (1) After choosing and completing C, the next recommendation excludes C.
- **Dependencies:** ROU-001 (confirmed)
- **Classification:** B, Valuable
- **Source:** Discovery §8.3; Rulebook §4
- **Open questions:** OD-071

### 6.7 COL: Physical collection and verification

#### COL-001 Physical verification list

- **Statement:** The system shall show the rider the assigned orders with product images, quantities and package type and quantity for physical verification.
- **Rationale:** Identification must be physical.
- **Primary actor:** Rider
- **Preconditions:** Rider is at the merchant.
- **Expected behaviour:** Rider matches each package before confirming.
- **States:** Ready, verifying
- **Exceptions and failures:** Exception handling beyond the listed reasons is not fully specified.
- **Acceptance criteria:** (1) Each assigned order shows the information needed to match its package.
- **Dependencies:** CAT-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §9.1; Rulebook §10
- **Open questions:** OD-023

#### COL-002 Individual collection confirmation

- **Statement:** The system shall let the rider mark individual orders collected, with a timestamp.
- **Rationale:** Some orders may be ready before others.
- **Primary actor:** Rider
- **Preconditions:** Package is physically verified.
- **Expected behaviour:** Only that order becomes collected.
- **States:** Collected
- **Exceptions and failures:** Ready or assigned alone never means collected.
- **Acceptance criteria:** (1) Collecting one order leaves the others uncollected. (2) The event has a timestamp.
- **Dependencies:** COL-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §9.2; Rulebook §10
- **Open questions:** OD-001

#### COL-003 Collect All

- **Statement:** The system shall offer Collect All with a confirmation dialogue stating that every assigned package has been physically collected and verified.
- **Rationale:** A bulk action needs a serious check.
- **Primary actor:** Rider
- **Preconditions:** All assigned packages are physically verified.
- **Expected behaviour:** Orders are marked collected only after confirmation.
- **States:** Collected
- **Exceptions and failures:** Cancelling the dialogue changes nothing.
- **Acceptance criteria:** (1) The dialogue states the required assertion. (2) Declining it collects nothing.
- **Dependencies:** COL-001 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §9.2; Rulebook §10
- **Open questions:** None

#### COL-004 Cannot-collect reasons

- **Statement:** The system shall require a reason when an assigned order cannot be collected: package not ready, missing package, incorrect package or quantity, merchant unavailable, or other with explanation.
- **Rationale:** The coordinator must act on failures.
- **Primary actor:** Rider
- **Preconditions:** An assigned order cannot be collected.
- **Expected behaviour:** Reason is recorded and the coordinator is notified immediately.
- **States:** Not collected
- **Exceptions and failures:** Overlap with discrepancy notification is undecided.
- **Acceptance criteria:** (1) Choosing Other without an explanation is not accepted. (2) The coordinator is notified at once.
- **Dependencies:** NOT-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §9.2; Rulebook §12
- **Open questions:** OD-017

#### COL-005 Start delivery with available packages

- **Statement:** The system shall let the rider start delivery after collecting and verifying the available assigned packages without coordinator approval.
- **Rationale:** Waiting wastes rider time.
- **Primary actor:** Rider
- **Preconditions:** Available packages are collected.
- **Expected behaviour:** Rider uses Start Delivery.
- **States:** Collected, departed
- **Exceptions and failures:** Handling of the uncollected remainder is only partly defined.
- **Acceptance criteria:** (1) With one of three orders not collectable, the rider can start with two.
- **Dependencies:** COL-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §9.2; Rulebook §6
- **Open questions:** OD-014, OD-016, OD-019

#### COL-006 Discrepancy reporting

- **Statement:** The system shall let the rider report a mismatch in quantity, package type, identity or customer details and notify the merchant.
- **Rationale:** The merchant is responsible for correct information.
- **Primary actor:** Rider
- **Preconditions:** A mismatch is found.
- **Expected behaviour:** Merchant clarifies or corrects; the event may show on the dashboard.
- **States:** Any custody stage
- **Exceptions and failures:** Resolution and rider behaviour meanwhile are undecided.
- **Acceptance criteria:** (1) A reported discrepancy reaches the merchant and not as a separate coordinator notification.
- **Dependencies:** NOT-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §9.3; Rulebook §10, 12
- **Open questions:** OD-017, OD-023, OD-024

### 6.8 HAN: Rider-to-rider handover

#### HAN-001 Direct and central collection

- **Statement:** The system shall support both riders collecting their own packages and one rider collecting all and passing them to assigned riders.
- **Rationale:** Both happen in the field.
- **Primary actor:** Rider
- **Preconditions:** Assignments exist.
- **Expected behaviour:** Each receiving rider sees intended packages before the meetup.
- **States:** Collected, awaiting handover
- **Exceptions and failures:** Assigned is not possession.
- **Acceptance criteria:** (1) A package assigned to B but held by A shows A as holder.
- **Dependencies:** COA-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §10.1, 10.2; Rulebook §6, 10
- **Open questions:** OD-014

#### HAN-002 Two-sided handover confirmation

- **Statement:** The system shall record a rider-to-rider custody transfer only when the sender confirms handover and the receiver independently verifies and confirms receipt.
- **Rationale:** One-sided records can misstate custody.
- **Primary actor:** Rider
- **Preconditions:** Sender holds the package.
- **Expected behaviour:** Both confirmations are recorded.
- **States:** Awaiting receipt, transferred
- **Exceptions and failures:** Capture method and disagreement handling are undecided.
- **Acceptance criteria:** (1) With only one confirmation the transfer is not shown complete.
- **Dependencies:** HAN-001 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §10.2; Rulebook §10, 11
- **Open questions:** OD-021, OD-022

### 6.9 DLV: Delivery and tracking

#### DLV-001 Rider delivery list and customer contact

- **Statement:** The system shall show the rider each assigned delivery's customer name, phone, full address, products, quantities, images, package type and quantity and collection amount including ₦0, with a Call Customer action.
- **Rationale:** Riders need complete instructions.
- **Primary actor:** Rider
- **Preconditions:** Delivery is assigned.
- **Expected behaviour:** Call Customer opens the device dialler. Available coordinates, delivery progress and the recommended next delivery are also shown.
- **States:** Any assigned
- **Exceptions and failures:** No in-app calling; no product prices.
- **Acceptance criteria:** (1) All listed fields appear, including ₦0. (2) Call Customer opens the native dialler.
- **Dependencies:** SEC-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §8.1; Rulebook §9
- **Open questions:** None

#### DLV-002 Mark Delivered

- **Statement:** The system shall let the rider mark each order Delivered after handover to the customer and record status and timestamp.
- **Rationale:** Completion must reflect reality.
- **Primary actor:** Rider
- **Preconditions:** Rider handed over the package.
- **Expected behaviour:** Order shows Delivered with time.
- **States:** Delivered
- **Exceptions and failures:** No photo, signature or customer confirmation is required.
- **Acceptance criteria:** (1) Delivered status has a timestamp. (2) No proof upload is demanded.
- **Dependencies:** BAT-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.7; Rulebook §10
- **Open questions:** OD-001

#### DLV-003 Delivery SMS

- **Statement:** The system shall send the customer an SMS automatically when an order is marked Delivered, including external orders with a valid phone number.
- **Rationale:** Customers are informed without an account.
- **Primary actor:** System
- **Preconditions:** Order marked Delivered; valid phone.
- **Expected behaviour:** SMS is sent; no routine coordinator push.
- **States:** Delivered
- **Exceptions and failures:** Provider, wording and failure handling are undecided.
- **Acceptance criteria:** (1) Marking Delivered triggers one SMS to a valid number.
- **Dependencies:** DLV-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.7, 7.4; Rulebook §12
- **Open questions:** OD-039, OD-040

#### DLV-004 Merchant tracking and history

- **Statement:** The system shall show the merchant rider names, each rider's orders, statuses, addresses and timestamped event history, without live rider location.
- **Rationale:** The merchant follows progress without GPS surveillance.
- **Primary actor:** Merchant
- **Preconditions:** Orders are in operation.
- **Expected behaviour:** Collected, in delivery, delivered and unresolved are distinguishable; expected and actual collections, outstanding balances, additional fees and their payment status are shown; rider events are read-only.
- **States:** Any
- **Exceptions and failures:** No live map.
- **Acceptance criteria:** (1) Merchant sees the rider name against each delivery. (2) Merchant cannot edit a rider-recorded event. (3) No live location is shown.
- **Dependencies:** SEC-001 (confirmed); AUD-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.2; Rulebook §9, 10
- **Open questions:** None

#### DLV-005 Marketplace customer tracking

- **Statement:** The system shall give marketplace customers with Zentra accounts access to the full tracking experience.
- **Rationale:** Account holders expect tracking.
- **Primary actor:** Marketplace customer
- **Preconditions:** Customer ordered via marketplace and has an account.
- **Expected behaviour:** Customer follows own delivery.
- **States:** Any
- **Exceptions and failures:** Contents of full tracking are undecided.
- **Acceptance criteria:** (1) An account holder can open tracking for own order only.
- **Dependencies:** SEC-004 (inferred)
- **Classification:** B, Valuable
- **Source:** Discovery §11.3; Rulebook §9
- **Open questions:** OD-033

#### DLV-006 Limited external-customer tracking

- **Statement:** The system shall initially give external customers a limited tracking experience.
- **Rationale:** They have no account.
- **Primary actor:** External customer
- **Preconditions:** Order was entered by the merchant.
- **Expected behaviour:** Limited information only.
- **States:** Any
- **Exceptions and failures:** Contents and permissions are undecided. Registration prompt and location confirmation are proposals.
- **Acceptance criteria:** (1) An external customer does not receive the full tracking experience.
- **Dependencies:** SEC-004 (inferred)
- **Classification:** B, Valuable (provisional)
- **Source:** Discovery §11.3; Rulebook §8, 9
- **Open questions:** OD-033, OD-034, OD-035

### 6.10 EXC: Delivery exceptions

#### EXC-001 Customer unreachable

- **Statement:** The system shall let the rider mark a delivery Unreachable after attempting contact and continue to the next delivery.
- **Rationale:** The round must continue.
- **Primary actor:** Rider
- **Preconditions:** Rider attempted contact.
- **Expected behaviour:** Coordinator and merchant notified; customer gets an SMS action link.
- **States:** Unreachable
- **Exceptions and failures:** No automatic expiry or return.
- **Acceptance criteria:** (1) Marking Unreachable notifies both and sends the link. (2) The order is not closed automatically.
- **Dependencies:** NOT-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.4; Rulebook §12
- **Open questions:** OD-001, OD-027

#### EXC-002 Unreachable response page

- **Statement:** The system shall provide a page from the SMS link that explains the attempt, shows the original address with a location indicator and lets the customer confirm it or give an updated location.
- **Rationale:** The customer can enable redelivery.
- **Primary actor:** External customer
- **Preconditions:** Customer received the link.
- **Expected behaviour:** Response is recorded and the rider notified immediately.
- **States:** Unreachable
- **Exceptions and failures:** Also applies to marketplace customers. Late responses are undecided.
- **Acceptance criteria:** (1) The customer can do either action without a full account flow being specified. (2) The rider is notified immediately. (3) No coordinator push.
- **Dependencies:** EXC-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.4; Rulebook §11, 12
- **Open questions:** OD-028, OD-029, OD-038, OD-039

#### EXC-003 Redelivery

- **Statement:** The system shall make an order with a customer response available for redelivery and let the rider use Redeliver when ready.
- **Rationale:** The rider sequences revisits.
- **Primary actor:** Rider
- **Preconditions:** Customer responded.
- **Expected behaviour:** No Accept or Cancel button; coordinator sees status on the dashboard.
- **States:** Awaiting redelivery
- **Exceptions and failures:** Responses after the round or merchant decision are undecided.
- **Acceptance criteria:** (1) A Redeliver action exists and no Accept or Cancel control.
- **Dependencies:** EXC-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.4; Rulebook §6
- **Open questions:** OD-028, OD-029

#### EXC-004 No response

- **Statement:** The system shall leave the merchant to decide return or reallocation when the customer has not responded by the time the rider completes the other deliveries.
- **Rationale:** The merchant owns the goods.
- **Primary actor:** Merchant
- **Preconditions:** No response; other deliveries completed.
- **Expected behaviour:** Merchant decides; custody stays with rider.
- **States:** Unreachable, in custody
- **Exceptions and failures:** No automatic expiry or return.
- **Acceptance criteria:** (1) Nothing changes automatically as time passes.
- **Dependencies:** EXC-001 (confirmed); PAK-006 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.4; Rulebook §7
- **Open questions:** OD-028, OD-037, OD-067

#### EXC-005 Customer changes location

- **Statement:** The system shall let the rider record Customer Changed Location against the delivery without notifying merchant or coordinator.
- **Rationale:** The rider handles it in the field.
- **Primary actor:** Rider
- **Preconditions:** Rider is handling the delivery.
- **Expected behaviour:** Event is stored; this differs from a pre-dispatch address correction.
- **States:** Delivering
- **Exceptions and failures:** Fee rules are in FIN-004.
- **Acceptance criteria:** (1) The event is recorded and no notification is sent.
- **Dependencies:** AUD-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.4; Rulebook §10
- **Open questions:** OD-030

#### EXC-006 Customer refusal

- **Statement:** The system shall notify the merchant immediately of a refusal and keep the package in rider custody pending her decision.
- **Rationale:** The rider must not decide the outcome.
- **Primary actor:** Rider
- **Preconditions:** Customer refuses.
- **Expected behaviour:** Rider waits for instructions; merchant may make it available for another customer or rider; physical transfer uses HAN-002.
- **States:** Refused, in custody
- **Exceptions and failures:** Neither rider nor coordinator picks the recipient. How the coordinator learns another rider is needed is undecided.
- **Acceptance criteria:** (1) Merchant is notified at once. (2) Rider cannot reallocate the package.
- **Dependencies:** HAN-002 (confirmed); NOT-002 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §11.4; Rulebook §10
- **Open questions:** OD-026, OD-027

#### EXC-007 Merchant edits after collection

- **Statement:** The system shall let the merchant edit phone, address, product, quantity and package information after collection, update rider instructions and notify affected riders.
- **Rationale:** Information can need correction.
- **Primary actor:** Merchant
- **Preconditions:** Order is collected.
- **Expected behaviour:** Previous values remain traceable; no separate coordinator notification.
- **States:** Collected, delivering
- **Exceptions and failures:** An edit must not silently change custody or erase completed events. Merchant error is not automatically rider negligence.
- **Acceptance criteria:** (1) The rider sees the new address and is notified. (2) The old value remains in history. (3) Custody is unchanged.
- **Dependencies:** AUD-001 (confirmed); NOT-004 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §11.5; Rulebook §10
- **Open questions:** OD-012, OD-030

#### EXC-008 Individual order cancellation

- **Statement:** The system shall let the merchant cancel one order, even during active delivery, without cancelling the batch.
- **Rationale:** One customer's order can fall away.
- **Primary actor:** Merchant
- **Preconditions:** Order exists.
- **Expected behaviour:** Package allocation becomes unallocated; rider notified; package stays in custody; merchant may reallocate or request return.
- **States:** Cancelled, in custody
- **Exceptions and failures:** Whether a fee applies is undecided. Cancellation does not show a return. Whether it also changes batch membership is not stated (OD-008).
- **Acceptance criteria:** (1) The batch remains. (2) The package shows unallocated and still with the rider.
- **Dependencies:** PAK-004 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §11.6; Rulebook §10
- **Open questions:** OD-008, OD-020

#### EXC-009 Reallocation of refused or cancelled packages

- **Statement:** The system shall allow only the merchant to reallocate refused or cancelled packages, with physical transfer confirmed by both riders.
- **Rationale:** Goods can reach another customer safely.
- **Primary actor:** Merchant
- **Preconditions:** Package is available and in custody.
- **Expected behaviour:** Allocation changes digitally; custody changes only by confirmed handover.
- **States:** Unallocated, in custody
- **Exceptions and failures:** Physical logistics to a departed rider are undecided.
- **Acceptance criteria:** (1) Reallocation alone does not change the holder.
- **Dependencies:** PAK-002 (confirmed); HAN-002 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §11.4, 11.6, 6.4; Rulebook §10
- **Open questions:** OD-013, OD-026

#### EXC-010 Physical package return

- **Statement:** The system shall treat a package as returned only after the physical return is confirmed.
- **Rationale:** Records must show what happened.
- **Primary actor:** Merchant
- **Preconditions:** Return requested.
- **Expected behaviour:** Status stays in custody until confirmed; verified returns are needed before full closure after departure cancellation.
- **States:** In custody, returned
- **Exceptions and failures:** Who verifies and how is undecided.
- **Acceptance criteria:** (1) A requested return is not shown as returned.
- **Dependencies:** PAK-006 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.4, 6.6, 11.6; Rulebook §10
- **Open questions:** OD-025

### 6.11 NOT: Notifications

#### NOT-001 Coordinator operational notifications

- **Statement:** The system shall notify the coordinator when a merchant creates a batch, adds or removes an order, makes another important pre-collection change, or a rider cannot collect an assigned order.
- **Rationale:** These need attention.
- **Primary actor:** System
- **Preconditions:** The event occurs.
- **Expected behaviour:** Only the coordinator receives these; cannot-collect is immediate.
- **States:** Batch changes; other important changes before collection
- **Exceptions and failures:** Whether add and remove notifications still apply after collection is unclear (OD-016): the event list is unqualified, while after collection the coordinator monitors by dashboard. "Important change" is not fully defined.
- **Acceptance criteria:** (1) Each listed event notifies the coordinator. (2) Routine completions do not.
- **Dependencies:** BAT-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §7.4; Rulebook §4
- **Open questions:** OD-016, OD-041

#### NOT-002 Merchant exception notifications

- **Statement:** The system shall notify the merchant of a refusal and of a rider-reported discrepancy.
- **Rationale:** The merchant decides and corrects.
- **Primary actor:** System
- **Preconditions:** The event occurs.
- **Expected behaviour:** Merchant is notified.
- **States:** Any
- **Exceptions and failures:** Channel is undecided.
- **Acceptance criteria:** (1) Both events notify the merchant.
- **Dependencies:** COL-006 (confirmed); EXC-006 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §7.4, 9.3; Rulebook §4
- **Open questions:** OD-017, OD-041

#### NOT-003 Unreachable and response notifications

- **Statement:** The system shall notify coordinator and merchant of an unreachable delivery, SMS the customer a link, and notify the rider immediately of the customer's response with coordinator dashboard visibility only.
- **Rationale:** Each party gets what it needs.
- **Primary actor:** System
- **Preconditions:** Delivery is Unreachable or answered.
- **Expected behaviour:** Recipients as stated.
- **States:** Unreachable
- **Exceptions and failures:** SMS provider and wording undecided.
- **Acceptance criteria:** (1) No coordinator push occurs for the response.
- **Dependencies:** EXC-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §7.4, 11.4; Rulebook §4
- **Open questions:** OD-039, OD-040, OD-041

#### NOT-004 Change notifications to affected riders

- **Statement:** The system shall notify only affected riders of merchant edits and individual order cancellations, and only the previous and new rider of an assignment change.
- **Rationale:** Avoids broadcast noise.
- **Primary actor:** System
- **Preconditions:** A change affects a rider.
- **Expected behaviour:** Merchant is not told of assignment changes.
- **States:** Any
- **Exceptions and failures:** Rider notification of a whole-batch cancellation is not stated.
- **Acceptance criteria:** (1) An unaffected rider receives nothing. (2) The merchant receives nothing for a reassignment.
- **Dependencies:** COA-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §7.4, 10.3, 11.5, 11.6; Rulebook §4
- **Open questions:** OD-041

#### NOT-005 Payout notifications

- **Statement:** The system shall notify the rider concerned when a payout is recorded or corrected.
- **Rationale:** Riders verify what they were paid.
- **Primary actor:** System
- **Preconditions:** A payout is recorded or corrected.
- **Expected behaviour:** Only that rider is notified.
- **States:** Payout
- **Exceptions and failures:** Channel undecided.
- **Acceptance criteria:** (1) The affected rider only is notified.
- **Dependencies:** PAY-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.4; Rulebook §4
- **Open questions:** OD-041

### 6.12 FIN: Financial operations

#### FIN-001 Merchant-set outstanding balance

- **Statement:** The system shall use the merchant-recorded outstanding balance as the rider's expected collection.
- **Rationale:** The merchant is the source of truth.
- **Primary actor:** Merchant
- **Preconditions:** Order is recorded.
- **Expected behaviour:** Zentra does not calculate price or prior payment.
- **States:** Any
- **Exceptions and failures:** Marketplace recording method is undecided.
- **Acceptance criteria:** (1) ₦0, ₦2,000, ₦5,000 and ₦1,000,000 each show unchanged to the rider.
- **Dependencies:** ORD-004 (inferred)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12; Rulebook §11
- **Open questions:** OD-004

#### FIN-002 Distinct collection figures

- **Statement:** The system shall record the rider's reported actual customer collection and payment method, and keep it distinct from expected collection, outstanding customer balance, additional fees, money handed over by the rider and money confirmed received by Zentra.
- **Rationale:** One figure must not stand in for another.
- **Primary actor:** Rider
- **Preconditions:** Delivery involves money.
- **Expected behaviour:** The rider reports what was actually collected and how (cash or transfer). When and through what steps the product collection is captured is not specified.
- **States:** Delivering, reconciling
- **Exceptions and failures:** When and how the actual product amount is recorded is not stated (source gap). Correction process undecided.
- **Acceptance criteria:** (1) Expected ₦5,000 with reported ₦3,000 keeps both values.
- **Dependencies:** FIN-001 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.2; Rulebook §10, 11
- **Open questions:** OD-051, OD-052

#### FIN-003 Product money separate from delivery fees

- **Statement:** The system shall keep product payment separate from Zentra delivery fees, Zentra revenue and merchant settlement.
- **Rationale:** Mixing them misstates revenue.
- **Primary actor:** Coordinator
- **Preconditions:** Money is recorded.
- **Expected behaviour:** Reports separate the categories.
- **States:** Any
- **Exceptions and failures:** Settlement process is undecided.
- **Acceptance criteria:** (1) Product collections never appear as Zentra revenue.
- **Dependencies:** None
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12, 12.6; Rulebook §11
- **Open questions:** OD-043, OD-045, OD-046

#### FIN-004 Failed-delivery additional fee

- **Statement:** The system shall apply a ₦500 customer-paid fee when the rider reaches the original location and the customer is unreachable or provides another location, once per incident.
- **Rationale:** The wasted trip has a cost.
- **Primary actor:** Rider
- **Preconditions:** Rider reached the original location.
- **Expected behaviour:** No fee if the location changed before the rider travelled to the original location. A change while the rider is on the way but has not arrived is undecided (OD-030). Separate from the delivery fee.
- **States:** Unreachable, location changed
- **Exceptions and failures:** Exceptional cases are undecided.
- **Acceptance criteria:** (1) Change before the rider travels to the original location: ₦0. (2) Arrival and unreachable: ₦500. (3) Unreachable then new location: ₦500 once.
- **Dependencies:** EXC-001 (confirmed); EXC-005 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.1; Rulebook §11
- **Open questions:** OD-030, OD-032, OD-074

#### FIN-005 Recording fee payment

- **Statement:** The system shall let the rider record a received fee with delivery, amount, method (cash or transfer) and time.
- **Rationale:** Money received must be traceable.
- **Primary actor:** Rider
- **Preconditions:** Payment received.
- **Expected behaviour:** Recorded immediately and available for reconciliation.
- **States:** Fee received
- **Exceptions and failures:** A reported transfer is not proof; keep reported and confirmed distinct if the existing system supports it. Refusal to pay undecided. No new verification workflow is introduced.
- **Acceptance criteria:** (1) A recorded fee shows delivery, amount, method and time. (2) A customer's claim alone does not mark it paid.
- **Dependencies:** FIN-004 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.1; Rulebook §10, 11
- **Open questions:** OD-031, OD-032, OD-051, OD-074

#### FIN-006 Rider handover to Zentra

- **Statement:** The system shall let the coordinator record and confirm money each rider hands over, by cash or transfer, separately from customer collection records.
- **Rationale:** Collected money is not yet received money.
- **Primary actor:** Coordinator
- **Preconditions:** Rider holds money.
- **Expected behaviour:** Recorded and confirmed amounts are distinct from collections. Money handed over and money confirmed received are separate figures.
- **States:** Handover pending, confirmed
- **Exceptions and failures:** Unconfirmed transfer and excess handling are undecided. Inclusion of the ₦500 fee is not stated (source gap).
- **Acceptance criteria:** (1) A collection record alone does not show money as received by Zentra.
- **Dependencies:** FIN-002 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.3; Rulebook §10, 11
- **Open questions:** OD-050, OD-051, OD-052

#### FIN-007 Handover discrepancies

- **Statement:** The system shall record differences between expected and actual handover and shall not turn a shortfall into a deduction without coordinator review establishing responsibility.
- **Rationale:** Shortfalls may not be the rider's fault.
- **Primary actor:** Coordinator
- **Preconditions:** A difference exists.
- **Expected behaviour:** Coordinator reviews then may approve a deduction.
- **States:** Under review
- **Exceptions and failures:** Refusal or nonpayment alone is not negligence.
- **Acceptance criteria:** (1) A shortfall changes no payout until approval.
- **Dependencies:** FIN-006 (confirmed); PAY-005 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.3; Rulebook §11
- **Open questions:** OD-049, OD-050

#### FIN-008 Merchant fees and payments

- **Statement:** The system shall record, per batch, delivery fees charged, cancellation and return charges, amounts paid to Zentra, outstanding balance and payment history and status.
- **Rationale:** The merchant must know what she owes.
- **Primary actor:** Coordinator
- **Preconditions:** Fees are charged or paid.
- **Expected behaviour:** Figures stay separate from product collections.
- **States:** Charged, part paid, paid
- **Exceptions and failures:** Pricing, payment method, offset and recording actor are undecided; recording by coordinator is inferred.
- **Acceptance criteria:** (1) Charged less paid is shown as outstanding without including product money.
- **Dependencies:** FIN-003 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.6; Rulebook §11
- **Open questions:** OD-018, OD-042, OD-043, OD-044, OD-046

#### FIN-009 Operational expenses

- **Statement:** The system shall allow approved operational expenses to be recorded against a batch.
- **Rationale:** Profitability needs costs.
- **Primary actor:** Coordinator
- **Preconditions:** An expense is approved.
- **Expected behaviour:** Recorded against the batch, for example transport or fuel.
- **States:** Recorded
- **Exceptions and failures:** Approval, categories and shared costs are undecided.
- **Acceptance criteria:** (1) A recorded expense appears on its batch.
- **Dependencies:** None
- **Classification:** B, Valuable
- **Source:** Discovery §12.8; Rulebook §11
- **Open questions:** OD-056, OD-057, OD-058

#### FIN-010 Batch profit or loss

- **Statement:** The system shall calculate batch profit or loss from recorded revenue and expenses.
- **Rationale:** The business needs to know results.
- **Primary actor:** Coordinator
- **Preconditions:** Revenue and expenses recorded.
- **Expected behaviour:** Shown to permitted coordinators only.
- **States:** Any
- **Exceptions and failures:** Calculation rules are undecided.
- **Acceptance criteria:** (1) The result is shown to a permitted coordinator and not to merchants.
- **Dependencies:** FIN-009 (confirmed); SEC-003 (confirmed)
- **Classification:** B, Valuable
- **Source:** Discovery §12.7, 12.8; Rulebook §11
- **Open questions:** OD-059

#### FIN-011 Merchant-facing completion

- **Statement:** The system shall show the merchant a batch as Completed once its delivery operations are completed, and outstanding rider payouts shall not prevent this.
- **Rationale:** Payouts are internal.
- **Primary actor:** System
- **Preconditions:** Delivery operations are completed.
- **Expected behaviour:** Merchant sees Completed.
- **States:** Completed
- **Exceptions and failures:** Whether unreachable or refused deliveries permit Completed is undecided (OD-067). The effect of reallocated, cancelled or otherwise unresolved orders is not stated. This requirement defines no terminal state.
- **Acceptance criteria:** (1) A batch whose orders are all Delivered and whose riders are unpaid shows Completed to the merchant.
- **Dependencies:** DLV-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.9; Rulebook §10
- **Open questions:** OD-027, OD-067

#### FIN-012 Financial closure blocked by unresolved collections

- **Statement:** The system shall not allow internal financial closure while customer collection obligations are outstanding and unresolved.
- **Rationale:** Money must be accounted for.
- **Primary actor:** Unresolved: closing authority (OD-065)
- **Preconditions:** Financial closure is attempted by whoever is authorised; that authority is undecided.
- **Expected behaviour:** Closure is blocked.
- **States:** Open financially
- **Exceptions and failures:** What resolves an obligation, whether unpaid merchant fees or rider payouts block closure, who may close and whether a batch can be reopened are undecided.
- **Acceptance criteria:** (1) Closure is refused with an unresolved collection.
- **Dependencies:** FIN-002 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.9; Rulebook §11, 12
- **Open questions:** OD-061, OD-062, OD-063, OD-064, OD-065, OD-066

#### FIN-013 Final reconciliation screen

- **Statement:** The system shall give the coordinator a final reconciliation screen showing outstanding financial obligations, including rider payouts.
- **Rationale:** The closer must see what remains.
- **Primary actor:** Coordinator
- **Preconditions:** Batch is completing.
- **Expected behaviour:** Obligations are listed.
- **States:** Reconciling
- **Exceptions and failures:** Whether payouts block closure is undecided. Having this screen does not give the coordinator closing authority (OD-065).
- **Acceptance criteria:** (1) Unpaid payouts and collections are visible before closure.
- **Dependencies:** FIN-012 (confirmed); PAY-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.9; Rulebook §9, 11
- **Open questions:** OD-063, OD-064

#### FIN-014 Verified returns before full closure

- **Statement:** The system shall require physical returns to be verified before a batch cancelled after departure is fully closed.
- **Rationale:** Goods must be accounted for.
- **Primary actor:** Coordinator (reconciliation); closing authority unresolved (OD-065)
- **Preconditions:** Cancelled after departure.
- **Expected behaviour:** Full closure waits for verification.
- **States:** Returns pending
- **Exceptions and failures:** Verification method undecided.
- **Acceptance criteria:** (1) Full closure is refused with an unverified return.
- **Dependencies:** EXC-010 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §6.6; Rulebook §10
- **Open questions:** OD-025, OD-065

#### FIN-015 Batch collection totals

- **Statement:** The system shall show the coordinator combined collection totals across a batch and each rider's individual figures, and show each rider only their own.
- **Rationale:** Reconciliation needs both levels without exposing riders to each other.
- **Primary actor:** Coordinator
- **Preconditions:** Riders have collection records.
- **Expected behaviour:** Totals and per-rider figures are available to the coordinator.
- **States:** Delivering, reconciling
- **Exceptions and failures:** Totals do not show that money was handed over or confirmed.
- **Acceptance criteria:** (1) Combined total matches the individual rider figures. (2) A rider sees no other rider's figures.
- **Dependencies:** FIN-002 (confirmed); SEC-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.2; Rulebook §11
- **Open questions:** None

### 6.13 PAY: Rider payouts

#### PAY-001 Rider earnings and balance

- **Statement:** The system shall show for each rider total delivery earnings, approved deductions, net payout, payments made, outstanding balance and history.
- **Rationale:** Both sides need one record.
- **Primary actor:** Coordinator
- **Preconditions:** Earnings exist.
- **Expected behaviour:** Coordinator sees every rider; a rider sees only own.
- **States:** Payout pending, paid
- **Exceptions and failures:** Earnings calculation and due dates are undecided.
- **Acceptance criteria:** (1) A rider cannot see another rider's figures.
- **Dependencies:** SEC-002 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.4; Rulebook §11
- **Open questions:** OD-047, OD-048

#### PAY-002 Full and partial payouts

- **Statement:** The system shall let the coordinator record full or partial payouts with amount, method, date and time.
- **Rationale:** Payment may come in parts.
- **Primary actor:** Coordinator
- **Preconditions:** Balance is outstanding.
- **Expected behaviour:** Balance reduces by the recorded amount; rider notified.
- **States:** Partly paid, paid
- **Exceptions and failures:** Payment methods list is not stated.
- **Acceptance criteria:** (1) A partial payout leaves the remainder outstanding.
- **Dependencies:** PAY-001 (confirmed)
- **Classification:** A, Necessary
- **Source:** Discovery §12.4; Rulebook §11
- **Open questions:** OD-048

#### PAY-003 Corrections and reversals

- **Statement:** The system shall let the coordinator correct or reverse payout records while keeping the original, previous and corrected values, user, time and reason.
- **Rationale:** Mistakes must be fixed without erasing history.
- **Primary actor:** Coordinator
- **Preconditions:** A record is wrong.
- **Expected behaviour:** Balance updates appropriately; rider notified.
- **States:** Corrected, reversed
- **Exceptions and failures:** Collection and handover corrections are undecided.
- **Acceptance criteria:** (1) A reversal restores the outstanding amount and keeps the original record.
- **Dependencies:** PAY-002 (confirmed); AUD-003 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.4; Rulebook §10, 11
- **Open questions:** OD-052

#### PAY-004 Payment-not-received reports

- **Statement:** The system shall let a rider report a recorded payout they did not receive.
- **Rationale:** Recorded is not received.
- **Primary actor:** Rider
- **Preconditions:** A payout is recorded.
- **Expected behaviour:** Report is captured against the payment.
- **States:** Reported
- **Exceptions and failures:** Handling and notified party are undecided.
- **Acceptance criteria:** (1) The report is linked to the payment and does not erase it.
- **Dependencies:** PAY-002 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.4; Rulebook §10
- **Open questions:** OD-055

#### PAY-005 Disputed deductions

- **Statement:** The system shall let riders dispute deductions, keep disputed amounts separate and not deduct them before review, preserving outcome and history.
- **Rationale:** Fairness and traceability.
- **Primary actor:** Rider
- **Preconditions:** A deduction is proposed or recorded.
- **Expected behaviour:** Disputed amount is excluded from confirmed deductions until reviewed.
- **States:** Disputed, reviewed
- **Exceptions and failures:** Reviewer, steps and time limits are undecided.
- **Acceptance criteria:** (1) A disputed amount is not subtracted from net payout before review.
- **Dependencies:** FIN-007 (confirmed)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.5; Rulebook §11
- **Open questions:** OD-053, OD-054

### 6.14 REP: Reporting and exports

#### REP-001 Merchant completed-batch report

- **Statement:** The system shall let the merchant export reports of completed batches with relevant delivery and financial information.
- **Rationale:** The merchant keeps records.
- **Primary actor:** Merchant
- **Preconditions:** Batch Completed.
- **Expected behaviour:** Report excludes Zentra profitability and rider payouts.
- **States:** Completed
- **Exceptions and failures:** Contents and format undecided.
- **Acceptance criteria:** (1) The export contains no profit or payout data.
- **Dependencies:** FIN-011 (confirmed); SEC-001 (confirmed)
- **Classification:** B, Valuable
- **Source:** Discovery §12.6; Rulebook §9
- **Open questions:** OD-060

#### REP-002 Coordinator batch financial report

- **Statement:** The system shall let a permitted coordinator export complete batch financial reports in PDF and Excel.
- **Rationale:** Reconciliation needs records.
- **Primary actor:** Coordinator
- **Preconditions:** Batch data exists.
- **Expected behaviour:** Export in either format.
- **States:** Any
- **Exceptions and failures:** Exact layout undecided.
- **Acceptance criteria:** (1) Both PDF and Excel exports are produced.
- **Dependencies:** FIN-010 (confirmed); SEC-003 (confirmed)
- **Classification:** B, Valuable
- **Source:** Discovery §12.7; Rulebook §9
- **Open questions:** OD-069

#### REP-003 Multi-batch financial summaries

- **Statement:** The system shall let a permitted coordinator view financial summaries across batches.
- **Rationale:** Trends span batches.
- **Primary actor:** Coordinator
- **Preconditions:** Several batches exist.
- **Expected behaviour:** Summary is shown.
- **States:** Any
- **Exceptions and failures:** Measures and periods are not specified.
- **Acceptance criteria:** (1) A summary covers more than one batch.
- **Dependencies:** REP-002 (confirmed)
- **Classification:** B, Valuable (provisional)
- **Source:** Discovery §12.7; Rulebook §16
- **Open questions:** OD-059

### 6.15 SEC: Access control and data visibility

#### SEC-001 Merchant data visibility

- **Statement:** The system shall limit the merchant to her own orders and batch information and withhold live GPS, internal payout reconciliation and Zentra profitability.
- **Rationale:** Internal data is not the merchant's.
- **Primary actor:** System
- **Preconditions:** Merchant is signed in.
- **Expected behaviour:** Only permitted data is returned.
- **States:** Any
- **Exceptions and failures:** Own-data isolation is inferred.
- **Acceptance criteria:** (1) No request by a merchant returns profitability or rider payouts.
- **Dependencies:** Backend enforcement (inferred)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §11.2, 12.6; Rulebook §11
- **Open questions:** OD-036

#### SEC-002 Rider data visibility

- **Statement:** The system shall limit riders to assigned deliveries, plus package information needed for a formal handover, and their own financial records, with no product prices.
- **Rationale:** Least information needed.
- **Primary actor:** System
- **Preconditions:** Rider is signed in.
- **Expected behaviour:** Other riders' data and prices are withheld.
- **States:** Any
- **Exceptions and failures:** Location data beyond addresses undecided.
- **Acceptance criteria:** (1) A rider cannot open another rider's delivery or see a product price.
- **Dependencies:** Backend enforcement (inferred)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §8.1, 12.4; Rulebook §11
- **Open questions:** OD-037

#### SEC-003 Coordinator role-based financial access

- **Statement:** The system shall grant complete batch financial information to users holding the coordinator role permission, not to a named person.
- **Rationale:** Continuity when staff change.
- **Primary actor:** Coordinator
- **Preconditions:** User holds the permission.
- **Expected behaviour:** Access covers collections, handovers, discrepancies, rider earnings, deductions and payouts, revenue, fees, expenses, profit or loss and outstanding obligations. A replacement with the same permission has the same access.
- **States:** Any
- **Exceptions and failures:** How roles are built is undecided.
- **Acceptance criteria:** (1) A second permitted coordinator sees the same data. (2) An unpermitted user does not.
- **Dependencies:** Role design (undecided)
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.7; Rulebook §11
- **Open questions:** OD-036

#### SEC-004 Customer data isolation

- **Statement:** The system shall expose to a customer only information about that customer's own delivery (inferred).
- **Rationale:** Protects other customers' data.
- **Primary actor:** System
- **Preconditions:** A customer uses tracking or a link.
- **Expected behaviour:** Other deliveries are not reachable.
- **States:** Any
- **Exceptions and failures:** Link security design is not decided.
- **Acceptance criteria:** (1) A link or account never shows another customer's delivery.
- **Dependencies:** None
- **Classification:** E, Critical safeguard (provisional)
- **Source:** Discovery §11.3, 11.4; Rulebook §11
- **Open questions:** OD-034

### 6.16 AUD: Auditability and history

#### AUD-001 Order, batch and allocation history

- **Statement:** The system shall keep history of order edits, batch membership changes, replacements, package allocation and assignment changes, with original values.
- **Rationale:** Accountability.
- **Primary actor:** System
- **Preconditions:** A change occurs.
- **Expected behaviour:** Previous values stay readable with time and actor (actor and time inferred for non-financial changes).
- **States:** Any
- **Exceptions and failures:** Retention period not stated.
- **Acceptance criteria:** (1) Each listed change leaves the earlier value retrievable.
- **Dependencies:** None
- **Classification:** E, Critical safeguard
- **Source:** Discovery §11.5, 6.3; Rulebook §10
- **Open questions:** OD-068

#### AUD-002 Operational event history

- **Statement:** The system shall keep timestamped collection, handover, delivery, exception and fee events that merchants cannot rewrite.
- **Rationale:** The record must reflect what happened.
- **Primary actor:** System
- **Preconditions:** An event occurs.
- **Expected behaviour:** Event is preserved.
- **States:** Any
- **Exceptions and failures:** Correction of rider events is not specified.
- **Acceptance criteria:** (1) A merchant edit leaves rider events unchanged.
- **Dependencies:** None
- **Classification:** E, Critical safeguard
- **Source:** Discovery §11.2, 11.5; Rulebook §10
- **Open questions:** OD-052

#### AUD-003 Financial history

- **Statement:** The system shall keep permanent history of financial transactions, corrections, reversals, deductions, handovers and payout decisions and never silently overwrite it.
- **Rationale:** Financial integrity.
- **Primary actor:** System
- **Preconditions:** A financial record changes.
- **Expected behaviour:** History is appended.
- **States:** Any
- **Exceptions and failures:** None stated.
- **Acceptance criteria:** (1) No change removes the earlier record.
- **Dependencies:** None
- **Classification:** E, Critical safeguard
- **Source:** Discovery §12.10; Rulebook §10, 11
- **Open questions:** None

## 7. Operational State Requirements

The discovery establishes events and distinctions, not a complete state machine. Full lifecycle states are unresolved (OD-001). Labels below are descriptive, not state names.

| # | Starting condition | Trigger | Actor | Result | Notifications | Physical implication | Restrictions | Unresolved |
|---|---|---|---|---|---|---|---|---|
| T1 | Order entered or submitted | Add or submit order | Merchant or customer | Order recorded, not Ready | None stated | No package movement | Readiness is separate | OD-001 |
| T2 | Order recorded | Mark Ready | Merchant | Ready | None stated | Declares package prepared | One order at a time | OD-001 |
| T3 | Orders available | Create batch | Merchant | Batch open | Coordinator | Nothing collected | Merchant only | OD-005 |
| T4 | Orders proposed for riders | Confirm or change allocation | Coordinator | Riders assigned | Initial assignment: none stated (no previous rider). Change to an existing assignment: previous and new rider | Custody unchanged | Coordinator decides | OD-072 |
| T5 | Rider at merchant, package verified | Mark collected or Collect All | Rider | Collected, in rider custody | None stated | Possession starts | Collect All needs confirmation | OD-019 |
| T6 | Assigned order cannot be collected | Record reason | Rider | Not collected | Coordinator, immediately | Package not received | Reason required | OD-017 |
| T7 | Sender holds package | Sender and receiver confirm | Both riders | Custody with receiver | None stated | Physical transfer | Both confirmations | OD-022 |
| T8 | Available packages collected | Start Delivery | Rider | Departed; five-minute window runs | None stated | Rider travels | No coordinator approval | OD-010, OD-014 |
| T9 | Window running | Five minutes elapse | System | Collection closed; the system enforces the timer. The rider holds closing authority; the precise rider action is not defined | None stated | None | No ordinary additions; remove and replace remain | OD-009, OD-012 |
| T10 | Order in batch | Replace with Ready order | Merchant | Digital replacement; rider instructions updated | Affected rider(s); coordinator before collection | Allocates, hands over and transfers nothing | Ready and compatible; allowed after closure | OD-007, OD-013, OD-073 |
| T11a | Order in batch | Remove from batch | Merchant | Order no longer in the active batch; not cancelled by removal | Affected rider informed; coordinator (see OD-016) | Package stays with rider if collected; no return implied | Permitted before and after closure | OD-007, OD-008, OD-016 |
| T11b | Order exists, including in active delivery | Cancel individual order | Merchant | Order cancelled; its package allocation unallocated | Affected rider | Package stays in rider custody; no return implied | Batch is not cancelled | OD-007, OD-008, OD-020 |
| T12 | Delivering | Mark Delivered | Rider | Delivered with timestamp | SMS to customer | Customer receives package | No proof required | OD-001 |
| T13 | Delivering | Mark Unreachable | Rider | Awaiting customer | Coordinator, merchant; SMS link to customer | Rider keeps package | No automatic expiry | OD-027 |
| T14 | Awaiting customer | Customer responds; rider uses Redeliver | Customer, rider | Redelivery in schedule | Rider; dashboard for coordinator | Rider revisits | No Accept or Cancel | OD-028, OD-029 |
| T15 | Delivering | Record refusal | Rider | Awaiting merchant decision | Merchant | Rider keeps package | Merchant decides | OD-026 |
| T16 | Package to go back | Confirmed handover or verified return | Not fully stated | Returned | None stated | Physical return | Instruction alone is not return | OD-025 |
| T17 | Delivery operations completed (not fully defined) | Completion | System | Completed to merchant | None stated | None | Payouts do not prevent it; no outcome is assumed to qualify beyond the source | OD-027, OD-067 |
| T18 | Completed operationally | Financial closure | Unresolved (OD-065) | Financially closed | None stated | Returns verified where required | Unresolved collections block | OD-061 to OD-066 |

### 7.1 Removal and cancellation

| Aspect | Removing an order from a batch | Cancelling an individual order |
|---|---|---|
| Order validity | Removal does not cancel it | Cancelled |
| Batch membership | Removed from the batch | Not stated (OD-008); the batch itself continues |
| Package allocation | Effect not stated (OD-007, OD-008) | Becomes unallocated |
| Physical possession | Unchanged; rider keeps a collected package | Unchanged; package stays with rider |
| Return or handover | Not implied; needs separate confirmation | Not implied; merchant may reallocate or request return |

### 7.2 Delivery outcomes and completion

| Outcome | Confirmed | Effect on merchant-facing Completed |
|---|---|---|
| Successful delivery | Rider marks Delivered; timestamp and customer SMS | That order has been delivered; the full completion condition is not defined |
| Customer unreachable | SMS link; no automatic expiry or return; merchant decides if no response by the end of the other deliveries | Undecided (OD-067) |
| Customer refusal | Merchant decides; rider keeps custody | Undecided (OD-067) |
| Merchant-directed reallocation | Allocation changes; custody changes only by confirmed handover | Not stated |
| Other unresolved outcomes | Handling undecided (OD-027) | Not stated |

### 7.3 Departure and collection closure

| Element | Confirmed | Unresolved |
|---|---|---|
| Rider's authority over closure | The rider, not the merchant, has it | The rider's precise closing action |
| Start Delivery | Rider action that starts the window | Exceptional cases (OD-010) |
| Departure confirmation and timestamp | Start Delivery is both; no separate Departed action | Per rider or per batch (OD-014) |
| Modification window | Five minutes after departure | Technical enforcement (OD-009) |
| Closure on expiry | Enforced by the system; no ordinary additions; remove and replace remain | Exceptional additions and quantity edits (OD-011, OD-012) |
| Exceptional cases | None defined; no manual override is approved | OD-010 |

### 7.4 Layers of a replacement

| Layer | Who or what changes it | Result of a digital replacement |
|---|---|---|
| Order in the digital batch | Merchant (BAT-006) | Changes |
| Rider's delivery instructions | System (BAT-007) | Updated |
| Customer and collection information | System (BAT-007) | Updated |
| Physical package allocation | Merchant (PAK-002) | Not created or changed by implication |
| Physical handover to a rider | Confirmed collection or handover (COL-002, HAN-002) | Does not occur |

How package quantities are determined (OD-073), how packages are reconciled (OD-007) and how a package reaches a departed rider (OD-013) are unresolved.

**Distinctions that must hold:** creation is not readiness; batch creation is not collection; assignment is not custody; collection is not Start Delivery; Start Delivery is not collection closure; removal is not package return; order replacement is not package reallocation; delivery completion is not financial closure.

## 8. Permission and Visibility Matrix

V = confirmed visible, X = confirmed not visible, — = not applicable, U = undecided. Merchant entries cover her own data, rider entries assigned or own data, and customer entries their own delivery. This is not a permission or RLS design. "V with permission" means the coordinator role permission of SEC-003; wherever a financial requirement names the coordinator as actor or viewer, that permission applies.

| Information | Merchant | Coordinator | Rider | Marketplace customer | External customer |
|---|---|---|---|---|---|
| Orders | V | V | V assigned | U | U |
| Customer name and phone | V | V | V assigned | — | — |
| Delivery addresses | V | V | V assigned | V on unreachable link | V on unreachable link |
| Product information | V | V | V, no prices | U | U |
| Individual product prices | V | U | X | U | U |
| Package allocation | V | U | V type and quantity, assigned | U | U |
| Batch membership | V | V | U | U | U |
| Rider assignments | V | V | V own; others X except handover | U | U |
| Delivery history | V | V dashboard | U | U | U |
| Customer collections | V | V with permission | V own | U | U |
| Rider handovers | U | V with permission | V own collection figures; handover record U | — | — |
| Rider payouts | X | V with permission | V own; others X | — | — |
| Merchant fees | V | V with permission | U | U | U |
| Zentra profitability | X | V with permission | U | — | — |
| Live GPS location | X | U | — | U | U |

## 9. Notification Matrix

Notifications are event-based and are not broadcast (Discovery §7.4). Three forms are kept apart: a push or other actionable notification, dashboard visibility and customer SMS. Except for customer SMS, the channel is undecided (OD-041). "Response" is included only where the discovery describes it.

| Event | Recipient | Channel | Response described | Dashboard only enough? | Requirement |
|---|---|---|---|---|---|
| Merchant creates batch | Coordinator | Undecided | Coordinator plans dispatch | No | NOT-001 |
| Order added to batch | Coordinator | Undecided | Not stated | No (after collection: OD-016) | NOT-001 |
| Order removed from batch | Coordinator | Undecided | Not stated | No (after collection: OD-016) | NOT-001 |
| Other important pre-collection change | Coordinator | Undecided | Not stated | No | NOT-001 |
| Rider cannot collect | Coordinator, immediately | Undecided | Not stated | No | COL-004 |
| Batch cancelled after departure | Coordinator | Undecided | Handle reconciliation | No | BAT-010 |
| Customer unreachable | Coordinator and merchant | Undecided | Merchant decides if there is no response | No | NOT-003 |
| Unreachable link | Customer | SMS | Confirm or update location | Not applicable | NOT-003 |
| Customer responds to link | Rider, immediately | Undecided | Rider chooses when to redeliver | Coordinator: yes, no push | NOT-003 |
| Customer refuses | Merchant, immediately | Undecided | Merchant decides | No | NOT-002 |
| Discrepancy reported | Merchant | Undecided | Merchant clarifies or corrects | Coordinator: yes | NOT-002 |
| Merchant edits order or allocation in active delivery | Affected rider(s) | Undecided | Rider follows updated instructions | Coordinator: yes | NOT-004 |
| Individual order cancelled | Affected rider | Undecided | Rider keeps custody | Not stated | NOT-004 |
| Initial rider assignment | Not stated | Undecided | Not stated | Not stated | COA-002 |
| Rider assignment changed | Previous and new rider; never the merchant | Undecided | Not stated | Coordinator: yes | NOT-004 |
| Customer changes location | Nobody; recorded only | None | Rider handles it | Record only | EXC-005 |
| Order removed from active delivery | Affected rider (informed) | Undecided | Rider keeps a collected package | Not stated | BAT-008 |
| Order marked Delivered | Customer | SMS | None | Coordinator: yes, no routine push | DLV-003 |
| Payout recorded or corrected | Rider concerned | Undecided | Rider may report non-receipt | No | NOT-005 |

**Explicit gap:** rider notification of a whole-batch cancellation is not stated, and none is defined here.

## 10. Financial Data and Reconciliation Requirements

| Figure | Business meaning | Recorded by | Visible to |
|---|---|---|---|
| Outstanding product balance | Amount the merchant says is still owed for products | Merchant | Merchant, assigned rider, coordinator |
| Expected customer collection | What the rider is instructed to collect | Follows the merchant balance | Merchant, assigned rider, coordinator |
| Reported actual collection | What the rider says was collected, with payment method | Rider; capture timing and workflow undecided | Merchant, rider (own), coordinator |
| Outstanding customer balance | Customer money still unresolved | Method undecided | Merchant, coordinator |
| Cash and transfer collections | Method by which money was received | Rider | Rider (own), coordinator |
| Failed-delivery additional fee | ₦500 in the confirmed cases | Rider records payment | Merchant, rider, coordinator |
| Rider handover to Zentra | Money a rider passes to Zentra | Coordinator | Coordinator; rider view U |
| Confirmed money received | Money the coordinator has confirmed | Coordinator | Coordinator |
| Collection discrepancy | Difference between expected and actual handover | Coordinator review | Coordinator |
| Merchant delivery fees | Fees charged per batch | Method undecided | Merchant, coordinator |
| Merchant payments to Zentra | What the merchant has paid | Method undecided | Merchant, coordinator |
| Operational expenses | Approved batch costs | Approval undecided | Coordinator |
| Zentra revenue | Delivery revenue and fees to Zentra | Calculation undecided | Coordinator |
| Batch profit or loss | From recorded revenue and expenses | Calculated | Permitted coordinator |

### Supported relationships

- Expected customer collection equals the merchant-recorded outstanding balance for the product.
- Outstanding payout balance reflects net payout less payments made; a reversal restores the reversed amount.
- Outstanding delivery-fee balance reflects charges and amounts paid. Offsets are undecided (OD-046).
- A disputed amount is excluded from approved deductions until reviewed.

Expected collection, reported actual collection, money handed over by the rider and money confirmed received by Zentra are four separate figures and are never equated. The ₦500 additional fee is kept separate; no approved rule folds it into another figure.

No formula is defined for profit, rider earnings, merchant settlement or total outstanding obligations. Collected money, handed-over money and confirmed money are never interchangeable. Whether the ₦500 fee is part of the rider handover is not stated.

## 11. Reporting Requirements

| Report | Audience | Content | Format | Undecided |
|---|---|---|---|---|
| Completed-batch report | Merchant | Relevant delivery and financial information; no Zentra profit or rider payouts | Not specified | Contents and format (OD-060) |
| Batch financial report | Permitted coordinator | Complete batch financial information | PDF and Excel | Layout |
| Multi-batch summary | Permitted coordinator | Financial summaries across batches | Not specified | Measures, periods, export |

## 12. Non-Functional Requirements

These carry their own IDs and are not counted among the functional requirements. No performance, uptime or service-level targets are set.

| ID | Requirement | Basis | Status |
|---|---|---|---|
| NFR-01 | Records shall not show success where the real operation failed or has not happened. | Rulebook §10; Discovery §14 | Supported |
| NFR-02 | Financial and operational history shall be preserved. | Discovery §12.10; Rulebook §10 | Supported |
| NFR-03 | The digital replacement and batch-membership change shall be atomic: never both orders in the batch and neither lost. This implies no physical package movement. | Discovery §6.3 | Supported |
| NFR-04 | Sensitive and financial rules shall be enforced in the backend, not only in the interface. | Rulebook §11 | Inferred |
| NFR-05 | Duplicate submissions of collection, payment and payout actions shall not create duplicate records. | Rulebook §11, §12 | Inferred |
| NFR-06 | The application shall not report an action as successful before the required persistence is confirmed, and recovery or retry shall not silently create duplicate effects. No offline-first design or local queue is implied. | Rulebook §10, §12 | Inferred |
| NFR-07 | Screens shall make the next action obvious and avoid needless administrative steps for riders and merchants. | Rulebook §9; Discovery §13 | Supported |
| NFR-08 | Existing catalog, workflows and infrastructure shall be reused where suitable, without duplicate implementations. | Rulebook §5; Discovery §15 | Supported |
| NFR-09 | Migration and backward compatibility with existing data and workflows are obligations for later technical design, not behaviour defined at this stage. | Rulebook §13; Discovery §18 | Later design obligation |

## 13. Acceptance Scenarios

### AT-01 Multiple products in one order

- **Requirements:** ORD-006
- **Given:** Products A, B and C exist
- **When:** One order records A x 2, B x 1, C x 3
- **Then (confirmed):** Three product lines keep those quantities
- **Unresolved:** Number and type of packages (OD-073)

### AT-02 Partial order readiness

- **Requirements:** ORD-007
- **Given:** 20 recorded orders, 12 prepared
- **When:** Merchant marks the 12 Ready
- **Then (confirmed):** 12 are Ready and 8 remain recorded
- **Unresolved:** Lifecycle state names (OD-001)

### AT-03 Batch creation

- **Requirements:** BAT-001, NOT-001
- **Given:** 30 orders, 12 Ready for collection
- **When:** Merchant selects the 12 and creates a batch, later another
- **Then (confirmed):** Batch 1 holds only those 12; coordinator is notified; a second batch can follow
- **Unresolved:** Batch limits (OD-005)

### AT-04 Replacement after closure

- **Requirements:** BAT-006, BAT-007, PAK-007
- **Given:** A closed batch holds Order A (recorded package: 1 of Type X; ₦4,000). Order B is Ready (recorded package: 1 of Type X; ₦0). Package counts are recorded separately from product quantities
- **When:** Merchant replaces A with B
- **Then (confirmed):** B is in the batch and A is back in the order list; the rider sees B's details and ₦0; no package allocation, handover or custody change results from the replacement
- **Unresolved:** How package counts are determined (OD-073); package reconciliation and how a package reaches a departed rider (OD-007, OD-013)

### AT-05 Package reallocation

- **Requirements:** PAK-001, PAK-002, PAK-004
- **Given:** An unallocated medium package exists
- **When:** Merchant allocates it to an order needing medium
- **Then (confirmed):** Allocation succeeds; a large-package requirement is refused; rider and coordinator cannot do it
- **Unresolved:** Package types and counts (OD-002, OD-073)

### AT-06 Reserve packages

- **Requirements:** PAK-005, COL-001
- **Given:** Merchant hands the rider two extra packages
- **When:** They are recorded and verified
- **Then (confirmed):** Both show unallocated and in rider custody until assigned
- **Unresolved:** Return handling (OD-025)

### AT-07 Partial collection

- **Requirements:** COL-002, COL-004, COL-005
- **Given:** Three assigned orders, one not ready
- **When:** Rider collects two and records Package not ready for one
- **Then (confirmed):** Coordinator is notified at once; rider can start delivery without approval
- **Unresolved:** Effect on the third order and fees (OD-014, OD-019)

### AT-08 Collect All

- **Requirements:** COL-003
- **Given:** All assigned packages verified
- **When:** Rider chooses Collect All and confirms the dialogue
- **Then (confirmed):** All are marked collected; declining marks none
- **Unresolved:** None

### AT-09 Collection discrepancy

- **Requirements:** COL-006, NOT-002
- **Given:** A package type differs from the order
- **When:** Rider reports it
- **Then (confirmed):** Merchant is notified and is responsible for correction
- **Unresolved:** Resolution and dual notification (OD-017, OD-023, OD-024)

### AT-10 Two-sided rider handover

- **Requirements:** HAN-001, HAN-002
- **Given:** Rider A holds a package assigned to B
- **When:** A confirms handover and B independently confirms receipt
- **Then (confirmed):** Custody moves to B only after both
- **Unresolved:** Disagreement (OD-022)

### AT-11 Rider assignment change

- **Requirements:** COA-003, NOT-004
- **Given:** A confirmed distribution exists
- **When:** Coordinator moves an order from A to B
- **Then (confirmed):** A and B are notified; merchant is not; custody is unchanged
- **Unresolved:** None for notification

### AT-12 Unreachable customer

- **Requirements:** EXC-001, EXC-002, EXC-003, NOT-003
- **Given:** Rider cannot reach the customer
- **When:** Rider marks Unreachable; customer later gives a new location
- **Then (confirmed):** Coordinator and merchant notified; SMS link sent; rider notified of response and may Redeliver; no coordinator push
- **Unresolved:** Late responses (OD-028, OD-029)

### AT-13 Customer location change

- **Requirements:** EXC-005, FIN-004
- **Given:** Rider is handling a delivery
- **When:** Customer gives a new location and rider records it
- **Then (confirmed):** Event stored with no notification. If the location changed before the rider travelled to the original location, no ₦500 fee applies; if the rider had reached it, one ₦500 fee applies per incident (FIN-004). A change while the rider is on the way is undecided (OD-030). This fee is separate from cancellation, return and delivery fees
- **Unresolved:** Exceptional fee cases (OD-030)

### AT-14 Customer refusal

- **Requirements:** EXC-006, EXC-009, NOT-002
- **Given:** Customer refuses
- **When:** Rider notifies merchant and waits
- **Then (confirmed):** Package stays in custody; only merchant reallocates
- **Unresolved:** Coordinator awareness (OD-026)

### AT-15 Merchant editing after collection

- **Requirements:** EXC-007, NOT-004
- **Given:** A collected order is being delivered
- **When:** Merchant changes the phone number and address
- **Then (confirmed):** Rider sees new values and is notified; old values remain; custody unchanged
- **Unresolved:** Quantity increases after closure (OD-012)

### AT-16 Individual order cancellation

- **Requirements:** EXC-008, PAK-006, NOT-004
- **Given:** An order is collected
- **When:** Merchant cancels it
- **Then (confirmed):** Package becomes unallocated and stays with the rider; rider is notified; batch continues; no return is shown
- **Unresolved:** Batch membership after cancellation (OD-008); fee (OD-020)

### AT-17 Failed-delivery additional fee

- **Requirements:** FIN-004, FIN-005
- **Given:** Rider reaches the original address
- **When:** Customer is unreachable, later gives a new location and pays by transfer
- **Then (confirmed):** One ₦500 fee; transfer recorded against the delivery, not assumed confirmed
- **Unresolved:** Refusal to pay (OD-031)

### AT-18 Customer collection reconciliation

- **Requirements:** FIN-001, FIN-002
- **Given:** Expected collection is ₦5,000
- **When:** Rider reports ₦3,000
- **Then (confirmed):** Both figures are kept; difference remains visible
- **Unresolved:** Resolution of the balance (OD-061)

### AT-19 Rider money handover

- **Requirements:** FIN-006, FIN-007
- **Given:** Rider reports collections
- **When:** Coordinator confirms less money than expected
- **Then (confirmed):** Difference recorded; no deduction without review
- **Unresolved:** Shortfall without rider fault (OD-049)

### AT-20 Disputed deductions

- **Requirements:** PAY-005
- **Given:** A deduction is proposed
- **When:** Rider disputes it
- **Then (confirmed):** It is not deducted before review; history kept
- **Unresolved:** Reviewer and time limits (OD-053, OD-054)

### AT-21 Partial rider payout

- **Requirements:** PAY-002, NOT-005
- **Given:** A rider has an outstanding balance
- **When:** Coordinator records part payment
- **Then (confirmed):** Balance reduces by that part; rider notified
- **Unresolved:** Payment due date (OD-048)

### AT-22 Payout reversal

- **Requirements:** PAY-003, AUD-003
- **Given:** A payout was recorded by mistake
- **When:** Coordinator reverses it with a reason
- **Then (confirmed):** Balance is restored; original and reversal both remain
- **Unresolved:** None

### AT-23 Merchant-facing completion

- **Requirements:** FIN-011
- **Given:** Delivery operations are done; a rider is unpaid
- **When:** Merchant opens the batch
- **Then (confirmed):** It shows Completed
- **Unresolved:** Unreachable or refused cases (OD-067)

### AT-24 Internal financial closure

- **Requirements:** FIN-012, FIN-013
- **Given:** A customer collection is unresolved
- **When:** Financial closure is attempted (who may do so: OD-065)
- **Then (confirmed):** Closure is blocked and the obligation is listed
- **Unresolved:** Other blockers and authority (OD-063, OD-064, OD-065)

### AT-25 Cancellation by stage

- **Requirements:** BAT-009, BAT-010, FIN-014
- **Given:** A rider has started delivery and delivered some orders
- **When:** Merchant cancels the batch
- **Then (confirmed):** Cancellation fee, delivery fees for completed orders and return fees apply; coordinator notified; returns verified before full closure
- **Unresolved:** Amounts (OD-018)

### AT-26 Five-minute window

- **Requirements:** BAT-003, BAT-004, BAT-005
- **Given:** Collection is open and the rider has collected the available packages
- **When:** Rider uses Start Delivery; the merchant tries to add an order after five minutes have passed
- **Then (confirmed):** Departure is timestamped with no separate Departed action; the window starts; on expiry collection is closed and the addition is refused; the merchant has no closing control
- **Unresolved:** Technical enforcement (OD-009); exceptional cases (OD-010); the rider's precise closing action is not defined

### AT-27 Visibility isolation

- **Requirements:** SEC-001, SEC-002, SEC-003
- **Given:** Two riders and one merchant have data
- **When:** Each opens financial information
- **Then (confirmed):** Rider sees only own; merchant sees no payouts or profit; permitted coordinator sees all; a coordinator without the permission does not see complete batch financial information
- **Unresolved:** Location data beyond addresses (OD-037)

### AT-28 Customer access isolation

- **Requirements:** SEC-004, DLV-005, DLV-006
- **Given:** A marketplace customer with an account and an external customer each have their own delivery, and other deliveries exist
- **When:** Each uses their own tracking or link and tries to reach another customer's delivery
- **Then (confirmed):** Each can reach only their own delivery (isolation is inferred, SEC-004); the account holder gets full tracking; the external customer gets limited tracking
- **Unresolved:** Tracking contents (OD-033); external permissions (OD-034); registration prompt (OD-035)

## 14. Dependencies and Constraints

| Dependency | Status |
|---|---|
| Replacement depends on readiness and package compatibility in quantity and type (BAT-006, ORD-007, PAK-001) | Principle confirmed; how physical package quantity and type are determined is undecided (OD-073) |
| Cancellation stages depend on rider arrival, collection, Start Delivery and delivery records (BAT-009) | Confirmed |
| Handover depends on assignment and custody visibility (HAN-002) | Inferred |
| Collection depends on accurate order and package information (COL-001) | Inferred |
| Financial closure depends on collection reconciliation (FIN-012, FIN-002) | Confirmed |
| Routing depends on usable delivery location information (ROU-001) | Inferred |
| SMS behaviour depends on a valid phone number and a provider (DLV-003, NOT-003) | Phone confirmed; provider undecided |
| Package rules depend on how packages are determined (PAK-001 to PAK-007) | Undecided (OD-073) |
| Profit depends on calculation rules (FIN-010) | Undecided (OD-059) |

Per-requirement dependencies are listed in section 6. **Constraints:** Zentra is an existing application that must be audited before design (Discovery §16; Rulebook §5). This stage authorises no implementation (Rulebook §8).

## 15. Proposals Register

Proposals PR-01 to PR-08 are listed in section 3.4. None is approved by this document. DLV-006 covers only the confirmed part of external tracking.

## 16. Unresolved Decisions Register

"Blocks" means the affected requirements should not be approved as complete until answered. It is this document's assessment, for the product owner to confirm.

### Orders, packages and batches

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-001 | Exact lifecycle states for orders, batches and packages. | State-based requirements cannot be fully tested | ORD-001, ORD-007, COL-002, DLV-002, EXC-001 | Yes | Owner confirmation of states observed in operations |
| OD-002 | The list of package types and how they are defined, beyond the rule that large and medium are not interchangeable. | Compatibility checks depend on the types | PAK-001 | Yes | Owner list of real package types |
| OD-003 | Where customer name and package information are entered when an order is created. | Riders are shown these fields | ORD-002, ORD-004 | Yes | Owner decision on the entry steps |
| OD-004 | How the outstanding balance is recorded for marketplace orders. | Expected collection needs a source for marketplace orders | ORD-003, FIN-001 | Yes | Owner decision |
| OD-005 | Batch composition limits. | Affects batch validation only | BAT-001 | No | Operational evidence on workable batch sizes |
| OD-006 | Whether replacement needs compatibility rules beyond Ready status, quantity and type. | Could tighten replacement eligibility | BAT-006 | No | Catalog review and owner confirmation |
| OD-007 | The exact process for reconciling physical packages after an order is replaced or removed. | Custody records can diverge from allocation | BAT-006, BAT-007, BAT-008, PAK-007 | Yes | Owner description of how packages are reconciled in the field |
| OD-008 | How removing an order from a batch differs from cancelling it. | Two actions have different effects | BAT-008, EXC-008 | Yes | Owner definition of removal against cancellation |
| OD-073 | How are physical package quantities and types required for an order determined and recorded, particularly when an order contains multiple products and quantities? | Allocation, verification, replacement and reserve stock depend on it | ORD-006, BAT-006, PAK-001, PAK-002, PAK-003, PAK-005, PAK-007 | Yes | Owner description of how packages are formed and counted |

### Collection, closure and cancellation

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-009 | How the rider's authority to close collection relates to Start Delivery and the five-minute window, and how the window is technically enforced. | Technical enforcement | BAT-004 | No | Technical design after audit; also the rider's precise closing action (interface detail) |
| OD-010 | How exceptional cases around Start Delivery and the window are handled. | Affects closure and cancellation outcomes | BAT-003, BAT-004 | Yes | Owner examples of exceptional cases |
| OD-011 | Whether any exceptional case permits an addition after closure. | Defines whether closure is absolute | BAT-005 | Yes | Owner decision |
| OD-012 | Whether an edit that raises quantities after closure counts as an ordinary addition. | Edits could bypass closure | BAT-005, EXC-007 | Yes | Owner decision |
| OD-013 | How an added or replacement package physically reaches a rider who has departed. | The replacement may be impossible to deliver | BAT-006, PAK-007, EXC-009 | Yes | Owner description of field practice |
| OD-014 | Whether departure and collection closure apply per rider or per batch, including central collection. | Closure timing differs with several riders | BAT-003, BAT-004, COL-005, HAN-001 | Yes | Owner decision |
| OD-015 | Whether cancellation stages are judged per rider or per batch. | Changes which fee applies | BAT-009 | Yes | Owner decision |
| OD-016 | Whether "before collection" batch notifications still apply once only some packages are collected. | Affects notification scope only | BAT-002, COL-005, NOT-001 | No | Owner decision |
| OD-017 | Whether a report that is both a discrepancy and prevents collection notifies both merchant and coordinator. | Affects notification scope only | COL-004, COL-006, NOT-002 | No | Owner decision |
| OD-018 | Cancellation and return fee amounts. | Cancellation cannot be charged without amounts | BAT-009, FIN-008 | Yes | Owner fee decision |
| OD-019 | Which fees apply when only some packages have been collected. | Stage table does not cover partial collection | BAT-009, COL-005 | Yes | Owner decision |
| OD-020 | Whether cancelling an individual order attracts any fee. | Determines charges | EXC-008 | Yes | Owner decision |

### Delivery and custody

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-021 | How handover confirmations are captured. | Technical capture method | HAN-002 | No | Technical design; owner input on usability |
| OD-022 | What happens if the two riders disagree about a handover. | Custody is uncertain without a rule | HAN-002 | Yes | Owner decision |
| OD-023 | How a discrepancy is resolved. | Delivery cannot proceed predictably | COL-001, COL-006 | Yes | Owner description of resolution |
| OD-024 | What the rider does while a discrepancy is unresolved. | Rider needs an instruction | COL-006 | Yes | Owner decision |
| OD-025 | How and when returned packages reach the merchant and are verified. | Gates custody and financial closure | BAT-010, PAK-006, EXC-010, FIN-014 | Yes | Owner description of returns |
| OD-026 | How the coordinator learns that a refused package needs another rider. | Reallocation may stall | EXC-006, EXC-009 | Yes | Owner decision |
| OD-027 | What happens when delivery fails for reasons other than refusal or an unreachable customer. | Failure path is incomplete | EXC-001, EXC-006, FIN-011 | Yes | Operational evidence |
| OD-028 | What happens if a customer responds after the rider has finished the other deliveries but before the merchant decides. | Affects redelivery and custody | EXC-002, EXC-003, EXC-004 | Yes | Owner decision |
| OD-029 | What happens if a customer responds after the merchant has decided. | Conflicts with a merchant decision are possible | EXC-002, EXC-003 | Yes | Owner decision |
| OD-030 | Whether the ₦500 fee applies in cases outside the confirmed ones: a location change while the rider is on the way but has not arrived, after a refusal, or after a merchant's address edit. | Fee application may be disputed | EXC-005, EXC-007, FIN-004 | Yes | Owner cases |
| OD-031 | What happens if the customer refuses to pay the ₦500 fee. | Affects collection and closure | FIN-005 | Yes | Owner decision |
| OD-032 | How the ₦500 fee is handled if the package is never redelivered. | A fee may be uncollectable | FIN-004, FIN-005 | Yes | Owner decision |
| OD-074 | Who keeps the ₦500 failed-delivery fee. | Revenue, handover and closure treatment depend on it | FIN-004, FIN-005 | Yes | Owner decision |

### Customers, permissions and messaging

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-033 | What the full and limited tracking experiences contain. | Refines a confirmed tracking scope | DLV-005, DLV-006 | No | UX requirements and owner approval |
| OD-034 | External customers' exact tracking permissions. | Privacy of external customers | DLV-006, SEC-004 | Yes | Owner decision |
| OD-035 | The registration prompt for external customers. | Proposal refinement | DLV-006 | No | Owner approval |
| OD-036 | Merchant and coordinator permissions beyond those confirmed. | Permission matrix has undecided cells | ORD-005, COA-001, SEC-001, SEC-003 | Yes | Owner decision |
| OD-037 | Who may see customer location data beyond the delivery addresses already confirmed as visible. | Privacy and security | COA-001, EXC-004, SEC-002 | Yes | Owner decision |
| OD-038 | How address accuracy and location verification are represented. | Affects data quality representation | ORD-004, ROU-001, EXC-002 | No | Field evidence on address problems |
| OD-039 | The SMS provider. | Provider selection | DLV-003, EXC-002, NOT-003 | No | Technical design |
| OD-040 | SMS and notification wording. | Wording | DLV-003, NOT-003 | No | Owner approval of text |
| OD-041 | Notification channels and timing. | Recipients are set but delivery method is not | NOT-001, NOT-002, NOT-003, NOT-004, NOT-005 | Yes | Owner decision |

### Money and reporting

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-042 | How delivery fees are priced. | Charged fees cannot be computed | FIN-008 | Yes | Owner pricing decision |
| OD-043 | Whether anyone other than the merchant ever bears the delivery fee. | Determines who owes Zentra | FIN-003, FIN-008 | Yes | Owner decision |
| OD-044 | How and when the merchant pays Zentra. | Merchant balances depend on it | FIN-008 | Yes | Owner decision |
| OD-045 | How and when collected product money is settled with merchants. | Product money flow is incomplete | FIN-003 | Yes | Owner settlement process |
| OD-046 | Whether delivery fees can be offset against product money held for the merchant. | Changes balances and settlement | FIN-003, FIN-008 | Yes | Owner decision |
| OD-047 | How rider earnings are calculated. | Earnings cannot be computed | PAY-001 | Yes | Owner pay rules |
| OD-048 | When rider payouts are due. | Affects payout timing only | PAY-001, PAY-002 | No | Owner decision |
| OD-049 | How a shortfall is resolved when the rider is not found responsible. | Shortfalls cannot be closed | FIN-007 | Yes | Owner decision |
| OD-050 | How excess handover amounts are resolved. | Excess money has no rule | FIN-006, FIN-007 | Yes | Owner decision |
| OD-051 | How unconfirmed transfers are resolved. | Confirmed money is unclear | FIN-002, FIN-005, FIN-006 | Yes | Owner decision and existing payment audit |
| OD-052 | How wrongly recorded collections or handovers are corrected. | Errors need a traceable fix | FIN-002, FIN-006, PAY-003, AUD-002 | Yes | Owner decision |
| OD-053 | Who reviews a disputed deduction and through what steps. | Disputes cannot conclude | PAY-005 | Yes | Owner decision |
| OD-054 | Time limits for disputes. | Refines the dispute process | PAY-005 | No | Owner decision |
| OD-055 | How a report of a payment not received is handled. | Reports have no handling path | PAY-004 | Yes | Owner decision |
| OD-056 | Who approves operational expenses. | Expenses need approval to count | FIN-009 | Yes | Owner decision |
| OD-057 | Expense categories and accounting policy. | Affects profit reporting | FIN-009 | Yes | Owner and accounting input |
| OD-058 | How shared costs are split across batches. | Affects multi-batch allocation | FIN-009 | No | Accounting policy |
| OD-059 | How profit or loss is calculated, including the treatment of rider earnings and unpaid fees. | Profit cannot be calculated | FIN-010, REP-003 | Yes | Owner and accounting input |
| OD-060 | Contents and format of merchant report exports. | Report detail | REP-001 | No | Owner review of sample reports |

### Completion and financial closure

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-061 | What counts as resolving a customer collection that will not be collected, such as after refusal or nonpayment. | Closure could be blocked indefinitely | FIN-012 | Yes | Owner decision |
| OD-062 | Whether other non-collection obligations block financial closure. | Closure gate is incomplete | FIN-012 | Yes | Owner decision |
| OD-063 | Whether unpaid merchant delivery fees block financial closure. | Closure gate is incomplete | FIN-012, FIN-013 | Yes | Owner decision |
| OD-064 | Whether outstanding rider payouts block internal financial closure. (They do not block merchant-facing completion.) | Closure gate is incomplete | FIN-012, FIN-013 | Yes | Owner decision |
| OD-065 | Who has final authority to close a batch financially. | No accountable closer | FIN-012, FIN-014 | Yes | Owner decision |
| OD-066 | Whether a closed batch can be reopened. | Affects corrections after closure | FIN-012 | Yes | Owner decision |
| OD-067 | Whether unreachable or refused deliveries allow a batch to show as Completed. | Completed could mislead the merchant | EXC-004, FIN-011 | Yes | Owner decision |

### Implementation

| ID | Question | Why it matters | Affects | Blocks | Needed |
|---|---|---|---|---|---|
| OD-068 | Database and technical implementation. | Later technical design | ORD-001, AUD-001 | No | Stage 2 audit and Stage 4 design |
| OD-069 | UI design and labels. | Later UX work | PAK-004, REP-002 | No | UX requirements |
| OD-070 | Routing provider. | Later technical design | ROU-001 | No | Technical evaluation |
| OD-071 | Route recommendation algorithm. | Later technical design | ROU-001, ROU-003 | No | Technical evaluation and field testing |
| OD-072 | Rider capacity and allocation algorithm. | Affects quality of recommendations only | COA-002 | No | Field evidence on rider workload |

## 17. Decision Classification

Classes follow Rulebook §17. **A** is used where the owner confirmed behaviour central to the order, delivery or money workflow. **B** is used for behaviour that improves operations but is not essential to integrity. **E** is used where a gap would risk money, custody, privacy or history. **C** and **D** are not assigned: proposals are held in section 3.4 and nothing confirmed was judged unnecessary. "Provisional" is an additional status that overlaps A, B or E, not a separate class; it means the sources give too little evidence of value or need. C and D remain unassigned; the proposals are unapproved and unclassified. The discovery records owner decisions but little frequency evidence, so all classes should be reviewed.

| Class | Count |
|---|---|
| A, Necessary | 54 |
| B, Valuable | 10 |
| E, Critical safeguard | 30 |
| **Total (A + B + E)** | 94 |
| Provisional (overlaps the above) | 3 |

Provisional requirements: DLV-006 (B), REP-003 (B), SEC-004 (E).

## 18. Requirement Traceability

Each requirement carries its source. This index groups them by primary discovery section.

| Source decision (Discovery) | Requirements | Open decisions | Scenarios |
|---|---|---|---|
| §3.1 One centralized order system | ORD-001, ORD-002, ORD-003 | OD-001, OD-003, OD-004, OD-068 | None |
| §3.2 Merchant owns and controls her orders | ORD-005 | OD-036 | None |
| §3.3 Order date does not equal delivery date | ORD-008 | None | None |
| §3.4 Multi-product orders | ORD-006 | OD-073 | AT-01 |
| §4 Merchant Product Catalog and Order Entry | CAT-001 | None | None |
| §4.1 Proposed order-entry workflow | ORD-002, ORD-004, CAT-001, CAT-002 | OD-003, OD-038 | None |
| §4.2 Product information available to riders | CAT-003 | None | None |
| §5 Order Readiness and Merchant Control | ORD-007 | OD-001 | AT-02 |
| §5.1 Expected pickup time | ORD-009, COA-001 | OD-036, OD-037 | None |
| §6.1 Merchant creates batches | BAT-001 | OD-005 | AT-03 |
| §6.2 Batch composition remains flexible | BAT-002, BAT-003, BAT-004, BAT-005, BAT-007, BAT-008, PAK-007 | OD-007, OD-008, OD-009, OD-010, OD-011, OD-012, OD-013, OD-014, OD-016, OD-073 | AT-04, AT-26 |
| §6.3 Order substitution | BAT-006, BAT-007, PAK-007, AUD-001 | OD-006, OD-007, OD-013, OD-068, OD-073 | AT-04 |
| §6.4 Package allocation and reallocation | PAK-001, PAK-002, PAK-003, PAK-004, PAK-006, EXC-009, EXC-010 | OD-002, OD-013, OD-025, OD-026, OD-069, OD-073 | AT-05, AT-14, AT-16 |
| §6.5 Extra packages (reserve stock) | PAK-005 | OD-073 | AT-06 |
| §6.6 Batch cancellation | BAT-009, BAT-010, EXC-010, FIN-014 | OD-015, OD-018, OD-019, OD-025, OD-065 | AT-25 |
| §7.1 Operational visibility | COA-001 | OD-036, OD-037 | None |
| §7.2 Rider estimation and allocation | COA-002, COA-003 | OD-072 | AT-11 |
| §7.3 Operational monitoring | PAK-002 | OD-073 | AT-05 |
| §7.4 Event-based notifications | DLV-003, NOT-001, NOT-002, NOT-003, NOT-004 | OD-016, OD-017, OD-039, OD-040, OD-041 | AT-03, AT-09, AT-11, AT-12, AT-14, AT-15, AT-16 |
| §8.1 Rider's assigned delivery list | ORD-004, CAT-003, ROU-001, DLV-001, SEC-002 | OD-003, OD-037, OD-038, OD-070, OD-071 | AT-27 |
| §8.2 Recommendation system | ROU-001 | OD-038, OD-070, OD-071 | None |
| §8.3 Rider retains freedom of choice | ROU-002, ROU-003 | OD-071 | None |
| §9.1 Rider verification interface | CAT-003, COL-001 | OD-023 | AT-06 |
| §9.2 Collection confirmation | COL-002, COL-003, COL-004, COL-005 | OD-001, OD-014, OD-016, OD-017, OD-019 | AT-07, AT-08 |
| §9.3 Package and order discrepancies | COL-006, NOT-002 | OD-017, OD-023, OD-024, OD-041 | AT-09, AT-14 |
| §10.1 Multiple riders collect directly | HAN-001 | OD-014 | AT-10 |
| §10.2 One rider collects centrally | HAN-001, HAN-002 | OD-014, OD-021, OD-022 | AT-10 |
| §10.3 Rider assignment changes | COA-003, NOT-004 | OD-041 | AT-11, AT-15, AT-16 |
| §11.2 Merchant tracking and visibility | DLV-004, SEC-001, AUD-002 | OD-036, OD-052 | AT-27 |
| §11.3 Customer tracking | DLV-005, DLV-006, SEC-004 | OD-033, OD-034, OD-035 | AT-28 |
| §11.4 Delivery exceptions | EXC-001, EXC-002, EXC-003, EXC-004, EXC-005, EXC-006, EXC-009, NOT-003, SEC-004 | OD-001, OD-013, OD-026, OD-027, OD-028, OD-029, OD-030, OD-034, OD-037, OD-038, OD-039, OD-040, OD-041, OD-067 | AT-12, AT-13, AT-14, AT-28 |
| §11.5 Merchant edits after collection | EXC-007, NOT-004, AUD-001, AUD-002 | OD-012, OD-030, OD-041, OD-052, OD-068 | AT-11, AT-15, AT-16 |
| §11.6 Cancelling an individual order | PAK-006, EXC-008, EXC-009, EXC-010, NOT-004 | OD-008, OD-013, OD-020, OD-025, OD-026, OD-041 | AT-11, AT-14, AT-15, AT-16 |
| §11.7 Delivery completion and proof | DLV-002, DLV-003 | OD-001, OD-039, OD-040 | None |
| §12 Product Payment and Cash Collection | FIN-001, FIN-003 | OD-004, OD-043, OD-045, OD-046 | AT-18 |
| §12.1 Failed-delivery additional fee | FIN-004, FIN-005 | OD-030, OD-031, OD-032, OD-051, OD-074 | AT-13, AT-17 |
| §12.2 Customer collection reconciliation | FIN-002, FIN-015 | OD-051, OD-052 | AT-18 |
| §12.3 Rider handover to Zentra | FIN-006, FIN-007 | OD-049, OD-050, OD-051, OD-052 | AT-19 |
| §12.4 Rider earnings and payouts | NOT-005, PAY-001, PAY-002, PAY-003, PAY-004, SEC-002 | OD-037, OD-041, OD-047, OD-048, OD-052, OD-055 | AT-21, AT-22, AT-27 |
| §12.5 Disputed deductions | PAY-005 | OD-053, OD-054 | AT-20 |
| §12.6 Merchant financial visibility | FIN-003, FIN-008, REP-001, SEC-001 | OD-018, OD-036, OD-042, OD-043, OD-044, OD-045, OD-046, OD-060 | AT-27 |
| §12.7 Coordinator financial visibility | FIN-010, REP-002, REP-003, SEC-003 | OD-036, OD-059, OD-069 | AT-27 |
| §12.8 Operational expenses and profitability | FIN-009, FIN-010 | OD-056, OD-057, OD-058, OD-059 | None |
| §12.9 Batch completion and financial closure | BAT-010, FIN-011, FIN-012, FIN-013 | OD-025, OD-027, OD-061, OD-062, OD-063, OD-064, OD-065, OD-066, OD-067 | AT-23, AT-24, AT-25 |
| §12.10 Auditability and financial integrity | AUD-003 | None | AT-22 |

### Index by requirement

"None" under scenarios means the requirement has no dedicated acceptance scenario; its own acceptance criteria still apply.

| Requirement | Discovery source | Open decisions | Scenarios |
|---|---|---|---|
| ORD-001 | §3.1 | OD-001, OD-068 | None |
| ORD-002 | §3.1 A, 4.1 | OD-003 | None |
| ORD-003 | §3.1 B | OD-004 | None |
| ORD-004 | §4.1, 8.1 | OD-003, OD-038 | None |
| ORD-005 | §3.2 | OD-036 | None |
| ORD-006 | §3.4 | OD-073 | AT-01 |
| ORD-007 | §5 | OD-001 | AT-02 |
| ORD-008 | §3.3 | None | None |
| ORD-009 | §5.1 | None | None |
| CAT-001 | §4, 4.1 | None | None |
| CAT-002 | §4.1 | None | None |
| CAT-003 | §4.2, 8.1, 9.1 | None | None |
| BAT-001 | §6.1 | OD-005 | AT-03 |
| BAT-002 | §6.2 A-B | OD-016 | None |
| BAT-003 | §6.2 C | OD-010, OD-014 | AT-26 |
| BAT-004 | §6.2 C | OD-009, OD-010, OD-014 | AT-26 |
| BAT-005 | §6.2 D | OD-011, OD-012 | AT-26 |
| BAT-006 | §6.3 | OD-006, OD-007, OD-013, OD-073 | AT-04 |
| BAT-007 | §6.2, 6.3 | OD-007 | AT-04 |
| BAT-008 | §6.2 | OD-007, OD-008 | None |
| BAT-009 | §6.6 | OD-015, OD-018, OD-019 | AT-25 |
| BAT-010 | §6.6, 12.9 | OD-025 | AT-25 |
| PAK-001 | §6.4 | OD-002, OD-073 | AT-05 |
| PAK-002 | §6.4, 7.3 | OD-073 | AT-05 |
| PAK-003 | §6.4 | OD-073 | None |
| PAK-004 | §6.4 | OD-069 | AT-05 |
| PAK-005 | §6.5 | OD-073 | AT-06 |
| PAK-006 | §6.4, 11.6 | OD-025 | AT-16 |
| PAK-007 | §6.2, 6.3 | OD-007, OD-013, OD-073 | AT-04 |
| COA-001 | §7.1, 5.1 | OD-036, OD-037 | None |
| COA-002 | §7.2 | OD-072 | None |
| COA-003 | §7.2, 10.3 | None | AT-11 |
| ROU-001 | §8.1, 8.2 | OD-038, OD-070, OD-071 | None |
| ROU-002 | §8.3 | None | None |
| ROU-003 | §8.3 | OD-071 | None |
| COL-001 | §9.1 | OD-023 | AT-06 |
| COL-002 | §9.2 | OD-001 | AT-07 |
| COL-003 | §9.2 | None | AT-08 |
| COL-004 | §9.2 | OD-017 | AT-07 |
| COL-005 | §9.2 | OD-014, OD-016, OD-019 | AT-07 |
| COL-006 | §9.3 | OD-017, OD-023, OD-024 | AT-09 |
| HAN-001 | §10.1, 10.2 | OD-014 | AT-10 |
| HAN-002 | §10.2 | OD-021, OD-022 | AT-10 |
| DLV-001 | §8.1 | None | None |
| DLV-002 | §11.7 | OD-001 | None |
| DLV-003 | §11.7, 7.4 | OD-039, OD-040 | None |
| DLV-004 | §11.2 | None | None |
| DLV-005 | §11.3 | OD-033 | AT-28 |
| DLV-006 | §11.3 | OD-033, OD-034, OD-035 | AT-28 |
| EXC-001 | §11.4 | OD-001, OD-027 | AT-12 |
| EXC-002 | §11.4 | OD-028, OD-029, OD-038, OD-039 | AT-12 |
| EXC-003 | §11.4 | OD-028, OD-029 | AT-12 |
| EXC-004 | §11.4 | OD-028, OD-037, OD-067 | None |
| EXC-005 | §11.4 | OD-030 | AT-13 |
| EXC-006 | §11.4 | OD-026, OD-027 | AT-14 |
| EXC-007 | §11.5 | OD-012, OD-030 | AT-15 |
| EXC-008 | §11.6 | OD-008, OD-020 | AT-16 |
| EXC-009 | §11.4, 11.6, 6.4 | OD-013, OD-026 | AT-14 |
| EXC-010 | §6.4, 6.6, 11.6 | OD-025 | None |
| NOT-001 | §7.4 | OD-016, OD-041 | AT-03 |
| NOT-002 | §7.4, 9.3 | OD-017, OD-041 | AT-09, AT-14 |
| NOT-003 | §7.4, 11.4 | OD-039, OD-040, OD-041 | AT-12 |
| NOT-004 | §7.4, 10.3, 11.5, 11.6 | OD-041 | AT-11, AT-15, AT-16 |
| NOT-005 | §12.4 | OD-041 | AT-21 |
| FIN-001 | §12 | OD-004 | AT-18 |
| FIN-002 | §12.2 | OD-051, OD-052 | AT-18 |
| FIN-003 | §12, 12.6 | OD-043, OD-045, OD-046 | None |
| FIN-004 | §12.1 | OD-030, OD-032, OD-074 | AT-13, AT-17 |
| FIN-005 | §12.1 | OD-031, OD-032, OD-051, OD-074 | AT-17 |
| FIN-006 | §12.3 | OD-050, OD-051, OD-052 | AT-19 |
| FIN-007 | §12.3 | OD-049, OD-050 | AT-19 |
| FIN-008 | §12.6 | OD-018, OD-042, OD-043, OD-044, OD-046 | None |
| FIN-009 | §12.8 | OD-056, OD-057, OD-058 | None |
| FIN-010 | §12.7, 12.8 | OD-059 | None |
| FIN-011 | §12.9 | OD-027, OD-067 | AT-23 |
| FIN-012 | §12.9 | OD-061, OD-062, OD-063, OD-064, OD-065, OD-066 | AT-24 |
| FIN-013 | §12.9 | OD-063, OD-064 | AT-24 |
| FIN-014 | §6.6 | OD-025, OD-065 | AT-25 |
| FIN-015 | §12.2 | None | None |
| PAY-001 | §12.4 | OD-047, OD-048 | None |
| PAY-002 | §12.4 | OD-048 | AT-21 |
| PAY-003 | §12.4 | OD-052 | AT-22 |
| PAY-004 | §12.4 | OD-055 | None |
| PAY-005 | §12.5 | OD-053, OD-054 | AT-20 |
| REP-001 | §12.6 | OD-060 | None |
| REP-002 | §12.7 | OD-069 | None |
| REP-003 | §12.7 | OD-059 | None |
| SEC-001 | §11.2, 12.6 | OD-036 | AT-27 |
| SEC-002 | §8.1, 12.4 | OD-037 | AT-27 |
| SEC-003 | §12.7 | OD-036 | AT-27 |
| SEC-004 | §11.3, 11.4 | OD-034 | AT-28 |
| AUD-001 | §11.5, 6.3 | OD-068 | None |
| AUD-002 | §11.2, 11.5 | OD-052 | None |
| AUD-003 | §12.10 | None | AT-22 |

Discovery §1, §13, §15, §16 and §18 (purpose, experience, principles, audit and stages) are reflected in sections 1 to 3, 12 and 14. §2, §10 and §14 also feed sections 2, 4 and 5.

## 19. Requirements Validation Checklist

**Script check** means `validate.py`, a temporary Python script that parsed the finished Markdown file (and the discovery headings and section 17) and was removed afterwards. It tests structure and references, not meaning. **Manual** means a reading review by the drafting agent, not an independent review.

| Check | Method | Result |
|---|---|---|
| 94 requirement IDs, all unique | Script check | Passed |
| Each requirement has all fields and a source section that exists in the discovery | Script check | Passed |
| Dependencies name existing requirements | Script check | Passed |
| Scenario requirement references exist | Script check | Passed |
| OD-001 to OD-074 present once; every OD reference exists | Script check | Passed |
| OD register "Affects" matches requirement open questions | Script check | Passed |
| OD register covers every item in discovery section 17 | Manual (version 0.4) | Passed after adding OD-074 and widening OD-009 and OD-030 |
| Classification totals and provisional IDs match the requirements | Script check | Passed |
| Scenario references are the right ones for each scenario | Manual | Reviewed; corrections made |
| Source mappings are semantically correct | Manual | SEC-003, EXC-010 corrected; PAK-002 confirmed. Not every mapping re-read line by line |
| Notification matrix against Discovery §7.4 | Manual | Reviewed; after-collection add/remove notices remain unclear |
| Permission matrix introduces no permissions | Manual | Not re-validated cell by cell |
| Every confirmed discovery decision is represented | None | Not validated |
| No invented or duplicated business rule anywhere | None | Not fully validated |
| Acceptance coverage is complete | Script check | Not complete: 36 of 94 requirements have no dedicated scenario |
| Version 0.3: IDs, counts, open-decision links, scenario references and traceability indexes | Script check (rerun) | Passed; internal consistency only |
| Version 0.4: requirements against the discovery | Manual reading review | Fee timing, fee ownership, closure wording and one permission cell corrected; not an independent review |
| Comparison with the application or database | None | Not performed; outside this stage |

## 20. Stage 1 Completion Report

### Counts

| Domain | Requirements |
|---|---|
| ORD: Order management | 9 |
| CAT: Product catalog | 3 |
| BAT: Batch management | 10 |
| PAK: Package management | 7 |
| COA: Coordination and rider allocation | 3 |
| ROU: Routing and recommendations | 3 |
| COL: Physical collection and verification | 6 |
| HAN: Rider-to-rider handover | 2 |
| DLV: Delivery and tracking | 6 |
| EXC: Delivery exceptions | 10 |
| NOT: Notifications | 5 |
| FIN: Financial operations | 15 |
| PAY: Rider payouts | 5 |
| REP: Reporting and exports | 3 |
| SEC: Access control and data visibility | 4 |
| AUD: Auditability and history | 3 |
| **Total** | 94 |

- Acceptance scenarios: 28
- Unresolved decisions: 74
- Proposals awaiting approval: 8
- Blocking open decisions: 54
- Non-functional requirements: 9

### Source tensions and gaps

These need the product owner's attention:

- §7.4: add and remove notices to the coordinator are listed without qualification, while after collection the coordinator monitors by dashboard (related: OD-016).
- §12.9 and §17: whether reallocated, cancelled or other unresolved orders permit Completed is not stated; OD-067 covers only unreachable and refused deliveries.
- §6.2: the rider's precise closing action is not defined; it falls under OD-009.
- §9.2 and §9.3: a cannot-collect record notifies the coordinator, while a discrepancy report does not. One event can be both (OD-017).
- §6.6: before collection, a cancellation after rider arrival carries a cancellation fee; after collection but before departure, only a return fee. This is recorded as confirmed; please check it is intended.
- §6.6 and §7.4: rider notification of a whole-batch cancellation is not stated.
- Notification on a rider's initial assignment is not stated in this document (the discovery covers changes only).
- Rulebook §2.2: requirements carry no evidence label (Observed, Recurring, Inferred, Proposed or Unknown) on each entry.
- §12.2: when and how the rider records the actual product amount collected is not stated.
- §6.6: cancellation stages depend on the rider arriving, but how arrival is recorded is not stated.
- §12.1 and §12.3: whether the ₦500 fee is included in the rider handover is not stated.
- §11.4: whether a rider may continue other deliveries while waiting for instructions after a refusal is not stated.

Apart from the items that name an OD, these are not numbered decisions. The register keeps the earlier 73 numbers and adds OD-074; the product owner may choose to add any of them.

### Written imprecisely because of open decisions

Package rules (PAK-001, PAK-003, PAK-007), external and full tracking (DLV-005, DLV-006), profit (FIN-010), financial closure (FIN-012, FIN-013) and multi-batch summaries (REP-003).

### Inferred statements

- ORD-004: the order must carry the customer name, because riders see it.
- FIN-008: the coordinator records merchant fee payments.
- SEC-001 and SEC-002: backend enforcement and own-data isolation.
- SEC-004: customers see only their own delivery.
- AUD-001: actor and time on non-financial history.
- NFR-04 to NFR-06.
- Dependencies marked inferred in sections 6 and 14.

No application code, database, migration, configuration or test was read or changed.
