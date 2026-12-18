# A clinical workstation triggers an EDR alert

[Healthcare architecture](README.md) · [Pilot evaluation](pilot-evaluation.md)

**Tabletop scenario** — An endpoint alert flags unusual process activity on a workstation that clinicians use to access patient records. The firewall shows a denied connection to a protected server. Is that enough to close the alert?

I would keep the investigation open. The denial accounts for one connection. I still need to understand what ran on the workstation and whether the account accessed records through an approved application.

## Reconstruct the activity

| Question | Who I’d work with | Evidence to compare |
| --- | --- | --- |
| What started the process? | Endpoint support | Parent process, signed-in user, file changes and connection attempts in the EDR timeline. |
| Which connections succeeded? | SOC analyst | Firewall decisions and matching source, destination, time and service in the SIEM. |
| Did the account view a record? | EHR application owner | Authentication history and application audit entries for the user, session and workstation. |
| What would isolation interrupt? | Clinical lead and IT operations | Active tasks and availability of another workstation for the care team. |

If the EHR audit trail is incomplete, I would document the missing time period and involve the privacy lead. A gap in logging leaves the question of record access unresolved.

## Containment and recovery

If the evidence supports compromise, I would coordinate isolation with the clinical lead and identify an alternate workstation for patient care. Endpoint support would preserve the event timeline while the identity team reviewed sessions and revoked compromised access.

If files were altered or encrypted, IT operations would restore affected systems from a verified backup. Before returning them to service, I’d ask the application owner to validate data integrity and complete the clinical task that was interrupted.

## What I would hand off

The next analyst should be able to tell which activity was confirmed, what remains unknown about record access and who owns the next decision. In the debrief, I would flag missing logs, delayed escalation and any clinical dependency that slowed containment.

*This exercise expands on the investigation and mitigation section of my capstone. It uses no live incident data or patient records.*
