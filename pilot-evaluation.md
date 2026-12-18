# Pilot and evaluation plan

[Healthcare architecture](README.md) · [Incident response tabletop](incident-response.md)

**Decision for the security sponsor** — Should the team expand the pilot to another clinic? I would ask for evidence that the design restricts unnecessary access, preserves the clinical workflow and gives the SOC enough visibility to investigate failures.

## Four milestones

| Weeks | Lead and partners | Evidence for the next decision |
| --- | --- | --- |
| 1–4 · Baseline | Network engineering with clinical application owners | Inventory of endpoints and critical servers, ePHI locations, current traffic flows and required vendor access |
| 5–8 · Design | Network and endpoint teams with security and privacy leads | Zone diagram, approved application flows, EDR configuration baseline and logging requirements |
| 9–12 · Limited pilot | Network engineering, desktop support and selected clinical teams | Workflow sign-off, firewall decisions, agent health reports and a list of exceptions with owners |
| 13–16 · Evaluation | Security operations with IT operations and compliance | Tabletop findings, performance measures, revised procedures and a recommendation to expand or retest |

## Acceptance criteria

| Measure | How to calculate or validate | Decision rule |
| --- | --- | --- |
| Protected systems | Divide identified ePHI hosts in protected server zones by all identified ePHI hosts | Account for every identified host. Resolve inventory gaps before claiming full coverage. |
| Internal reachability | Compare the same set of workstation-to-service paths before and after the pilot | Confirm required flows still work. Investigate every remaining unauthorized path. |
| EDR deployment | Divide managed Windows endpoints with an agent by all in-scope managed Windows endpoints | Assess against the proposal’s 95% threshold. The policy calls for all in-scope endpoints to have an agent. Assign each remaining gap to an owner. |
| Agent health | Review last check-in, update status and receipt of process, network and authentication events | Track silent or outdated agents separately from installation counts. |
| Detection and escalation | For each exercise, subtract the test start time from the first relevant alert time. Record analyst acknowledgement and escalation separately. | Review missed detections and incomplete handoffs before calculating the mean for detected events. |

## How to interpret the numbers

The proposal illustrates a reduction from 200 reachable paths to 40. That removes 160 of 200 paths, or **80%**. It meets an illustrative 80% target exactly. The remaining paths still need individual review because one unauthorized route to a protected server could carry substantial risk.

Similarly, if exactly 100 managed Windows endpoints were in scope, 95 installations would meet the pilot threshold. The identities and clinical roles of the five uncovered devices would matter to the rollout decision.

Both calculations are examples. The capstone provides no measured pilot results.

## Release decision

I would recommend expansion only after clinical owners validate essential workflows, security and compliance leaders approve the procedures, and the teams document unresolved risks. If a required workflow fails, record the dependency, revise the narrowest applicable rule and repeat both the approved and denied cases.

*Adapted from the graduate proposal’s stakeholder, milestone and evaluation sections, with additional review questions for the portfolio.*
