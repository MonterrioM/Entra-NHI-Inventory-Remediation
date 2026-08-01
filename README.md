# Entra ID Non-Human Identity (NHI) Inventory & Remediation

## Project Overview

This project demonstrates how to identify, assess, and remediate common security risks associated with Microsoft Entra ID Non-Human Identities (NHIs). Three application registrations were created to simulate real-world security issues involving ownership, client secrets, and Microsoft Graph API permissions. Microsoft Graph PowerShell was then used to inventory the service principals before and after remediation.

**Technologies Used**

- Microsoft Entra ID
- Microsoft Graph PowerShell SDK
- PowerShell
- Google Sheets
- GitHub

---

# Project Walkthrough

## 1. App Registrations

**Screenshot:** `01-app-registrations.png`

Created three sample Non-Human Identities (application registrations):

- NHI-Payroll-API
- NHI-Legacy-CRM-Sync
- NHI-User-Automation

These applications were intentionally configured with common security weaknesses to simulate a real enterprise remediation project.

![App Registrations](01-app-registrations.png)

---

## 2. Unmanaged Payroll API

**Screenshot:** `02-payroll-no-owner.png`

Verified that the Payroll API application had **no assigned owner**.

### Risk

Without an owner:

- Nobody is accountable for reviewing or maintaining the application.
- Expired credentials may go unnoticed.
- Excessive permissions may never be removed.
- Orphaned applications often remain active after they are no longer needed, increasing attack surface.

![Payroll API without owner](02-payroll-no-owner.png)

---

## 3. Legacy CRM Expiring Secret

**Screenshot:** `03-legacy-expiring-secret.png`

Created a temporary short-lived client secret to simulate an expiring application credential.

The secret value was intentionally hidden because client secrets function like application passwords and should never be exposed in screenshots, documentation, or public repositories.

### Risk

A short-lived unmanaged secret can:

- Cause application authentication failures when it expires.
- Create unexpected service outages.
- Encourage emergency credential changes if expiration is not monitored.

![Legacy CRM expiring secret](03-legacy-expiring-secret.png)

---

## 4. Excessive Microsoft Graph Permissions

**Screenshot:** `04-automation-permission-before.png`

The NHI-User-Automation application was configured with:

- User.Read.All
- Directory.Read.All

Although the application only needed to generate user reports, it was granted Directory.Read.All, which provides broader directory visibility than required.

### Risk

Granting unnecessary Microsoft Graph permissions violates the Principle of Least Privilege.

If the application or its credentials were compromised, an attacker could access significantly more directory information than the application actually requires.

![Excessive Graph permissions](04-automation-permission-before.png)

---

## 5. Microsoft Graph Inventory

**Screenshot:** `05-microsoft-graph-nhi-inventory.png`

Used Microsoft Graph PowerShell to query all service principals beginning with the **NHI-** naming convention.

The inventory was exported into a CSV report to establish the remediation baseline.

![Microsoft Graph Inventory](05-microsoft-graph-nhi-inventory.png)

---

## 6. Risk Register

**Screenshot:** `06-risk-register.png`

Created a formal risk register documenting:

- Finding
- Risk level
- Evidence
- Potential impact
- Recommended action
- Owner
- Status

This provides a structured way to track remediation progress.

![Risk Register](06-risk-register.png)

---

## 7. Owner Remediation

**Screenshot:** `07-owner-remediated.png`

Assigned an owner to the Payroll API application.

### How this mitigates the risk

Assigning an owner establishes accountability.

The designated owner becomes responsible for:

- Reviewing permissions
- Rotating credentials
- Monitoring the application
- Removing unused access
- Maintaining the application's security throughout its lifecycle

This greatly reduces the likelihood of the application becoming orphaned.

![Owner Remediation](07-owner-remediated.png)

---

## 8. Client Secret Remediation

**Screenshot:** `08-secret-remediated.png`

Performed a client secret rotation by creating a replacement credential.

After verifying the replacement credential, the original temporary secret was deleted.

The secret value remains hidden because client secrets are sensitive authentication credentials and should never be publicly disclosed.

### How this mitigates the risk

Credential rotation:

- Replaces an expiring credential before service interruption occurs.
- Reduces the lifetime of exposed credentials.
- Maintains secure authentication for the application.
- Eliminates the temporary secret that originally represented the security risk.

![Secret Remediation](08-secret-remediated.png)

---

## 9. Microsoft Graph Permission Remediation

**Screenshot:** `09-permissions-remediated.png`

Removed the unnecessary **Directory.Read.All** permission.

The application now retains only:

- User.Read.All

### How this mitigates the risk

Removing unnecessary permissions enforces the Principle of Least Privilege.

If the application is ever compromised, the attacker can only perform the limited actions required by the application's intended function rather than accessing broader directory information.

This significantly reduces the potential impact of credential compromise.

![Permission Remediation](09-permissions-remediated.png)

---

## 10. Final Validation

**Screenshot:** `10-final-validation.png`

Performed a final validation comparing the environment before and after remediation.

Validated that:

- Payroll API owner assigned
- Client secret successfully rotated
- Temporary secret removed
- Excessive Microsoft Graph permission removed
- Microsoft Graph inventory exported
- Risk register completed

All remediation objectives were successfully completed.

![Final Validation](10-final-validattion.png)

---

# Skills Demonstrated

- Microsoft Entra ID Administration
- Non-Human Identity (NHI) Security
- Microsoft Graph PowerShell
- Service Principal Inventory
- Client Secret Rotation
- Microsoft Graph API Permissions
- Principle of Least Privilege
- Identity Governance
- Identity Risk Assessment
- Risk Register Documentation
- Security Remediation
- PowerShell Automation
