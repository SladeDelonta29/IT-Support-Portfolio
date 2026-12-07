# Ticket #009: Slow Morning Startup — Scheduled Antivirus Full Scan During Sign-In

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC9025189  
**Category:** Hardware › Startup  
**Priority:** P3 Moderate  
**Status:** Resolved

## 1. Issue

Devon Park, a Warehouse Supervisor in Operations, reported that every morning after signing in, his device (**NL-TAB-0221**) was unusable for four to five minutes. The fan ran at full speed, the disk light stayed on, and every application took a long time to open.

After those first few minutes, the device worked normally for the rest of the day. A teammate suggested it was caused by programs loading at startup, but Devon said he had barely installed anything on the device.

## 2. Investigation

I started by gathering information from the user to narrow down the cause:

- **How long has this been happening?** A couple of weeks, maybe longer. It happened every morning.
- **Are other users affected?** He didn't know. He only knew his own device did it every morning.
- **Are there any error codes?** No. The screen came up normally; it was just slow for a few minutes.
- **Has anything been downloaded recently?** I asked to rule out newly installed software as the cause.

![Ticket INC9025189 and questions asked to the user](images/01-ticket-and-user-questions.png)

I then started a remote session to the device and opened **Task Manager**, sorted by CPU usage.

Overall CPU usage was at **90%** and disk usage at **100%**. The process using most of the resources was **MsMpEng.exe** (the antivirus scanning engine), at:

- **61.8% CPU**
- **742 MB memory**
- **81.0 MB/s disk**

No other process came close, which pointed to the antivirus engine as the source of the slowdown rather than startup apps.

![Task Manager showing MsMpEng.exe using most CPU, memory, and disk](images/02-task-manager-msmpeng.png)

Next, I opened **Northline Endpoint Protection** and checked the scan schedule.

A **full scan** was scheduled to run **every day at 8:00 AM**, the same time Devon signs in each morning. The application warned that the scan starts inside the window when people sign in, so it competes with everything the user is trying to open.

![Scheduled full scan set to every day at 8:00 AM](images/03-scan-scheduled-8am.png)

## 3. Root Cause

The daily antivirus **full scan was scheduled for 8:00 AM**, during working hours.

A full scan reads every file on the disk, so when it started at the same time Devon signed in, it used most of the device's CPU and disk. This left little capacity for his applications until the scan finished its heaviest work, which explains why the slowdown happened every morning and never later in the day.

## 4. Resolution

I did not disable or delete the scheduled scan. Turning off antivirus scanning would have fixed the slowdown but left the device less protected, creating a security problem in place of a performance one.

Instead, I kept the **full scan running every day** and changed the **start time from 8:00 AM to 2:00 AM**, outside working hours.

## 5. Verification

After the change, Northline Endpoint Protection showed the scheduled scan as:

- **Full scan, every day at 2:00 AM**
- Status: **"This scan runs outside working hours and will not interrupt anyone."**
- Virus and threat protection settings: **No action needed**
- Security intelligence: **Up to date**

The scan status icon changed from a warning to a green check, confirming the schedule was now set correctly.

![Scheduled full scan moved to every day at 2:00 AM](images/04-scan-rescheduled-2am.png)

After making the change, I followed up with Devon, and he confirmed that his device was working normally.

**Final disposition:** Daily full scan moved outside working hours. Antivirus protection kept fully in place. Fix confirmed by the user. Ticket resolved.

## 6. Key Takeaway

This ticket showed the value of **asking good questions first**. Learning that the slowdown happened every morning, lasted a few minutes, and showed no errors pointed toward something scheduled rather than a hardware failure or a bad install.

**Task Manager** turned that into evidence by showing exactly which process was using the resources. Instead of guessing about startup apps, I could see that **MsMpEng.exe** was the cause and follow it to the scan schedule.

Most importantly, the fix **balanced performance and security**. Disabling the scan would have been faster, but it would have reduced the device's protection. Moving the scan outside working hours solved the user's problem without giving up any security.

**Follow-up consideration:** The scan schedule is set by Northline Corp IT policy. In a real environment, if other users are affected, the better long-term fix would be to update the schedule in the central policy so every device benefits, and to confirm devices are powered on or set to wake for the overnight scan.
