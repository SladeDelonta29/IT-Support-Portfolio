# Ticket #007: Contractor Account Provisioning with Limited, Time-Bound Access

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8404861  
**Category:** Identity and Access Management (IAM) / Active Directory — Account Provisioning  
**Priority:** P3 Moderate  
**Status:** Resolved

## 1. Issue

Amara Singh, a Procurement Analyst in the Finance department, submitted a ticket requesting an account for Selina Voss, a contractor joining the warehouse inventory project for six weeks.

The request stated that Selina needed a login to work on the project, but the contract required that contractors receive no access beyond what the project needs. The ticket noted that Operations had approved the request.

The approved request details listed:

- **Name:** Selina Voss
- **Job title:** Inventory Project Contractor
- **Department / OU:** Operations
- **Start date:** 9/7/2026

![Ticket INC8404861 request details](images/01-ticket-request.png)

## 2. Investigation

Before making any changes, I reviewed the ticket to confirm what had been approved and what limits applied.

I confirmed that:

- Operations had approved the account.
- Access had to be limited to what the project required.
- The contract ran for six weeks starting 9/7/2026, so access needed to end on **10/19/2026**.
- Selina would be working with the Operations team, so she needed the same project resources as Operations staff and nothing beyond that.

## 3. Root Cause

This was a service request, not a fault. A new contractor needed an Active Directory account to begin approved project work.

Because she was a contractor on a fixed-length contract, the account needed least-privilege group access and an automatic expiration date so access would not continue after the project ended.

## 4. Resolution

In Active Directory, I configured Selina Voss's account (`svoss@northline.corp`) with the following settings:

**Account tab:**

- **User must change password at next logon:** Enabled, so Selina would replace the temporary password with her own.
- **Account expires:** Set to the end of **10/19/2026**, the last day of the six-week contract. After that date, the account stops working automatically but stays in the directory and can be extended if the contract is renewed.
- **Organizational Unit:** Corp / Employees / Operations, matching the Department / OU in the approved request.

![Account settings showing expiration date and password change requirement](images/02-account-expiration.png)

**Member Of tab:**

- Added Selina to the **Operations-Staff** security group so she could access the same project resources as the Operations team.
- No other groups were added. Her only other membership is the default **Domain Users** group.

![Group membership showing Domain Users and Operations-Staff only](images/03-group-membership.png)

I then emailed Selina her temporary password and asked her to change it immediately after signing in. In hindsight, sending the password by email was a mistake (see Key Takeaway).

![Email sending temporary password to the contractor](images/04-password-email.png)

## 5. Verification

Selina replied to confirm that she had signed in, that Windows prompted her to set a new password straight away, and that she was able to reach Windows without any trouble.

This confirmed that:

- The account was active and working.
- The forced password change at first logon worked as intended.
- She had the access she needed to start the project.

![Contractor confirming successful sign-in and password change](images/05-user-confirmation.png)

**Final disposition:** Contractor account created with least-privilege group access and an expiration date matching the contract end. Sign-in verified with the user. Ticket resolved.

## 6. Key Takeaway

This ticket reinforced the **principle of least privilege**: a user should get only the access their role requires. Instead of granting broad access, I added the contractor to a single security group tied to the team she was supporting.

It also showed the value of **time-bound access** for contractors and temporary staff. Setting an account expiration date makes sure access ends automatically when the contract does, even if no one remembers to submit an offboarding ticket. Leftover accounts like that are a common security risk.

Requiring a password change at first logon makes sure only the user knows her final password.

### Mistake and Lesson Learned

I made a mistake in how I delivered the temporary password. I first sent it to the requester, who correctly pointed out that this was not safe, because she was not the account owner. I then sent it to the contractor by email, which was also not secure. Email can be forwarded, stored, or read by someone other than the intended user, and a brand-new user cannot reliably check an inbox before they are able to sign in.

Delivering a password insecurely is a security issue, because anyone who sees it could sign in as that user before they change it.

Next time, I will deliver temporary passwords directly to the user through a channel other than email, so that only the user receives it. That could be a phone call to a verified number on file, an in-person handoff after confirming identity, or another secure method approved by the organization. I will also verify the user's identity before sharing the password and continue to require a password change at first logon.
