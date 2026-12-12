# Azure Cloud Migration & Security Architecture

Graduate-level academic portfolio project for ISM530 — Enterprise Cyber Security at Colorado State University Global, dated February 8, 2026.

## Overview

This case study proposes a phased Microsoft Azure migration and enterprise security strategy for First Contact Solutions, a fictitious contact center with on-premises infrastructure, branch offices, and remote employees. The Module 8 report integrates the Module 2 and Module 5 milestones and organizes recommendations around four core security areas.

[Read the complete academic report](docs/Academic_Report.md)

## Security architecture and strategy

| Area | Proposed approach |
| --- | --- |
| Planning | Risk-based migration, NIST Risk Management Framework, security control families, and stakeholder reporting |
| Network access | Microsoft Entra Private Access for identity-first Zero Trust Network Access (ZTNA); Azure Virtual WAN for encrypted site-to-site VPN connectivity in a hub-and-spoke model |
| Access control | Hybrid role-based and attribute-based access control (RBAC + ABAC), least privilege, MFA, contextual conditions, just-in-time access, and audit logging |
| Security operations | Continuous monitoring, Microsoft Sentinel (SIEM), security baselines, endpoint monitoring, and weekly CIO/CISO reporting |

## Frameworks referenced in the original report

- NIST SP 800-37 Rev. 2 — Risk Management Framework
- NIST SP 800-53 Rev. 5 — Security and privacy controls
- NIST SP 800-207 — Zero Trust Architecture
- NIST SP 800-162 — Attribute Based Access Control
- NIST SP 800-63-4 — Digital identity guidelines
- NIST SP 800-137 — Information security continuous monitoring

## Skills demonstrated

Cloud security planning, enterprise network architecture, identity and access management, risk management, security operations planning, technical research, and executive communication.

## Scope and evidence

This is an academic design and recommendations exercise, not a production migration or hands-on deployment. The recovered source is a 14-page academic report; no Azure configuration files, deployment logs, measured outcomes, or lab screenshots were supplied. The report preserves the original historical academic wording and citations. No new implementation or independent validation of the cited standards or services was performed for this portfolio presentation.
