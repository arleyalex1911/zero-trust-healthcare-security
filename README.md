# Zero Trust for healthcare · Network segmentation and endpoint response

**Arley Alexandre** · Western Governors University · Graduate cybersecurity capstone

How do you limit what a compromised workstation can reach while keeping patient records available to clinicians? I designed a segmentation policy, an endpoint monitoring standard and a response plan for a modeled healthcare provider with **approximately 100 Windows endpoints and 10 critical servers**.

[Four-page case study (PDF)](Zero_Trust_Healthcare_Capstone_Case_Study.pdf) · [Pilot and evaluation plan](pilot-evaluation.md) · [Incident response tabletop](incident-response.md)

> **Design decision**  
> Permit documented clinical and business traffic across zones. Deny other interzone connections by default. Before expanding the pilot, have clinical application owners confirm that staff can still complete essential electronic health record (EHR) workflows.

## From a flat network to controlled access

[![Proposed architecture separating user workstations, protected servers, medical devices and management systems](diagrams/proposed_zero_trust_architecture.png)](diagrams/proposed_zero_trust_architecture.png)

[Compare the original flat network](diagrams/current_flat_network.png) · [Open the proposed design at full size](diagrams/proposed_zero_trust_architecture.png)

| Risk in the modeled environment | Design choice | How I would evaluate it |
| --- | --- | --- |
| A workstation can reach unrelated clinical systems | Route interzone traffic through a next-generation firewall and allow documented flows only | Pair an approved EHR workflow with an unauthorized server access attempt. Verify both outcomes. |
| An endpoint alert gives limited information about patient data exposure | Correlate endpoint detection and response (EDR) events with firewall decisions and application audit records in the SIEM | Reconstruct which process ran, which connection succeeded and whether the application recorded access to a patient record. |
| A vendor account has broader access than its support task requires | Document the systems and services each vendor needs | Confirm that the approved support task works and that an out-of-scope request is denied and logged. |

## What would justify a wider rollout?

I planned a **16-week rollout** with four stages covering inventory, design, pilot testing and evaluation. The pilot would check placement of every identified system hosting electronic protected health information (ePHI), assess EDR coverage against a **95% threshold** and measure how quickly analysts detect test incidents.

The main operational risk is interrupting care with an overly restrictive rule. If an approved EHR workflow fails, I would pause expansion and have the application owner and network engineer identify the missing dependency before retesting.

[Review the pilot criteria and measurement examples →](pilot-evaluation.md)

## How would the SOC handle an alert?

A firewall denial can establish that a connection was blocked. It leaves open whether the same account used another route to access records. My [tabletop walkthrough](incident-response.md) follows a clinical workstation alert from the first process event through containment, recovery and review.

## Scope and related work

This academic design draws on NIST SP 800-207, NIST SP 800-53 and HIPAA Security Rule considerations. The metrics are proposed evaluation criteria. No production deployment, measured risk reduction or compliance determination is claimed.

[Strategic CTI Portfolio](https://github.com/arleyalex1911/strategic-cti-portfolio) · [SOC Analyst Portfolio](https://github.com/arleyalex1911/SOC-Analyst-Portfolio)
