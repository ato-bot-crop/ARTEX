# Lead discovery and outreach pilot

[Epic #2](https://github.com/ato-bot-crop/ARTEX/issues/2) · [Team board](https://github.com/orgs/ato-bot-crop/projects/1)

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

## First campaign

Use the product to find small businesses that sell to other businesses. Pick one segment and region. Start with a public fact and explain how it made the business discoverable. Offer a sample of relevant buyers. Do not imply a sample was researched unless it exists.

For a fictional office cleaning company that advertises after-hours service in Toronto, a discovery-led message could read as follows.

> **Subject — How we found Nightshift Cleaning**
>
> Hi Nightshift team,
>
> Surprised we found you? Your after-hours service stood out when we looked for Toronto cleaners who can work around office schedules.
>
> We help businesses find potential customers the same way. Would you like to see three local offices that could be a fit, with a short explanation for each?

For the direct variant, lead with the offer and keep the buyer segment and sample size the same. Append the approved sender identity, mailing address and unsubscribe option before presenting either version for approval. Keep real contact information out of fixtures.

## Delivery acceptance for the live pilot

Use one client and campaign at a time. Freeze the reporting window before launch. A proposed default is 72 hours after the last first attempt. Record the cutoff and publish an updated result if a late event changes the outcome.

- Count one attempt per distinct recipient when the first submission to the provider begins. Include failures, timeouts and unknown outcomes. Exclude drafts, pre-send suppressions and test traffic. Record those counts separately.
- Count a delivery only with receiving-server acceptance evidence from a verified provider event tied to that recipient. A successful API request, a Sent folder entry or lack of a bounce is insufficient. A final non-delivery event supersedes earlier acceptance. Report inbox placement as unknown unless separately measured.
- Deduplicate retry attempts and replayed events. Check provider event ownership and match the campaign and recipient. Recompute from the event record when events arrive out of order.
- Apply the owner's strict threshold using integer arithmetic. Pass when twice the number of confirmed recipients exceeds the attempted count. Zero attempts produce no result. Unknown attempts remain in the denominator. Never extrapolate from a provider that cannot report delivery.
- Keep opt-outs, complaints and qualified replies separate from delivery status. Report counts and rates per client. Enforce provider and safety limits even when the campaign passes.

| Attempted | Confirmed | Failed or bounced | Unknown | Expected result |
|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 0 | No result |
| 1,000 | 500 | 100 | 400 | Fail at 50% |
| 1,000 | 501 | 100 | 399 | Pass at 50.1% |
| 1,000 | 500 | 101 | 399 | Fail after one late bounce from the previous row |
| 3 | 2 | 1 | 0 | Pass without rounding |

## Scale and recovery demo

Run 100,000 synthetic jobs for multiple clients with outbound mail restricted to an internal receiver. Generate fixture messages locally. Throttle one client, simulate a provider outage, kill a worker after acceptance but before persistence, replay events and issue an unsubscribe with pending work. Resume from persisted state. Account for every job and match the receiver log to unique authorized submissions. Quarantine uncertain submissions for reconciliation. Require zero duplicate receipts, cross-client disclosures or sends after a suppression takes effect.

Report elapsed time, throughput, peak queue depth, oldest pending age, resource usage and recovery time. Measure research and model costs separately on a representative sample. A queue benchmark cannot establish provider permission, real inbox delivery or customer demand.

## Release decisions

1. Human approval and merge of the plan unlock the first runtime change. Each following card needs its predecessor's demonstrated behavior.
2. Before live sending, verify source rights, permission for each contact, client authorization, sender authentication, unsubscribe processing and provider support for this use case and delivery events. If any are unresolved, keep the demo on the internal receiver.
3. Publish only redacted evidence to the epic. Preserve the original source and notices. Exclude secrets, real recipients and client records from test data, screenshots and logs shared publicly.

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
