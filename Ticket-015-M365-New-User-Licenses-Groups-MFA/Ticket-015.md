# Ticket #015: New Microsoft 365 User — Licenses, Groups, and MFA Setup

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC6626471  
**Category:** Identity › Account provisioning (Microsoft 365)  
**Status:** Resolved

## 1. Issue

Elena submitted a request for a new Microsoft 365 account. Ivy Santos was starting on **January 5, 2027** as a **Project Scheduler**, shared between Elena's team and Facilities, and would own the master schedule.

The request specified:

- **Username:** ivy@user.northline
- **Licenses:** Microsoft 365 Business Standard and Project Plan 3
- **Groups:** All Staff and Project Delivery
- **MFA:** Help Ivy set up Microsoft Authenticator
- **Password:** An agreed temporary password, which Ivy must change at first sign-in

![Ticket request for a new Microsoft 365 user](images/01-ticket-request.png)

## 2. Investigation

I reviewed the request to confirm exactly what had been agreed: the username, the two licenses, the two groups, the temporary password with a required change, and MFA setup. Provisioning only what was approved keeps the account aligned with the **principle of least privilege** and avoids paying for licenses the user doesn't need.

## 3. Root Cause

This was a new-user provisioning request, not a fault. A new employee needed a Microsoft 365 account with the approved licenses, group access, and multi-factor authentication before her start date.

## 4. Resolution

In the **Microsoft 365 admin center**, under **Users › Active users**, I selected **Add a user**.

**Basics:**

- First name **Ivy**, last name **Santos**, display name **Ivy Santos**
- Username **ivy@user.northline**
- Set the agreed temporary password
- Enabled **"Require this user to change their password when they first sign in"**

![Basics: user details and required password change](images/02-basics-password-change.png)

**Product licenses** (usage location: United States):

- **Microsoft 365 Business Standard**
- **Project Plan 3**

No other licenses were assigned.

![Assigning the two approved licenses](images/03-assign-licenses.png)

The admin center confirmed: **"Ivy Santos was added to Northline,"** with both licenses assigned.

![User added with the correct username and licenses](images/04-user-added.png)

**Groups:** In Ivy's user details, I added her to **All Staff** and **Project Delivery** only.

![Group membership: All Staff and Project Delivery](images/05-group-membership.png)

**MFA setup:** I contacted Ivy and walked her through setting up **Microsoft Authenticator**. During setup, her computer displayed a number, which she entered on her phone (**number matching**) and then approved the sign-in. Her work account then listed Authenticator as **verified**.

![Walking the user through Microsoft Authenticator setup](images/06-authenticator-setup.png)

## 5. Verification

- The account was created with the correct username, both approved licenses, and both groups.
- Ivy confirmed that Microsoft Authenticator was set up and verified on her work account.
- I let Ivy know her account was created and ready to use, and she confirmed she was all set.

![User confirming the account is ready](images/07-user-confirmation.png)

As requested, I then emailed Elena to let her know that Ivy's account was ready for use.

![Email notifying the requester that the account is ready](images/08-requester-notified.png)

**Final disposition:** Microsoft 365 account provisioned with approved licenses and groups, required password change at first sign-in, and MFA set up with Microsoft Authenticator. User and requester both notified. Ticket resolved.

## 6. Key Takeaway

Provisioning a user in the **Microsoft 365 admin center** connected directly to the identity work I've done in on-premises Active Directory. The same principles apply in the cloud:

- **Least privilege:** Assign only the approved licenses and groups.
- **Secure first sign-in:** Require a password change so only the user knows her final password.
- **Multi-factor authentication:** Protect the account with something the user has (her phone), not just something she knows (her password).

**Number matching** in Microsoft Authenticator is an important security feature. Because the user must type the number shown on screen, she can't approve a sign-in by accident, which helps stop **MFA fatigue attacks**, where an attacker sends repeated approval requests hoping the user taps "Approve."

**Security note:** The requester included the temporary password in the ticket itself. Ticket text can be seen by others and may be stored for a long time, so passwords are best shared through a separate secure channel, and the required change at first sign-in limits how long the temporary password is valid.
