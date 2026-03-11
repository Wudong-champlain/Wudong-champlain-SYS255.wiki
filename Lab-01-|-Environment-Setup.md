# SEC-350 Lab 1 — Virtual Firewall and Windows Workstation Configuration

> **FW01 WAN IP:** `10.0.17.106` *(verify your assigned IP on Canvas)*
> **FW01 LAN:** `10.0.5.2/24`
> **WKS01 LAN:** `10.0.5.100/24`
> **Gateway / DNS:** `10.0.5.2`

This lab built the base network that all future labs depend on. FW01 was configured as a pfSense firewall separating the WAN from a private LAN, and WKS01 was set up as a Windows workstation routing through the firewall. Once both were configured, WKS01 could reach the internet and access the pfSense web GUI for final wizard setup.

---

## 📋 Table of Contents

- [Part 1 — Configure FW01](#-part-1--configure-fw01)
- [Part 2 — Configure WKS01](#-part-2--configure-wks01)
- [Part 3 — Finish pfSense Setup from WKS01](#-part-3--finish-pfsense-setup-from-wks01)
- [Part 4 — Deliverables](#-part-4--deliverables)
- [Reflection](#-reflection)

---

## 🔥 Part 1 — Configure FW01

### Step 1 — Verify FW01 Network Adapters in Proxmox

**Proxmox Web Interface:**

| Adapter | Connected Network |
|---|---|
| Network Adapter 1 | `WAN` |
| Network Adapter 2 | `LAN-yourname` |

**Why I ran this:** If the adapters are reversed, the firewall will have its WAN and LAN sides swapped, breaking all routing. Virtual cabling must be verified before powering on.

**Result:** Both adapters confirmed on correct networks. FW01 powered on.

> 📸 **Screenshot:** FW01 Proxmox hardware tab showing both adapters

<img width="923" height="285" alt="image" src="https://github.com/user-attachments/assets/a0c6a198-75d5-45e9-9ad3-1ce4f87467af" />

---

### Step 2 — Assign Interfaces in pfSense

**FW01 Console — Option 1 (Assign Interfaces):**
```
VLANs: n
WAN interface: em0
LAN interface: em1
Optional interface: [Enter]
Proceed: y
```

**Why I ran this:** pfSense needs to know which NIC maps to WAN and which to LAN. `em0` = Network Adapter 1 (WAN), `em1` = Network Adapter 2 (LAN).

**Result:** Interfaces assigned. pfSense reboots and shows both em0 and em1 at the console menu.

> 📸 **Screenshot:** pfSense interface assignment confirmation

<img width="225" height="39" alt="image" src="https://github.com/user-attachments/assets/2b5648c4-22c8-4a07-ac15-8b7c6a88b66f" />

---

### Step 3 — Configure WAN and LAN IP Addresses

**FW01 Console — Option 2 (Set Interface IP Address) — WAN:**
```
Configure IPv4 via DHCP? n
WAN IPv4 address: 10.0.17.106 (Look at canvas for you OWN IP address, DON'T use mine)
Subnet bit count: 24
Upstream gateway: 10.0.17.2
Configure IPv6 via DHCP6? n
WAN IPv6 address: [Enter]
Revert to HTTP? n
```

**FW01 Console — Option 2 (Set Interface IP Address) — LAN:**
```
Configure IPv4 via DHCP? n
LAN IPv4 address: 10.0.5.2
Subnet bit count: 24
LAN gateway: [Enter]
LAN IPv6 address: [Enter]
Enable DHCP on LAN? n
Revert to HTTP? n
```

**Why I ran this:** Static addresses are required so WKS01 and future VMs always know where to find the firewall. The WAN IP is assigned per-student on Canvas — using the wrong one breaks routing or conflicts with another student.

**Result:** FW01 console status shows WAN = `10.0.17.106/24` and LAN = `10.0.5.2/24`.

> 📸 **Screenshot:**

<img width="417" height="46" alt="image" src="https://github.com/user-attachments/assets/ef53d85a-7c51-4e9f-be3b-5f48311fc538" />

---

### Step 4 — Test Internet Access from FW01

**FW01 Console — Option 8 (Shell):**
```bash
ping champlain.edu
exit
```

**Why I ran this:** Confirms FW01 can reach external networks through the WAN before relying on it as a gateway for WKS01. If this fails, the WAN IP or gateway is misconfigured.

**Result:** Ping replies from `champlain.edu`. FW01 has working WAN connectivity.

> 📸 **Screenshot:** FW01 ping champlain.edu

<img width="585" height="232" alt="image" src="https://github.com/user-attachments/assets/ff9b1b62-4b02-40c0-92a5-5db1e7534f6b" />

---

## 💻 Part 2 — Configure WKS01

### Step 1 — Verify WKS01 Network Adapter in Proxmox

**Proxmox Web Interface:**

Navigate to **WKS01 → Hardware tab** and confirm the network adapter is attached to `LAN-yourname`. Correct it if not, then power on WKS01.

**Why I ran this:** WKS01 needs to be on the same LAN segment as FW01's LAN interface. If it's on the wrong virtual network it has no path to the firewall or the internet.

**Result:** Adapter confirmed on `LAN-yourname`. WKS01 powered on.

> 📸 **Screenshot:** WKS01 Proxmox hardware tab

<img width="928" height="322" alt="image" src="https://github.com/user-attachments/assets/e2cc2022-0660-4a58-ac13-22d53cc6f43a" />

---

### Step 2 — Rename WKS01

**WKS01 — File Explorer:**

Right-click **This PC → Properties → System → About → Rename this PC**, enter:
```
Computer name: wks01-yourname
```
Click **OK** and restart when prompted.

**Why I ran this:** A consistent hostname is required for identification across the network. All later labs reference this machine by name so it needs to be correct from the start.

**Result:** WKS01 restarts and comes back with the updated hostname.

> 📸 **Screenshot:** WKS01 rename dialog

<img width="591" height="342" alt="image" src="https://github.com/user-attachments/assets/7707f732-0beb-4268-9f93-809d48bcf13c" />

---

### Step 3 — Set Static IPv4 Address on WKS01

**WKS01 — Settings → Network & Internet → Advanced network settings → Network Adapters → Ethernet → More adapter options → edit → Internet Protocol Version 4:**

| Field | Value |
|---|---|
| IP address | `10.0.5.100` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.0.5.2` |
| Preferred DNS | `10.0.5.2` |

**Why I ran this:** WKS01 needs a static address so it's always reachable at a known IP. Both gateway and DNS point at FW01 so all traffic routes through the firewall.

**Result:** IPv4 settings applied. Adapter reflects the new static configuration.

> 📸 **Screenshot:** WKS01 IPv4 properties

<img width="606" height="522" alt="image" src="https://github.com/user-attachments/assets/2df82aeb-530f-4f42-ba76-ed582dcfa116" />

---

### Step 4 — Verify Workstation Network Settings

**WKS01 — PowerShell:**
```powershell
whoami
hostname
ping -n 1 google.com
ipconfig
```

**Why I ran this:** Confirms correct user context, hostname, IP assignment, and end-to-end internet connectivity in one shot. All four together make a clean single-screenshot deliverable.

**Result:** `whoami` and `hostname` reflect expected values. `ping google.com` returns replies. `ipconfig` shows `10.0.5.100` with gateway `10.0.5.2`.

> 📸 **Screenshot:**

<img width="554" height="538" alt="image" src="https://github.com/user-attachments/assets/9021eb7b-9fc9-493c-9c02-aa0b0b466291" />

---

## 🛠️ Part 3 — Finish pfSense Setup from WKS01

### Step 1 — Access pfSense Web GUI

**WKS01 — Chrome:**
```
https://10.0.5.2
```
Bypass the certificate warning and log in with the pfSense console password.
I logged in with:
- Username: admin
- Password: pfsense

**Why I ran this:** The setup wizard is only available through the web GUI. The cert warning is expected — pfSense uses a self-signed certificate by default.

**Result:** pfSense dashboard loads. Setup wizard prompt appears.


---

### Step 2 — Complete the pfSense Setup Wizard

**WKS01 — pfSense Web GUI:**

**General Settings page:**

| Field | Value |
|---|---|
| Hostname | `fw1-yourfirstname` |
| Domain | `yourfirstname.local` |
| Primary DNS | `8.8.8.8` |
| Secondary DNS | `1.1.1.1` |
| Override DNS on WAN | ✅ checked |

**WAN Settings page:**
- Uncheck **Block private networks from entering via WAN**

**Why I ran this:** Unchecking the private network block is required because the lab WAN is RFC 1918 space (`10.0.17.0/24`) — leaving it checked drops all WAN traffic and breaks the whole lab.

**Result:** Wizard completes. pfSense applies settings and reloads.

---

### Step 3 — Verify WKS01 Internet Access

**WKS01 — PowerShell:**
```powershell
ping 10.0.5.2
ping google.com
```

**Why I ran this:** Two-step check — first ping confirms WKS01 can reach FW01's LAN interface, second confirms FW01 is forwarding traffic to the internet. If only the second fails, routing or NAT on FW01 is the issue.

**Result:** Both pings return replies. WKS01 has full internet access through FW01.

---

## 📊 Part 4 — Deliverables

### FW01 — Internet Access Proof

**FW01 Console — Option 8 (Shell):**
```bash
ping champlain.edu
exit
```

> 📸 **Screenshot:** FW01 ping champlain.edu output

<img width="641" height="505" alt="image" src="https://github.com/user-attachments/assets/9d701349-a864-4072-a25a-0c29decda719" />

---

### WKS01 — PowerShell Snapshot

**WKS01 — PowerShell:**
```powershell
whoami
hostname
ping -n 1 google.com
ipconfig
```

> 📸 **Screenshot:** WKS01 PowerShell combined output

<img width="562" height="539" alt="image" src="https://github.com/user-attachments/assets/b12256d1-57c0-4061-bd8d-3b3267014ae0" />

---

### WKS01 — Route Verification

**WKS01 — PowerShell:**
```powershell
tracert -h 3 champlain.edu
```

**Why I ran this:** Shows the first three hops toward `champlain.edu`. Hop 1 should be FW01 at `10.0.5.2`, confirming WKS01 is routing through the firewall before exiting to the internet.

**Result:** Hop 1 = `10.0.5.2` (FW01). Routing path confirmed.

> 📸 **Screenshot:** WKS01 tracert output

<img width="591" height="231" alt="image" src="https://github.com/user-attachments/assets/81bc7bf9-34d4-49bc-9302-f34b1796060b" />

---

### Browser Access — champlain.edu

**WKS01 — Chrome:**

Navigated to `champlain.edu` to prove full browser-based internet access from behind the firewall.

> 📸 **Screenshot:** champlain.edu in Chrome with Proxmox VM banner visible

<img width="617" height="462" alt="image" src="https://github.com/user-attachments/assets/96223668-ff63-4346-bfb5-d73660c9f312" />

---

## 💡 Reflection

- Always verify your assigned WAN IP on Canvas before configuring FW01 — using the wrong one breaks your routing and may conflict with another student's address.
- Unchecking "Block private networks from entering via WAN" is easy to miss in the wizard but completely kills lab connectivity if skipped since the WAN segment is RFC 1918 space.
- The two-hop ping test (firewall first, then internet) is a useful diagnostic pattern — it isolates whether a failure is local or at the routing/NAT layer.
- pfSense's certificate warning on first login is expected and not a misconfiguration — just bypass it.
- With both gateway and DNS pointed at FW01, if pfSense goes down WKS01 loses routing and name resolution simultaneously.

---
