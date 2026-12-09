# Ticket #013: Fake Voicemail Email — Credential Phishing Attempt

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC9319685  
**Category:** Security › Phishing  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Tyler Brooks in Facilities reported an email saying he had a new 47-second voicemail from a number he didn't recognize. When he clicked **Play**, it opened a page asking for his Northline email and password.

He found this suspicious and closed the page **without entering anything**. He noted that their desk phones don't normally send voicemails by email, and the message was still in his inbox.

![Ticket INC9319685 reporting a suspicious voicemail email](images/01-ticket-request.png)

## 2. Investigation

I reviewed the email in Tyler's mailbox **without clicking any links or opening attachments**. It showed several clear signs of phishing:

| Red flag | What I found |
|---|---|
| **External sender** | NorthMail displayed a banner: *"CAUTION: This email originated from outside of Northline."* |
| **Look-alike domain** | Sent as "Northline Phone System" from `voicemail@nl-voip-notify.com`, not from Northline's own `northline.corp` domain |
| **Credential request** | "To listen, sign in with your Northline email and password." A voicemail should never require entering a password on a web page. |
| **Unusual process** | According to the user, Northline desk phones don't email voicemails |
| **Unknown caller** | From an unrecognized number, designed to make the user curious enough to click |

Northline's **Safe Links** protection had also checked the link's destination and classified it as **malicious**: a phishing site that collects sign-in details. The link pointed to `nl-voip-notify.com/vm/login.php`, a fake login page built to look like an internal voicemail system. It even included Tyler's username in the link (`mbx=tbrooks`), showing the message was targeted at him.

![Phishing email with red flags, and Safe Links classifying the site as malicious](images/02-phishing-email-and-safe-links.png)

## 3. Root Cause

This was a **credential phishing attempt** disguised as a voicemail notification, a technique often called **"vishing-themed" phishing**. The goal was to trick the user into entering his Northline email and password on a fake login page so the attacker could take over his account.

The attack **did not succeed**. Tyler recognized the warning signs and closed the page without entering his credentials, and Safe Links had already identified the site as malicious.

## 4. Resolution

1. **Confirmed with the user** that he did not enter his email, password, or any other information on the page.
2. **Reported the email** using the **Report** button in NorthMail, which flags the message as phishing so the email protection system and security team can act on it.
3. **Deleted the email** from Tyler's inbox so it couldn't be opened again by accident.
4. **Escalated the ticket** to the security team for awareness.

Because no credentials were entered, a password reset was not required.

## 5. Verification

I confirmed with Tyler that the phishing email had been removed from his inbox and that he had not entered any information on the page.

**Final disposition:** Phishing email reported and removed. No credentials compromised. Ticket resolved.

## 6. Key Takeaway

This ticket shows why **user awareness** matters. The user's instinct to stop when a voicemail asked for his password prevented an account compromise. Recognizing red flags like external senders, look-alike domains, and unexpected login requests is one of the strongest defenses an organization has.

**When to escalate a phishing ticket:** After I escalated, the simulation indicated that this case was **within Tier 1 scope**. This helped me learn where the line usually falls. A reported phishing email where the user **did not** enter credentials or open anything can typically be handled at Tier 1: report it, remove it, and confirm with the user. Escalation to the security team is needed when:

- The user **entered their credentials** (password reset, session revocation, and sign-in log review are needed)
- The user **opened an attachment or ran a file** (possible malware)
- **Many users** received the same email (a wider campaign that may need to be purged from all mailboxes)
- There are signs of **suspicious sign-ins** or account activity

Using the **Report** button already sends the message to the security team's tools, so security is informed even when the ticket stays at Tier 1.

**Follow-up consideration:** Checking whether other users received the same email, and blocking the sender's domain (`nl-voip-notify.com`), would help protect the rest of the organization.
