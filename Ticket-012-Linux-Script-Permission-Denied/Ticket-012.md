# Ticket #012: "Permission Denied" When Running a Script on Ubuntu — Missing Execute Permission

**Environment:** SysDesks IT Support Simulation  
**Ticket Number:** INC6612266  
**Category:** Software › Ubuntu workstation  
**Priority:** P4 Low  
**Status:** Resolved

## 1. Issue

Grace Kim reported that **clean-downloads.sh**, a script IT had given her to tidy up her Downloads folder, had stopped working. Whenever she double-clicked it or ran it, she got a **"Permission denied"** error. She had copied the script again from IT's email that morning, but the error continued.

![Ticket INC6612266 reporting Permission denied](images/01-ticket-request.png)

## 2. Investigation

I first confirmed the scope with Grace. She could open the folder normally, and nothing else on her machine was slow or failing. The only problem was running the script itself.

On her Ubuntu workstation (**nl-ubu-lt-115**), I opened the Terminal and listed the script's folder with its permissions:

```bash
ls -l /home/grace/bin
```

The output showed:

```
-rw-r--r-- 1 grace grace 56 Nov 9 10:00 clean-downloads.sh
```

Reading the permission string `-rw-r--r--`:

| Who | Permissions | Meaning |
|---|---|---|
| Owner (grace) | `rw-` | Read and write, **no execute** |
| Group (grace) | `r--` | Read only |
| Others | `r--` | Read only |

Nobody, including Grace, had **execute (x)** permission on the file. In Linux, a script can't be run without execute permission, which explained the "Permission denied" error.

![File permissions before the fix: no execute permission](images/02-permissions-before.png)

## 3. Root Cause

The script file was missing **execute permission**.

When a file is copied or saved from an email attachment, it's typically saved as an ordinary file with read and write permissions only. Linux does not treat it as a program that can be run until execute permission is added. Re-copying the script from the email didn't help, because each new copy came in the same way.

## 4. Resolution

I changed the file's permissions to **755**:

```bash
sudo chmod 755 /home/grace/bin/clean-downloads.sh
```

- `chmod` changes a file's permissions.
- `sudo` runs the command with administrator privileges.
- `755` sets the permissions to:

| Who | Number | Permissions |
|---|---|---|
| Owner | 7 (4 + 2 + 1) | Read, write, execute (`rwx`) |
| Group | 5 (4 + 1) | Read, execute (`r-x`) |
| Others | 5 (4 + 1) | Read, execute (`r-x`) |

(Each permission has a value: read = 4, write = 2, execute = 1. Adding them gives each digit.)

![Running chmod 755 on the script](images/03-chmod-755.png)

## 5. Verification

I listed the folder again to confirm the change took effect:

```bash
ls -l /home/grace/bin
```

```
-rwxr-xr-x 1 grace grace 56 Nov 9 10:00 clean-downloads.sh
```

The `x` now appears for the owner, group, and others, confirming the script can be executed.

![File permissions after the fix: execute permission added](images/04-permissions-after.png)

I then asked Grace to test the script. She confirmed it was running and working again.

![User confirming the script works](images/05-user-confirmation.png)

**Final disposition:** Execute permission added to the script. Fix confirmed by the user. Ticket resolved.

## 6. Key Takeaway

This was my **first time troubleshooting on Linux**, and it showed me how much carries over from Windows. The process was the same: gather information from the user, investigate, find the root cause, fix it, and verify it. Only the tools were different.

What I learned about Linux file permissions:

- `ls -l` shows a file's permissions, owner, and group.
- Permissions are split into **owner, group, and others**, each with **read (r), write (w), and execute (x)**.
- A script needs **execute permission** to run, and files copied from email or downloads usually don't have it.
- `chmod` changes permissions, using numbers (like `755`) or letters (like `chmod +x`).

**Going forward:** Because Grace owns the file, `chmod u+x clean-downloads.sh` (add execute for the owner only) would also have fixed it, without needing `sudo` or giving everyone execute access. Using the smallest change that solves the problem follows the **principle of least privilege**, the same idea I apply to user accounts in Active Directory.

Linux is used heavily in servers and cloud environments, so building skills beyond Windows is a priority for me.
