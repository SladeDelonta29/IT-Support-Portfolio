# Ticket #010: Stolen Loaner Laptop — Disabling the Computer Account in Active Directory

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8276998  
**Category:** Identity › Computer accounts  
**Priority:** P3 Moderate  
**Status:** Resolved

## 1. Issue

Henry Liu reported that the loaner laptop he had been using while his own laptop was being repaired, **NL-LPT-0590**, was stolen from his car overnight. He had already filed a police report.

His own laptop had been returned, so he was able to keep working. He needed IT to make sure nobody could use the stolen laptop to get onto the company network.

![Ticket INC8276998 reporting the stolen loaner laptop](images/01-ticket-request.png)

## 2. Investigation

The ticket already gave me the key details: the device name, that it was stolen, and that a police report had been filed. Because the laptop was in unknown hands, I treated this as a time-sensitive security incident and acted immediately instead of spending time on further questions.

I located the computer object in **Active Directory** and confirmed it was the correct device:

- **Computer name:** NL-LPT-0590
- **DNS name:** nl-lpt-0590.northline.corp
- **Description:** Loaner pool — issued to Henry Liu
- **Operating system:** Windows 11 Enterprise
- **OU:** Corp / Workstations

## 3. Root Cause

This was a security incident, not a technical fault. A domain-joined company laptop was stolen.

As long as its computer account stayed active in Active Directory, the device could still be trusted by the domain, giving whoever had it a possible path onto the company network.

## 4. Resolution

I **disabled the computer account** for NL-LPT-0590 in Active Directory by checking **Account is disabled**.

This stops the device from authenticating to the domain, so it can no longer be used to reach company network resources. I disabled the account instead of deleting it, so the object and its history stay available for the police report, any investigation, or recovery of the device.

![NL-LPT-0590 computer account disabled in Active Directory](images/02-computer-account-disabled.png)

## 5. Verification

I checked Henry's **user account** to make sure disabling the loaner didn't affect him:

- His account (`hliu@northline.corp`) was **enabled and not locked out**.
- **badPwdCount** was **0**, with no failed sign-in attempts.
- Recent sign-in activity showed only successful logons from his own laptop, **NL-LAPTOP-0629**, and nothing from the stolen device.

![Henry Liu's user account still active, with no failed sign-ins](images/03-user-account-still-active.png)

I then confirmed with Henry that he could still sign in and work normally on his own laptop, so his workflow wasn't disrupted. After he confirmed, I documented the actions in my notes and closed the ticket.

**Final disposition:** Stolen loaner's computer account disabled. User's own account confirmed working. Ticket resolved.

## 6. Key Takeaway

This ticket taught me to **recognize when to act fast**. Some tickets give you time to gather information, but a stolen device is a security incident. Every minute the device stays trusted is a minute an attacker could try to use it, so the first priority was to cut off its access, and then confirm the user was unaffected.

It also reinforced **disabling instead of deleting**. A disabled account blocks access right away but keeps the record in place in case the device is recovered or an investigation needs it.

**Follow-up considerations for a stolen device:**

- **Reset the user's password.** The user's credentials may be cached on the stolen laptop, so a password reset protects his account even if someone gets past the device.
- **Remotely lock or wipe the device** through an endpoint management tool such as Microsoft Intune, if available.
- **Confirm the drive is encrypted** (for example, with BitLocker) so data can't be read by removing the drive.
- **Monitor sign-in logs** for any activity from the stolen device's name or unusual locations.
