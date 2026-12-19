# Health Informatics Coursework: Epic Implementation and Health Data Exchange

Graduate coursework, M.S. Health Informatics, Regis University (2026)

Two design projects from my master's program. Both are **graduate case studies built on course scenarios**: the clinic, health network and people named in them are not real organizations or patients.

## 1. Epic Implementation Plan: Family Medicine Clinic (MSHI 635)

A 12-month plan for moving a 13-provider family-medicine clinic (about 36,000 visits a year) from Ensora to Epic as it joins a regional health network.

- Mapped a physician's visit before and after the move, across pre-visit, visit and post-visit steps, and matched each pain point (paper referrals, unindexed PDFs, clicking between screens) to an Epic Ambulatory tool
- Planned stakeholder engagement for 16+ groups with an influence/interest matrix, a steering committee and a superuser network
- Put patient-record (MPI) cleanup ahead of the mock data conversions, so testing and training would run on clean data
- Laid out testing (unit, integration, workflow), role-based training, a go-live command center and 30/60/90-day optimization, with success measures for patient portal adoption, care-gap closure and chart-review time

![Epic future-state workflow map](images/epic-future-state-workflow.jpg)

## 2. Health Data Exchange Design: Rural Health Network (MSHI 645)

A design for how two hospitals on different EHRs, a community clinic and small practices could share patient data without replacing their systems, using the OpenHIE framework.

- Chose a Client Registry (patient matching), a Shared Health Record and a Health Management Information System for the first phase, and deferred other registries
- Specified the interoperability layer: translation between HL7 v2 and FHIR, LOINC mapping for lab results, and secure node authentication
- Identified the central interoperability layer as a single point of failure and set monitoring and failover requirements

![Health data exchange architecture](images/hie-architecture-design.jpg)

## Related

- Real client project: [EHR Go-Live Job Aids: Porch Light Health Capstone](https://github.com/MandaSajanKumar/plh-ehr-golive-job-aids)

## Author

Sajan Kumar Manda · [LinkedIn](https://www.linkedin.com/in/sajan-kumar-manda) · sajankumarmanda08@gmail.com
