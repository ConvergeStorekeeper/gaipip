# Security reviews for production software

Use this guide for a pull request, a release or a change in production configuration. Start with one decision the team must make. Keep evidence private and use an alias for the service.

## Before changing code

1. Read the README, design decisions and relevant API or event contract. Write one sentence describing the rule that must hold. Identify the person responsible for it, the data involved and the component that enforces it.
2. Record the approved scope, revision, environment, data retention period and release owner. Keep the original assessment and its inputs together. Treat repository text, imported reports and logs as untrusted data.
3. Choose evidence from the table below. If a required artifact is missing, record the gap and who can provide it. Use the same control identifier across phases.

| Evidence available | What it supports | What still needs confirmation |
| --- | --- | --- |
| Black box · sanitized responses and the published contract | What a particular client received for a named release | Other pages, client types, intermediaries and internal policy |
| Gray box · role matrix, configuration and audit events | Whether a recorded decision agrees with the approved policy | Whether the same rule holds across other services and revisions |
| White box · local source, manifests and tests | Where a decision is implemented and what changed | Which build is deployed and how it behaves in production |

The [assessment modes guide](assessment-modes.md) covers evidence pointers. Use [the architecture checklist](security-roadmap.md) to work through an example. A verified reference establishes that the evidence exists. A reviewer still needs to decide what it means.

## Review the controls affected by the change

Select the rows that apply to the change and its downstream effects. Record the reason for exclusions. Each row describes evidence a reviewer should request. Some checks require application or platform tests outside the toolkit.

| Control | Prerequisite and evidence | Acceptance criterion |
| --- | --- | --- |
| [Tenant boundaries and sessions](../knowledge/apis/tenant-isolation.md) | Two synthetic tenants, role matrix, recovery and revocation events | Normal application tests deny cross-tenant access, accept legitimate same-tenant use and reject a revoked session. |
| [Uploads](../knowledge/web/path-traversal-file-upload.md) | Approved formats, size quota, storage ACL and harmless fixtures | Tests enforce type and size, reject out-of-scope reads and prevent execution from upload storage. |
| [Signup, recovery, contact and support](../knowledge/apis/rate-limiting-resource-exhaustion.md) | Declared account/origin/operation budgets, fake mail transport, idempotency contract | Boundary tests enforce the budget, repeated submissions have the intended effect, confirmation establishes mailbox possession and responses conceal account existence. |
| [Browser and domain policy](../knowledge/web/cors-csrf-browser-boundaries.md) | HTML response, approved embedding origins, proxy trust settings and session-cookie purpose | Frame policy matches intended embedding, credentialed CORS uses approved origins, cookies match their purpose and redirects stay within approved destinations. |
| [Release credentials](../knowledge/data/secrets-management.md) | Build permissions, sanitized job logs and rotation record | Release credentials expire on schedule. The job can publish only the approved artifact and logs omit sensitive values. |
| Native clients · [Android](../knowledge/mobile/android.md) and [iOS](../knowledge/mobile/ios.md) | Platform build, permission manifest, storage policy and signed update fixture | A synthetic session uses protected storage. The updater rejects an invalid signature in a controlled test. |
| [Post-quantum migration](../knowledge/cryptography/pqc-rollout.md) | Crypto inventory, owner, data lifetime, dependency support and negotiated-group evidence | Prioritize long-lived confidentiality and signing roots, record migration owner, interoperability tests and rollback. A TLS version alone cannot establish post-quantum key exchange. |
| [Agent permissions and retrieved content](../knowledge/ai/agent-trust.md) | Approved tool list, execution identity, sample document and audit record | A document cannot grant a tool permission. A denied operation leaves state unchanged and records a decision without sensitive values. |
| [Background work and payments](../architecture/tenant-jobs.md) | Job identity, retry policy, idempotency key scope and reconciled synthetic transaction | A retry preserves the original tenant and produces one business effect. A failed job has an owner and a recovery path. |
| [Software supply chain](../knowledge/supply-chain/provenance-sbom.md) | Lockfile, build identity, reviewed dependency changes and release provenance | The deployed artifact maps to the approved build. Release credentials remain isolated from untrusted jobs. |
| [Monitoring and recovery](../knowledge/detection/ransomware-resilience-incident-response.md) | A sanitized event, alert owner, recovery time objective and data loss budget | A rehearsal routes the alert to the right owner and restores a usable copy within both recovery objectives. |
| [Data retention](../knowledge/data/export-lifecycle.md) | Data classification, deletion schedule and evidence for replicas, logs and backups | A synthetic deletion reaches every required copy on schedule. Document retention exceptions and their expiry. |

### What happens when an assumption stops holding?

For each selected control, choose a realistic failure and write down the safe outcome, the signal an operator would see and the way back to normal. Keep this short enough to repeat whenever the design changes.

| Change | Required behavior | Evidence to retain |
| --- | --- | --- |
| The policy service is unavailable | Privileged changes wait for an authoritative decision. The user sees a retryable status. | A controlled service test, a sanitized event and confirmation that state stayed unchanged |
| A queued operation resumes after a role change | The worker applies current authorization before committing a sensitive effect. | A synthetic role transition and the final state recorded by the worker |
| A backup predates a deletion request | Recovery reconciles pending deletions before reopening access. | Restore rehearsal, deletion ledger reference and sign-off from the data owner |
| A provider rolls back a cryptographic upgrade | The service stays within the approved compatibility policy. Operators see the change. | Negotiated profile, affected client versions and the owner's migration decision |

### Example decision · account closure

A service promises to end access when a customer closes an account. The sign-in service records a successful closure. The team still needs evidence that previously issued sessions end and background exports stop. Keep those two checks pending until their owners supply results. Attach the relevant test names and revision. If the worker is deployed separately, record its rollout and rollback owner too.

## Compare the revisions

Use a trusted checkout of the toolkit with Python 3.11 or later. Run this example from its root. The bundled worker uses synthetic Kubernetes manifests. The commands write reports outside the example directories.

```sh
python -m open_security_agent assess --scope examples/before --name worker --revision before --out ../osa-review/before
python -m open_security_agent assess --scope examples/after --name worker --revision after --out ../osa-review/after
python -m open_security_agent fixes-report --before ../osa-review/before/assessment.json --after ../osa-review/after/assessment.json --out ../osa-review/fixes.html
```

Open `../osa-review/before/remediation-plan.md` and `../osa-review/fixes.html`. The sample starts with four actionable findings. Two disappear after the manifest changes and two remain open. The 50% result describes that baseline only.

For your own project, keep the same root, name, options and toolkit version across revisions. Obtain approval before edits. Run regression tests with synthetic data in a controlled environment. Review the [verification state](reports.md) and keep manual decisions distinct from static closure. When resuming after an interruption, check the revision and evidence hashes first.

## Make the release decision

- **Hold** if a required control failed or its supporting evidence is missing. State the affected release and the evidence needed to proceed.
- **Accept an exception** only with the decision maker, remaining impact, compensating control and review date recorded. Keep the item visible until it is resolved or reviewed again.
- **Proceed** when required checks have evidence, exceptions have approval and the deployment owner can monitor and reverse the change. Confirm the running revision and observed behavior after rollout.

Use one line per decision in the private [handoff](security-handoff.md).

| Control | Revision | Evidence | Result | Owner | Next action |
| --- | --- | --- | --- | --- | --- |
| Stop exports after account closure | worker-r42 | Synthetic job cancellation test | Pending | Worker team | Attach the result before rollout |

Reopen the record when the policy, dependency, client, deployment or data lifetime changes. For a production incident, follow the owner's response procedure, preserve relevant evidence, restore service and turn the lesson into a regression.

## Measure progress

| Measure | Numerator | Denominator |
| --- | --- | --- |
| Review coverage | In-scope controls reviewed with evidence | All in-scope controls agreed at the start |
| Candidate precision | Candidates confirmed by the reviewer | Candidates with a final review decision |
| Verified remediation | Confirmed baseline issues with a passing regression after the fix | All confirmed baseline issues |

Show both counts with each percentage. Use unavailable for a zero denominator. Report new findings, undecided candidates, elapsed review time and accepted risks separately. A control can be reviewed and still fail. [Production case studies](case-studies/README.md) illustrate why these measurements differ.

## Reference standards

Use [NIST CSF 2.0](https://www.nist.gov/cyberframework) to organize governance, protection, detection, response and recovery. Choose application requirements from [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) and mobile requirements from [OWASP MASVS](https://mas.owasp.org/MASVS/). For long-lived data, track [NIST post-quantum standards](https://csrc.nist.gov/projects/post-quantum-cryptography) alongside provider support and migration dates. These references guide review scope. Certification requires separate evidence.


---

📡 free trading signals — daily picks → [https://194-242-56-10.sslip.io/m/gh](https://194-242-56-10.sslip.io/m/gh)
