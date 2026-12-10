# Ticket #016: Printer Showing Offline After Replacement — Printer Port Pointing to the Old IP Address

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8000957  
**Category:** Hardware › Printer Port  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Zoe Martin reported that since the floor printer was replaced, her computer showed it as **Offline** and her documents just sat in the print queue.

Her coworkers could print to the same printer without any trouble, and the printer's own screen said it was connected to the network. The issue had been going on all morning and was starting to affect her work.

![Ticket INC8000957 reporting the printer as offline](images/01-ticket-request.png)

## 2. Investigation

The details in the ticket helped narrow the problem down quickly:

- The printer itself was **working**: coworkers could print, and it showed as connected to the network.
- The problem was **only on Zoe's computer**.
- It started **after the printer was replaced**.

That pointed to a setting on Zoe's computer that still referenced the old printer.

In **Settings › Printers & scanners**, the printer **Northline PrintStation C33 — Receiving** showed as **Offline**, using the port **IP_192.0.2.46**.

![Printer showing Offline on the user's computer](images/02-printer-offline.png)

In **Printer properties › Ports**, the printer was assigned to a **Standard TCP/IP Port** named **IP_192.0.2.46**.

![Printer properties showing the Standard TCP/IP port](images/03-printer-ports.png)

To find the replacement printer's correct address, I checked the **Northline IT device label** on the PrintStation C33 in the Receiving office. It listed the printer's address as **192.0.2.44**, not the **.46** address Zoe's computer was using.

![Printer device label showing the new IP address, 192.0.2.44](images/04-printer-device-label.png)

## 3. Root Cause

Zoe's computer was still sending print jobs to the **old printer's IP address (192.0.2.46)**. The replacement printer is on a **different IP address (192.0.2.44)**.

Because nothing was answering at the old address, Windows marked the printer as Offline and her jobs stayed stuck in the queue. Her coworkers' computers were already set up for the new printer, which is why only Zoe was affected.

## 4. Resolution

I opened **Configure Port** for the printer's Standard TCP/IP port and changed **Printer Name or IP Address** from the old address to the replacement printer's address, **192.0.2.44**.

The other port settings stayed the same:

- **Protocol:** Raw
- **Port number:** 9100 (the standard port for raw network printing)
- **SNMP Status Enabled:** On (lets Windows check the printer's online status)

![Updating the port to the new printer's IP address, 192.0.2.44](images/05-configure-port-ip.png)

## 5. Verification

After the change, the printer status changed from **Offline** to **Ready**, using port **IP_192.0.2.44**.

I printed a **Windows test page**, which printed successfully. This confirmed the printer was installed, the port was reachable, and the driver was working. The print queue was clear.

![Printer Ready, with the test page printed successfully](images/06-ready-test-page-printed.png)

I then asked Zoe to print one of her own documents. She confirmed it printed successfully.

![User confirming she can print again](images/07-user-confirmation.png)

**Final disposition:** Printer port updated to the replacement printer's IP address. Test page and user print confirmed. Ticket resolved.

## 6. Key Takeaway

The ticket description gave me most of the answer before I touched the computer. **If the printer works for everyone else, the problem is on the one computer that can't print**, and a recent change (a replaced printer) was the most likely cause.

Network printers are reached by **IP address**. When a printer is replaced or its address changes, any computer still pointing at the old address will show it as Offline, even though the printer is working fine.

Testing in two steps gave me confidence in the fix: a **Windows test page** proved the connection from the computer to the printer, and **the user printing her own document** proved her normal workflow was working again.

**Security observation:** The printer's device label also displayed the **admin username and password** for the printer's management page, which is reachable from any workstation on the corporate network. Anyone walking past could use them to change the printer's settings. Admin credentials shouldn't be printed on a device; they belong in a secured password vault, and this would be worth reporting so the password can be changed.

**Follow-up consideration:** Assigning printers a **static IP or DHCP reservation**, and deploying printers centrally (for example, through Group Policy or a print server), helps prevent this issue the next time a printer is replaced.
