 ## ZTA Component Definitions

**1. Affirm (Verify Explicitly)**
**2. Access (Based on Privilege)**
**3. Assume (Act as Network is Compromised**


## Use Least Privilege

Policy Engine (PE) decides ultimate decision to grant, deny or permanently revoke access. In regards to Golden State Water Treatment Facility, water treatment technicians (for example) will be limited to accessing sample data while operators will have access to sample data, system operation and equipment monitoring networks.

##Policy Requirement Table

| Resource            | Signal (Inputs)       |  Condition         | Enforcement    |
|---------------------|-----------------------|--------------------|----------------|
| Water-Sample-       | Certificate +         | Must be "VALID"    | ALLOW (via     |
| Results Database    | MAC Address Validation| AND "Group LabData"| Identity-Aware)|



##Git Repository Metadata

Project: Lab 6 - Zero Trust Policy

Filename: ZT-Policy-Profile.md

Commit Message: "docs: profile is used for educational purposes. <https://github.com/ambjlou>" 

Due Date: Feb 27, 2026