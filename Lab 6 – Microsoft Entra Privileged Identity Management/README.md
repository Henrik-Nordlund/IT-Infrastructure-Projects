# Lab 6 – Microsoft Entra Privileged Identity Management

## Overview

This lab explores the implementation of Microsoft Entra Privileged Identity Management (PIM) to manage and control privileged access within a Microsoft-based enterprise environment.

The lab builds upon the identity infrastructure, administrative roles and security controls established in previous labs within the fictional company Nordlund Industries. This company serves as the enterprise environment throughout my Microsoft infrastructure and security labs. See the previous labs focused on RBAC and Least Privilege and Microsoft Entra Conditional Access for reference.

The primary focus here is to reduce standing administrative privileges and implement time-limited access to privileged roles, thereby increasing control and reducing the risks associated with unnecessary administrative privileges.

The lab also explores approval-based role activation, separation of duties and the use of audit logs to establish accountability for privileged access.

## Business Scenario

Nordlund Industries has established a corporate identity structure, role-based access control (RBAC), endpoint management and Conditional Access policies.

However, permanent administrative role assignments may expose the organisation to unnecessary security risks. A compromised administrative account with permanently active privileges could provide an attacker with immediate access to sensitive security configurations.

To reduce these risks, the organisation intends to introduce Privileged Identity Management, allowing administrators to activate privileged roles when required rather than maintaining permanent active access.

The Security Administrator role was selected for the initial implementation of PIM. The organisation also intends to evaluate whether an approval-based activation process can provide an additional layer of control over privileged access.

## Objectives

The objective of this lab is to demonstrate my ability to:

- Distinguish between eligible and active role assignments.
- Reduce standing administrative privileges.
- Implement Just-in-Time (JIT) privileged access.
- Configure role activation and assignment requirements.
- Implement and evaluate approval-based role activation.
- Verify administrative access before, during and after role activation.
- Apply separation of duties within the privileged access management process.
- Monitor privileged role assignments and activation events through audit logs.
- Preserve emergency administrative access.

## Lab Environment

- Fictional organisation: Nordlund Industries
- Microsoft 365 E5 Developer tenant
- Microsoft Entra ID
- Microsoft Entra Privileged Identity Management
- Existing administrative test accounts
- Existing Conditional Access policies
- Microsoft Authenticator

### Administrative Accounts

| Account | Role | Function within the lab |
|---|---|---|
| Erik Holm | Security Administrator | Eligible administrator requesting privileged access |
| Henrik Nordlund (administrative account) | Global Administrator | PIM configuration and approval of activation requests |
| Emergency Access Administrator | Global Administrator | Emergency administrative access |

The existing Helpdesk Administrator and User Administrator assignments were retained without modification.

## Implementation and Verification

### 1. Review Existing Administrative Role Assignments

The administrative roles and assignments established in previous labs were reviewed to identify suitable candidates for conversion from permanently active to eligible assignments.

The existing administrative structure included:

- Global Administrator
- Security Administrator
- Helpdesk Administrator
- User Administrator

The Security Administrator role assigned to Erik Holm was selected for the initial implementation of Privileged Identity Management.

Unlike the administrative unit-scoped Helpdesk Administrator and User Administrator roles, the Security Administrator role was assigned at the tenant level.

Reducing standing privileges associated with this role was therefore considered a suitable starting point for the implementation of PIM.

<img width="1532" height="730" alt="Existing active administrative role assignments prior to the implementation of Privileged Identity Management" src="https://github.com/user-attachments/assets/b5f61df8-0660-4793-b814-e5e6922637d1" />  

*Figure 1 – Existing active administrative role assignments prior to the implementation of Privileged Identity Management.*

### 2. Configure Eligible Role Assignments

The existing permanent active Security Administrator role assignment for Erik Holm was converted to a permanent eligible assignment using Microsoft Entra PIM.

An eligible assignment allows a user to activate a privileged role when required, subject to the activation requirements configured for that role.

Unlike a permanent active assignment, an eligible assignment does not continuously provide the administrative privileges associated with the role.

<img width="1547" height="902" alt="Update assignments Erik Holm" src="https://github.com/user-attachments/assets/42d06ebe-4318-4bc5-a441-2febc49712ed" />

*Figure 2 – Modification of the existing Security Administrator role assignment for Erik Holm.*

The assignment type was changed from Active to Eligible.

Permanent eligibility was retained to reflect Erik Holm's ongoing responsibilities as a member of the organisation's security administration function.

<img width="1557" height="722" alt="Erik Holm Is eligible" src="https://github.com/user-attachments/assets/3e8836fb-eed3-4d60-83ef-b89e6bc30f91" />

*Figure 3 – Security Administrator role listed under Eligible assignments.*

The conversion was verified by confirming that Erik Holm appeared under Eligible assignments and was no longer listed under Active assignments.

<img width="1552" height="731" alt="Erik Holm is not active" src="https://github.com/user-attachments/assets/86bfd33b-092d-4eab-ae8f-460f01571f0d" />

*Figure 4 – Active administrative role assignments following the conversion of the Security Administrator role.*

The membership settings were also reviewed to confirm that the assignment was permanently eligible rather than permanently active.

<img width="1555" height="847" alt="Erik Holm activity details membership settings" src="https://github.com/user-attachments/assets/e4926b92-8252-48dd-91ac-cd75ec31302f" />

*Figure 5 – Membership settings confirming permanent eligibility for the Security Administrator role.*

All other administrative role assignments remained unchanged.

### 3. Configure Role Activation and Assignment Requirements

The existing PIM role settings for Security Administrator were reviewed before implementing additional security controls.

The initial configuration permitted an activation duration of up to eight hours and allowed permanent active role assignments.

<img width="1431" height="852" alt="Securty admin initial settings" src="https://github.com/user-attachments/assets/3671fac0-871c-4647-a4c8-7a08f4ceacdc" />

*Figure 6 – Initial PIM role settings for Security Administrator prior to security hardening.*

#### 3.1 Activation Settings

The maximum activation duration was reduced from eight hours to one hour.

This limits the period during which an administrator can retain elevated privileges following a successful activation request.

The existing requirements for multifactor authentication and activation justification were retained.

For the initial activation test, approval was not required.

<img width="1520" height="890" alt="Edit role settings Security administrator" src="https://github.com/user-attachments/assets/0a065ee2-03e8-4666-8491-8acec6b16110" />

*Figure 7 – Configuration of Just-in-Time activation with a maximum duration of one hour, MFA and mandatory justification.*

#### 3.2 Assignment Settings

Additional restrictions were implemented to reduce the possibility of establishing unnecessary standing administrative privileges.

Permanent active assignments were disabled for the Security Administrator role.

Direct active assignments were restricted to a maximum duration of 15 days, down from the default of 6 months, with requirements for MFA and justification. 

Permanent eligible assignments remained permitted.

<img width="1562" height="891" alt="Hardening security administrator" src="https://github.com/user-attachments/assets/cd5139ca-725d-4a68-829f-1e6c7e9e0fa0" />

*Figure 8 – Hardened assignment settings restricting permanent active assignments and requiring MFA and justification for direct active assignments.*

The distinction between activation duration and active assignment duration is important.

The one-hour activation limit applies when an eligible administrator activates the role through PIM. The 15-day limit applies to direct, time-limited active role assignments.

These settings govern different methods of obtaining administrative privileges.

#### 3.3 Notification Settings

The existing notification settings were reviewed and retained.

Notifications were enabled for relevant recipients in connection with eligible assignments, active assignments and privileged role activation.

These notifications support administrative oversight by providing visibility into changes to privileged access.

<img width="1197" height="861" alt="notification settings role settings security administrator" src="https://github.com/user-attachments/assets/50c8da78-974c-4003-a29b-f24b9b06a9f4" />

*Figure 9 – Notification settings for privileged role assignments and activation events.*

#### 3.4 Verification of Role Settings

Following the configuration changes, the updated role settings were reviewed to verify that the intended security controls had been applied.

| Security control | Initial configuration | Updated configuration |
|---|---|---|
| Maximum activation duration | 8 hours | 1 hour |
| MFA on activation | Required | Required |
| Justification on activation | Required | Required |
| Approval on activation | Not required | Not required during initial test |
| Permanent eligible assignments | Allowed | Allowed |
| Permanent active assignments | Allowed | Not allowed |
| Maximum direct active assignment duration | N6 months for time-limited assignments; permanent assignments permitted | 15 days |
| MFA on direct active assignment | Not required | Required |
| Justification on direct active assignment | Required | Required |

<img width="1202" height="837" alt="saved documentation security hardening" src="https://github.com/user-attachments/assets/de4dd54b-31c5-4b44-b100-67f004a94c30" />

*Figure 10 – Verification of the hardened Security Administrator role settings.*

### 4. Test Just-in-Time Privileged Role Activation

The first test scenario was designed to evaluate whether Erik Holm could activate the Security Administrator role when required and whether administrative access would be removed following deactivation.

The business justification for the activation was a scheduled security review of existing Conditional Access policies at Nordlund Industries.

#### 4.1 Verify Access Before Activation

Erik Holm signed in to the Microsoft Entra admin centre.

During the initial sign-in, the account was required to register and use Microsoft Authenticator in accordance with the existing MFA requirements established in the Conditional Access lab.

An attempt was then made to access Conditional Access without activating the Security Administrator role.

Access was denied with the following error:

> Error code: 401  
> Insufficient privileges to complete the operation.

<img width="1552" height="800" alt="Erik Holm does not have access" src="https://github.com/user-attachments/assets/eece1f2e-e684-4700-a1b7-ddfe99b91240" />

*Figure 11 – Access to Conditional Access denied before activation of the eligible Security Administrator role.*

This confirmed that permanent eligibility alone did not provide the administrative privileges associated with the role.

#### 4.2 Request Privileged Role Activation

Erik Holm navigated to Privileged Identity Management and selected the Security Administrator role under My roles.

The activation duration was set to one hour, corresponding to the maximum duration configured in the PIM role settings.

The following business justification was provided:

> Perform a scheduled security review of existing Conditional Access policies at Nordlund Industries.

<img width="1547" height="907" alt="Activation Panel Erik Holm before activation" src="https://github.com/user-attachments/assets/7814c8f1-d9a5-444e-ba4d-c51c02c2acd1" />

*Figure 12 – Just-in-Time activation request for the Security Administrator role, including activation duration and business justification.*

The activation request was submitted successfully.

As approval was not required in this initial scenario, the role could be activated without intervention from another administrator.

The Security Administrator role subsequently appeared under Active assignments with a defined expiration time.

<img width="1552" height="525" alt="Erik Holm is activated" src="https://github.com/user-attachments/assets/0bfcd628-954e-41bf-9248-b76016470879" />

*Figure 13 – Security Administrator role successfully activated with a time-limited assignment.*

#### 4.3 Verify Administrative Access Following Activation

Following activation, Erik Holm navigated to Conditional Access to perform the scheduled security review.

The account was now able to access the existing Conditional Access policies established in Lab 5.

The following four policies were visible:

- CA-BASE-Block-Legacy-Authentication
- CA-BASE-Require-MFA-AllUsers
- CA-GEO-Block-China
- CA-LAB5-Require-Compliant-Device-Engineering

<img width="1542" height="907" alt="Erik Holm can now see conditional access policies" src="https://github.com/user-attachments/assets/310f45b3-939c-4fac-af20-7bf3d2a17f8d" />

*Figure 14 – Successful access to existing Conditional Access policies following activation of the Security Administrator role.*

No changes were made to the existing Conditional Access policies.

The purpose of the test was to verify the availability of administrative access following role activation rather than to modify the organisation's existing security controls.

#### 4.4 Deactivate the Privileged Role

Following the simulated security review, Erik Holm manually deactivated the Security Administrator role before the configured expiration time.

A subsequent attempt to access Conditional Access was denied.

<img width="1567" height="842" alt="Erik Holm has not got any access any longer" src="https://github.com/user-attachments/assets/744eac9a-0e11-4895-a44e-dd15e17f1b08" />

*Figure 15 – Administrative access denied following manual deactivation of the Security Administrator role.*

This demonstrated that elevated administrative privileges could be removed when no longer required, without waiting for the maximum activation duration to expire.

### 5. Test Approval-Based Privileged Role Activation

The second test scenario introduced an additional security control requiring approval from an authorised approver before the Security Administrator role could be activated.

The purpose was to evaluate how Microsoft Entra PIM can support separation of duties within a privileged access management process.

#### 5.1 Configure Approval Requirements

The activation settings for the Security Administrator role were modified to require approval.

The existing administrative Global Administrator account was designated as the authorised approver.

The previously configured activation requirements remained in place:

- Maximum activation duration of one hour.
- Multifactor authentication.
- Mandatory business justification.

<img width="1566" height="906" alt="separation of duties" src="https://github.com/user-attachments/assets/e9398652-f803-4576-9872-16aaae6667c7" />

*Figure 16 – Configuration of mandatory approval for Security Administrator role activation, with a designated approver.*

This configuration established separate identities for requesting and approving privileged access.

#### 5.2 Submit an Activation Request

Erik Holm submitted a new activation request for the Security Administrator role.

The business justification was:

> Perform a follow-up security review of Conditional Access policies as part of the privileged access management process at Nordlund Industries.

Unlike the initial activation scenario, the role was not immediately activated.

The request remained pending until reviewed by the designated approver.

<img width="1552" height="546" alt="Privileged role activation pending approval" src="https://github.com/user-attachments/assets/457862e9-6fcf-45cf-955a-3f4250ef42d7" />

*Figure 17 – Security Administrator activation request pending approval.*

#### 5.3 Verify Access While Awaiting Approval

Before the activation request was approved, Erik Holm attempted to access Conditional Access.

Access was denied because the Security Administrator role had not yet been activated.

<img width="1567" height="781" alt="Access denied while awaiting approval" src="https://github.com/user-attachments/assets/3ae753b8-ba9a-4177-bf99-28764995ecb5" />

*Figure 18 – Access to Conditional Access denied while the privileged role activation request was awaiting approval.*

This confirmed that submitting an activation request was not sufficient to obtain elevated administrative privileges when approval was required.

#### 5.4 Review and Approve the Activation Request

The designated approver signed in using the separate Global Administrator account and navigated to the PIM approval interface.

The pending activation request was reviewed, including:

- Requested administrative role.
- Identity of the requestor.
- Business justification.
- Requested activation period.

The request was approved with the following justification:

> Approved for a scheduled follow-up security review of existing Conditional Access policies at Nordlund Industries.

<img width="1552" height="891" alt="Privileged role activation approved" src="https://github.com/user-attachments/assets/231342a6-42ae-4933-9c08-3c1d0994a462" />

*Figure 19 – Review and approval of the Security Administrator activation request by the designated approver.*

The approval process demonstrated how privileged access can be subject to administrative oversight before elevated permissions are granted.

#### 5.5 Verify Role Activation Following Approval

Following approval, Erik Holm reviewed the active role assignments in Microsoft Entra PIM.

The Security Administrator role was now listed as Activated, with a defined expiration time.

<img width="1550" height="442" alt="Privileged role activated following approval" src="https://github.com/user-attachments/assets/05ab9e0e-6801-4e5d-988c-0998c1fc2cc6" />

*Figure 20 – Successful activation of the Security Administrator role following approval.*

The expiration time reflected the one-hour activation period following approval.

#### 5.6 Verify Administrative Access Following Approval

Erik Holm subsequently attempted to access the existing Conditional Access policies.

Initially, access was still denied despite the role being listed as active.

Following a browser page refresh, the Conditional Access policies became accessible without requiring another sign-in.

<img width="1547" height="906" alt="Access granted following approval" src="https://github.com/user-attachments/assets/c452eacb-ad34-4a48-87f1-95a65fe0b1a9" />

*Figure 21 – Successful access to Conditional Access policies following approval and activation of the Security Administrator role.*

This confirmed that the approved activation request resulted in the administrative access required to perform the simulated security review.

The temporary delay between role activation and effective access is discussed further in the Lessons Learned section.

#### 5.7 Deactivate the Privileged Role

Following completion of the simulated security review, Erik Holm manually deactivated the Security Administrator role.

The Active assignments view was reviewed to verify that the role was no longer active.

<img width="1556" height="546" alt="Privileged role deactivated" src="https://github.com/user-attachments/assets/459d8eb1-e4f3-4d26-a64a-b2a4eea5412a" />

*Figure 22 – No active role assignments remaining following deactivation of the Security Administrator role.*

A subsequent attempt to access Conditional Access was denied.

<img width="1537" height="762" alt="Privileged role deactivated no access" src="https://github.com/user-attachments/assets/5fe9c200-b1bc-4a8d-afd1-85eaad7676b2" />

*Figure 23 – Access to Conditional Access denied following deactivation of the approved privileged role.*

The approval-based activation scenario therefore demonstrated the complete process of requesting, approving, activating, using and relinquishing privileged access.

### 6. Monitoring and Audit Logs

The PIM Resource Audit log was reviewed to verify the traceability of privileged access management activities throughout both activation scenarios.

<img width="1552" height="887" alt="Resource audit" src="https://github.com/user-attachments/assets/50cd5de4-c2cb-4711-b8fb-120304d77281" />

*Figure 24 – PIM Resource Audit showing role assignment changes, configuration updates, activation requests, approval and deactivation events.*

As shown above, the audit records confirmed the following activities:

- Removal of the permanent active Security Administrator assignment.
- Creation of a permanent eligible role assignment.
- Modification of PIM role settings.
- Submission of Just-in-Time activation requests.
- Successful role activation without approval during the initial test.
- Manual deactivation following the initial security review.
- Introduction of mandatory approval requirements.
- Submission of an activation request requiring approval.
- Approval of the activation request by the designated approver.
- Successful role activation following approval.
- Manual deactivation following the second security review.

The audit trail provides visibility into who requested privileged access, who approved the request, when the role was activated and when elevated permissions were removed.

The recorded events also demonstrate the distinction between requesting privileged access and successfully obtaining it.

This supports accountability, administrative oversight and auditable privileged access management.

### 7. Emergency Access

The existing Emergency Access Administrator account established during the Conditional Access lab retained its permanently active Global Administrator role assignment.

No changes were made to this account during the implementation of Privileged Identity Management.

The emergency access account therefore remained independent of the PIM activation and approval process introduced for the Security Administrator role.

The existing emergency access arrangement was preserved to reduce the risk of administrative lockout.

The emergency access account had previously been tested during the Conditional Access lab. A separate emergency access sign-in test was not performed as part of this lab.

## Verification Results

The following table summarises the results of the practical verification and configuration review.

| Security control or test | Result |
|---|---|
| Conversion from permanent active to eligible assignment | Verified |
| Removal of standing Security Administrator privileges | Verified |
| Access before role activation | Denied |
| Just-in-Time activation without approval | Successful |
| Administrative access following activation | Granted |
| Maximum activation duration of one hour | Configured |
| MFA requirement on activation | Configured |
| Mandatory activation justification | Configured; justification provided during both activation tests |
| Restriction of permanent active assignments | Configured |
| Maximum direct active assignment duration of 15 days | Configured |
| Approval-based activation | Verified |
| Access while awaiting approval | Denied |
| Administrative approval of activation request | Successful |
| Administrative access following approved activation | Granted |
| Manual role deactivation | Successful |
| Administrative access following deactivation | Denied |
| PIM audit logging | Verified |
| Existing emergency access assignment | Preserved |

## Security Principles Demonstrated

### Principle of Least Privilege

The conversion of the permanent active Security Administrator assignment to an eligible assignment reduced the account's standing administrative privileges.

Administrative permissions were made available when required rather than remaining continuously active.

### Just-in-Time Access

Time-limited role activation reduced the period during which the account held elevated administrative privileges.

The maximum activation duration was restricted to one hour, and manual deactivation allowed privileges to be relinquished before expiration.

### Separation of Duties

The approval-based activation scenario demonstrated how separate identities can be used to request and approve privileged access.

This reduces the ability of an individual administrator to obtain elevated privileges without oversight.

The separation of duties was simulated using two separate administrative identities within the lab environment.

### Accountability and Traceability

Mandatory business justification and PIM audit logging established a traceable record of privileged access activities.

The audit records provided evidence of role assignment changes, activation requests, approval decisions, activation and deactivation.

### Defence in Depth

Privileged Identity Management was implemented alongside the existing Conditional Access policies and role-based access controls established in previous labs.

These controls address different aspects of identity security.

Conditional Access governs the conditions under which access is permitted, while PIM governs when eligible users can obtain elevated administrative privileges.

## Lessons Learned

### Role Eligibility Does Not Provide Administrative Access

A permanent eligible assignment does not provide the same permissions as a permanent active assignment.

The practical tests demonstrated that an eligible administrator could be denied access to administrative resources until the required role had been activated.

### Role Activation and Effective Access May Not Be Simultaneous

During the approval-based activation test, the Security Administrator role appeared as active in Microsoft Entra PIM before access to Conditional Access became available.

Refreshing the browser page resolved the issue without requiring the administrator to sign out and sign in again.

This demonstrated that there may be a delay between successful role activation and effective access within the administrative interface.

When troubleshooting privileged access following PIM activation, it is therefore important to verify the activation status and allow for potential propagation or session-related delays before concluding that the role configuration is incorrect.

The precise technical cause of the observed delay was not investigated further.

### Activation Duration and Assignment Duration Are Different Controls

The maximum activation duration determines how long an eligible administrator can retain elevated privileges following activation.

The maximum active assignment duration determines how long a direct active role assignment can remain valid.

Understanding this distinction is important when configuring PIM role settings and reducing standing administrative privileges.

### Approval Introduces an Additional Layer of Control

Requiring approval prevented the eligible administrator from obtaining privileged access immediately after submitting an activation request.

Administrative access only became available following approval and successful role activation.

In a production environment, the approval process must balance security requirements with operational availability. Relying on a single designated approver may introduce an operational dependency if that individual is unavailable. Larger organizations may therefore handle this dependency better than smaller ones. 

### Privileged Access Should Be Relinquished When No Longer Required

Although the maximum activation duration was restricted to one hour, the administrator did not need to retain elevated privileges for the entire activation period.

Manual deactivation following completion of an administrative task further reduces unnecessary exposure.

### Audit Logs Provide Evidence of Security Control Operation

The PIM Resource Audit log provided a chronological record of both activation scenarios.

Reviewing these records made it possible to verify the privileged access management process independently of the administrative interface used to request and activate roles.

This is particularly relevant to security investigations, internal audits and compliance activities.

## Scope and Limitations

The lab focused on the Security Administrator role within Microsoft Entra ID.

The following limitations apply:

- Automatic expiration of an activated role after one hour was configured but not practically tested. Both activation scenarios concluded through manual deactivation.
- MFA was configured as an activation requirement. MFA was completed during the initial sign-in, but a separate MFA challenge during role activation was not observed.
- The approval workflow was tested through successful approval. Rejection of an activation request was not tested.
- Separation of duties was simulated using separate accounts operated within the same lab environment.
- Notification settings were reviewed, but email delivery was not independently verified.
- The existing emergency access configuration was preserved rather than independently retested.

## Conclusion

The implementation of Microsoft Entra Privileged Identity Management demonstrated how an organisation can reduce standing administrative privileges while retaining the ability to perform necessary security administration tasks.

The Security Administrator role was converted from a permanent active assignment to a permanent eligible assignment, with time-limited activation, mandatory justification and MFA requirements.

Two activation scenarios were successfully evaluated: Just-in-Time activation without approval and activation requiring approval from a designated administrator.

Practical testing demonstrated that access to Conditional Access policies was denied before activation, granted following successful activation and denied again following manual deactivation.

The approval-based scenario further demonstrated how administrative oversight can be introduced before privileged access is granted.

The PIM Resource Audit log provided a traceable record of the privileged access lifecycle, supporting accountability and verification of the implemented controls.

Together with the role-based access controls and Conditional Access policies established in previous labs, the implementation provides an additional layer of identity security within the Nordlund Industries environment.

## Related Labs

- Lab 1 – Microsoft Entra ID Corporate Identity Structure
- Lab 2 – RBAC and Least Privilege
- Lab 3 – Microsoft Intune Endpoint Management
- Lab 5 – Microsoft Entra Conditional Access

## References

Further reading and technical reference documentation:

- [Microsoft Learn – What is Microsoft Entra Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- [Microsoft Learn – Configure Microsoft Entra role settings in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Microsoft Learn – Activate Microsoft Entra roles in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role)
- [Microsoft Learn – Approve activation requests for Microsoft Entra roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-approval-workflow)
- [Microsoft Learn – View audit history for Microsoft Entra roles in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-use-audit-log)
