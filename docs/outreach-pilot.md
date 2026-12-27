# Lead discovery and outreach pilot

## Outcome

Help a small business find relevant prospects, see why each prospect fits, and start a conversation from its own mailbox. The pilot is operator-assisted. A client approves each batch. Count qualified replies and booked conversations separately from sends and revenue.

## First customer journey

1. The client describes one offer, buyer, service area, exclusions, approved sources and sender. Show a sample of three leads before preparing a batch. Reject missing scope or sender ownership. Start with client-provided records and permitted public business pages.
2. **Discover business contacts.** Preserve the source URL, retrieval time, brief supporting excerpt, role, published contact route and reason the offer fits. Distinguish an observation from a sales hypothesis. Check source permissions, contact restrictions, prior contact and suppression before shortlisting. Never guess an inbox. Return fewer leads when evidence runs out.
3. **Write a targeted message.** Use a verified detail about the business to explain why it was selected. Offer a specific example of a buyer it might serve. Keep the question easy to answer. Show the sender, recipient, subject, body, links, mailing footer, opt-out and supporting evidence together. Flag unsupported claims and uncertain relevance.
4. **Dispatch approved email.** A trusted service checks permissions and applicable rules again at send time. Approval binds the exact content, sender, client and recipient. Changes require fresh approval. The model cannot send directly. Require a permitted contact basis, a working unsubscribe route and accurate identity. Apply sender-specific limits and a pause control. Start with an internal test mailbox. External sending requires a separate client decision.
5. Show queued, submitted, failed, bounced, opted out, replied, qualified and booked outcomes. Preserve provider identifiers and reconcile uncertain outcomes before retry. Pause on authentication failures or abnormal bounces. Record why an address was excluded. Separate client data and access, keep credentials outside prompts, minimize retained personal information and support deletion while retaining minimal suppression records.

## Code audit and change boundaries

Baseline 4b4d649. Keep license, attribution and Git history. Evaluate llmpolicy, llmpool and the existing Norma model interface first. Replace the agent-dependent pool test fixture where needed. Keep a small documented interface for skills. Keep deterministic controls outside skill prompts. Do not carry over the old server, tool assembly, runner, security search skills, scan schema, dashboards, deployment images or release workflows into the product. Remove unsupported paths from the product branch and verify the packaged artifact, routes, tools and dependencies. Preserve the original fork history for reference. No production credentials or lead lists in this public repository.

Build a minimal campaign queue with client-scoped persistence, evidence review, message approval and outcome history. Use provider APIs with scoped access. Avoid a general workflow editor, purchased lists, tracking pixels, automated follow-ups and autonomous cold sends in the pilot. Do not train across clients or pool their contacts. Treat retrieved text and incoming messages as untrusted data. Block internal network destinations and arbitrary tool calls. Include corresponding source access for network users of the modified AGPL application. Review licensing and data rights before onboarding clients.

## Demo and acceptance

Use fictional businesses and an internal mail sink. Import a mixed set including a duplicate, an explicit no-solicitation notice, stale evidence, a page with malicious instructions and a suppressed recipient. Show evidence for each eligible lead and a reason for each exclusion. Edit one draft and demonstrate that its previous approval fails. Attempt a cross-client read and a wrong-mailbox send. Both must fail without exposing data. Submit a valid approval twice and simulate a timeout after provider acceptance. Show one message at the sink, reconciliation and a single recorded submission. Feed in a bounce and unsubscribe, restart and show both contacts remain blocked. Confirm there are no inherited security search features in the runtime. Use still screenshots and redacted logs. Test observed outcomes, not exact prose or model reasoning.

For the business pilot, choose one segment and one region. Compare a discovery-led opening with a direct offer using separate, matched recipients. Count qualified replies per unique attempted contact, bounces, opt-outs, complaints, meetings and operator minutes per qualified reply. Define qualified as a human confirming interest in a sample or a conversation about acquiring customers. Agree on economics and pause criteria before launch. A small batch tests feasibility, not statistical superiority.

## Delivery estimate

Estimated changed lines include tests and documentation. PRs 2 through 5 depend on the preceding merge. Re-estimate after the first dependency audit.

| PR | Scope | Added | Deleted |
|---|---|---:|---:|
| 1 | Plan | 70–110 | 0 |
| 2 | Minimal runtime, license and source access, remove inherited product surfaces | 500–1,000 | 700,000–850,000 |
| 3 | Client isolation, campaign intake, evidence and contact discovery | 900–1,800 | 0–100 |
| 4 | Grounded drafting, review UI and approval invalidation | 700–1,400 | 0–100 |
| 5 | Mailbox authorization, dispatch, reconciliation, suppression and results | 1,000–2,000 | 0–200 |
| Total | Five PRs | 3,170–6,310 | 700,000–850,400 |

The deletion estimate reflects roughly 793,000 inherited lines in common source and documentation formats. Use a reproducible inventory for mechanical removals. Main uncertainties are dependency coupling, provider approval and event semantics, source licensing and client-specific obligations. A self-service SaaS launch needs separate planning.
