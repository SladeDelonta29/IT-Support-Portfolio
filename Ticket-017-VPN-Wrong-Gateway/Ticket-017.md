# Ticket #017: VPN Keeps Dropping and Internal Resources Unreachable — Wrong VPN Gateway

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8000952  
**Category:** Network › VPN  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Henry Liu reported that **Northline Secure Access** (the company VPN) kept turning green, dropping, and reconnecting over and over. Even while it was connected, he couldn't open the company shared drives or the internal portal. Regular internet worked the whole time.

He had reconnected the VPN about twenty times that morning.

![Ticket INC8000952 reporting unstable VPN and no access to internal resources](images/01-ticket-request.png)

## 2. Investigation

The ticket gave an important clue: **internet worked, but internal resources didn't.** That meant his basic network connection was fine, and the problem was specific to the VPN path into the company network.

I asked Henry when he last connected successfully and whether others were affected. He hadn't checked with anyone else.

I started a remote session to his laptop (**NL-LPT-0629**) and ran:

```cmd
ipconfig /all
```

The output showed a healthy network configuration: an IPv4 address (**10.20.14.89**), a default gateway (**10.20.14.1**), and Northline's DNS servers (**10.20.14.10** and **10.20.14.11**) on the **northline.corp** domain. This ruled out a basic IP or DNS configuration problem.

![ipconfig /all showing a valid network configuration](images/02-ipconfig.png)

Next, I tested whether the laptop could reach the internal resource at **10.20.20.40**:

```cmd
ping 10.20.20.40
```

The result was **"Request timed out" with 100% packet loss**, confirming the laptop couldn't reach the internal network through the VPN.

I then reviewed the **Gateways** page in Northline Secure Access. Each site gateway only provides access to its own networks:

| Gateway | Networks | Serves |
|---|---|---|
| **Austin HQ** | 10.20.14.0/24, 10.20.20.0/24 | Head office desktops, NorthMail, HR portal, print services |
| **Distribution Center** | 10.30.40.0/24, 10.30.50.0/24 | Warehouse systems, inventory database |
| **Core Datacenter** | 10.10.10.0/24 | Domain controllers, backup, infrastructure management |

The resource Henry needed (**10.20.20.40**) is in the **10.20.20.0/24** network, which is only served by the **Austin HQ** gateway.

On the **Connection** page, Henry's selected gateway was **Distribution Center (San Marcos, TX)**, which only routes **10.30.40.0/24** and **10.30.50.0/24** (warehouse systems, the inventory database, and project file servers). The client showed **"Reconnecting… The tunnel to Distribution Center closed,"** with auto-connect bringing it back, which matched the drop-and-reconnect loop Henry described. The client also advised picking a different site under Gateways if the needed resource isn't on one of these networks.

![VPN connected to the Distribution Center gateway, which doesn't route the needed network](images/03-wrong-gateway-distribution-center.png)

## 3. Root Cause

Henry's VPN was connected to the **wrong site gateway**: Distribution Center instead of Austin HQ. Because the Distribution Center gateway doesn't provide access to the 10.20.20.0/24 network, his traffic to the company drives and internal portal had no route, and the connection kept failing and reconnecting.

His regular internet traffic didn't depend on the VPN gateway, which is why it kept working.

## 4. Resolution

In Northline Secure Access, I switched Henry's connection to the **Austin HQ** gateway, which serves the 10.20.20.0/24 network where his company drives and internal portal are hosted.

## 5. Verification

I ran the ping again:

```cmd
ping 10.20.20.40
```

This time it returned **4 replies with 0% packet loss** (about 3–4 ms response time), confirming the laptop could now reach the internal network.

I asked Henry to check his access. He confirmed that the **company drives opened, the internal portal loaded, and the VPN stayed connected** the whole time.

![Austin HQ gateway connected, ping successful, and user confirmation](images/04-gateway-ping-confirmation.png)

**Final disposition:** VPN switched to the correct site gateway. Internal access confirmed by ping and by the user. Ticket resolved.

## 6. Key Takeaway

**"Internet works, but internal resources don't"** is a key troubleshooting clue. It points away from the user's basic connection and toward the VPN, routing, or the internal network.

This ticket also taught me to use a **before-and-after test**. Pinging the same internal address before the fix (100% loss) and after the fix (0% loss) gave clear proof that the change worked, not just the user's impression.

Finally, it showed how **VPN gateways and network ranges** work. In a multi-site organization, each gateway provides access to specific networks. Matching the gateway to the network the user needs is just as important as being connected at all.
