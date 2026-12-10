# Ticket #018: Internal Websites Fail with DNS_PROBE_FINISHED_NXDOMAIN — Stale DNS Cache

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC8000958  
**Category:** Network › DNS  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Nisha Raman reported that her computer showed as connected and ordinary websites loaded, but every company address returned **DNS_PROBE_FINISHED_NXDOMAIN**. The issue started that morning, and the coworkers on either side of her could open the same pages.

![Ticket INC8000958 reporting DNS errors on company websites](images/01-ticket-request.png)

## 2. Investigation

Two details in the ticket narrowed the problem down right away:

- **External websites worked, internal ones didn't.** Her basic internet connection was fine.
- **Her neighbors could reach the same pages.** The problem was isolated to her workstation, not the company DNS servers or the websites.

**NXDOMAIN** means "non-existent domain": the computer was told that the name it looked up doesn't exist. That pointed to **name resolution (DNS)** rather than a network outage.

**Step 1: Check the network configuration**

```cmd
ipconfig /all
```

Her workstation (**NL-DSK-0224**) had a normal configuration: IPv4 address **10.20.14.40**, subnet mask **255.255.255.0**, default gateway **10.20.14.1**, DHCP enabled, and the correct company DNS servers (**10.20.14.10** and **10.20.14.11**).

![ipconfig /all showing a normal network configuration](images/02-ipconfig.png)

**Step 2: Query DNS directly**

I used `nslookup` to look up the internal portal against both configured DNS servers. Both lookups returned a **non-existent domain** error.

**Step 3: Inspect the local DNS cache**

```cmd
ipconfig /displaydns
```

The local DNS cache contained **cached records for internal company resources**, meaning her computer was holding on to saved lookup results.

**Step 4: Test connectivity by IP address vs. hostname**

- Ping by **IP address**: **0% packet loss**, so the network path to the server worked.
- Ping by **hostname**: **failed (100% packet loss)**, because the name couldn't be resolved.

This confirmed the problem was **name resolution**, not network connectivity.

## 3. Root Cause

Nisha's workstation was relying on **outdated (stale) DNS records in its local cache**. Instead of getting correct, current answers for internal company names, the computer kept using saved results that said those names didn't exist. That's why only her machine was affected while her coworkers' computers worked normally.

## 4. Resolution

I cleared the workstation's local DNS cache:

```cmd
ipconfig /flushdns
```

I didn't change the DNS server, DHCP, or gateway settings, because the investigation showed they were already correct. Changing working settings could have introduced new problems.

## 5. Verification

I ran `nslookup` again, and the internal portal's hostname **resolved successfully to an IP address**.

I then let Nisha know, in non-technical language, that the issue wasn't caused by anything she did: her computer had been using outdated information to find the company's internal websites, and I had refreshed it. I asked her to confirm. She confirmed the **company pages were loading and the portal opened without any problem**.

![User confirming company websites load again](images/03-user-confirmation.png)

**Final disposition:** Local DNS cache flushed. Name resolution and user access confirmed. Ticket resolved.

## 6. Key Takeaway

**Ping by IP and by name** is a fast way to separate network problems from DNS problems. If the IP works but the name doesn't, the network is fine and DNS is the issue.

The fix was the **smallest change that solved the problem**. The settings were correct, so instead of changing them, I cleared the stale data. This follows a good troubleshooting principle: don't change what isn't broken.

I also practiced **explaining technical issues in plain language**. "Your computer was using outdated information to find the company's websites" tells the user what happened, and that it wasn't her fault, without overwhelming her with terms like DNS cache.

**Useful DNS commands:**

| Command | What it does |
|---|---|
| `ipconfig /all` | Shows the full network configuration, including DNS servers |
| `nslookup <name>` | Asks a DNS server to resolve a name |
| `ipconfig /displaydns` | Shows the computer's local DNS cache |
| `ipconfig /flushdns` | Clears the local DNS cache |
