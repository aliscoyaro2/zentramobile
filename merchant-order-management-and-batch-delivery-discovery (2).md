# Zentra — Operational Discovery, Product Vision and Workflow Handoff

Document type: Product discovery and operational workflow record  
Project: Zentra  
Phase: Operational discovery — before formal requirements and codebase audit  
Audience: Product owner, technical lead, Claude Code and future development agents  
Status: Decisions reconciled 24 December 2026; technical validation pending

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

The numbered sections hold the full detail.

### Confirmed business decisions (23–24 December 2026)

Confirmed by the product owner. These are business rules, not technical design.

**Orders, packages and batches**

- One centralised order system for both entry mechanisms (3.1).
- One order can contain several products, each with its own quantity (3.4).
- The merchant creates batches and controls readiness and batch selection (5, 6.1).
- A replacement order must already be Ready, and package quantity and type must be compatible (6.3).
- The merchant controls package allocation and reallocation, including unallocated packages and reserve stock (6.4, 6.5).
- The merchant can edit orders after collection and cancel individual orders during delivery (11.5, 11.6).
- Batch cancellation fees depend on the operational stage (6.6).

**Dispatch and collection**

- The system recommends rider allocation and route sequence; the coordinator confirms allocation and the rider chooses where to start (7.2, 8.3).
- Riders confirm collection per order or with Collect All, and record a reason when they cannot collect (9.2).
- Start Delivery is the official departure confirmation; the five-minute window follows it (6.2).
- The rider, not the merchant, has authority to close collection (6.2).
- Physical handover between riders needs confirmation from both (10.2).

**Delivery and customers**

- Riders mark each order Delivered; the customer gets an SMS; no other proof is required for now (11.7).
- Unreachable customers get an SMS action link, and the rider chooses when to redeliver (11.4).
- On refusal, the merchant decides what happens and the rider keeps custody (11.4).
- A ₦500 failed-delivery additional fee applies in defined cases (12.1).
- Marketplace account holders get full tracking; external customers initially get limited tracking (11.3).

**Permissions, notifications and money**

- Rider, merchant and coordinator visibility are distinct (8.1, 11.2, 12.7).
- Notifications are event-based (7.4).
- The merchant is the source of truth for the amount the rider collects (12).
- Collections, handovers, payouts, deductions, expenses and reporting follow 12.2 to 12.8 and 12.10.
- Merchant-facing completion and internal financial closure are separate (12.9).

### Other stated product decisions

- The merchant owns and controls her orders; no unnecessary permission limits at first (3.2).
- No mandatory delivery date or scheduling engine at this stage (3.3).
- Both multi-rider collection arrangements are to be considered (10).
- Product payment is separate from Zentra's delivery fee (12).

### Proposals, not yet final

- The order-entry steps (4.1).
- External-customer tracking details: location confirmation, registration prompt and reliance on SMS by unregistered customers (11.3).
- Substitution steps and the "Select Orders → Create Batch" wording (6.1, 6.3).
- H3 as a possible analysis technique, not an approved routing algorithm (8.2).
- An "order organizer" role, illustrative only (7).

### Superseded

- Late additions after closure by operational acceptance (6.2).
- Collecting ₦500 from an unreachable customer only when a new location is arranged (12.1).

### Open

See section 17.

---

## 2. Product Vision

Zentra should connect three important operational participants:

1. Merchant: Owns and manages customer orders, prepares packages and decides when orders are ready for collection.
2. Zentra operations/coordinator: Monitors accumulating orders and merchant-created batches, analyses delivery addresses, estimates rider requirements and coordinates dispatch.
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
- Allocate and reallocate packages (6.4).
- Cancel individual orders, including during delivery (11.6).

The initial approach should not impose unnecessary restrictions on merchant permissions.

The product owner wants to observe real usage patterns before deciding which editing permissions should eventually be restricted.

However, merchant editing must not destroy operational history or silently invalidate an active delivery.

Editing remains possible after physical collection (11.5).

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

### 3.4 Multi-product orders

One customer order can contain multiple products, each with its own quantity. For example: Product A × 2, Product B × 1 and Product C × 3.

## 4. Merchant Product Catalog and Order Entry

The merchant already has a product catalog.

This catalog should be reused when creating orders.

### 4.1 Proposed order-entry workflow

When the merchant chooses Add Order:

1. Open the product catalog selection interface.
2. Merchant selects one or more products.
3. Merchant enters the quantity of each.
4. Merchant enters the customer's phone number.
5. Merchant enters the delivery address.
6. Merchant enters the outstanding product balance the rider is to collect (₦0 if nothing is owed).
7. Merchant adds the order.

The merchant can repeat this process to record multiple customer orders.

Riders see the customer's name and the package type and quantity (8.1), so the order must carry them. Where they enter this workflow is not yet defined.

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

The merchant creates batches. Zentra operations does not create them; it monitors them and coordinates the delivery (7).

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

#### Stage A — Open batch

While collection is open, the merchant can:

- Add orders.
- Remove orders.
- Replace orders.

The coordinator and riders should see relevant changes.

#### Stage B — Collection in progress

A rider has arrived and package collection has started. Collection is still open, so the merchant can still add, remove or replace orders.

The rider must receive updated information and physically reconcile any changes.

#### Stage C — Departure and collection closure

- The rider has authority to close collection. The merchant does not.
- The rider's **Start Delivery** action is the official departure confirmation and timestamp. There is no separate Departed action.
- A five-minute modification window follows departure.
- Following that window, collection is closed.

Physical collection, Start Delivery and collection closure are three different events.

#### Stage D — After collection closes

- Ordinary additions are no longer permitted.
- The merchant can still remove orders.
- The merchant can still replace orders. A replacement is not an ordinary addition.

#### Removal and physical custody

- Removing an order from the active delivery list does not mean its package has been returned.
- If an order is removed after collection, the rider keeps physical custody of the package.
- The removed delivery disappears from the rider's active delivery list, and the rider is informed of the removal.
- A removed order may later be replaced with another customer's order through the permitted process.
- A replacement must update the active delivery information, so the rider knows which customer and delivery instructions now apply.

A database change alone must not imply that a physical package has been returned. The return, reconciliation and replacement processes are not yet defined.

The five-minute window is a confirmed business decision. Its technical enforcement, exceptional cases and detailed rider interface remain implementation questions.

*Earlier proposal, now superseded:* late additions after closure would have required explicit operational acceptance or coordination.

Do not assume GPS distance alone should determine whether a batch can be modified.

A rider may be physically close to the merchant but already travelling through traffic. Another may be farther away but still waiting nearby.

Operational state is more reliable than straight-line distance.

### 6.3 Order substitution

Order substitution is an important merchant requirement.

This is not ordinary deletion followed by an unrelated addition.

It is a deliberate replacement of one batch order with another existing order from the merchant's general order list.

Replacement remains available after collection closes (6.2).

This is **order-level replacement**. Moving physical packages between orders is package-level allocation (6.4).

Only an order already marked Ready can be the replacement. Pending orders cannot be selected.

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
3. Zentra presents eligible orders: Ready orders from the merchant's existing order list.
4. Merchant selects Order B.
5. System checks package quantity and package-type compatibility.
6. Merchant confirms replacement.
7. Order B enters the batch.
8. Order A returns to the merchant's available order list.

Order A is not deleted or discarded.

It remains a valid order and can be included in another batch later. Its return to the order list is a digital change only; it does not mean a collected package has been returned.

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

### 6.4 Package allocation and reallocation

The merchant controls package allocation and reallocation. Zentra operations coordinates delivery but does not decide which customer receives a package.

- Individual physical packages can be allocated to customer orders.
- Packages can be moved from one order's allocation to another.
- Package type must be compatible: a large package is not interchangeable with a medium one.
- Only physically available packages can be allocated. The system must not create imaginary or unavailable packages.
- The merchant can see packages not assigned to any customer, in an unallocated-package list (the label is open).
- An unallocated package can be assigned to another customer, or marked for return after delivery operations.
- A return instruction does not prove physical return.
- Rider custody continues until a physical handover is confirmed.

### 6.5 Extra packages (reserve stock)

The merchant can intentionally give riders extra packages as reserve stock. These packages:

- Must be recorded.
- Must be physically verified.
- Stay unallocated until the merchant assigns them.
- Can later be assigned to a customer.
- Stay traceable while in rider custody.

### 6.6 Batch cancellation

| Operational stage | Cancellation rule |
|---|---|
| Before the rider arrives | Merchant can cancel free of charge. |
| Rider arrives but packages are not collected | Cancellation fee. |
| Packages collected but rider has not departed | Return fee only. |
| Rider has departed, no orders delivered | Cancellation fee plus return fee. |
| Rider has departed, some orders delivered | Cancellation fee, normal delivery fees for completed orders and return fees for remaining packages. |

Departure means the rider's Start Delivery action.

For cancellation after departure, the coordinator is notified and handles reconciliation. Physical returns must be verified before the batch is fully closed.

Cancellation and return fee amounts are not yet set.

## 7. Zentra Operations and Order Organizer

The product owner described an operational role that could be called an order organizer.

This was an illustrative role, not a finalized permission or account type.

Do not assume a new role must be created.

Financial access is a role-based permission held by the coordinator role, not by a particular person (12.7). This does not decide how roles or account types are built.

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

### 7.2 Rider estimation and allocation

Since Zentra has customer addresses before collection, the system can analyse the geographical distribution of orders. This avoids waiting until packages arrive before beginning address analysis.

The system recommends rider allocation based on the delivery workload, and the coordinator reviews and confirms it. The system recommends; the coordinator decides.

The coordinator can, before or after confirmation:

- Change assigned riders.
- Move or reallocate deliveries between riders.
- Edit the proposed distribution.

Reallocating a delivery between riders is different from the merchant reallocating a package between orders (6.4).

The algorithm, rider capacity and geographic thresholds are not decided.

### 7.3 Operational monitoring

The coordinator's visibility should support planning and coordination without unnecessarily taking ownership of merchant decisions.

Merchant controls her orders and readiness.

Zentra coordinates the logistics.

Merchants control orders and package allocation. Zentra operations controls delivery coordination and rider assignments.

### 7.4 Event-based notifications

- Notifications are event-based and go only to participants who need to know or act.
- Not every event is broadcast to every participant.
- Routine operational updates are generally visible on the relevant dashboard without push notifications.
- The coordinator has operational visibility without excessive notifications.

After physical collection, the coordinator monitors through the dashboard. Routine delivery-completion notifications are not sent.

| Event | Recipient |
|---|---|
| Merchant creates a batch | Coordinator |
| Merchant adds an order to a batch | Coordinator |
| Merchant removes an order from a batch | Coordinator |
| Important batch changes before collection | Coordinator |
| Rider cannot collect an assigned order | Coordinator (immediately) |
| Merchant cancels a batch after the rider departs | Coordinator |
| Customer unreachable | Coordinator and merchant |
| Customer unreachable | SMS with action link to the customer |
| Customer responds to the SMS link | Rider immediately; coordinator sees it on the dashboard only |
| Customer refuses a package | Merchant (immediately) |
| Rider reports a discrepancy | Merchant |
| Merchant edits an order or package allocation during active delivery | Affected rider(s) |
| Merchant cancels an individual order | Affected rider |
| Coordinator changes a rider assignment | Previous and new rider; not the merchant |
| Customer changes location (recorded by the rider) | No notification; record only |
| Rider marks an order Delivered | SMS to the customer; no routine coordinator push |
| Payout recorded or corrected | Rider concerned |

Notification channels, wording and timing are not yet defined.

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

Riders see only their assigned deliveries, except package information needed for a formal physical handover. For each assigned delivery they see:

- Customer name and phone number.
- Full delivery address.
- Product names, quantities and images from the merchant's existing catalog.
- Package type and quantity.
- Outstanding collection amount, including ₦0.

Riders do not see individual product prices. A **Call Customer** action opens the device's phone dialler; no in-app calling is required.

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

The system recommends the route sequence. The rider must be free to choose where to start and which of their assigned pending deliveries to do next.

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

Recorded reserve packages (6.5) are expected and are verified like any other. They are not a discrepancy.

### 9.2 Collection confirmation

There must be a distinction between:

- An order being recorded.
- An order being marked ready.
- A package being physically verified.
- A package being collected.

These are different operational events.

When the rider confirms collection, Zentra should know that the relevant package has physically entered the delivery operation.

- The rider can mark individual orders collected, so ready orders can be collected while others are not.
- **Collect All** can be used once all assigned packages are physically verified. It requires a serious confirmation dialogue stating that every assigned package has been physically collected and verified.
- If an assigned order cannot be collected, the rider records a reason: package not ready, missing package, incorrect package or quantity, merchant unavailable, or other with an explanation. The coordinator is notified immediately.
- After collecting and verifying the available assigned packages, the rider can start delivery without coordinator approval.

The collection-state implementation requires technical investigation.

### 9.3 Package and order discrepancies

A discrepancy means the physical packages or delivery information do not match the recorded order, for example an incorrect quantity, package type, package identity or customer details.

- When a rider reports a discrepancy, the merchant is notified.
- The merchant is responsible for clarifying or correcting order and package information.
- The coordinator needs no separate notification, though the event can remain visible on the dashboard.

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

**Confirmed handover rule:** the sending rider confirms the handover, and the receiving rider independently verifies and confirms receipt.

A future technical requirements phase should determine how these confirmations are captured and recorded.

### 10.3 Rider assignment changes

When the coordinator changes rider assignments or moves orders between riders:

- The previous rider is notified that the order has been removed from their assignment.
- The new rider is notified that the order has been assigned to them.
- Only affected riders are notified.
- The merchant is not notified.
- The changes remain visible to the coordinator on the dashboard.

A changed assignment does not by itself move physical custody of a package. The coordinator's assignment controls are in 7.2.

## 11. Delivery Tracking

After collection and distribution, riders begin delivering their assigned packages.

### 11.1 Rider experience

The rider:

1. Taps Start Delivery.
2. Sees the recommended next delivery.
3. Checks the customer address.
4. Chooses the recommended delivery or another assigned delivery.
5. Navigates to the destination, calling the customer if needed.
6. Hands over the package and marks the order Delivered.
7. Receives updated recommendations.

This cycle continues until the assigned deliveries are completed or appropriately resolved.

### 11.2 Merchant tracking and visibility

The merchant can monitor her orders after collection and distinguish collected, in-delivery, delivered and pending or unresolved orders.

She can see:

- Assigned riders' names, and which orders each rider carries.
- Individual delivery statuses, with the rider's name against each.
- Customer delivery addresses.
- Delivery event history with timestamps.
- Expected and actual customer collections, and outstanding balances.
- Additional fees and their payment status.

She cannot see live GPS rider location or a live rider map. She can inspect delivery history but cannot rewrite rider-recorded events.

### 11.3 Customer tracking

Customers should also be able to follow their deliveries.

The initial tracking scope is:

- **Marketplace customers with Zentra accounts** can access the full tracking experience.
- **External customers**, who did not order through the marketplace, initially receive a limited tracking experience.
- External customers may be encouraged to register on Zentra to access fuller tracking.

The proposed external-customer experience includes confirming their location and being offered registration. Under this proposal, customers who do not register rely on SMS notifications.

The registration prompt and the exact external tracking permissions require further specification, as does the tracking interface. The confirmed delivery and unreachable SMS messages are covered in 11.4 and 11.7.

### 11.4 Delivery exceptions

#### Customer unreachable

1. The rider attempts to contact the customer.
2. The rider marks the delivery "Unreachable"; the coordinator and merchant are notified.
3. The rider moves to the next delivery.
4. The system sends the customer an SMS containing an action link.

The link opens a simple delivery page explaining that the rider attempted delivery, showing the original address with a location indicator. The customer can confirm that the original location is still available, or provide an updated location.

When the customer responds:

- The rider is notified immediately.
- The order becomes available for redelivery in the rider's schedule.
- The rider chooses when to revisit, based on current progress, using a **Redeliver** action. There is no Accept or Cancel button.
- The coordinator sees the response and redelivery status on the dashboard, without a push notification.

If the customer has not responded by the time the rider completes the other deliveries, the merchant decides whether the package is returned or reallocated. There is no automatic expiry or automatic return. For the fee, see 12.1.

#### Customer changes delivery location

This applies when a rider is already handling the delivery and the customer gives a new location.

- The rider handles the situation and records "Customer Changed Location".
- The event stays recorded against the delivery.
- Neither the merchant nor the coordinator is notified.

This is different from an ordinary address correction made before dispatch. For the fee, see 12.1.

#### Customer refuses a package

1. The rider immediately notifies the merchant.
2. The rider waits for the merchant's instructions.
3. The merchant decides what happens to the package.
4. The merchant may make it available for reallocation to another customer.
5. The package stays in the rider's physical custody until a confirmed handover or other arrangement.

Neither the rider nor the coordinator decides which customer receives the package.

The merchant may make the package available to another rider. Any physical handover follows the confirmed handover rule (10.2).

### 11.5 Merchant edits after collection

The merchant can edit an order even after physical collection, including customer phone number, address, product information, quantities and package information. During an active delivery:

- Affected riders are notified.
- The rider's delivery instructions are updated.
- Previous values and changes remain traceable.
- The coordinator is not notified separately for every such change.

An edit must not silently change physical custody records or erase completed delivery events. Merchant error does not automatically become rider negligence.

A digital change does not show that any package has physically moved. The rule against ordinary additions after collection closure still applies (6.2).

### 11.6 Cancelling an individual order

The merchant can cancel an individual order, even after collection and during active delivery. Then:

- Its package allocation becomes unallocated.
- The affected rider is notified.
- The physical package stays in rider custody.
- The merchant can reallocate it or request its return.

Cancelling one order does not cancel the batch.

### 11.7 Delivery completion and proof

The rider marks each order Delivered after handing the package to the customer, and the system records the status and timestamp. The customer automatically receives an SMS, including for externally entered orders with a valid phone number.

Photo, signature and customer confirmation are not required in the current scope. They may be considered later.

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

The merchant is the source of truth for the outstanding product balance. Zentra does not need to calculate the original product price or work out how much the customer previously paid. The merchant supplies the amount to collect, and the rider follows it.

| Merchant-recorded outstanding balance | Rider's expected collection |
|---|---|
| ₦0 | ₦0 |
| ₦2,000 | ₦2,000 |
| ₦5,000 | ₦5,000 |
| ₦1,000,000 | ₦1,000,000 |

The expected collection is not proof of the cash actually collected, and neither is the same as later reconciliation or settlement.

Order replacement must also update the applicable cash collection instruction.

### Important financial distinctions

The future requirements must keep these concepts separate. Listing the product order amount and the amount already paid does not require Zentra to capture or calculate them.

- Product order amount.
- Amount already paid by customer.
- Outstanding product balance.
- Expected cash collection from customer.
- Actual cash collected by rider.
- Zentra delivery fee.
- Merchant settlement amount.

Do not treat product payment and delivery payment as one financial transaction merely because they may both involve cash.

Collection reconciliation, rider payouts and financial closure are covered in 12.2 to 12.10. Settlement with merchants is not yet specified and requires its own detailed requirements.

### 12.1 Failed-delivery additional fee

Previously called the relocation fee. It is a fixed ₦500, paid by the customer, and separate from the normal delivery fee.

| Situation | Fee |
|---|---|
| Customer changes location before the rider travels to the original location | None |
| Rider reaches the original location and the customer is unreachable | ₦500 |
| Rider reaches the original location and the customer provides another location, then or later | ₦500 |

One incident is charged once, even if it involves both an unreachable attempt and a location change.

#### Payment recording

The customer pays by cash or bank transfer to the rider. The amount and method are linked to the relevant delivery. The rider must record the payment immediately after receiving it, capturing:

- The relevant delivery.
- The fee amount.
- The payment method: Cash or Transfer.
- The payment occurrence.

Records must remain available for later reconciliation.

A customer saying they have made a transfer does not show that it succeeded. Keep a reported transfer distinct from a confirmed payment if the existing system supports that distinction. No new verification workflow is introduced.

### 12.2 Customer collection reconciliation

Keep these figures distinct:

- Expected customer collection.
- Amount the rider reports as collected.
- Outstanding customer balance.
- Cash collections and bank-transfer collections.
- Additional customer fees.
- Cash handed over by the rider.
- Amount Zentra operations has received and confirmed.

The coordinator sees combined totals across all riders in a batch and each rider's individual figures. Each rider sees only their own collection and payout records.

### 12.3 Rider handover to Zentra

This is money passing from a rider to Zentra, not the rider-to-rider package handover in 10.2.

- The coordinator records and confirms money each rider hands over, by cash or transfer.
- Customer collection records are kept separate from the actual handovers.
- Differences between expected and actual handover are recorded.
- A shortfall does not automatically become a rider deduction.
- The coordinator reviews the difference and establishes responsibility before approving any deduction.
- Customer refusal or nonpayment does not by itself establish rider negligence.

### 12.4 Rider earnings and payouts

For each rider, the coordinator sees total delivery earnings, approved deductions, net payout, payments made, outstanding payout balance and payment history.

The rider sees their own earnings, deductions, payments, outstanding balance and payout history, and no other rider's financial information.

The coordinator can:

- Record full or partial payouts, with amount, method, date and time.
- Track outstanding balances.
- Correct wrongly recorded payment information.
- Reverse payments recorded by mistake.

Every correction and reversal preserves the original record, the previous and corrected values, the responsible user, the timestamp and the reason. A reversal updates the outstanding payout balance accordingly.

Riders are notified when payouts are recorded or corrected. They can report a recorded payment they did not actually receive.

### 12.5 Disputed deductions

- Riders can dispute deductions they believe are wrong.
- Disputed amounts stay separate from confirmed deductions until reviewed.
- Disputed amounts are not automatically deducted from payouts.
- The review outcome and decision history are preserved.

### 12.6 Merchant financial visibility

For each batch, the merchant sees:

- Total delivery fees charged.
- Amount paid to Zentra.
- Outstanding delivery-fee balance.
- Additional charges, including cancellation and return fees.
- Payment history and status.

The merchant does not see Zentra's profitability or internal rider payout reconciliation.

Merchant financial reporting distinguishes product collections from delivery fees and Zentra revenue. The merchant can export completed batch reports with the relevant delivery and financial information.

### 12.7 Coordinator financial visibility

A coordinator with the appropriate permissions has complete batch financial information:

- Customer collections, rider handovers and collection discrepancies.
- Rider earnings, approved deductions and payouts.
- Zentra delivery revenue and additional fees.
- Operational expenses and total expenses.
- Batch profit or loss.
- Outstanding financial obligations.

The permission belongs to the role. A replacement coordinator with the same permissions has the same access.

The coordinator can export complete batch financial reports in PDF and Excel, and view financial summaries across multiple batches.

### 12.8 Operational expenses and profitability

Approved operational expenses can be recorded against a batch, for example transport, fuel where applicable and other legitimate operational costs. The system calculates batch profit or loss from recorded revenue and expenses.

Expense categories, accounting policy and calculation rules are not finalised (section 17).

### 12.9 Batch completion and financial closure

These are not the same event.

**Merchant-facing completion**

- Once delivery operations are completed, the merchant sees the batch as Completed.
- Outstanding rider payouts do not prevent this. Payouts are Zentra's internal responsibility.

**Internal financial closure**

- Customer collection obligations must be resolved first.
- A batch cannot be financially closed while customer collections are outstanding and unresolved.
- The coordinator has a final reconciliation screen showing outstanding financial obligations.
- Rider payout obligations stay visible and trackable internally. The merchant does not need to see them.
- After a batch cancellation following departure, physical returns are verified before the batch is fully closed (6.6).

### 12.10 Auditability and financial integrity

Keep a permanent history of financial transactions, corrections, reversals, deductions, handovers and payout decisions. Never silently overwrite financial history.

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
| Order quantity | Number of units of each product in an order |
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
| Order replacement | Swapping one batch order for another Ready order |
| Package allocation | Which order a physical package is for, set by the merchant |
| Unallocated package | A physical package not currently assigned to an order |
| Delivery reallocation | Moving a delivery between riders, set by the coordinator |
| Start Delivery | The rider's departure confirmation and timestamp |
| Collection closure | The point after which ordinary additions stop |
| Rider money handover | Cash or transfer passed from a rider to Zentra |
| Merchant-facing completion | Delivery operations are finished, as shown to the merchant |
| Financial closure | Internal close once customer collection obligations are resolved |

These distinctions should guide the later data model and application audit.

Examples of incorrect assumptions to avoid:

- Order created = package ready.
- Package ready = package collected.
- Order assigned = rider physically possesses package.
- Batch created = collection completed.
- Recommendation selected = delivery completed.
- Order removed from batch = physical package returned.
- Customer paid for product = Zentra delivery fee paid.
- Customer says a transfer was made = payment confirmed.
- Failed-delivery additional fee = normal delivery fee.
- Return instruction = physical return.
- Order cancelled = package returned.
- Physical collection = Start Delivery = collection closure.
- Money collected = money handed over to Zentra.
- Payment recorded = payment confirmed or received.
- Gross rider earnings = net payout.
- Disputed deduction = approved deduction.
- Merchant delivery fees charged = fees paid.
- Product collections = Zentra revenue.
- Batch completed = batch financially closed.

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

Only the undecided part of each matter is listed. These do not prevent documenting the current vision.

**Orders, packages and batches**

1. Exact lifecycle states for orders, batches and packages.
2. The list of package types and how they are defined, beyond the rule that large and medium are not interchangeable.
3. Order-entry details, including where customer name and package information are entered, and how the outstanding balance is recorded for marketplace orders.
4. Batch composition limits.
5. Whether replacement needs compatibility rules beyond Ready status, quantity and type.
6. How removing or replacing an order affects its package allocation, and how removal differs from cancellation.

**Collection, closure and cancellation**

7. How the rider's authority to close collection relates to Start Delivery and the five-minute window, and how the window is technically enforced.
8. Whether any exceptional case permits an addition after closure, including an edit that raises quantities.
9. Physical logistics for added or replacement packages once a rider has departed.
10. Whether departure, closure and cancellation stages apply per rider or per batch, including central collection.
11. Whether "before collection" batch notifications still apply once only some packages are collected.
12. Whether a report that both is a discrepancy and prevents collection notifies both merchant and coordinator.
13. Cancellation and return fee amounts, and which fees apply when only some packages have been collected.
14. Whether cancelling an individual order attracts any fee.

**Delivery and custody**

15. How handover confirmations are captured, and what happens if riders disagree.
16. How a discrepancy is resolved and what the rider does meanwhile.
17. How and when returned packages reach the merchant and are verified.
18. How the coordinator learns a refused package needs another rider.
19. What happens when delivery fails for reasons other than refusal or an unreachable customer.
20. What happens if a customer responds after the rider has finished, or after the merchant has decided.
21. Whether the ₦500 applies if the location changes while the rider is on the way but has not arrived, or after a refusal or a merchant address edit.
22. Who keeps the ₦500, how it is collected if the package is never redelivered, and what happens if the customer will not pay.

**Customers, permissions and messaging**

23. Full and limited tracking experiences, external permissions and the registration prompt.
24. Merchant and coordinator permissions beyond those confirmed.
25. Customer location visibility by role, and how address accuracy and location verification are represented.
26. SMS provider, message wording, notification channels and timing.

**Money and reporting**

27. Delivery-fee pricing, who pays, and how and when the merchant pays Zentra.
28. The merchant settlement process, including whether fees are offset against product money.
29. How rider earnings are calculated and when payouts are due.
30. How shortfalls, excess amounts and unconfirmed transfers are resolved.
31. How wrongly recorded collections or handovers are corrected.
32. Dispute reviewer workflow and time limits.
33. How a report of a payment not received is handled.
34. Expense approval, categories and accounting policy, and profit or loss calculation rules.
35. Closure rules for unresolved non-collection obligations, including refusal and nonpayment.
36. Whether unpaid fees or payouts block closure, who closes a batch and whether it can be reopened.
37. Whether unreachable or refused deliveries allow a batch to show as Completed.
38. Contents and format of merchant report exports.

**Implementation**

39. Database and technical implementation, UI design and labels.
40. Routing provider, recommendation algorithm and rider capacity.

Record these for the formal requirements phase.

## 18. Required Next Development Stages

After this discovery document has been created and reviewed, the project should proceed through these stages.

### Stage 1 — Formal requirements

Convert the operational vision into structured requirements, starting from the confirmed decisions above. This stage has not begun.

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
