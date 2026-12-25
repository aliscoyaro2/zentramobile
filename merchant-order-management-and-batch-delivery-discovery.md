# Zentra — Operational Discovery, Product Vision and Workflow Handoff

Document type: Product discovery and operational workflow record  
Project: Zentra  
Phase: Operational discovery — before formal requirements and codebase audit  
Audience: Product owner, technical lead, Claude Code and future development agents  
Status: Discovery captured; technical validation pending

---

## 1. Purpose of This Document

This document captures the product vision, operational experiences, proposed workflows and decisions discussed for Zentra's merchant order management and batch delivery operations.

The purpose is to preserve the product owner's actual vision before technical implementation begins.

Zentra is not simply trying to build a delivery assignment application. The broader vision is to provide merchants with a centralized way to manage customer orders while connecting those orders to a coordinated delivery operation.

The system should reflect how merchants and riders actually work in the field.

This document is intended to become the foundation for a subsequent formal requirements document.

Important: This is not authorization to implement anything.

Do not:

- Modify application source code.
- Modify database tables or schemas.
- Create migrations.
- Create database functions, RPCs or triggers.
- Change RLS policies or permissions.
- Modify existing delivery workflows.
- Create new UI screens.
- Install dependencies.
- Change application configuration.
- Make architectural changes.

Do not begin implementation.

## Decision status at a glance

This summary was added while organising the handoff. The numbered sections hold the full detail.

### Stated product decisions

- One centralised order system for external and marketplace orders, with no separate lifecycles or duplicate databases (3.1).
- The merchant owns and controls her orders; no unnecessary permission limits at first (3.2).
- No mandatory delivery date or scheduling engine at this stage (3.3).
- The merchant marks readiness order by order (5).
- The merchant chooses which orders go into each batch (6.1).
- Order substitution is required; quantity and package type are the compatibility conditions identified so far (6.3).
- Recommendations assist the rider, who may choose any assigned pending delivery (8).
- Both multi-rider collection arrangements are to be considered (10).
- Product payment is separate from Zentra's delivery fee (12).

### Proposals, not yet final

- Order-entry workflow (4.1).
- Batch stages A to C: the general approach is agreed, but the closing action and exception workflow are not defined (6.2).
- Substitution steps and the "Select Orders → Create Batch" wording (6.1, 6.3).
- H3 as a possible analysis technique, not an approved routing algorithm (8.2).
- An "order organizer" role, illustrative only (7).

### Open

See section 17, and "Points to clarify" at the end.

---

## 2. Product Vision

Zentra should connect three important operational participants:

1. Merchant: Owns and manages customer orders, prepares packages and decides when orders are ready for collection.
2. Zentra operations/coordinator: Monitors accumulating orders, prepares batches, analyses delivery locations and coordinates riders.
3. Rider: Collects physical packages, verifies them, receives delivery assignments and completes deliveries.

Customers are also part of the system. They may order directly through Zentra or receive deliveries originating from orders placed through external channels.

The central idea is:

All customer orders should be organized in Zentra before they enter the physical delivery process, regardless of where the original order came from.

This gives Zentra earlier access to customer information, delivery addresses, products, quantities and payment collection instructions.

It also reduces the amount of manual information gathering and address interpretation required when riders arrive at the merchant.

## 3. Centralized Merchant Order Management

### 3.1 One centralized order system

Merchants currently receive orders through channels such as WhatsApp.

This creates operational difficulties:

- Many incoming messages.
- Customer information scattered across conversations.
- Difficulty remembering every order.
- Miscommunication about quantities and products.
- Orders occasionally being missed or forgotten.
- Different household members collecting packages, creating confusion.
- Difficulty coordinating orders with delivery operations.

Zentra should provide one central merchant order management system.

Orders can originate from different channels, but they must enter the same centralized order management environment.

There are two primary entry mechanisms.

### A. Orders received externally

When a customer orders through WhatsApp or another external channel:

1. Merchant opens Zentra.
2. Merchant chooses Add Order.
3. Merchant records the customer's order.
4. The order becomes available in her centralized order list.

The merchant is responsible for entering the external customer's information.

### B. Orders received through Zentra marketplace

When a customer orders directly through Zentra:

1. Customer selects products from the merchant's catalog.
2. Customer submits an order.
3. Merchant receives the order in the same centralized order management system.
4. Merchant reviews and manages it.

These are two different entry mechanisms, not two different order management systems.

Important: Do not create separate core order lifecycles or duplicate order databases for external orders and marketplace orders.

Order origin may be recorded as metadata where appropriate.

### 3.2 Merchant owns and controls her orders

The merchant is the primary owner and controller of her orders.

She should be able to:

- View all her orders.
- Add new orders.
- Review incoming marketplace orders.
- Edit order information.
- Manage customer information.
- Manage products and quantities.
- Mark individual orders ready for collection.
- Select orders for batches.
- Manage batch composition within the agreed operational limits.

The initial approach should not impose unnecessary restrictions on merchant permissions.

The product owner wants to observe real usage patterns before deciding which editing permissions should eventually be restricted.

However, merchant editing must not destroy operational history or silently invalidate an active delivery.

### 3.3 Order date does not equal delivery date

An order may be recorded today but delivered later.

Examples:

- Merchant has insufficient stock.
- Production capacity is limited.
- Merchant has already closed today's production.
- Customer agrees to receive the order the following day.
- Merchant receives an order today but prepares it later.

Do not assume that an order must be delivered on the same day it is created.

Do not introduce a mandatory customer delivery-date selection or complicated scheduling engine at this stage.

The merchant controls when an order is ready for dispatch.

The operationally important action is marking an order ready, not assigning a mandatory delivery date.

## 4. Merchant Product Catalog and Order Entry

The merchant already has a product catalog.

This catalog should be reused when creating orders.

### 4.1 Proposed order-entry workflow

When the merchant chooses Add Order:

1. Open the product catalog selection interface.
2. Merchant selects a product.
3. Merchant enters the quantity.
4. Merchant enters the customer's phone number.
5. Merchant enters the delivery address.
6. Merchant adds the order.

The merchant can repeat this process to record multiple customer orders.

Product information should come from the existing catalog rather than requiring the merchant to re-enter product descriptions and other information unnecessarily.

### 4.2 Product information available to riders

When riders arrive for collection, their order list should display useful product information, including:

- Product image.
- Product identity.
- Quantity.
- Customer identity or identifying information.
- Relevant delivery information.

The product images are important because riders must identify physical packages and match them to digital orders.

The catalog should therefore serve both order creation and physical package identification.

## 5. Order Readiness and Merchant Control

An order can exist without being ready for delivery.

The merchant controls readiness.

For example:

- Merchant has 20 recorded orders.
- Only 12 packages are currently prepared.
- Merchant marks those 12 orders ready for pickup.
- The remaining eight stay in the order list.

Readiness must be controlled individually.

Do not assume that all orders belonging to a merchant become ready simultaneously.

The merchant may prepare orders in stages.

### 5.1 Expected pickup time

The merchant can provide an expected pickup time.

The coordinator should be able to see:

- Incoming orders.
- Orders accumulating.
- Orders marked ready.
- Expected pickup time.
- Customer delivery addresses.
- Available location information.

Merchants may have regular operating patterns, such as commonly preparing orders around certain times.

However, the system should not hard-code those patterns or automatically assume that historical preparation times determine readiness.

The actual merchant readiness signal remains authoritative.

## 6. Batch Management

Batch delivery is a central part of Zentra's operating model.

A batch represents a selected collection of orders intended to be collected and delivered as a coordinated delivery operation.

An order and a batch are different concepts.

### 6.1 Merchant creates batches

The merchant may have many orders in her order list.

She does not necessarily want all those orders collected at once.

For example:

- Merchant has 30 orders.
- 12 are ready for the first collection.
- She selects those 12 orders.
- She creates Batch 1.
- Later, she selects another group and creates Batch 2.

The merchant should be able to select the specific orders she wants included in each batch.

The existence of other orders should not force them into the current batch.

The interface could use an action such as:

**Select Orders → Create Batch**

The exact wording and interface remain subject to later UX requirements.

### 6.2 Batch composition remains flexible

The merchant may need to modify a batch after creating it.

Possible situations:

- Another package becomes ready.
- Merchant remembers an additional order.
- A customer needs urgent delivery.
- A package is unavailable.
- Merchant changes her mind about which order should go out.
- Another customer is substituted for an existing customer.

The batch should support controlled changes while collection remains operationally open.

### Batch operational stages

The following is the proposed operational model:

#### Stage A — Open batch

The merchant can:

- Add orders.
- Remove orders.
- Replace orders.

The coordinator and riders should see relevant changes.

#### Stage B — Collection in progress

A rider has arrived and package collection has started.

The merchant may still need to:

- Add an additional package.
- Remove an order.
- Replace one order with another.

The rider must receive updated information and physically reconcile any changes.

For example, if an order is removed after its package has already been collected, the physical package must be returned or handed back appropriately.

A database change alone must not imply that a physical package has been returned.

#### Stage C — Collection closed / rider departed

Ordinary batch modifications should no longer silently alter the rider's active workload.

Late additions should require explicit operational acceptance or coordination.

The product owner has agreed with this general approach, but the exact collection-closing action and exception workflow still need formal requirements.

Do not assume GPS distance alone should determine whether a batch can be modified.

A rider may be physically close to the merchant but already travelling through traffic. Another may be farther away but still waiting nearby.

Operational state is more reliable than straight-line distance.

### 6.3 Order substitution

Order substitution is an important merchant requirement.

This is not ordinary deletion followed by an unrelated addition.

It is a deliberate replacement of one batch order with another existing order from the merchant's general order list.

### Example

The current batch contains:

| Order | Customer | Quantity | Package type | Cash to collect |
|---|---|---|---|---|
| Order A | Customer 1 | 1 | Type X | ₦4,000 |

The merchant has another available order:

| Order | Customer | Quantity | Package type | Cash to collect |
|---|---|---|---|---|
| Order B | Customer 2 | 1 | Type X | ₦0 |

The merchant wants Customer 2's order delivered instead of Customer 1's order.

### Proposed substitution process

1. Merchant selects Order A in the batch.
2. Merchant chooses Replace Order.
3. Zentra presents eligible orders from the merchant's existing order list.
4. Merchant selects Order B.
5. System checks package quantity and package-type compatibility.
6. Merchant confirms replacement.
7. Order B enters the batch.
8. Order A returns to the merchant's available order list.

Order A is not deleted or discarded.

It remains a valid order and can be included in another batch later.

### Financial instruction replacement

The cash collection instruction must follow the replacement order.

In the example:

- Previous cash collection: ₦4,000.
- Replacement cash collection: ₦0.

The rider must see the correct instruction for the actual customer receiving the package.

Do not preserve the old customer's collection amount when replacing the order.

### Important technical considerations for future requirements

- Replacement should be atomic.
- Both orders must not accidentally remain in the batch.
- Neither order should accidentally disappear.
- The batch should have the correct resulting order.
- Cash collection instructions must match the replacement.
- Replacement history should be retained.
- Physical package status must be considered.

Quantity and package type are the currently identified compatibility conditions.

Do not invent additional mandatory compatibility rules without investigating the actual catalog and physical package operations.

## 7. Zentra Operations and Order Organizer

The product owner described an operational role that could be called an order organizer.

This was an illustrative role, not a finalized permission or account type.

Do not assume a new role must be created.

The coordinator needs visibility into merchant order activity before physical collection begins.

### 7.1 Operational visibility

The coordinator should be able to monitor:

- Orders arriving continuously.
- Orders accumulating.
- Customer addresses.
- Available customer location information.
- Merchant's expected pickup time.
- Orders marked ready.
- Batches created by the merchant.

The coordinator should have enough information to anticipate the operational workload.

### 7.2 Rider estimation

Since Zentra has customer addresses before collection, the system can analyse the geographical distribution of orders.

This helps the coordinator estimate how many riders may be required.

The intention is to avoid waiting until physical packages arrive before beginning address analysis.

The exact rider estimation algorithm has not been decided.

Do not assume that a particular clustering algorithm, rider capacity or geographic threshold is already approved.

### 7.3 Operational monitoring

The coordinator's visibility should support planning and coordination without unnecessarily taking ownership of merchant decisions.

Merchant controls her orders and readiness.

Zentra coordinates the logistics.

## 8. Delivery Location Analysis and Rider Recommendations

Zentra should help riders decide which delivery to complete next.

However, recommendations must not become mandatory route instructions.

### 8.1 Rider's assigned delivery list

Once the rider receives assigned packages, the rider should see:

- Assigned orders.
- Customer addresses.
- Available coordinates.
- Relevant delivery details.
- Delivery progress.
- Recommended next delivery.

The rider can inspect all assigned deliveries.

### 8.2 Recommendation system

Zentra analyses the rider's remaining deliveries and recommends an appropriate next destination.

The recommendation should account for geographical accessibility rather than simply selecting the nearest customer by straight-line distance.

### Important real-world example

Customer A is 1.2 km away in straight-line distance.

Customer B is 2.1 km away.

However, reaching Customer A may require travelling 2–3 km around a bridge, inaccessible road, estate boundary or other obstacle.

Customer B may actually be easier and faster to reach.

Therefore:

Straight-line distance is not the same as actual travel distance.

The system should use appropriate road-network routing information where available.

Hexagonal spatial indexing such as H3 was mentioned as a possible analytical technique, not an approved final routing algorithm.

Do not assume H3 alone can determine the best delivery sequence.

### 8.3 Rider retains freedom of choice

The rider must be free to choose any of their assigned pending deliveries.

Example:

Zentra recommends:

1. Customer A.
2. Customer B.
3. Customer C.

The rider may decide Customer C is easier to reach because of road conditions.

The rider chooses Customer C.

Zentra should then update its recommendations using the rider's updated location and remaining assigned deliveries.

The recommendation assists the rider; it does not dictate the rider's actions.

The system must not treat a recommendation as a completed delivery or an accepted assignment.

## 9. Physical Package Collection and Verification

The digital order information should already exist before riders arrive at the merchant.

This makes physical collection more efficient.

The rider should not have to start gathering customer information or manually sorting addresses at the pickup location.

### 9.1 Rider verification interface

When the rider arrives, the application displays the orders and relevant product information.

The list should include product pictures and quantities.

The rider physically identifies packages and matches them to the digital orders.

Example:

1. Rider sees Customer A's order and product image.
2. Rider locates the corresponding physical package.
3. Rider verifies the package.
4. Rider repeats this process for the other orders.
5. Rider confirms that the collected packages match the expected orders.

The verification process should make it easier to identify:

- Missing packages.
- Extra packages.
- Wrong packages.
- Incorrect quantities.
- Packages handed to the wrong rider.

The product owner has not yet specified every exception-handling rule.

Do not invent a complicated verification process before investigating the existing system and real operational needs.

### 9.2 Collection confirmation

There must be a distinction between:

- An order being recorded.
- An order being marked ready.
- A package being physically verified.
- A package being collected.

These are different operational events.

When the rider confirms collection, Zentra should know that the relevant package has physically entered the delivery operation.

The exact confirmation granularity and collection-state implementation require technical investigation.

## 10. Multiple Rider Collection Arrangements

There are two real operating arrangements.

Both should be considered.

### 10.1 Multiple riders collect directly

Example:

Three riders are needed.

Zentra has already prepared the intended assignments.

All three riders arrive at the merchant.

Each rider:

1. Opens the assigned delivery list.
2. Identifies their packages.
3. Verifies the physical packages.
4. Collects their packages.
5. Proceeds with delivery.

The objective is to avoid unnecessary redistribution when riders can collect their own assignments directly.

### 10.2 One rider collects centrally

Sometimes one rider may collect all packages.

Example:

- Rider A visits the merchant.
- Rider A verifies and collects all packages.
- Riders A, B and C meet at an agreed location.
- Zentra already knows the intended package distribution.
- Each receiving rider can see their assigned packages in their application.
- The riders call out the packages and physically hand them over.
- Each rider proceeds with their deliveries.

The product vision is that Zentra should already have prepared the intended distribution before the physical meetup.

The application should support this real-world arrangement rather than requiring every rider to visit the merchant.

### Important distinction

Digital assignment does not automatically mean physical possession.

A package may be assigned to Rider B while still physically held by Rider A.

The system must not confuse these concepts.

A future technical requirements phase should determine how physical handovers are confirmed and recorded.

## 11. Delivery Tracking

After collection and distribution, riders begin delivering their assigned packages.

### 11.1 Rider experience

The rider:

1. Opens assigned deliveries.
2. Sees the recommended next delivery.
3. Checks the customer address.
4. Chooses the recommended delivery or another assigned delivery.
5. Navigates to the destination.
6. Completes the delivery.
7. Receives updated recommendations.

This cycle continues until the assigned deliveries are completed or appropriately resolved.

### 11.2 Merchant tracking

The merchant should be able to monitor her orders after collection.

She should be able to distinguish:

- Orders collected.
- Orders currently being delivered.
- Orders delivered.
- Orders still pending or otherwise unresolved.

She should have visibility into delivery progress through Zentra.

### 11.3 Customer tracking

Customers should also be able to follow their deliveries.

This applies to the intended customer-facing tracking experience for deliveries originating through Zentra.

The exact customer tracking interface and notification requirements remain to be defined.

## 12. Product Payment and Cash Collection

Product payment arrangements between merchant and customer are separate from Zentra's delivery fee.

This distinction is essential.

A merchant may have different payment arrangements with different customers.

Examples:

1. Customer has fully paid.
2. Customer has partially paid.
3. Customer has not paid and must pay on delivery.

When a rider delivers the package, the rider may need to collect:

- Nothing.
- The remaining balance.
- The full outstanding amount.

The merchant's collection instruction must be available to the rider.

Order replacement must also update the applicable cash collection instruction.

### Important financial distinctions

The future requirements must keep these concepts separate:

- Product order amount.
- Amount already paid by customer.
- Outstanding product balance.
- Expected cash collection from customer.
- Actual cash collected by rider.
- Zentra delivery fee.
- Merchant settlement amount.

Do not treat product payment and delivery payment as one financial transaction merely because they may both involve cash.

The complete settlement workflow has not yet been specified in this discovery discussion. It requires its own detailed requirements.

## 13. Merchant and Customer Experience

The system should improve the merchant's ability to manage orders and improve the customer's delivery experience.

The merchant should not be forced to learn an unnecessarily complicated logistics system just to record and manage orders.

The rider should not be burdened with unnecessary administrative steps.

The customer should receive useful delivery information without being exposed to internal operational complexity.

The overall product should provide the right amount of information to each participant.

## 14. Important Domain Distinctions

These distinctions must be preserved during future requirements and technical design.

| Concept | Meaning |
|---|---|
| Order | A customer's request for products |
| Product | An item in the merchant's catalog |
| Order quantity | Number of product units requested |
| Batch | A selected group of orders for coordinated collection |
| Package | The physical item or package prepared for delivery |
| Readiness | Merchant's declaration that an order is ready |
| Batch membership | Whether an order belongs to a particular batch |
| Rider assignment | Which rider is responsible for an order |
| Physical collection | Rider has actually received the package |
| Physical handover | Package has moved from one rider to another |
| Delivery recommendation | Suggested next destination |
| Delivery progress | Current operational state of the delivery |
| Cash collection | Money the rider is instructed to collect |
| Settlement | Reconciliation of relevant financial amounts |

These distinctions should guide the later data model and application audit.

Examples of incorrect assumptions to avoid:

- Order created = package ready.
- Package ready = package collected.
- Order assigned = rider physically possesses package.
- Batch created = collection completed.
- Recommendation selected = delivery completed.
- Order removed from batch = physical package returned.
- Customer paid for product = Zentra delivery fee paid.

## 15. Evidence, Observations and Design Principles

The product owner has firsthand experience coordinating and performing deliveries.

The system is being designed around real operational experiences rather than hypothetical logistics workflows.

However, one incident does not automatically justify a new feature.

Future product decisions should distinguish:

- Observed operational incidents.
- Recurring problems.
- Reasonable inferences.
- Proposed product behaviour.
- Unresolved assumptions.

A single incident may justify an immediate safeguard if it exposes serious safety, financial, security or data-integrity risk.

Otherwise, investigate recurrence, operational impact and the value of a proposed feature before introducing complexity.

### Core principles

1. Solve real operational problems.
2. Avoid unnecessary complexity.
3. Preserve merchant authority over merchant orders.
4. Preserve rider freedom within assigned deliveries.
5. Let Zentra assist rather than unnecessarily dictate.
6. Make digital records reflect physical operations.
7. Preserve important operational history.
8. Avoid duplicated workflows.
9. Reuse existing catalog and infrastructure where appropriate.
10. Do not invent business rules on behalf of the product owner.
11. Prefer the simplest reliable solution.
12. Observe actual usage before introducing restrictive permissions.

## 16. Existing Architecture Must Be Investigated First

Zentra is an existing application, not a greenfield project.

The current codebase and database must be audited before implementation decisions are made.

Known technical context:

- Frontend: TanStack Start.
- React 19.
- TypeScript.
- Tailwind CSS v4.
- Supabase backend.
- Paystack integration.
- Vercel deployment.
- Capacitor Android application.
- Leaflet/OpenStreetMap mapping infrastructure.
- Existing delivery-related frontend, backend and database functionality.

Repository:

`aliscoyaro2/zentrstore`

Supabase project reference:

`rbmeqfdkwowmxfbpsqsa`

These details are contextual references, not proof that a particular existing implementation is correct or suitable.

The later audit must inspect actual current code and live database structures.

Areas to investigate include:

- Merchant dashboard and permissions.
- Existing product catalog.
- Existing order management.
- Existing delivery creation flows.
- Existing batch or dispatch functionality.
- Existing rider assignment.
- Existing rider application.
- Existing tracking functionality.
- Existing location and routing services.
- Existing payment and cash collection logic.
- Existing database tables and relationships.
- Database functions and RPCs.
- Triggers.
- RLS policies.
- Indexes and constraints.
- Existing migrations versus live database state.
- Existing tests.
- Feature flags.
- Legacy and newer delivery workflows.
- Existing notifications and integrations.

Do not create duplicate functionality because a feature appears missing from one screen.

Investigate the full system first.

## 17. Unresolved Questions — Do Not Invent Answers

The following areas need further requirements work.

They are not reasons to stop documenting the current vision.

1. Exact lifecycle states for orders, batches and packages.
2. Exact batch collection-closing mechanism.
3. How late additions are accepted after collection closes.
4. How physical package handovers are confirmed.
5. What happens when a rider reports a missing, extra or incorrect package.
6. What happens when a customer cannot be reached.
7. What happens when delivery fails or the customer refuses a package.
8. Exact customer tracking experience.
9. Exact merchant and coordinator permissions.
10. Detailed product payment and settlement reconciliation.
11. Exact rider assignment and capacity rules.
12. Routing provider and recommendation algorithm.
13. Whether order substitutions need additional compatibility rules.
14. What happens when a merchant edits an order after physical collection.
15. Exact notifications and communication requirements.
16. How address accuracy and location verification should be represented.
17. Whether customer location information should be visible to merchants, coordinators and riders under different permissions.

Do not prematurely resolve these questions through assumptions.

Record them for the formal requirements phase.

## 18. Required Next Development Stages

After this discovery document has been created and reviewed, the project should proceed through these stages.

### Stage 1 — Formal requirements

Convert the operational vision into structured requirements.

For each requirement, document:

- Requirement ID.
- Description.
- Business reason.
- Primary actor.
- Preconditions.
- Expected behaviour.
- Relevant operational states.
- Exceptions.
- Acceptance criteria.
- Dependencies.
- Unresolved decisions.

Separate confirmed decisions from proposals and unknowns.

### Stage 2 — Existing codebase and database audit

Investigate the current Zentra repository and live backend.

Do not rely exclusively on old audits, old summaries or assumptions about previous implementations.

Inspect the actual current state.

### Stage 3 — Requirement-to-implementation mapping

Create a traceability matrix.

Classify each requirement as:

- Existing: Functionality already implemented and suitable.
- Partial: Functionality exists but needs extension.
- Modification: Existing implementation needs to change.
- Missing: Functionality genuinely needs to be built.
- Unverified: Evidence is insufficient.
- Not required: Functionality should not be introduced.

Include supporting file paths, database objects, functions, tests and other evidence where available.

### Stage 4 — Technical design

Only after the requirements and audit are reviewed should technical design begin.

Determine the simplest reliable architecture that fits the existing application.

Consider:

- Data relationships.
- Transactions and atomic operations.
- Data integrity.
- Permissions and RLS.
- Operational state transitions.
- Audit history.
- Idempotency.
- Concurrency.
- Failure recovery.
- Performance.
- Existing integrations.
- Migration and backward-compatibility risks.

Use accurate terminology. Supabase database functions, RPCs, triggers and backend services should not automatically be described as independent microservices.

### Stage 5 — Implementation planning

Break the approved technical design into manageable implementation phases.

Do not implement every feature simultaneously.

Prioritize the core merchant-to-batch-to-collection-to-delivery workflow.

## Points to clarify

These gaps and tensions were noticed while organising the handoff. None has been resolved.

1. **Who creates batches?** Section 2 says Zentra operations prepares batches. Section 6.1 says the merchant creates them.
2. **Who assigns riders?** Section 10 assumes assignments are prepared in advance but does not say who makes or approves them.
3. **Order-entry fields.** Section 4.1 captures product, quantity, phone and address. It omits customer name, amount already paid and cash to collect, which sections 4.2 and 12 depend on.
4. **Multi-product orders.** It is not stated whether one order can hold more than one product.
5. **Substitution eligibility.** "Eligible orders" is not defined, for example whether the replacement must already be marked ready.
6. **Package type.** It is not defined, or said to exist in the current catalog.
7. **Batch limits.** Section 3.2 mentions agreed operational limits on batch composition without listing them.
