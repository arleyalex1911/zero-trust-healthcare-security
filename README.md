# Arley Alexandre · Zero Trust for Healthcare

**Western Governors University · Graduate cybersecurity capstone**

A clinician needs access to the electronic health record (EHR) system. How much of the rest of the network should that workstation be able to reach?

I designed a segmentation and endpoint monitoring plan for a modeled healthcare provider with approximately **100 Windows endpoints and 10 critical servers**. My main concern was how to reduce the reach of a compromised workstation without interrupting patient care.

[Case study (PDF)](Zero_Trust_Healthcare_Capstone_Case_Study.pdf) · [Pilot and evaluation plan](pilot-evaluation.md) · [Incident response tabletop](incident-response.md)

## Where I drew the boundaries

In the [original flat network](diagrams/current_flat_network.png), a workstation could reach systems outside its clinical role. I separated user workstations, servers holding electronic protected health information (ePHI), medical devices and management systems into distinct zones.

[![Proposed network zones and the firewall controlling traffic between them](diagrams/proposed_zero_trust_architecture.png)](diagrams/proposed_zero_trust_architecture.png)

My proposed firewall policy allows documented clinical and business traffic between zones and denies other interzone connections by default. The difficult part is identifying dependencies. If the team overlooks a service the EHR relies on, a rule can work exactly as written and still prevent a clinician from opening a chart.

That’s why I paired two checks in the pilot. Have a clinical application owner complete an approved EHR workflow, then confirm that the workstation cannot reach an unrelated protected service. Both checks need to pass.

## What the SOC would see

I proposed collecting process, connection and sign-in events through endpoint detection and response (EDR). An analyst could then compare that timeline with firewall and application records in the SIEM.

Each source answers a different question. The endpoint shows what ran. The firewall shows whether the connection crossed a zone boundary. The EHR audit trail helps establish whether the account viewed a patient record.

[Walk through a simulated workstation alert](incident-response.md)

## How I would evaluate the design

The [16-week pilot plan](pilot-evaluation.md) explains how I would measure access, agent coverage and detection time. It also covers a decision the percentages alone can’t settle. If five workstations lack coverage, does it matter which five?

## Project scope

I used NIST SP 800-207 and SP 800-53 to frame the design and considered HIPAA Security Rule requirements for access and audit controls. This was an academic proposal. The project did not include a production deployment, measured risk reduction or a compliance audit.

[Strategic CTI Portfolio](https://github.com/arleyalex1911/strategic-cti-portfolio) · [SOC Analyst Portfolio](https://github.com/arleyalex1911/SOC-Analyst-Portfolio)

*Adapted from my graduate capstone proposal and final submission. AI assisted with drafting and editing the portfolio pages.*
