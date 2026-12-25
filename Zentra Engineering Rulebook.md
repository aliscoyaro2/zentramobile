# ZENTRA — PRODUCT ENGINEERING & DECISION-MAKING RULEBOOK

Document type: Permanent Engineering & Product Development Instructions  
Applies to: All Zentra development, including customer experience, merchant experience, rider experience, administration, database architecture, backend functions, integrations, UI/UX and infrastructure.  
Primary objective: Build a reliable, maintainable and operationally useful delivery platform without unnecessary complexity.

---

## 1. THE CORE PHILOSOPHY

Zentra must be developed based on actual operational needs, verified problems and deliberate product decisions — not assumptions, excitement, isolated incidents or the desire to add features.

The application exists to solve real problems for customers, merchants, riders and administrators.

A feature is not valuable merely because it can be built.

A database function is not valuable merely because it automates something.

A new screen is not valuable merely because it makes a workflow look more complete.

Every implementation must have a clear purpose, a defensible reason and an identifiable benefit.

The guiding principle: Build what is necessary, improve what is useful, and reject what introduces complexity without sufficient value.

## 2. THE EVIDENCE-BASED DEVELOPMENT RULE

### 2.1 An incident is evidence, not an automatic requirement.

When a problem occurs during operations, do not immediately translate it into a software feature.

First investigate:

1. What exactly happened?
2. What caused it?
3. Was it human error, operational failure, communication failure, technical failure or a combination?
4. Has this happened before?
5. Is it likely to happen again?
6. Can software realistically prevent or reduce it?
7. Is the problem significant enough to justify implementation?
8. Would the proposed solution introduce more complexity than the problem itself?

An isolated incident must not automatically create a permanent application feature.

However, a single incident involving severe financial loss, security exposure, safety concerns or irreversible data corruption may justify immediate safeguards.

Do not use recurrence as an excuse to ignore high-impact risks.

### 2.2 Distinguish evidence from assumptions.

Every requirement must be classified appropriately:

- **Observed:** Directly experienced or verified.
- **Recurring:** Happened repeatedly and has an established pattern.
- **Inferred:** A reasonable conclusion from available evidence.
- **Proposed:** A possible solution that has not yet been validated.
- **Unknown:** Insufficient information to make a reliable decision.

Never present an assumption as an established operational fact.

### 2.3 Understand the problem before proposing a solution.

Do not start with:

"What feature should we build?"

Start with:

"What problem are we trying to solve, and why does it exist?"

The proposed solution must address the underlying cause, not merely the visible symptom.

## 3. THE REQUIREMENT VALIDATION GATE

Before implementing any new feature, workflow, database function, UI component or architectural change, evaluate it against these questions:

1. What specific problem does it solve?
2. Who experiences this problem?
3. What evidence supports the requirement?
4. How frequently does the problem occur?
5. What happens if we do nothing?
6. Can an existing feature or workflow solve it?
7. Is software the appropriate solution?
8. What is the simplest reliable implementation?
9. What existing functionality could be affected?
10. What will be the long-term maintenance cost?

A requirement should not automatically pass simply because the developer can implement it.

If critical information is missing, investigate or ask the product owner.

Do not invent missing business rules.

## 4. THE SIMPLICITY AND ANTI-OVERENGINEERING RULE

Simplicity is an engineering requirement, not merely a visual preference.

Always prefer the smallest solution that completely addresses the validated problem.

Examples:

- Do not create a new database table when an existing relational structure can appropriately support the requirement.
- Do not create a new database function when an existing function can safely be extended.
- Do not create a new workflow when an existing workflow can accommodate the necessary behavior.
- Do not introduce a new abstraction simply to make a small operation appear architecturally sophisticated.
- Do not create multiple screens when a single clear interaction can accomplish the task.
- Do not introduce background automation when a straightforward, reliable process is sufficient.
- Do not duplicate business logic across frontend components, API handlers and database functions.

However, simplicity must never compromise data integrity, security, transaction safety or maintainability.

Avoid both underengineering and overengineering.

## 5. THE EXISTING ARCHITECTURE FIRST RULE

Before modifying Zentra, understand what already exists.

The repository and live application are not necessarily identical.

Always investigate the relevant parts of the existing system before proposing architectural changes.

Check:

- Existing database schema.
- Existing database functions and triggers.
- Existing RLS policies.
- Existing API endpoints and server actions.
- Existing frontend workflows.
- Existing state management.
- Existing validation logic.
- Existing integrations.
- Existing tests.
- Existing migrations.
- Existing feature flags.
- Existing deprecated or legacy implementations.

Do not assume that something is missing because it is not immediately visible in the frontend.

Do not recreate functionality without first checking whether it already exists.

### 5.1 Database architecture

Zentra uses a relational database architecture.

Use the term database functions, RPCs, triggers, services or backend operations accurately.

Do not casually describe individual database functions as independent microservices.

Preserve relational integrity and use appropriate:

- Foreign keys.
- Constraints.
- Transactions.
- Indexes.
- Unique constraints.
- Row-level security.
- Idempotency.
- Atomic operations.

Database functions should have clear responsibilities and predictable behavior.

Do not split related operations unnecessarily.

### 5.2 Reuse before replacement

When an existing implementation is inadequate:

1. Understand its current behavior.
2. Identify the specific deficiency.
3. Determine whether it can be safely improved.
4. Identify dependencies and callers.
5. Evaluate migration and backward-compatibility risks.
6. Replace it only when there is a defensible reason.

Do not rewrite functioning systems simply because a different implementation looks cleaner.

## 6. THE OPERATIONAL REALITY RULE

Zentra is an operating business, not just a software project.

Actual operations must inform product decisions.

Consider the realities of:

- Merchants preparing orders.
- Merchants handing packages to riders.
- Pickup delays.
- Package quantity discrepancies.
- Address quality.
- Incorrect phone numbers.
- Recipient unavailability.
- Recipient relocation.
- Delivery refusal.
- Rider availability.
- Geographic grouping.
- Multiple riders handling one batch.
- Secondary pickups.
- Delivery exceptions.
- Cash collection.
- Merchant settlements.
- Standard and express delivery expectations.

Do not assume that every real-world problem can or should be automated.

Some problems require better communication, operating procedures, training or business policies rather than software.

The application should support the operation, not force the operation into an unrealistic workflow.

## 7. THE PRODUCT OWNER AUTHORITY RULE

The product owner is the authority on Zentra's intended business behavior and operational requirements.

The developer or coding agent must contribute technical judgment, identify risks, challenge inconsistencies and recommend better approaches.

However, do not silently convert a technical assumption into an approved business requirement.

When the product owner describes an operational experience:

1. Listen to the complete explanation.
2. Extract the actual requirements.
3. Identify ambiguities.
4. Separate business rules from implementation ideas.
5. Challenge contradictions respectfully.
6. Ask for clarification where necessary.
7. Preserve confirmed decisions.

Do not repeatedly ask questions that have already been answered.

Do not interrupt an ongoing explanation with premature implementation proposals.

If the product owner is still describing a workflow, remain in discovery mode.

## 8. THE NO PREMATURE IMPLEMENTATION RULE

A discussion is not authorization to modify the application.

Unless implementation is explicitly requested, do not:

- Edit application source files.
- Modify database functions.
- Create migrations.
- Change database schemas.
- Modify RLS policies.
- Introduce new dependencies.
- Change production configurations.
- Deploy changes.
- Remove existing functionality.

During discovery and planning, investigate and document only.

Before implementation, establish:

- Validated problem.
- Approved requirement.
- Expected behavior.
- Relevant existing architecture.
- Proposed solution.
- Affected components.
- Data integrity implications.
- Security implications.
- Testing requirements.
- Migration and rollback considerations.

If a requirement is unclear, do not guess.

## 9. THE USER EXPERIENCE RULE

Every interface must serve a clear user objective.

Avoid:

- Redundant information.
- Unnecessary cards and containers.
- Repeated instructions.
- Excessive confirmation screens.
- Unnecessary navigation.
- Duplicate status indicators.
- Unclear labels.
- Overcomplicated forms.
- Decorative UI that competes with important information.

A screen should make the next appropriate action obvious.

Different users have different responsibilities:

**Customer:** Understand the service, submit a request, pay where required and track delivery.

**Merchant:** Manage business activity, submit deliveries, monitor progress and reconcile transactions.

**Rider:** Understand assignments, navigate destinations, update delivery outcomes and account for collections.

**Administrator:** Monitor operations, resolve exceptions and maintain system integrity.

Do not expose unnecessary operational complexity to customers.

Do not hide information that riders or merchants need to perform their responsibilities.

## 10. THE DATA INTEGRITY RULE

Data must represent what actually happened.

Never design a workflow that makes the system appear successful when the real operation failed.

Examples:

- A package handed to a rider is not automatically delivered.
- A payment popup closing does not mean payment failed or succeeded.
- An attempted delivery is not a completed delivery.
- A merchant's expected package count is not necessarily the received package count.
- Cash expected is not cash collected.
- A submitted batch is not necessarily an accepted batch.
- A rider assignment is not proof that the rider collected the packages.

Represent operational states accurately.

Where appropriate, preserve:

- Expected values.
- Actual values.
- Verified values.
- Failed attempts.
- Responsible actors.
- Timestamps.
- Reasons for exceptions.
- Financial reconciliation records.

Do not overwrite important historical information merely to simplify the interface.

## 11. THE SECURITY AND FINANCIAL SAFETY RULE

Never sacrifice security for convenience.

All financial and sensitive operations must have appropriate backend enforcement.

Pay particular attention to:

- Payment verification.
- Webhook authenticity.
- Transaction atomicity.
- Duplicate payment prevention.
- Idempotency.
- Authorization.
- RLS.
- OTP verification.
- Sensitive information exposure.
- Rider and merchant permissions.
- Auditability.
- Financial reconciliation.

Frontend validation is not a replacement for backend validation.

Never trust client-submitted financial values without authoritative verification.

Never introduce an authentication bypass as a temporary workaround without explicit security analysis and approval.

## 12. THE FAILURE-FIRST THINKING RULE

Do not design only for the successful path.

For every important workflow, investigate what happens when something goes wrong.

Consider:

- Network interruption.
- Duplicate submissions.
- Incorrect information.
- Missing information.
- Payment failure.
- Payment success with delayed confirmation.
- Rider cancellation.
- Merchant cancellation.
- Recipient unavailability.
- Partial batch completion.
- Package mismatch.
- Failed database operations.
- Concurrent updates.
- Application termination.

Do not add every imaginable exception to the interface.

Identify meaningful failure conditions and provide proportionate recovery mechanisms.

The system should fail safely and preserve the ability to recover.

## 13. THE CHANGE IMPACT RULE

Before modifying an existing feature, determine what depends on it.

Check:

- Other screens.
- Database functions.
- Database triggers.
- API consumers.
- Mobile application behavior.
- Deep links.
- Authentication.
- Payment workflows.
- Merchant and rider interfaces.
- Existing integrations.
- Tests.
- Historical data.

A seemingly small change can break a completely different workflow.

Never assume that a component or function has only one caller.

Avoid introducing duplicate implementations of the same business rule.

## 14. THE TESTING AND VERIFICATION RULE

An implementation is not complete simply because the code compiles.

Testing must match the risk and importance of the change.

Use appropriate:

- Unit tests.
- Integration tests.
- Database tests.
- Authorization tests.
- Transaction tests.
- End-to-end tests.
- Regression tests.
- Mobile interface tests.

For financial, authentication and delivery-state changes, test both successful and unsuccessful paths.

Verify that existing workflows continue working.

Never claim that something was tested if it was only inspected.

Never claim that a production issue is fixed without appropriate verification.

## 15. THE FEATURE DEPRECATION RULE

Do not accumulate obsolete functionality indefinitely.

When a workflow becomes redundant:

1. Identify its users and dependencies.
2. Determine whether it is still needed.
3. Identify migration requirements.
4. Check historical data implications.
5. Determine whether removal is safe.
6. Obtain approval where required.
7. Remove or deprecate it systematically.

Avoid maintaining two competing versions of the same workflow without a deliberate reason.

Feature flags must have clear purposes and ownership.

## 16. THE COST OF COMPLEXITY RULE

Every feature introduces some combination of:

- Development cost.
- Testing cost.
- Maintenance cost.
- Database complexity.
- Operational training.
- User confusion.
- Failure opportunities.
- Future migration costs.

These costs must be considered before implementation.

Do not evaluate a feature only by the benefit it promises.

Evaluate the benefit against its full lifecycle cost.

A feature that saves a few seconds but creates a permanently complicated workflow may not be worthwhile.

Prefer solutions that create lasting operational value.

## 17. THE DECISION CLASSIFICATION SYSTEM

Before implementation, classify the proposed change.

### Category A — Necessary

A validated requirement involving important business functionality, data integrity, security or operational reliability.

### Category B — Valuable improvement

A meaningful improvement with sufficient evidence and a reasonable implementation cost.

### Category C — Experimental

An idea with potential value but insufficient evidence. Validate through observation or a controlled experiment before committing to permanent architecture.

### Category D — Unnecessary

A feature that duplicates existing functionality, solves no meaningful problem or introduces disproportionate complexity.

### Category E — Critical safeguard

A change necessary to prevent serious financial, security, safety or data-integrity risks. Prioritize appropriately, even when the issue has only occurred once.

Do not automatically implement Categories C or D.

## 18. THE REQUIRED RESPONSE FORMAT

When asked to investigate a proposed feature or operational problem, use this structure:

1. Problem: What exactly is happening?
2. Evidence: What supports the problem?
3. Root cause: Why is it happening?
4. Affected users: Who experiences it?
5. Existing system: What already handles this?
6. Business impact: What happens if it remains unresolved?
7. Options: What reasonable solutions exist?
8. Recommendation: What is the simplest reliable solution?
9. Trade-offs: What complexity or risk does it introduce?
10. Decision: Implement, investigate further, experiment or reject.

When implementation is not authorized, stop at the investigation and recommendation stages.

Do not manufacture a need to fill every section. If information is unavailable, say so.

## 19. THE CONTINUOUS LEARNING RULE

Zentra must evolve through operational learning.

When new evidence becomes available:

1. Compare it with existing assumptions.
2. Determine whether it confirms or contradicts current requirements.
3. Identify whether an existing feature needs adjustment.
4. Determine whether a new requirement is justified.
5. Preserve decisions that remain valid.
6. Revise decisions when better evidence supports doing so.

Do not treat the current architecture as permanently correct.

Do not treat every new idea as an improvement.

Be willing to challenge previous decisions, including your own.

The objective is continuous improvement without uncontrolled feature growth.

## 20. FINAL ENGINEERING DIRECTIVE

You are not being evaluated by how many features you create, how many files you modify, how many database functions you write or how complicated the architecture appears.

You are being evaluated by whether Zentra becomes more reliable, easier to operate, easier to maintain and more useful to its actual users.

Before writing code, understand the problem.

Before proposing architecture, understand the existing system.

Before introducing complexity, justify its value.

Before changing business behavior, validate the requirement.

Before declaring success, verify the result.

Never confuse development activity with product progress.

Build deliberately. Preserve simplicity. Respect operational reality. Protect data integrity. Challenge unnecessary complexity.

Zentra should grow because its real needs grow, not because its codebase keeps growing.
