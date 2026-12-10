# Ticket #019: Email Client Frozen During Month-End Close — Ended Unresponsive Process

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8678968  
**Category:** Software › Email  
**Priority:** P3 Moderate  
**Status:** Resolved

## 1. Issue

Carlos Mendez from Finance reported that **NorthMail** (the company email client) had locked up in the middle of **month-end close**. He couldn't click anything, the whole window was unresponsive, and closing it with the **X** did nothing.

He needed to get back into his email that day to send out approvals, which made this time-sensitive for the business.

![Ticket INC8678968 reporting NorthMail frozen](images/01-ticket-request.png)

## 2. Investigation

I let Carlos know I was looking into his ticket. He confirmed NorthMail was completely locked up and that the X button didn't close it.

A window that doesn't respond to clicks **or** to the close button usually means the application's **process has hung**: it's still running in the background but has stopped responding. In that state, the app can't process the normal close request, so it has to be ended another way.

## 3. Root Cause

The **NorthMail process had become unresponsive (hung)**, so the application couldn't respond to clicks or close normally.

## 4. Resolution

1. Opened **Task Manager** and selected **End task** on the unresponsive NorthMail process to force it to close.
2. **Reopened NorthMail** and confirmed myself that it opened and worked normally.

## 5. Verification

I asked Carlos whether he could access his email. He confirmed that NorthMail was **opening and working normally**.

![User confirming NorthMail is working again](images/02-user-confirmation.png)

**Final disposition:** Unresponsive NorthMail process ended through Task Manager and the application reopened successfully. User confirmed email access. Ticket resolved.

## 6. Key Takeaway

When an application won't respond to clicks **or** the close button, **Task Manager › End task** is the standard way to force it closed. It's often the quickest fix for a frozen app, and it's far less disruptive than restarting the whole computer.

This ticket also showed the importance of **business impact**. Carlos was in the middle of month-end close and needed to send approvals that day. A simple, fast fix that got him back to work mattered more than a lengthy investigation.

**Follow-up consideration:** If the same application keeps freezing, it's worth looking deeper: checking for application updates, large mailbox or attachment sizes, add-ins, or available memory. A one-time freeze can be fixed by ending the task, but a repeating one needs its root cause found.
