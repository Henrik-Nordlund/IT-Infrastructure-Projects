# Lab 7 - Entra ID Protection - Risk Analysis & Reporting

## Project Overview

This lab explores Microsoft Entra ID Protection and its role in identity and access management (IAM), focusing on the identification, assessment, investigation and remediation of identity-related risks.

The lab combines theoretical understanding with practical configuration and investigation in a Microsoft 365 / Microsoft Entra ID environment.

## Objectives

- Understand the purpose and capabilities of Microsoft Entra ID Protection.
- Understand the distinction between User Risk and Sign-in Risk.
- Explore risk detection types and risk levels.
- Understand how identity risks can be addressed through Conditional Access.
- Investigate risky users and sign-ins.
- Explore available risk reports and data export capabilities.
- Document investigation procedures, findings and remediation methods.

## Technologies & Services

- Microsoft Entra ID
- Microsoft Entra ID Protection
- Microsoft Entra Conditional Access
- Microsoft 365 Developer Sandbox

## Lab Scope

### 1. Identity Protection – Fundamentals

- Identity-based threats and risks.
- User Risk vs. Sign-in Risk.
- Risk detection types.
- Risk levels: Low, Medium and High.
- Identity Protection architecture and capabilities.

### 2. Risk Detection & Investigation

- Risky Users report.
- Risky Sign-ins report.
- Risk Detection details.
- Investigation of suspicious sign-in activity.
- Understanding risk indicators and detection context.

### 3. Risk-Based Conditional Access

- Risk-based access policies.
- User Risk and Sign-in Risk conditions.
- Authentication and access requirements.
- Integration between Identity Protection and Conditional Access.

### 4. Risk Remediation

- Reviewing and managing risky users.
- Password reset and secure authentication.
- Dismissing or confirming risk where appropriate.
- Revoking sessions.
- Understanding the remediation workflow.

### 5. Risk Reporting & Data Export

- Available risk reports.
- Exporting risk-related information.
- Understanding exported data and available fields.
- Reporting capabilities and limitations.

## Documentation & Findings

The lab documentation will include:

- Configuration steps and relevant screenshots.
- Observations from the lab environment.
- Examples of risk investigation and remediation.
- Relevant security considerations.
- Limitations imposed by licensing and sandbox capabilities.

## Security Considerations

Identity Protection is an important component of a broader identity security strategy.

The lab highlights the importance of continuous risk monitoring, risk-based access decisions and appropriate remediation procedures.

No real personal information, credentials or sensitive organizational data will be published in this repository.


#### Risky Users – Initial Assessment

The initial assessment of the tenant showed 21 users
classified as No risk (100%).

No users were classified as Low, Medium or High risk
at the time of inspection.

This provides a baseline for understanding how
Microsoft Entra ID Protection presents user risk
information in the environment.

#### Risk Detections – Investigation

The Risk Detections report was inspected. No risk
detection records were available in the tenant at
the time of investigation.

Microsoft Entra ID Protection provides 23 detection
types covering identity-related threats and anomalous
activities, including:

- Anonymous and malicious IP addresses
- Atypical and impossible travel
- Password spray
- Device code phishing
- Anomalous tokens
- Suspicious MFA activity
- Suspicious inbox manipulation
- Unfamiliar sign-in properties
- Microsoft Entra threat intelligence

The report supports CSV exports of up to 250,000
records. Larger datasets can be retrieved through
reporting APIs.

## References

- [Microsoft Entra ID Protection Documentation](https://learn.microsoft.com/en-us/entra/id-protection/)
- [What is Microsoft Entra ID Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [Export risk data](https://learn.microsoft.com/en-us/entra/id-protection/howto-export-risk-data)
- [Investigate risk](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-investigate-risk)

## Project Status

Planned – Documentation and practical lab implementation.
