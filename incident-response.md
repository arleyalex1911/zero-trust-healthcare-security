# Tabletop exercise · A clinical workstation triggers an EDR alert

[Healthcare architecture](README.md) · [Pilot and evaluation plan](pilot-evaluation.md)

**Scenario** — A high-severity endpoint alert identifies unusual process activity on a clinical workstation. The SOC needs to determine whether the activity reached a protected system and what containment would mean for patient care.

This is a proposed exercise based on the capstone’s investigation and mitigation plan. No live incident or patient data is represented.

## Reconstruct the sequence

| Owner | Question | Evidence to request |
| --- | --- | --- |
| Endpoint support | Which process started the activity and under whose account? | EDR process timeline, parent process, signed-in user, file changes and attempted connections |
| SOC analyst | Did the traffic cross a security boundary? | Match timestamps, source, destination and service against firewall allow or deny events in the SIEM. Record the matching policy. |
| EHR application owner | Did the account authenticate or access records? | Compare authentication events with application audit entries for the user and workstation. Record gaps in logging. |
| Clinical lead and IT operations | What would workstation isolation interrupt? | Identify active clinical tasks, an alternate workstation and a point of contact for continuity of care. |

## Decisions to rehearse

- **The firewall denied the connection.** Preserve the denial and investigate the endpoint alert. Check for other successful sessions before drawing a conclusion about record access.
- **A connection succeeded.** Compare the flow with the approved application path. Review application audit records before escalating a potential exposure to the privacy lead.
- **Evidence supports endpoint compromise.** Coordinate isolation with the clinical lead, preserve the endpoint timeline and review affected sessions. Revoke compromised access and correct any overly broad firewall rule.
- **Files were altered or encrypted.** Have IT operations restore affected systems from a verified backup. Ask the application owner to validate data integrity and the clinical workflow before returning the service to use.

## Handoff and lessons learned

The analyst should record the affected device and identity, confirmed activity, evidence gaps, containment owner and next decision. During the debrief, compare detection and escalation times, identify missing logs and assign owners for rule changes, EDR tuning and staff training.

**Exercise outcome to look for** — The team can explain separately whether the endpoint was compromised, whether traffic reached the protected zone and whether any record access was observed.
