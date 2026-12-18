# When would I expand the pilot?

[Healthcare architecture](README.md) · [Incident response tabletop](incident-response.md)

If 95 of 100 managed Windows endpoints had EDR installed, the pilot would meet the proposal’s 95% threshold. Before recommending expansion, I’d ask where the five missing agents were. Five devices awaiting retirement and five workstations used every day to access patient records would lead to different decisions.

That example illustrates the difference between the pilot threshold and the endpoint policy. The policy calls for an agent on every managed Windows endpoint in scope.

## The proposed 16 weeks

| Weeks | Work | Evidence for the next review |
| --- | --- | --- |
| 1–4 | Network engineers and clinical owners map required access. | Inventory of critical systems, ePHI locations, application dependencies and vendor access. |
| 5–8 | Network and endpoint teams design the zones and monitoring policy. | Approved traffic flows, EDR baseline and expected log sources. |
| 9–12 | A limited clinical group tests everyday tasks with the new rules. | Workflow results, firewall decisions and agent health reports. |
| 13–16 | The SOC and service owners run a tabletop and review gaps. | Detection times, unresolved exceptions, assigned owners and a recommendation to expand or retest. |

## What I would measure

**Access to protected systems.** Reconcile every identified ePHI host with its assigned zone. Compare the same workstation and service pairs before and after the pilot. Confirm that approved workflows still work and investigate any unexpected connection that succeeds.

**Endpoint visibility.** Divide the number of endpoints with an agent by all managed Windows endpoints in scope. Report outdated agents and missing telemetry separately. An installed agent that stopped reporting could leave an analyst without a usable timeline.

**Detection time.** Measure from the start of each exercise event to the first relevant alert. Report missed detections alongside the mean time for detected events. Record analyst acknowledgement and escalation separately.

## Interpreting a reduction in access

The proposal uses an illustrative baseline of 200 reachable paths. If 40 remained, the team would have removed 160, meeting an 80% reduction target exactly. I would still review the 40 remaining paths. An approved EHR connection and an unnecessary route to a protected server count equally in that calculation.

## My recommendation

I would pause expansion if a required workflow failed. The application owner and network engineer would identify the missing dependency, revise the rule and repeat both the allowed and denied tests. Before expanding, I’d ask security and compliance leads to review the remaining exceptions and approve the procedures.

*The timeline and numerical examples come from the capstone proposal. They describe evaluation criteria and hypothetical outcomes.*
