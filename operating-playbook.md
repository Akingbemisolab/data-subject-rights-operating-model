# Operating Playbook

## 1. Service scope

Northline Desk provides business software and receives requests from users and contacts. This model covers information the company controls for the scenario. If a request relates to records Northline Desk processes for a customer, the case owner checks the contract and forwards it securely to the responsible controller under the agreed process. Do not send the underlying records to a requester without authority.

Use **one restricted case record per request**. The public workbook is a fictional case tracker. In a real workflow, the case record would contain only necessary metadata and pointers to approved storage. Raw exports, personal identifiers, credentials, identity documents, and secure delivery links do not belong in the workbook.

## 2. Ownership

| Role | Accountable work |
| --- | --- |
| Privacy Operations case owner | Log the request, manage the clock, coordinate tasks, keep the requester informed, and obtain sign-off before sending. |
| Privacy lead | Approve disputed scope, extension or closure; triage deadline risk and verify the process has been followed. |
| Legal counsel | Decide or advise on refusal, disputed identity, applicable retention or legal holds, third-party rights, and jurisdiction-specific time calculations. |
| System and records owners | Search or act in assigned systems, preserve relevant evidence when needed, and confirm completion or exceptions. |
| Vendor Operations | Coordinate with authorized processors using a restricted channel. Record what was searched or changed, not just that a ticket was opened. |
| Security / incident team | Handle suspected impersonation or misdelivery under the security incident process. |

## 3. Workflow

### A. Receive and log

Accept a request through the portal, inbox, support, or another recognized channel. Staff forward it promptly to Privacy Operations rather than requiring the person to submit it again. Keep the original received date and channel, assign a case ID and an owner, and record the requester's stated goal. Log multiple rights in separate linked tasks or cases; splitting a request does not reset receipt. Acknowledge promptly. The exercise has an internal goal to log within one business day and acknowledge within two; these are targets, not legal deadlines.

### B. Verify identity and clarify scope

Use the lowest-friction route consistent with the risk. A request from a signed-in account may be sufficient if it matches records and there is no reason for doubt. If identity is reasonably in doubt, explain why additional verification is necessary and use a secure, proportionate method. A representative must show appropriate authority and the case owner records the check. Do not release data or execute irreversible changes until identity and authority are sufficiently established. Keep the verification method, outcome, reviewer, and date. Avoid keeping copies of ID unless necessary under an approved policy.

If clarification would make the search more accurate, ask a focused question and offer concrete options, such as the account, product, time period, or categories of records. Do not make someone narrow a request just because it is broad. Record the original wording, what was clarified, and what the team can already search for. **Keep the original monitoring date visible** while verification or clarification is pending. Any legally justified adjustment must be reviewed, documented and tracked separately; the workbook does not pause or restart a clock.

### C. Apply deadline and assign work

For this EU GDPR baseline, Article 12(3) generally requires action information without undue delay and within one month of receipt. Up to two additional months may be available where necessary given complexity or request volume, with notice and reasons within the initial month. The workbook uses calendar-month planning dates, not a fixed 30 days. Privacy confirms the applicable rule, date computation, holidays, and any approved adjustments before relying on it.

Each task needs a system owner, scope, completion target, and evidence pointer. Review the queue at least daily. For the exercise, review cases approaching seven calendar days, escalate a blocker to the Privacy lead before the expected deadline, and treat an overdue case as urgent. If an extension is justified, approve it, give timely notice with reasons and the target date, and record the actual notice date. Staffing shortages alone should not be assumed to justify extensions. Never retrospectively label a late case as on time.

### D. Search and validate the data

Use an approved data map and authorized access. Start with confirmed identifiers in the product account, CRM, support system, and billing where relevant; extend to archives or processors when justified. An owner records the system, identifier used, time scope, result, any no-match or excluded area, and the reason. Store exports securely and transfer via approved channels. The case owner reconciles all assigned tasks and obtains a written response for unresolved data locations.

| Source | Owner | Typical search or action evidence |
| --- | --- | --- |
| Product account | Product Operations | Account key, requested data categories, export or action confirmation |
| CRM and marketing | CRM Operations | Contact link, profile changes, suppression or erasure confirmation |
| Support and archive | Support | Ticket scope, extraction result, third-party review and exclusions |
| Billing and invoices | Finance Records | Matched billing key, correction status, legal retention reason if applicable |
| Authorized processors | Vendor Operations | Secure task reference, processor response, and action attestation |

### E. Decide and respond

- **Access:** Deliver the required personal data and accompanying Article 15 information in a clear format. Review third-party rights case by case; provide what can be shared rather than assuming the whole request must be refused.
- **Rectification:** Validate the requested correction, update the relevant systems, and record whether recipient communication is required under Article 19.
- **Erasure and restriction:** Check applicability under Articles 17 and 18; obtain Legal review for retention, legal claims, legal holds or a partial refusal. Delete eligible data, restrict necessary retained data as approved, and record what remained and why. Track recipient communication under Article 19 where applicable.
- **Portability, objection or automated decisions:** Route to Privacy/Legal to confirm the conditions and action under Articles 20–22. Portability and access have different scopes. Treat a direct-marketing objection as urgent and route it for immediate suppression.
- **Partial or no action:** Record the legal or factual basis, the approver and date, and the affected part of the request. Give clear reasons and include complaint and judicial remedy information when Article 12(4) applies. Do not conflate verifying identity with refusing the request.

Confirm the destination independently before delivery. Use an authenticated portal or another approved secure method. Have a second person check the recipient, attachments, necessary redactions, and scope. Keep the final response and evidence of transmission in the restricted case record. If delivery fails, reopen the delivery task and escalate rather than marking it complete.

### F. Close and review

Record work completed, exceptions and their basis, privacy approval, response date, delivery evidence, and next review for retained records. Do not close until each assigned task has evidence or a documented disposition. Apply the approved retention schedule to verification artifacts, working copies and case evidence; preserve only as legally required or needed under the approved policy. Use the evidence pointer, not the personal data, in reporting.

Review overdue cases, cases due within seven days, incomplete evidence, unconfirmed processor searches and recurring exceptions. Reconcile the workbook against the case system rather than treating spreadsheet status as proof that a response went out.

## 4. Workbook guardrails

The base date is one calendar month from receipt. A case-specific extension is reflected only when an approved extension decision for the same case is logged, the notice date is between receipt and the original due date, and the approved revised date is within the model's outer cap. Business-day rules, identity-related timing differences, or other legally justified adjustments are not automated. Matching delivery evidence is required for the workbook to show a case as closed on time or late. Identity and disclosure sign-off, task completeness, actual delivery, and the legal deadline must still be checked by a human.
