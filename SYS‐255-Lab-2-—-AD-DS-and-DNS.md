# SYS-255 Lab 2 — AD DS and DNS

> **AD01 IP:** `10.0.5.5/24`
> **Gateway / DNS (pre-AD):** `10.0.5.2`
> **DNS (post-AD):** `10.0.5.5`
> **Domain:** `wu.local`
> **WKS01 IP:** `10.0.5.100/24`

In this lab, I configured AD01 as a Windows Server providing both Active Directory Domain Services and DNS for the `10.0.5.0/24` network. After installing AD DS and promoting the server into a new forest, I configured forward and reverse DNS records, created named domain user accounts, updated WKS01 to use AD01 as its DNS server, and joined WKS01 to the domain.

This lab depends on the network from Lab 1 already working. Before starting, WKS01 needed to be able to ping `champlain.edu` through FW01 at `10.0.5.2`.

---

## 📋 Table of Contents

- [Part 1 — Configure AD01](#-part-1--configure-ad01)
- [Part 2 — Install AD DS and Promote AD01](#-part-2--install-ad-ds-and-promote-ad01)
- [Part 3 — Configure DNS on AD01](#-part-3--configure-dns-on-ad01)
- [Part 4 — Create Named Domain Users](#-part-4--create-named-domain-users)
- [Part 5 — Prepare WKS01 to Join the Domain](#-part-5--prepare-wks01-to-join-the-domain)
- [Part 6 — Join WKS01 to the Domain](#-part-6--join-wks01-to-the-domain)
- [Part 7 — Deliverables](#-part-7--deliverables)
- [Reflection](#-reflection)

---

## 🖥️ Part 1 — Configure AD01

### Step 1 — Verify AD01 Network Adapter in Proxmox

**Proxmox Web Interface:**

Navigate to **AD01 → Hardware tab** and confirm the network adapter is attached to the `LAN` network for the `10.0.5.0/24` segment. Correct it if not, then power on AD01.

**Why I ran this:** AD01 needs to be on the same LAN segment as FW01 and WKS01. If the adapter is on the wrong virtual network it has no path to the rest of the lab.

**Result:** Adapter confirmed on correct network. AD01 powered on.

> 📸 **Screenshot:** AD01 Proxmox hardware tab

<img width="922" height="287" alt="image" src="https://github.com/user-attachments/assets/db334f6e-ee44-4d2d-aea6-3fcc5def87bc" />

---

### Step 2 — Configure AD01 Hostname and Network Settings

**AD01 — Server Manager → Local Server:**

| Field | Value |
|---|---|
| IP address | `10.0.5.5` |
| Subnet mask | `255.255.255.0` |
| Gateway | `10.0.5.2` |
| DNS | `10.0.5.2` |
| Time zone | `UTC-5:00 Eastern Time (US & Canada)` |
| Computer name | `ad01-yourname` |

**Step-by-step to change the IP address:**
1. Opened **Server Manager**.
2. Clicked **Local Server** in the left pane.
3. In the main Local Server page, clicked the blue **Ethernet** link next to the network adapter.
4. In the **Network Connections** window, right-clicked **Ethernet**.
5. Clicked **Properties**.
6. Clicked **Internet Protocol Version 4 (TCP/IPv4)**.
7. Clicked **Properties**.
8. Selected **Use the following IP address**.
9. Entered:
    - IP address: `10.0.5.5`
    - Subnet mask: `255.255.255.0`
    - Default gateway: `10.0.5.2`
10. Selected **Use the following DNS server addresses**.
11. Entered:
    - Preferred DNS server: `10.0.5.2`
12. Left the **Alternate DNS server** blank.
13. Clicked **OK**.
14. Clicked **Close**.
15. If the discoverable network prompt appeared, selected **Yes**.

> 📸 **Screenshot:** AD01 IPv4 Edit

<img width="301" height="184" alt="image" src="https://github.com/user-attachments/assets/f9291edc-fbc3-4265-8c49-9bfa20de9934" />

**Step-by-step to change the time zone:**
1. In **Server Manager → Local Server**, clicked the blue time zone link.
2. Clicked **Change time zone**.
3. Selected **(UTC-05:00) Eastern Time (US & Canada)**.
4. Clicked **OK**.

> 📸 **Screenshot:** AD01 Time Change

<img width="609" height="372" alt="image" src="https://github.com/user-attachments/assets/8ed2ea40-4425-4eb6-ae32-f016f9810ce3" />

**Step-by-step to change the computer name:**
1. In **Server Manager → Local Server**, clicked the blue computer name link.
2. In the **System Properties** window, clicked **Change**.
3. Entered the new computer name:
   - `ad01-yourname`
4. Clicked **OK**.
5. Clicked **OK** again when prompted.
6. Rebooted when prompted.

> 📸 **Screenshot:** AD01 rename dialog

<img width="393" height="419" alt="image" src="https://github.com/user-attachments/assets/9fb4ab8d-6b62-4749-ac25-bc3fea41bcf2" />

If the discoverable network prompt appeared, selected **Yes**. Rebooted when prompted.

**Why I ran this:** AD01 needs a static address so it's always reachable at a known IP, and it needs the correct hostname before promoting it to a domain controller.

**Result:** AD01 reboots with the new hostname and static IP applied.

> 📸 **Screenshot:** AD01 Local Server settings

<img width="813" height="209" alt="image" src="https://github.com/user-attachments/assets/1239e08f-65bf-4864-8da8-5430b4fb28d6" />

---

### Step 3 — Check Networking on AD01

**AD01 — PowerShell:**
```powershell
hostname
ping champlain.edu
ipconfig
```

**Why I ran this:** Confirms the hostname updated correctly, the static IP is applied, and AD01 can reach the internet through FW01 before starting the AD DS installation.

**Result:** Hostname reflects `ad01-yourname`. Ping replies from `champlain.edu`. `ipconfig` shows `10.0.5.5/24` with gateway `10.0.5.2`.

---

## 🏛️ Part 2 — Install AD DS and Promote AD01

### Step 1 — Install the AD DS Role

**AD01 — Server Manager → Manage(Top Right) → Add Roles and Features:**

- Installation type: **Role-based or feature-based installation**
- Destination server: **AD01**
- Server role: ✅ **Active Directory Domain Services** → click **Add Features**
- Check: ✅ **Restart the destination server automatically if required** → confirm → **Install**

**Step-by-step to install the AD DS role:**
1. Opened **Server Manager**.
2. Clicked **Manage** in the top-right corner.
3. Clicked **Add Roles and Features**.
4. In the wizard, clicked **Next** on the Before You Begin page.
5. On **Installation Type**, selected **Role-based or feature-based installation**.
6. Clicked **Next**.
7. On **Server Selection**, made sure **AD01** was selected.
8. Clicked **Next**.
9. On **Server Roles**, checked **Active Directory Domain Services**.
10. When the popup window appeared, clicked **Add Features**.
11. Clicked **Next** through the Features page.
12. Clicked **Next** on the AD DS information page.
13. Checked **Restart the destination server automatically if required**.
14. Clicked **Yes** to confirm automatic restart if prompted.
15. Clicked **Install**.
16. Waited for the installation to finish.

**Screenshot:** AD DS role selection in wizard
<img width="512" height="390" alt="image" src="https://github.com/user-attachments/assets/345dfee3-b327-4cd3-9f65-4e36e57b1bd2" />

**Why I ran this:** The AD DS role installs the binaries needed for domain controller promotion. Without this role installed first, the promote option does not appear.

**Result:** Role installation completes. The notification flag in Server Manager shows the promote option.

**Screenshot:** Notification flag
<img width="382" height="183" alt="image" src="https://github.com/user-attachments/assets/36e77133-fecf-4aa4-b85d-3c298c28d830" />

---

### Step 2 — Promote AD01 to a Domain Controller

**AD01 — Server Manager → Notification Flag → Promote this server to a domain controller:**

| Field | Value |
|---|---|
| Deployment Operation | `Add a new forest` |
| Root domain name | `wu.local` |
| Forest functional level | `Windows Server 2016` or default shown |
| Domain functional level | `Windows Server 2016` or default shown |
| DNS server | `Checked` |
| Global Catalog (GC) | `Checked` |
| Read-only domain controller (RODC) | `Unchecked` |
| DSRM password | `Set and remember it` |

**Step-by-step to promote AD01:**
1. After the AD DS role finished installing, stayed in **Server Manager**.
2. Clicked the **notification flag** in the top-right corner.
3. Clicked **Promote this server to a domain controller**.
4. In the **Deployment Configuration** page, selected **Add a new forest**.
5. In the **Root domain name** box, entered:
   - `yourFristname.local`
6. Clicked **Next**.
7. On the **Domain Controller Options** page, left the default options selected unless instructed otherwise.
8. Made sure **DNS server** was checked.
9. Made sure **Global Catalog (GC)** was checked.
10. Made sure **Read-only domain controller (RODC)** was NOT checked.
11. Entered a **DSRM password**.
12. Re-entered the same **DSRM password** to confirm it.
13. MAKE sure to remember that password for later.
14. Clicked **Next**.
15. On the DNS options page, ignored the delegation warning if it appeared.
16. Clicked **Next**.
17. On the **Additional Options** page, confirmed the NetBIOS name that auto-filled.
18. Clicked **Next**.
19. On the **Paths** page, left the default database, log, and SYSVOL paths unchanged.
20. Clicked **Next**.
21. On the **Review Options** page, checked the settings.
22. Clicked **Next**.
23. Waited for the prerequisites check to complete.
24. If the only warnings were normal lab warnings, clicked **Install**.
25. Waited for the domain controller promotion to finish.
26. Let the server reboot automatically.

Continued through the wizard. Ignored the `.local` DNS delegation warning — this is an internal lab domain. Finished and allowed the server to reboot.

**Why I ran this:** Promotion creates the new `wu.local` forest, installs the domain controller role, and configures AD DS to start serving the domain. After this reboot AD01 is the authoritative domain controller and DNS server for `wu.local`.

**Result:** AD01 reboots into the domain. Login prompt shows `WU\Administrator`.

> 📸 **Screenshot:** wu.local in Server Manager
<img width="745" height="266" alt="image" src="https://github.com/user-attachments/assets/b8c50c2c-c427-4ed9-959a-25f3f6d21481" />

---

### Step 3 — Log In After Promotion

**AD01 — PowerShell:**
```powershell
whoami
hostname
```

**Why I ran this:** Confirms the server promoted successfully and that the login context is now the domain (`wu\administrator`) rather than a local account.

**Result:**
```
wu\administrator
ad01-yourname
```

---

## 🌐 Part 3 — Configure DNS on AD01

After promotion, AD01 uses itself for DNS. I needed to add the forward and reverse records used in the lab. The forward lookup zone for the domain created during promotion is `wu.local`.

### Step 1 — Open DNS Manager

**AD01 — Server Manager → Tools → DNS:**

**Why I ran this:** DNS stands for **Domain Name System**. Its job is to translate names into IP addresses and also, in some cases, translate IP addresses back into names. This is important because people usually work with names like `wu.local` or `fw01-yourname`, while computers actually communicate using IP addresses like `10.0.5.2`. Without DNS, systems on the network would have a much harder time finding each other by name.

DNS Manager is the place where all of these name-resolution settings are managed. It lets me work with **zones** and **records**.

A **zone** is a section of DNS that stores information for part of a namespace. In this lab, there are two main types of zones:

- **Forward Lookup Zone**  
  This is used to look up a **name** and find its **IP address**.  
  Example: finding the IP address for `fw01-yourname.wu.local`.

- **Reverse Lookup Zone**  
  This is used to look up an **IP address** and find the **name** attached to it.  
  Example: finding that `10.0.5.2` belongs to `fw01-yourname.wu.local`.

Inside those zones, DNS stores different kinds of **records**. A record is just an entry in DNS that maps one piece of information to another. The main records I use in this lab are:

- **A Record**  
  Maps a hostname to an IPv4 address.  
  Example: `fw01-yourname` → `10.0.5.2`

- **PTR Record**  
  Maps an IPv4 address back to a hostname.  
  Example: `10.0.5.2` → `fw01-yourname.wu.local`

So in simple terms:
- the **forward zone** answers “what IP goes with this name?”
- the **reverse zone** answers “what name goes with this IP?”
- **A records** are name-to-IP
- **PTR records** are IP-to-name

DNS Manager opens after promotion with the `wu.local` zone already present because Active Directory created it as part of the domain setup. I opened DNS Manager here so I could confirm the domain DNS was working and then add the records needed for the rest of the lab.

**Result:** DNS Manager opens. `wu.local` forward lookup zone is visible.

> 📸 **Screenshot:** DNS Manager open with `wu.local` zone

<img width="878" height="502" alt="image" src="https://github.com/user-attachments/assets/9f018b79-76ab-46c4-b08b-0ea31c5826ed" />

---

### Step 2 — Create the A Record for FW01

**AD01 — DNS Manager → Forward Lookup Zones → wu.local → Right-click → New Host (A or AAAA):**

| Field | Value |
|---|---|
| Name | `fw01-yourname` |
| IP address | `10.0.5.2` |
| Create associated PTR record | ✅ checked |

Click **Add Host**.

**Why I ran this:** FW01 needs a DNS record in `wu.local` so domain-joined machines can resolve it by name. Checking the PTR option creates the reverse record at the same time if the reverse zone already exists.

**Result:** A record for `fw01-yourname` appears in the `wu.local` zone.

> 📸 **Screenshot:** fw01 A record creation

<img width="277" height="276" alt="image" src="https://github.com/user-attachments/assets/7b2a9465-f26c-49bf-809c-dc2481e8f93e" />

<img width="254" height="176" alt="image" src="https://github.com/user-attachments/assets/36814498-b02b-4df8-bea3-ed1bfadc9bb4" />


---

### Step 3 — Create the Reverse Lookup Zone

**AD01 — DNS Manager → Reverse Lookup Zones → Right-click → New Zone:**

- Zone type: **Primary Zone**
- Store the zone in Active Directory: **Checked**
- Replication scope: leave the default option selected
- Reverse lookup zone type: **IPv4 Reverse Lookup Zone**
- Network ID: `10.0.5`

**Step-by-step to create the reverse lookup zone IF you DON'T have the `5.0.10.in-addr.arpa` folder:**
1. In **DNS Manager**, expanded the server name in the left pane.
2. Right-clicked **Reverse Lookup Zones**.
3. Clicked **New Zone**.
4. In the **New Zone Wizard**, clicked **Next** on the welcome screen.
5. On the **Zone Type** page, left **Primary Zone** selected.
6. Left **Store the zone in Active Directory** checked.
7. Clicked **Next**.
8. On the replication scope page, left the default option selected.
9. Clicked **Next**.
10. On the **Reverse Lookup Zone Name** page, selected:
    - **IPv4 Reverse Lookup Zone**
11. Clicked **Next**.
12. On the **Network ID** page, entered:
    - `10.0.5` (DO NOT PUT 10.0.5.0)
13. Clicked **Next**.
14. On the dynamic update page, left the recommended default option selected.
15. Clicked **Next**.
16. Reviewed the summary.
17. Clicked **Finish**.

**Why I ran this:** A reverse lookup zone is used when DNS needs to take an IP address and tell me the hostname that belongs to it. That is the opposite of a forward lookup zone, which takes a hostname and finds the IP address. In this lab, I needed a reverse lookup zone for the `10.0.5.0/24` network so DNS could store and answer **PTR record** lookups. PTR records are important because they let me confirm that an address like `10.0.5.2` maps back to the correct hostname, such as `fw01-yourname.wu.local`. Without a reverse lookup zone for `10.0.5`, the server would not have a place to store those PTR records, so reverse DNS lookups would fail.

**Result:** The `5.0.10.in-addr.arpa` reverse lookup zone appears in DNS Manager and is ready for PTR records.

> 📸 **Screenshot:** Reverse lookup zone creation

<img width="141" height="30" alt="image" src="https://github.com/user-attachments/assets/3b026028-7e60-4e9b-910f-8f7c4273ce12" />

---

### Step 4 — Create PTR Records for FW01 and AD01

**AD01 — DNS Manager → Forward Lookup Zones → wu.local:**

**Step-by-step to create the PTR records:**
1. In **DNS Manager**, expanded **Forward Lookup Zones**.
2. Clicked **wu.local**.
3. In the right pane, found the host record for:
   - `fw01-yourname`
4. Right-clicked `fw01-yourname` and clicked **Properties**.
5. Found the option for **Update associated PTR record**.
6. Unchecked that option.
7. Clicked **Apply**.
8. Checked **Update associated PTR record** again.
9. Clicked **Apply** again.
10. Clicked **OK**.

11. Repeated the same process for:
   - `ad01-yourname`

12. In the left pane, clicked **Reverse Lookup Zones**.
13. Opened the `5.0.10.in-addr.arpa` zone.
14. Looked for PTR records for:
   - `10.0.5.2` → `fw01-yourname.wu.local`
   - `10.0.5.5` → `ad01-yourname.wu.local`

15. If the PTR records did not appear right away, clicked the **Refresh** button in DNS Manager while viewing the reverse lookup zone.
16. If needed, refreshed again and checked the zone one more time.

**Screenshot:**  

<img width="402" height="45" alt="image" src="https://github.com/user-attachments/assets/cfc496ac-982e-46b2-810f-49bcb3ae5f0c" />

**Why I ran this:** PTR records are used for **reverse DNS lookups**, which means DNS takes an IP address and tells me the hostname that belongs to it. When I use the **Update associated PTR record** option on an existing A record, DNS Manager writes or updates the matching PTR record in the reverse lookup zone that I already created. In this lab, that means it takes the forward records for `fw01-yourname` and `ad01-yourname` and creates the reverse mappings so IP addresses like `10.0.5.2` and `10.0.5.5` point back to the correct hostnames. If the PTR records do not appear immediately, using the **Refresh** button in the reverse lookup zone forces DNS Manager to reload the view so I can confirm whether the records were created.

**Result:** PTR records for both `fw01-yourname` and `ad01-yourname` are visible in the `5.0.10.in-addr.arpa` zone.

---

## 👤 Part 4 — Create Named Domain Users

### Step 1 — Create the Two User Accounts

**Step-by-step to create the two user accounts:**
1. On **AD01**, opened **Server Manager**.
2. Clicked **Tools** in the top-right corner.
3. Clicked **Active Directory Users and Computers**.
4. In the left pane, expanded:
   - `wu.local`
5. Clicked the **Users** container.

<img width="579" height="584" alt="image" src="https://github.com/user-attachments/assets/8f2e42ed-4107-4ef1-bcc3-5c0f3b9736e5" />

#### Create the admin account
6. Right-clicked inside the right pane.
7. Clicked **New** → **User**.
8. In the user creation window, entered the name for:
   - `first.lastname-adm`
9. Clicked **Next**.
10. Entered a password REMEMBER THIS PASSWORD, you will need it later to add your WKS to the domain.
11. Unchecked:
    - **User must change password at next login**
12. Left the other password options at the default setting unless told to change them.
13. Clicked **Next**.
14. Clicked **Finish**.

<img width="324" height="262" alt="image" src="https://github.com/user-attachments/assets/e88a455a-5e7e-40ae-b785-9b753427ba17" />

#### Create the standard user account
15. Right-clicked inside the right pane again.
16. Clicked **New** → **User**.
17. In the user creation window, entered the name for:
   - `first.lastname`
18. Clicked **Next**.
19. Entered a password.
20. Unchecked:
   - **User must change password at next login**
21. Left the other password options at the default setting unless I was told to change them.
22. Clicked **Next**.
23. Clicked **Finish**.

24. Looked in the **Users** container and confirmed that both new accounts appeared in the list.

**Screenshot:**  

<img width="117" height="33" alt="image" src="https://github.com/user-attachments/assets/f147def4-4fc7-4ba0-a60a-d0a01241d7a5" />

**Why I ran this:** A domain works best when it uses named user accounts instead of relying on the built-in Administrator for everything. This makes it easier to manage who is doing what and keeps administration cleaner. In this lab, I created one regular user account for normal sign-in and one separate admin account for elevated tasks. That way, the `-adm` account can be used only when administrator privileges are needed, while the standard account can be used for everyday domain logins.

**Result:** Both new user accounts appear in the **Users** container in Active Directory Users and Computers.
---

### Step 2 — Add the Admin Account to Domain Admins

**AD01 — ADUC → Right-click `first.lastname-adm` → Properties → Member Of → Add:**
```
Domain Admins → Check Names → OK → Apply
```

**Why I ran this:** Without Domain Admins membership, the `-adm` account cannot perform administrative tasks like joining machines to the domain or managing AD objects.

**Result:** `first.lastname-adm` is now a member of Domain Admins.

> 📸 **Screenshot:** -adm account Member Of tab showing Domain Admins

<img width="624" height="395" alt="image" src="https://github.com/user-attachments/assets/778d19a4-3f50-412f-a4ac-eda628455d0e" />

---

## 🔧 Part 5 — Prepare WKS01 to Join the Domain

### Step 1 — Change DNS on WKS01

**WKS01 — Settings → Network & Internet → Advanced network settings → More adapter options → Ethernet → Properties → IPv4 → Properties:**

| Field | Old Value | New Value |
|---|---|---|
| Preferred DNS | `10.0.5.2` | `10.0.5.5` |

Click **OK** and close.

**Why I ran this:** WKS01 must use AD01 (`10.0.5.5`) as its DNS server before attempting the domain join. If it still points at FW01, it cannot resolve `wu.local` and the domain join fails.

**Result:** !!CHANGE!! WKS01 DNS to `10.0.5.5`.

---

### Step 2 — Test DNS Before Joining

**WKS01 — PowerShell:**
```powershell
nslookup 10.0.5.2
nslookup fw01-yourname
nslookup wu.local
```

**Why I ran this:** Verifies that AD01's DNS is answering correctly for both forward and reverse lookups before attempting the domain join. If any of these fail, the join will fail and this catches it early.

**Result:** All three lookups return correct responses from `10.0.5.5`.

> 📸 **Screenshot:** nslookup test results on WKS01

<img width="309" height="361" alt="image" src="https://github.com/user-attachments/assets/bb739ca6-710d-4149-9f4f-6b53d1a5d34e" />

---

## 🔗 Part 6 — Join WKS01 to the Domain

### Step 1 — Join the Domain

**Step-by-step to join WKS01 to the domain:**
1. On **WKS01**, logged into Windows.
2. Opened **File Explorer**.
3. In the left pane, right-clicked **This PC**.
4. Clicked **Properties**.
5. In the System > About, go down and clicked **Domain or workgroup**.
6. In the **System Properties** window, made sure the computer name was:
   - `wks01-yourname`
7. Clicked **Change**.
8. In the **Member of** section, selected:
   - **Domain**
9. In the domain name box, entered:
   - `wu.local`
10. Clicked **OK**.
11. When Windows prompted for credentials, entered the username and password for the named domain admin account created earlier on AD01 So your -adm user name and password.
12. Waited for Windows to contact the domain controller and process the request.
13. When the welcome message appeared, clicked **OK**.
14. Clicked **OK** again on the message saying a restart was required.
15. Clicked **Close** in the System Properties window.
16. Chose **Restart Now** to reboot WKS01.

**Screenshot:**  

<img width="683" height="370" alt="image" src="https://github.com/user-attachments/assets/1a85bbff-0899-4cef-a126-8104fe94b19f" />
[Insert screenshot of welcome to the wu.local domain message here]

**Why I ran this:** Joining the domain registers WKS01 as a domain member and creates a computer account for it in Active Directory. That allows domain user accounts to log into the workstation and lets the computer use domain-based identity, authentication, and management. In simple terms, this step connects WKS01 to the `wu.local` domain so it becomes part of the Windows domain environment instead of staying as a standalone local computer.

**Result:** The **“Welcome to the wu.local domain”** message appears, and WKS01 restarts as a domain-joined workstation.

---

### Step 2 — Log In Using the Regular Domain User

**WKS01 — Login screen:**

Selected **Other user** logged in with the standard named domain user credentials (`first.lastname`). Made sure the login context showed the domain, not the local workstation.

**Why I ran this:** Confirms that domain authentication is working end-to-end and that standard users can log into the workstation using their domain credentials.

**Result:** Desktop loads as the named domain user. Login confirmed.

> 📸 **Screenshot:** WKS01 domain user login screen

<img width="737" height="549" alt="image" src="https://github.com/user-attachments/assets/dd5babdb-b335-432e-85c8-f20cf067e81b" />


---

## 📊 Part 7 — Deliverables

### WKS01 Visible in Active Directory

**AD01 — Active Directory Users and Computers:**

Confirmed WKS01 appears in the **Computers** container under `wu.local`.

> 📸 **Screenshot:** WKS01 computer object in ADUC

<img width="492" height="189" alt="image" src="https://github.com/user-attachments/assets/88160e38-68f8-46a4-a019-3dea0155bd6f" />
D

---

### Both Named Users Visible in ADUC

**AD01 — Active Directory Users and Computers → Users:**

> 📸 **Screenshot:** Both named user accounts in the Users container

<img width="480" height="84" alt="image" src="https://github.com/user-attachments/assets/67e44995-d5e8-4c0d-a230-b562046775e3" />

---

### Deliverable Commands on WKS01

**WKS01 — PowerShell:**
```powershell
nslookup 10.0.5.2
nslookup fw01-yourname
nslookup wu.local
whoami
hostname
```

**Why I ran this:** Proves DNS is resolving correctly through AD01 and that WKS01 is logged in as a domain user on the correct machine.

**Result:** All three nslookups resolve correctly. `whoami` shows `wu\first.lastname`. `hostname` shows `wks01-yourname`.

> 📸 **Screenshot:** All deliverable command output on WKS01

<img width="307" height="358" alt="image" src="https://github.com/user-attachments/assets/3f62942a-0f39-4557-906e-860f67f408ea" />

---

## 💡 Reflection

- AD01's DNS must be temporarily pointed at FW01 during initial setup so it can reach the internet — it switches to pointing at itself after promotion.
- Changing WKS01's DNS to `10.0.5.5` before the domain join is easy to skip, but without it `wu.local` cannot resolve and the join fails immediately.
- The PTR toggle-and-reapply method is needed because the reverse zone doesn't exist when the A record is first created — creating the reverse zone first would avoid this extra step.
- The `.local` DNS delegation warning during promotion is expected for internal lab domains and can be safely ignored.
- Using the `-adm` account for the domain join rather than the built-in Administrator is good practice — it keeps the built-in account reserved and ties administrative actions to named accounts.

---