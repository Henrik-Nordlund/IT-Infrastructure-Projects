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

### Risk-Based Conditional Access – Policy Configuration

The Conditional Access policy creation interface was inspected to examine how identity risk signals can be incorporated into access control decisions.

The following risk conditions were available:

- **User risk:** Evaluates the likelihood that a user account has been compromised.
- **Sign-in risk:** Evaluates the likelihood that a sign-in session has been compromised.
- **Agent risk:** Evaluates the likelihood that an agent is exhibiting anomalous behavior.
- **Insider risk:** Assesses user risk based on data-related activities through Microsoft Purview Insider Risk Management.

User risk and Sign-in risk were identified as configurable conditions within standard Conditional Access policies.

The tenant contained four existing user-created Conditional Access policies. No dedicated risk-based policies were configured at the time of inspection.

No new policies were created or existing policies modified during this investigation.

#### Risk Condition Configuration

The Conditional Access policy interface was examined to identify the available configuration options for User risk and Sign-in risk.

Both conditions provide a Yes/No configuration toggle and allow policies to target specific risk levels.

**User risk levels:**
- High
- Medium
- Low

**Sign-in risk levels:**
- High
- Medium
- Low
- No risk

Sign-in risk is generated based on real-time risk detections.

This demonstrates how identity risk signals can be incorporated into Conditional Access policies to enforce different access requirements depending on the assessed risk level.

No policy configuration was saved or activated during this investigation.

**Insider risk**

The Conditional Access interface also provides an Insider risk condition integrated with Microsoft Purview Insider Risk Management and Adaptive Protection.

Insider risk evaluates users based on risky data-related activities and supports three risk levels:

- Elevated
- Moderate
- Minor

These risk levels are assigned through Adaptive Protection and can be used as conditions in Conditional Access policies.

#### Grant Controls

The Grant controls section was examined to identify the available access enforcement options in Conditional Access.

The interface provides two primary access decisions:

- Block access
- Grant access

Grant access can be configured with requirements such as:

- Multifactor authentication
- Authentication strength
- Compliant device
- Microsoft Entra hybrid joined device
- Approved client app
- App protection policy
- Password change
- Risk remediation
- Identity verification

When multiple grant controls are selected, the policy can require either all selected controls or at least one of them.

The **Require risk remediation** control is particularly relevant to Identity Protection, as it allows access enforcement to be linked to risk remediation requirements.

No policy configuration was saved or activated during this investigation.

#### Session Controls

The Session controls section was examined to identify the available options for controlling user sessions after access has been granted.

The available controls include:

- App enforced restrictions
- Conditional Access App Control
- Sign-in frequency
- Persistent browser session
- Continuous Access Evaluation (CAE) customization
- Resilience defaults
- Token protection for sign-in sessions
- Global Secure Access security profiles

App enforced restrictions are supported by Office 365, Exchange Online and SharePoint Online. Global Secure Access security profiles apply only to Global Secure Access resources.

Session controls complement Grant controls by allowing organizations to manage session behavior and limit access within supported cloud applications.

No session controls were configured or activated during this investigation.

**Risk Assessment and Policy Enforcement**

Risk levels are assessed by Microsoft Entra ID Protection, not manually defined by the administrator.

The administrator determines which risk levels should trigger a Conditional Access policy and what access requirements or restrictions should apply.

Microsoft Entra ID Protection analyzes risk signals and detections, assigns a risk level (Low, Medium or High), and makes this assessment available to Conditional Access.

This separation allows organizations to use Microsoft's risk assessment capabilities while retaining control over how each risk level affects access decisions.

## References

- [Microsoft Entra ID Protection Documentation](https://learn.microsoft.com/en-us/entra/id-protection/)
- [What is Microsoft Entra ID Protection?](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- [Export risk data](https://learn.microsoft.com/en-us/entra/id-protection/howto-export-risk-data)
- [Investigate risk](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-investigate-risk)

## Project Status

Planned – Documentation and practical lab implementation.
