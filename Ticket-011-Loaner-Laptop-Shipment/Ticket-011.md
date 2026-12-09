# Ticket #011: Shipping an Approved Loaner Laptop Before a Customer Visit

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC6694976  
**Category:** Hardware › Shipment fulfillment  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Marcus Webb, a Field Sales Rep, reported that his laptop (**NL-LPT-0448**, Lenovo ThinkPro T14 Gen 4) was booked in for a hinge repair. He was leaving the next day for a customer visit and needed a working laptop in hand before he left.

His field lead had approved a loaner. The request specified:

- **Loaner:** Lenovo ThinkPro T14 Field (**NL-LN-204**)
- **Destination:** Cedar Park branch, Sales reception
- **Instruction:** Keep the incident open until tracking confirms delivery

![Ticket INC6694976 requesting a loaner laptop shipment](images/01-ticket-request.png)

## 2. Investigation

Before shipping, I confirmed the details in the ticket:

- The loaner was **approved** by the field lead.
- The specific reserved device (**NL-LN-204**) was identified.
- The **authorized destination** was stated in the ticket: Cedar Park branch, Sales reception.
- The ticket's fulfillment workflow required an **outbound shipment** linked to INC6694976.

Shipping only the approved device to the authorized destination helps make sure company hardware ends up in the right hands.

## 3. Root Cause

This was a hardware fulfillment request, not a fault. The user's own laptop was out for repair, and he needed an approved loaner delivered before an upcoming customer visit.

## 4. Resolution

In **Shipments**, I created an outbound loaner shipment and linked it to the ticket:

- **Shipment ID:** SHP-2026-0001
- **Type:** Loaner Ship (Outbound)
- **Asset:** NL-LN-204 (Laptop, ThinkPro T14 Field)
- **Destination:** Cedar Park branch, Sales reception (taken from the ticket)
- **Linked ticket:** INC6694976
- **Carrier:** SwiftParcel, tracking **SPESX02UFEX6Q**

Following the ticket's instructions, I kept the incident open while I tracked the shipment through all seven stages: Pending, Approved, Packed, Awaiting pickup, In transit, Shipped, and Delivered.

![Shipment SHP-2026-0001 tracked to Delivered](images/02-shipment-delivered.png)

## 5. Verification

Tracking confirmed the shipment was **Delivered** to Cedar Park branch, Sales reception on **12/9/2026 at 8:01 AM**.

I messaged Marcus to confirm he had received the loaner. He couldn't confirm it in person yet, but his shipping notice showed the same request number, carrier, tracking number, and delivered status at the correct destination. I let him know the loaner had been delivered successfully.

![Messages with the user confirming the delivery notice](images/03-user-communication.png)

With delivery confirmed by tracking, as the ticket required, I resolved the incident.

**Final disposition:** Approved loaner shipped to the authorized destination, tracked to delivery, and confirmed with the user. Ticket resolved.

## 6. Key Takeaway

This ticket showed that IT support includes **asset and logistics work**, not just troubleshooting. Getting a user the right equipment on time keeps the business moving, especially before a customer visit.

It also reinforced **following the ticket's instructions and chain of custody**:

- Ship only the **approved, specific asset** listed in the request.
- Send it only to the **authorized destination**.
- **Link the shipment to the ticket** so the asset can be tracked and audited.
- **Keep the ticket open until delivery is confirmed**, rather than closing it as soon as the package leaves.

**Follow-up consideration:** Once Marcus picks up the loaner at the branch, it's good practice to confirm he has it in hand, and to arrange the loaner's return when his repaired laptop is ready.
