# Enterprise Cyber Security

**Module 8: Portfolio Project**  
Adam S. Cubbage  
Colorado State University-Global  
25WB-ISM530-1: Enterprise Cyber Security  
Dr. Turano  
February 8, 2026

> Historical academic report converted from the annotated PDF. Original prose, section numbering, and references are retained; page headers, page numbers, printed contents page, and instructor annotations are omitted. The case describes a proposed architecture for a fictitious organization, not an independently verified deployment.

## 1.0 Introduction

This paper presents the Module 8 Portfolio Project (Turano, 2026), combining the Module 2 and Module 5 milestones into a full security strategy for First Contact Solutions, a fictitious contact center undergoing a cloud migration led by a new CIO. Acting as the organization’s security administrator, the project addresses four core areas—Planning, Network Access, Access Control, and Security Operations—guided by NIST Special Publication 800 series and Microsoft documentation. Each section provides targeted recommendations to modernize the company’s security posture, concluding with key takeaways for executive leadership.

## 2.0 Planning

This section outlines a planning strategy for First Contact Solutions, as a contact center undergoing IT transformation through cloud migration. The approach incorporates procedural and technical controls (Easttom, 2018), applies the Six Ps framework—planning, policy, programs, protection, people, and project management (Whitman & Mattord, 2022)—and aligns with NIST Special Publications 800‑53r5 (NIST, 2020) and 800‑37r2 (NIST, 2018). The section proceeds with an organizational overview, followed by challenges, strategy, and key planning takeaways.

### 2.1 Organizational Overview

First Contact Solutions is a mid-sized contact center offering customer support, virtual reception, and answering services via voice, chat, and email. Headquarters hosts on-premises infrastructure and offices for IT, HR, Operations, QA, and Compliance. Most frontline staff work remotely using company-issued devices with secure access to internal systems. Current operations rely on legacy applications, but leadership has approved a phased migration to Microsoft Azure to enhance scalability, resilience, and centralized analytics.

### 2.2 High-Level Security Challenges

First Contact Solutions is modernizing its infrastructure with input from internal stakeholders, clients, and technology partners. To minimize risk during migration, the organization must address the following security challenges:

- Legacy system vulnerabilities:
  - Outdated applications may lack modern controls, complicating patching and integration.
- Limited visibility:
  - Without centralized logging, threats may go undetected and delay incident response.
- Complex access controls:
  - Hybrid environments increase the risk of inconsistent permissions and a broader attack surface.
- Unclear cloud responsibilities:
  - Azure integration requires clearly defined responsibilities for access, configuration, and monitoring.
- Regulatory compliance:
  - Security controls must meet legal and client expectations throughout migration.

### 2.3 Strategy

First Contact Solutions uses a risk-based approach (NIST, 2020), emphasizing control families such as Planning (PL), Program Management (PM), Risk Assessment (RA), Assessment and Authorization (CA), and Awareness Training (AT). To minimize risk and avoid disruption, migration should be incremental and prioritized by risk impact, business continuity, compliance, and organizational readiness (NIST, 2018)

Key considerations:

- Follow the Risk Management Roadmap (RMF) to guide all migration phases with defined security priorities (NIST, 2018).
- Implement Roll Based Access Control (RBAC) for baseline permissions and enforce the Principle of Least Privilege (PoLP) to meet security requirements for logging, access, configuration, and incident response (NIST, 2020).

### 2.4 Planning Takeaways

As First Contact Solutions transitions to the cloud under new CIO leadership, frequent reporting and open communication are essential. An Agile-inspired approach can support task prioritization and keep stakeholders engaged. Status updates, risks, and recommendations should be regularly shared with IT leadership.

## 3.0 Network Access

This section outlines how the new CIO of First Contact Solutions can enable secure cloud access for remote workers without exposing application ports and maintain always-on connectivity between branch offices and HQ. Azure Virtual WAN supports a hub-and-spoke site-to-site VPN model (Microsoft, n.d.), while Entra Private Access and NIST SP 800-207 justify a Zero Trust Network Access (ZTNA) approach for remote access (Microsoft, 2025; Rose et al., 2020). The sections that follow summarize recommended tools, architecture, and rationale.

### 3.1 Remote Worker Network Access (No Exposed Ports)

Easttom (2018) categorizes cybersecurity defenses as either procedural or technical. Guided by NIST SP 800-207, Zero Trust Network Access (ZTNA) shifts remote access to a technical, policy-driven model. Microsoft Entra Private Access implements ZTNA by verifying user identity, device posture, and enforcing multi-factor authentication (MFA) before granting session-based access to approved resources (Microsoft, 2025). This brokered approach avoids exposing application ports, reduces reliance on traditional VPNs, and lowers overall access risk. As a result, First Contact Solutions can focus procedural efforts on initiatives like Security Education, Training, and Awareness (SETA).

### 3.2 Branch Office Always-On Connectivity to HQ

Whitman and Mattord (2022) note that VPN-based solutions prevent exposure by encrypting inter-site traffic. To maintain continuous, secure connectivity between branch offices and HQ, First Contact Solutions can use Azure Virtual WAN. This service provides encrypted, always-on site-to-site VPN tunnels within a hub-and-spoke architecture that centralizes routing, policy enforcement, monitoring, and segmentation (Microsoft, n.d.). This reduces the risk of unencrypted traffic and misconfigured branch networks.

### 3.3 Network Access Takeaways

The new CIO identified two priorities: secure remote access without exposing application ports, and continuous connectivity between branch offices and HQ. This paper proposes a cloud-based solution that meets both goals. Entra Private Access delivers an identity-first ZTNA model, while Azure Virtual WAN provides centralized, always-on site-to-site VPN connectivity. Together, these tools reduce risk and simplify management. By leveraging Microsoft’s integrated environment, First Contact Solutions can streamline operations, support client expectations, and uphold regulatory compliance.

## 4.0 Access Control

This section presents an access control strategy for First Contact Solutions that supports both internal and remote users. In response to the CIO’s request, the CISO must identify key focus areas and recommend an appropriate model. Using NIST SP 800-63-4 and SP 800-162, the strategy emphasizes identity assurance and attribute-based access control (ABAC). The subsections outline critical areas and propose a hybrid model, followed by key takeaways.

### 4.1 Access Control Focus Area

A hybrid model combining RBAC and ABAC enables First Contact Solutions to grant role-based access while enforcing contextual conditions (e.g., employment status, device trust, location, and resource type). Paired with an identity-first ZTNA approach, this strategy strengthens security for both on-site and remote users.

Key considerations:

- Centralize identity management for streamlined login and account control.
- Enforce strong passwords and MFA to support the PoLP.
- Apply just-in-time access with time limits and context-aware checks.
- Conduct regular audits and enable continuous monitoring.

### 4.2 Access Control Model for Remote and Office Users

A layered RBAC + ABAC model suits First Contact Solutions by granting access based on job roles and contextual conditions (NIST, 2014). Centralized enforcement and audit logging ensure consistent policy application. This approach supports both office and remote users by enabling fine-grained permissions, assurance levels, and risk-based authentication (NIST, 2025). Office users benefit from trusted locations and devices, while remote users face stricter conditions—such as requiring secure connections and MFA.

### 4.3 Access Control Takeaways

The access control strategy prioritizes centralized identity management, strong authentication, assurance-level alignment, context-aware enforcement, just-in-time privileged access, and continuous monitoring with regular audits. A layered RBAC + ABAC model enables First Contact Solutions to support secure remote access by assigning baseline permissions through roles and enforcing risk-based conditions using dynamic attributes such as location, device trust, employment status, and data sensitivity.

## 5.0 Security Operations

This section outlines how First Contact Solutions can enforce security standards and provide weekly reports to the CIO and CISO. The implementation approach is guided by NIST SP 800-137 (NIST, 2011), while operational controls align with NIST SP 800-53 (NIST, 2020). The subsections below present recommended standards, implementation strategies, reporting structure, and key takeaways.

### 5.1 Recommended Security Standards

To ensure consistent enforcement of security practices, First Contact Solutions can adopt the NIST Risk Management Framework (NIST, 2018), which outlines the steps: Prepare, Categorize, Select, Implement, Assess, Authorize, and Monitor. This structured approach supports a layered, risk-based strategy across systems, processes, and organizational levels. Key control families (NIST, 2020) include Audit and Accountability (AU), Incident Response (IR), System and Information Integrity (SI), Assessment and Authorization (CA), System and Communications Protection (SC), and Physical and Environmental Protection (PE). These standards define control baselines, assign enforcement responsibilities, and promote continuous reassessment to ensure alignment with evolving threats and business objectives.

### 5.2 Implementation Approach

NIST SP 800-137 outlines a six-step Information Security Continuous Monitoring (ISCM) process: define the strategy, establish and implement the program, analyze and report findings, respond to results, and review and update the program (NIST, 2011). At First Contact Solutions, this approach complements identity-first ZTNA by enabling real-time threat detection through Microsoft's SIEM tool, Sentinel. Security baselines are set, endpoint behavior is monitored, and alerts are automated—ensuring continuous visibility and rapid response. Collected data is then aggregated for executive reporting. Network security baselines are established, threat detection is automated, and endpoint behavior is tracked. This data is then collected and summarized for reporting.

### 5.3 Weekly Security Reporting for CIO and CISO

The CIO and CISO require weekly reports highlighting detected unauthorized components and the corrective actions taken. Reports should include key metrics such as top risks, incidents, vulnerabilities, identity and access signals, control health, and action plans. A dashboard with graphs and risk summaries can highlight trends like policy violations, malware alerts, failed logins, and patch compliance. These reports keep leadership informed with clear, actionable insights that support data-driven risk decisions.

### 5.4 Security Operations Takeaways

First Contact Solutions’ security operations follow NIST frameworks to standardize implementation, enforcement, and reporting. These measures enable continuous monitoring, real-time threat detection, and informed risk decisions. Selected control families and a structured risk lifecycle support the consistent enforcement of risk-based controls across operations.

## 6.0 Conclusion

This paper applied NIST-based frameworks to support First Contact Solutions in adopting Microsoft Azure for cloud operations. Risk-informed planning and well-defined control families help establish a secure foundation and clarify stakeholder expectations. The network access strategy ensures always-on, secure connectivity for both office and remote users, with no exposed ports. A hybrid access control model, combining static role-based and dynamic attribute-based policies, enables fine-grained enforcement. Security operations integrate continuous monitoring and identity-first Zero Trust Network Access (ZTNA), strengthening resilience. Together, these layered strategies enable scalable and secure cloud operations.

## References

Easttom, C. (2018). Network defense and countermeasures: Principles and practices (3rd ed.). Pearson.

Microsoft. (n.d.). Virtual WAN documentation. Microsoft Learn. Retrieved January 14, 2026, from https://learn.microsoft.com/en-us/azure/virtual-wan/

Microsoft. (2025, February 21). Learn about Microsoft Entra Private Access. Microsoft Learn. https://learn.microsoft.com/en-us/entra/global-secure-access/concept-private-access

National Institute of Standards and Technology. (2011). Information security continuous monitoring (ISCM) for federal information systems and organizations (Special Publication 800-137). U.S. Department of Commerce. https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-137.pdf

National Institute of Standards and Technology. (2014, January). Guide to attribute based access control (ABAC) definition and considerations (NIST Special Publication 800-162). U.S. Department of Commerce. https://doi.org/10.6028/NIST.SP.800-162

National Institute of Standards and Technology. (2018). Risk management framework for information systems and organizations: A system life cycle approach for security and privacy (NIST Special Publication 800-37, Rev. 2). U.S. Department of Commerce. https://doi.org/10.6028/NIST.SP.800-37r2

National Institute of Standards and Technology. (2020). Security and privacy controls for information systems and organizations (NIST Special Publication 800-53, Revision 5). U.S. Department of Commerce. https://doi.org/10.6028/NIST.SP.800-53r5

National Institute of Standards and Technology. (2025, July). Digital identity guidelines (NIST Special Publication 800-63-4). U.S. Department of Commerce. https://doi.org/10.6028/NIST.SP.800-63-4

Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020, August). Zero trust architecture (NIST Special Publication 800-207). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-207

Turano, J. (2026, February). Module 8: portfolio project. 25WB-ISM530. Canvas Student.

Whitman, M. E., & Mattord, H. J. (2022). Principles of information security (7th ed.). Cengage Learning.
