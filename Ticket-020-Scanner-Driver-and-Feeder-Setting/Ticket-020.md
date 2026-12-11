# Ticket #020: Scanner Not Working After Maintenance — Missing Acquisition Driver and Feeder Setting

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC6641676  
**Category:** Hardware › Scanner  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Noah Williams in Sales reported that after someone from IT fixed his label printer the day before, his scanning application, **ScanDesk Capture**, said the **acquisition driver wasn't installed**, and his scanner wouldn't scan. He followed up on the ticket because he was still unable to work.

## 2. Investigation

The timing was the first clue: the problem started **right after maintenance on a different device** (his label printer) on the same workstation. Changes made during that work had likely affected the scanner's setup.

I started a remote session to Noah's laptop (**NL-LPT-0621**) and worked through the problem in two layers:

**Software layer: the driver**

ScanDesk Capture reported the **acquisition driver** as missing. An acquisition driver is the software that lets a scanning application talk to the scanner hardware. Without it, the application can't receive images from the scanner. I installed the required scanner driver.

Noah still couldn't scan after the driver was installed, so the driver wasn't the only problem.

**Hardware layer: the device configuration**

Next, I opened the **Office Equipment** panel for the scanner, **ScanStation D70 (Receiving)**, and checked its **Feeder** configuration. The feeder's **Originals** setting was set to **3**, while only **one** document was loaded in the feeder. Because the job's settings didn't match what was physically loaded, the scan couldn't complete.

## 3. Root Cause

There were **two problems**:

1. **Missing acquisition driver:** The scanner's driver was no longer installed after the label printer maintenance, so ScanDesk Capture couldn't communicate with the scanner.
2. **Mismatched feeder setting:** The feeder's Originals setting (3) didn't match the number of documents loaded (1), which prevented the scan from completing even after the driver was installed.

## 4. Resolution

1. **Installed the required acquisition driver** so ScanDesk Capture could communicate with the scanner again.
2. In the ScanStation D70's **Feeder** settings, changed **Originals from 3 to 1** to match the single document loaded.
3. Ran a **test scan** with one document.

## 5. Verification

In ScanDesk Capture's **Batch manager**, the test scan produced a released batch:

- **Receiving batch**, 12/11/2026, 12:25 AM
- **1 original · 2 images · 1 file**
- Output file: **Receiving batch.pdf**

This confirmed the scanner, driver, and application were working together end to end.

![Scanner feeder settings and the successful test scan batch](images/01-ticket-scanner-panel-batch.png)

I then asked Noah to try scanning himself. He confirmed **the scan went through**.

![User confirming the scan worked](images/02-user-confirmation.png)

**Final disposition:** Acquisition driver installed and scanner feeder setting corrected. Test scan produced a PDF, and the user confirmed scanning works. Ticket resolved.

## 6. Key Takeaway

This was my first time troubleshooting **scanner hardware and acquisition drivers**, and the biggest lesson was that **one fix doesn't always solve the whole problem**. Installing the driver fixed the error message, but the scanner still didn't work until the device configuration was corrected too.

When a fix doesn't fully resolve the issue, the next step is to **keep checking each layer**: the software (applications and drivers), the device settings, and the physical hardware.

It also reinforced the value of **recent changes as a clue**. The problem started right after maintenance on another device, which pointed toward something that changed during that visit.

Finally, I verified the fix with an **actual test scan that produced a PDF**, not just the absence of an error message. That proved the whole process worked from start to finish before I asked the user to confirm.
