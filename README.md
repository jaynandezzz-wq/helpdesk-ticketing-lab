# Help Desk Ticketing Lab

## Overview
Simulated real-world help desk tickets using Spiceworks and a Windows Active Directory lab environment. This project demonstrates troubleshooting, documentation, user support, Active Directory administration, DNS troubleshooting, and shared drive access support.

---

## Environment
- Windows Server 2022
- Windows 11 Client
- Active Directory Domain Services
- Group Policy Management
- Spiceworks Help Desk
- Shared Network Folder / Mapped Drive

---

## Tickets Completed

### Ticket 1: User Unable to Access Internet

**Issue:**  
User reported no internet access on their workstation.

**Troubleshooting Steps:**
- Checked network adapter settings
- Ran `ipconfig /all`
- Tested connectivity using `ping`
- Verified DNS configuration
- Compared IP connectivity vs name resolution





**Root Cause:**  
Incorrect DNS configuration prevented proper name resolution.

**Resolution:**  
Updated DNS settings to the correct DNS server and flushed DNS cache.
- <img width="1259" height="911" alt="Screenshot 2026-04-30 124759" src="https://github.com/user-attachments/assets/418d863f-7906-49d1-9ffb-4bc516d2525f" />
<img width="1232" height="850" alt="Screenshot 2026-04-30 125020" src="https://github.com/user-attachments/assets/3253695b-caf8-4fc4-a921-c761d81add7f" />
<img width="929" height="274" alt="Screenshot 2026-04-30 125101" src="https://github.com/user-attachments/assets/71ae18ef-26cc-4460-a53f-6238859660bd" />
<img width="1206" height="862" alt="Screenshot 2026-04-30 125403" src="https://github.com/user-attachments/assets/e8e012a4-7415-4b8d-92c6-71b9f5dc5b1d" />
<img width="648" height="288" alt="Screenshot 2026-04-30 125507" src="https://github.com/user-attachments/assets/4d46895a-8a4e-4576-ae1d-70492b467ae9" />

**Commands Used:**
```bash
ipconfig /all
ipconfig /flushdns
ping 8.8.8.8
ping google.com
```




### Ticket 2: Password Reset in Active Directory

**Issue:**  
User was unable to log in and required a password reset.

**Troubleshooting Steps:**
- Verified user was attempting to log in with correct username
- Checked account status in Active Directory
- Confirmed account was not disabled or locked
- Identified password issue

**Root Cause:**  
User password was incorrect / expired, preventing login.

**Resolution:**  
Reset the user’s password in Active Directory and required password change at next login. Verified successful login after reset.

**Tools Used:**
- Active Directory Users and Computers

---

#### Screenshots

**User Account in Active Directory:**
<img width="1280" height="968" alt="Screenshot 2026-04-29 104223" src="https://github.com/user-attachments/assets/1bcd8369-d7aa-4ee5-b67e-2c1da40cc13d" />


**Password Reset Action:**
<img width="1273" height="979" alt="Screenshot 2026-04-29 103822" src="https://github.com/user-attachments/assets/f1f76373-b344-443e-b7eb-1dc0806b7968" />



---

**Status:** Resolved


## Ticket 3: User Unable to Access Shared Drive

**Issue:**  
User was unable to access a mapped network drive

**Troubleshooting Steps:**
- Verified network connectivity to file server
- Confirmed correct shared folder path
- Checked existing mapped drives on client machine
- Reviewed Active Directory group membership
- Investigated Group Policy Object (GPO) drive mapping settings
- Verified GPO linkage and security filtering

**Root Cause:**  
The correct Group Policy Object (GPO) for drive mapping was not applied to the appropriate user group, preventing the mapped drive from being deployed.

**Resolution:**  
Updated the GPO to apply to the correct security group and ensured proper linkage to the Organizational Unit (OU). Forced a Group Policy update on the client machine and verified the mapped drive was successfully applied.
<img width="820" height="671" alt="Screenshot 2026-05-06 080605" src="https://github.com/user-attachments/assets/623d5fa3-366d-4139-9f14-2394eeda1a62" />
<img width="570" height="683" alt="Screenshot 2026-05-06 080752" src="https://github.com/user-attachments/assets/b65468b1-8a54-4cff-a374-ec7151c47d56" />
<img width="703" height="657" alt="Screenshot 2026-05-06 080804" src="https://github.com/user-attachments/assets/811d6cf9-b022-487b-b367-34a5eb8f422c" />
<img width="754" height="654" alt="Screenshot 2026-05-06 080821" src="https://github.com/user-attachments/assets/95eac9c4-73c5-41d5-8489-517cfb18e5c4" />
<img width="928" height="534" alt="Screenshot 2026-05-06 080924" src="https://github.com/user-attachments/assets/775b35f9-c87e-408d-9eb8-735383b35f7f" />
<img width="801" height="653" alt="Screenshot 2026-05-06 081030" src="https://github.com/user-attachments/assets/a3456f9a-6e42-47be-bc01-6ef86a111004" />







**Commands Used:**
```bash
gpupdate /force
gpresult /r

```
**Spiceworks Tickets**
<img width="1583" height="860" alt="Screenshot 2026-05-06 085540" src="https://github.com/user-attachments/assets/886ae0fd-ad13-4856-9cc2-386d96cd19bc" />
<img width="1558" height="875" alt="Screenshot 2026-05-06 085554" src="https://github.com/user-attachments/assets/498b8ae8-d549-4088-bcb9-6a75c37df9c7" />
<img width="1584" height="870" alt="Screenshot 2026-05-06 085604" src="https://github.com/user-attachments/assets/66218d95-a6bd-4cb8-9831-ed2fdadaba61" />




