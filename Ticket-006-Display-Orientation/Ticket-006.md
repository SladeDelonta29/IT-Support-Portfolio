# Ticket #006: Screen Displaying Upside Down — Display Orientation Correction

**Environment:** SysDesks IT Support Simulation  
**Category:** Windows Troubleshooting / Display Settings  
**Status:** Resolved

## 1. Issue

A user submitted a support ticket reporting that her computer screen was displaying upside down.

The flipped display made the computer difficult to use and prevented her from working normally.

## 2. Investigation

I accessed the user's Windows display settings to check the current screen configuration.

I navigated to:

**Settings → System → Display → Display orientation**

The display orientation was set to **Landscape (flipped)**, which rotates the screen 180 degrees and makes it appear upside down.

## 3. Root Cause

The display orientation had been changed from **Landscape** to **Landscape (flipped)**.

This setting caused Windows to render the screen upside down. The ticket did not establish how or when the orientation was changed.

## 4. Resolution

In **Display orientation**, I changed the setting from **Landscape (flipped)** back to **Landscape**.

Windows applied the change, and the screen returned to its normal orientation.

## 5. Verification

I confirmed with the user that her screen was displaying in the normal orientation again and that she could use her computer as expected.

After the user confirmed the fix, I closed the ticket.

## 6. Key Takeaway

This ticket reinforced that some problems that look serious to a user can be fixed quickly by checking basic Windows settings.

When a screen appears upside down or sideways, the **Display orientation** setting in **Settings → System → Display** is one of the first things to check.

On some computers, keyboard shortcuts provided by the graphics driver (such as **Ctrl + Alt + Arrow key**) can also rotate the screen, which is one way a display can be flipped accidentally.

Confirming the fix with the user before closing the ticket ensures the issue is actually resolved from their perspective.
