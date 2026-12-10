# Ticket #014: Trojan Detected from a Supplier Invoice Attachment — Threat Removed

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC6667570  
**Category:** Security › Malware  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Nisha Raman reported that a red Windows Security warning had popped up on her PC saying it found a threat. She believed it came from an invoice attachment sent by a supplier she didn't recognize.

She hadn't touched anything since the warning appeared, because she didn't want to make it worse.

![Ticket INC6667570 reporting a virus warning](images/01-ticket-request.png)

## 2. Investigation

I gathered information from Nisha first:

- **When did it start?** About half an hour before she raised the ticket. She was going through supplier invoices when an attachment from an unrecognized supplier came through, and the red warning appeared right after.
- **Is anyone else affected?** She didn't know. She had only seen the warning on her own machine.

![Questions asked to the user](images/02-user-questions.png)

Nisha described the warning: **Northline Endpoint Protection** had flagged **Trojan:Win32/Wacatac.B!ml** with a red **"Active — action needed"** status.

A **Trojan** is malware disguised as something harmless, in this case an invoice, to trick the user into opening it. The `!ml` at the end means it was detected by the antivirus engine's machine-learning analysis.

## 3. Root Cause

A malicious file delivered through an **email attachment disguised as a supplier invoice** was detected on the workstation by Northline Endpoint Protection. Fake invoices are a common malware delivery method, because opening invoices is a normal part of many people's jobs.

The endpoint protection caught the threat, but it remained in an **active** state that needed action.

## 4. Resolution

I started a remote session to Nisha's workstation (**NL-DSK-0224**), opened **Northline Endpoint Protection**, and selected **Remove** on the Trojan.

I then checked **Protection history**, which confirmed:

- **Trojan:Win32/Wacatac.B!ml — Removed** (Severity: Severe)
- **Definitions up to date** (security intelligence version 1.421.512.0)
- **Tamper protection on**, managed by Northline Corp IT, so the protection settings can't be changed on the device

![Protection history showing the Trojan removed](images/03-protection-history-removed.png)

## 5. Verification

I asked Nisha to confirm the removal. She had watched me open Northline Endpoint Protection, remove the Trojan, and check the protection history, and she confirmed the red warning was gone.

![User confirming the threat was removed](images/04-user-confirmation.png)

**Final disposition:** Trojan removed by endpoint protection and confirmed in protection history. User confirmed the warning was gone. Ticket resolved.

## 6. Key Takeaway

The user did exactly the right thing: she **stopped, didn't touch anything, and reported it**. Malware incidents get worse when users try to fix them themselves, so quick reporting gives IT the best chance to contain the threat.

This ticket also showed how **layered defenses** work. The endpoint protection detected the Trojan, tamper protection prevented its settings from being turned off, and the help desk confirmed removal.

**Follow-up considerations for a malware detection:**

- **Run a full scan** after removal to make sure no other malicious files remain.
- **Report and delete the original email** so the attachment can't be opened again.
- **Check whether other users received the same email**. Fake invoices are often sent to many people at once.
- **Escalate to the security team** if the attachment was opened or run, since some Trojans (Wacatac is often a "downloader") try to install additional malware.
