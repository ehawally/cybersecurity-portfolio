# Control Assessment — [Company X]

> **Note:** Organization name omitted in accordance with security and privacy best practices.

## Scope
- **Environment / Assets:** Covers the overall security program at Company X, including employee equipment and devices, the internal network, and core systems. Existing assets, current security controls, and compliance practices are reviewed against this scope.
- **Goals:** Assess existing assets and complete the controls and compliance checklist to identify control gaps and compliance best practices needed to strengthen Company X’s security posture.
- **Criteria:** Does Company X currently have this control in place?

## Controls Assessment

| Control | Status |
| :--- | :---: |
| Least Privilege |No|
| Disaster recovery plans |No|
| Password policies |No|
| Separation of duties |No|
| Firewall |Yes|
| Intrusion detection system (IDS) |No|
| Backups |No|
| Antivirus software |Yes|
| Manual monitoring, maintenance, and intervention for legacy systems | No|
| Encryption |No|
| Password management system |No|
| Locks (offices, storefront, warehouse) |Yes|
| Closed-circuit television (CCTV) surveillance |Yes|
| Fire detection/prevention (fire alarm, sprinkler system, etc.) |Yes|


## Compliance Checklist

### Payment Card Industry Data Security Standard (PCI DSS)

| Item | Status / Response |
| :--- | :--- |
| Only authorized users have access to customers’ credit card information. |No|
| Credit card information is stored, accepted, processed, and transmitted internally, in a secure environment. |No|
| Implement data encryption procedures to better secure credit card transaction touchpoints and data. |No|
| Adopt secure password management policies. |No|

### General Data Protection Regulation (GDPR)

| Item | Status / Response |
| :--- | :--- |
| E.U. customers’ data is kept private/secured. |No|
| There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach. |Yes|
| Ensure data is properly classified and inventoried. |No|
| Enforce privacy policies, procedures, and processes to properly document and maintain data. |No|

### System and Organizations Controls (SOC Type 1, SOC Type 2)

| Item | Status / Response |
| :--- | :--- |
| User access policies are established. |No|
| Sensitive data (PII/SPII) is confidential/private. |No|
| Data integrity ensures the data is consistent, complete, accurate, and has been validated. |Yes|
| Data is available to individuals authorized to access it. |No|

## Recommendations

- **Password Policies:** While a baseline password policy exists, weak complexity requirements reduce its effectiveness. Standardize password requirements across all access points.
- **Compensating Controls & Separation of Duties:** Implement compensating controls to add extra protection while Separation of Duties is not yet formally defined, keeping in mind that compensating controls do not replace proper Separation of Duties when broad access to sensitive data exists.
- **GDPR Compliance & Risk Exposure:** Gaps in GDPR alignment pose significant regulatory and business risks—including potential termination of European Union B2B partnerships and financial penalties—if E.U. customer data is exposed or breached.
- **Core Security Principles & Data Protection:** Apply Least Privilege, Separation of Duties, and Fail-safe principles when prioritizing remediation steps, paired with timely data encryption to help mitigate risks involving PII and SPII.
