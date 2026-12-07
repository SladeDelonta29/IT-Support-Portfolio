# Ticket #008: Locking a Workstation Without Losing Open Work — Insider Threat Mitigation

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8907986  
**Category:** Software › Sign-in & Security  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Tyler Brooks, a Facilities Coordinator, submitted a ticket after Security walked past his desk and told him off for leaving his screen open while he went for coffee.

He had a spreadsheet and about six browser tabs open and didn't want to shut everything down every time he stepped away for a few minutes. He asked whether there was a way to lock his computer so nobody could use it, while keeping all his work open for when he returned.

![Ticket INC8907986 request details](images/01-ticket-request.png)

## 2. Investigation

I assigned the ticket to myself and started a remote session to Tyler's workstation, **NL-LPT-0410**.

I confirmed that he was signed in and had his work open: the Northline Intranet and several other tabs in his browser, plus WorkSuite 365.

![Remote session showing the user's open browser tabs and applications](images/02-remote-session-open-work.png)

## 3. Root Cause

This was a security awareness and how-to request, not a technical fault.

The user didn't know how to lock his workstation. He believed his only options were to leave the computer unlocked or shut down his work, so he was leaving his session open and unattended whenever he stepped away.

## 4. Resolution

Through the remote session, I sent **Ctrl + Alt + Del** to the workstation and selected **Lock**.

![Ctrl + Alt + Del security options with Lock selected](images/03-ctrl-alt-del-lock.png)

The workstation went to the lock screen. His session and all of his open applications kept running in the background, but nobody could use the computer without his password.

![Workstation lock screen](images/04-lock-screen.png)

## 5. Verification

I messaged Tyler and asked him to confirm that his screen was locked and that his tabs were still there.

He confirmed that the computer was asking for his password to get back in and that his spreadsheet and all of his tabs were still open behind the lock screen.

I then explained how to do this himself in the future: press **Ctrl + Alt + Del** and select **Lock**, then sign back in with his password when he returns.

![User confirming the lock worked and receiving instructions](images/05-user-confirmation.png)

**Final disposition:** User shown how to lock his workstation without closing his work. Lock confirmed working by the user. Ticket resolved.

## 6. Security Impact

This was a simple ticket, but it addressed a real security risk.

An **unlocked, unattended workstation** gives anyone nearby full access to the signed-in user's session, including insider threats such as a coworker, visitor, or contractor with bad intentions. In just a few minutes, that person could:

- Read or copy confidential files, emails, and internal systems the user is already signed into
- Send emails or messages that appear to come from the user
- Install malicious software, such as a **software keylogger**, to capture the user's passwords and anything else they type after returning

Because actions taken in an unlocked session appear to come from the signed-in user, misuse can also be hard to trace back to the person who actually did it.

**Locking the workstation mitigates this risk** by requiring the user's password before anyone can use the session. It does not stop every threat (for example, it cannot prevent someone from physically tampering with the hardware), but it removes one of the easiest opportunities for an insider to access confidential data.

## 7. Key Takeaway

Security isn't only firewalls and antivirus. **User behavior and awareness** are a major part of protecting an organization, and helping a user build a secure habit is a real security win.

Ways to lock a Windows workstation:

- **Ctrl + Alt + Del**, then select **Lock**
- **Windows key + L** (the fastest option)

Organizations can add another layer of protection by enforcing an **automatic screen lock after a period of inactivity** through Group Policy, so a workstation still locks even if a user forgets.
