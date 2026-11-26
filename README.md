# AI Startup Due Diligence

A sample investment committee memo and reusable checklist by Sheyla Felix. The company, repository observations and financial figures are fictional.

## Investment committee memo

**Decision: Advance to confirmatory diligence. Defer any price or investment commitment.**

The target sells an AI tool that reads supplier documents and flags missing information for procurement teams. Customers pay an annual subscription. The investment thesis is that fewer manual checks can reduce onboarding time and operating costs. Verify that buyers see those savings in production and that the company retains enough of the value after model and support costs.

| Commercial snapshot | Illustrative assumption | What to verify |
| --- | --- | --- |
| Contracted ARR | $1.2m across 12 annual customers | Reconcile signed recurring contracts to invoices and cash collections. Exclude pilots and implementation fees. |
| Customer concentration | Largest customer represents 25% of ARR | Check renewal timing and interview the buyer. Losing this account would reduce ARR to $900k before new sales. |
| Gross margin | 72% base case, 60% downside | At $1.2m ARR, annualized gross profit falls from $864k to $720k if cost of revenue rises from 28% to 40%. Validate hosting, model usage and directly attributable support costs. |
| Product value | Faster supplier onboarding | Compare time per case, exception rates and human review costs against the current workflow using representative documents. |

### What the public repository can tell us

Suppose the public SDK shows three releases in six months, recent maintainer responses to issues and release notes documenting a breaking change. Those observations suggest active maintenance of the SDK. Review who approves changes and whether outside contributors receive follow-up. Ask engineering to show whether the same practices apply to the private production code. Check how releases are tested, deployed and rolled back. Public repository activity has limited coverage of the underlying business and engineering team.

### What would change the decision

- **VC investment:** Move toward a term sheet if customer references confirm measurable savings and cohort economics support repeatable growth. Pause if renewals depend on custom services or model costs rise faster than usage revenue.
- **M&A:** Build the standalone valuation from verified retention and cost assumptions. Model integration costs and buyer-specific synergies separately. Keep the price discussion open until the team verifies IP ownership, customer consent and whether key contracts can transfer.

## Reusable diligence checklist

| Check | Evidence to request | Decision it informs |
| --- | --- | --- |
| Revenue quality | Contract register, invoices, collections and renewal cohorts | Sustainable ARR and downside exposure |
| ROI for customers | Before-and-after workflow data, references and buyer interviews | Willingness to renew and expand |
| AI reliability | Labeled evaluation set, false-negative rates by document type, escalation rules and review logs | Whether customers can trust flagged exceptions |
| Gross margin | Model usage invoices and support hours by customer tier | Pricing and downside assumptions |
| Engineering execution | Public release notes and issue history, followed by a private walkthrough of release approvals and rollback procedures | Delivery cadence and dependence on key people |
| Data and IP rights | Model provider terms, data retention policy, IP assignments and open-source license inventory | Rights to operate, integrate and scale |
