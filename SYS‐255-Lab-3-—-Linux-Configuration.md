# SYS-255 Lab 3 — Linux Configuration

**System:** `dhcp01-wu`  
**IP Address:** `10.0.5.3/24`  
**Gateway:** `10.0.5.2`  
**DNS Server:** `10.0.5.5`  
**Search Domain:** `wu.local`  
**Linux User Created:** `wu`

In this lab, I configured a Rocky Linux system so it could function inside the same enterprise network as my Windows systems from the earlier labs. I verified the VM network settings in Proxmox, used `nmtui` to set a static IP address and hostname, created a named Linux user, added that user to the `wheel` group so it could use `sudo`, created DNS records on `ad01`, tested name resolution from `wks01`, connected remotely with SSH, and completed the Linux navigation and shell history tasks required for the deliverables. This lab was a good introduction to how Linux systems are managed in a mixed Windows and Linux environment.

---

## Part 1 — Verify the VM and Configure DHCP01 Networking

### Step 1 — Check the VM network adapter in Proxmox

Before I started configuring Linux, I first made sure the `dhcp01` virtual machine was connected to the correct internal lab network in Proxmox.

**Why I did this:**  
Even if the Linux IP settings are correct, the VM still will not communicate properly if its network adapter is attached to the wrong virtual bridge or network. This is one of the first things to check before troubleshooting anything else.

### Step-by-step

1. Log in to the **Proxmox** web interface.
2. In the left-side panel, click the VM named `dhcp01`.
3. Click the **Hardware** tab.
4. Find the network adapter entry, usually called something like **Network Device**.
5. Confirm that it is attached to the correct internal LAN bridge used by the rest of the lab systems.
6. If needed, take a snapshot before making changes.

**Result:**  
The VM was connected to the correct internal network and was ready to be configured.

**Screenshot placeholder:**  
Proxmox hardware settings for `dhcp01`

---

### Step 2 — Open `nmtui` on Rocky Linux

After booting `dhcp01`, I logged in at the Linux console and opened the text-based network manager:

```bash
sudo nmtui
```

**Why I did this:**  
`nmtui` is a text-based NetworkManager interface used on Linux to configure networking. It is much easier for a newer student than manually editing configuration files.

### What `nmtui` is

`nmtui` stands for **Network Manager Text User Interface**. It lets you:

- edit network connections
- set a static IP address
- configure the gateway
- configure DNS servers
- set the hostname
- activate or deactivate connections

### How to navigate inside `nmtui`

This is important because new students often open it and do not know how to move around.

- Use the **arrow keys** to move up and down
- Use **Tab** to move between fields and buttons
- Use **Enter** to select an option
- Use the **space bar** to check or uncheck a box
- Use **OK** to save
- Use **Back** to go back to the previous screen

---

### Step 3 — Set the static IP configuration in `nmtui`

Inside `nmtui`, I configured the Linux server with the static settings required for the lab.

### Step-by-step inside `nmtui`

1. From the main `nmtui` menu, choose **Edit a connection** and press **Enter**.
2. Highlight the active network interface. On many Rocky systems, this may be named something like `ens18`, `ens33`, or `eth0`.
3. Press **Enter** on **Edit**.
4. Move down to the **IPv4 CONFIGURATION** section.
5. Change it from **Automatic** to **Manual**.
6. In the **Addresses** field, enter:

   ```text
   10.0.5.3/24
   ```

7. In the **Gateway** field, enter:

   ```text
   10.0.5.2
   ```

8. In the **DNS servers** field, enter:

   ```text
   10.0.5.5
   ```

9. In the **Search domains** field, enter:

   ```text
   wu.local
   ```

10. Make sure the interface is set to connect automatically if that option is shown.
11. Tab down to **OK** and press **Enter**.

**Why I did this:**  
The lab required `dhcp01` to use a static IP instead of DHCP. This makes sure the Linux server always keeps the same address so DNS and remote access work consistently.

---

### Step 4 — Change the hostname in `nmtui`

After setting the IP information, I also changed the system hostname in `nmtui`.

### Step-by-step to change hostname

1. After saving the connection settings, return to the main `nmtui` menu.
2. Select **Set system hostname**.
3. Press **Enter**.
4. In the hostname field, type:

   ```text
   dhcp01-wu
   ```

5. Select **OK** and press **Enter**.
6. Return to the main screen.

**Why I did this:**  
The lab required the hostname format to follow the naming convention `dhcp01-yourname`. Setting the hostname here makes the system easier to identify on the network and keeps it consistent with the rest of the lab environment.

---

### Step 5 — Reactivate the connection in `nmtui`

After changing both the network settings and hostname, I reactivated the network connection.

### Step-by-step

1. From the main `nmtui` menu, select **Activate a connection**.
2. Highlight the network adapter.
3. Deactivate it.
4. Activate it again.
5. Exit `nmtui`.

**Why I did this:**  
Reactivating the connection forces Linux to apply the new settings right away.

**Result:**  
The system now had the correct static IP address, DNS server, search domain, and hostname.

**Screenshot placeholder:**  
`nmtui` showing static network settings and hostname

---

### Step 6 — Verify the network settings in the terminal

After closing `nmtui`, I checked the new settings from the command line.

```bash
hostname
ip a
ip route
cat /etc/resolv.conf
```

**Why I did this:**  
It is always important to confirm the settings actually applied. Saving them in `nmtui` does not help if something was typed incorrectly or the connection was not properly reactivated.

### What each command checks

`hostname`  
Shows the current system hostname.

`ip a`  
Shows all interfaces and IP addresses.

`ip route`  
Shows the routing table and confirms the default gateway.

`cat /etc/resolv.conf`  
Shows the DNS server information in use.

**What I expected to see**

- Hostname: `dhcp01-wu`
- IP address: `10.0.5.3/24`
- Gateway: `10.0.5.2`
- DNS server: `10.0.5.5`

**Result:**  
All settings matched the lab requirements.

**Screenshot placeholder:**  
Hostname, IP, route, and DNS verification

---

## Part 2 — Create a New Linux User and Give It sudo Access

### Step 1 — Create the named user

After networking was working, I created my named Linux user account.

```bash
sudo useradd -m wu
```

**Why I did this:**  
The lab required the use of a named user instead of doing all work as `root`. This is better security practice because it avoids logging in directly as the root account for normal work.

### What this command does

- `useradd` creates a new user
- `-m` creates a home directory for that user automatically

So this command created the user `wu` and also created the home directory `/home/wu`.

---

### Step 2 — Set a password for the new user

After creating the account, I gave it a password.

```bash
sudo passwd wu
```

Then I typed the new password when prompted.

**Why I did this:**  
A new user account needs a password before it can be used for login, including SSH login later in the lab.

### What happens during this command

1. Linux asks for the new password.
2. You type the password.
3. Linux asks you to retype it.
4. If both entries match, the password is set.

**Result:**  
The user `wu` now existed and had a password.

**Screenshot placeholder:**  
Creating the user and setting the password

---

### Step 3 — Add the user to the `wheel` group

After creating the account, I added `wu` to the `wheel` group.

```bash
sudo usermod -aG wheel wu
```

**Why I did this:**  
On Rocky Linux, members of the `wheel` group are allowed to use `sudo`. This is how a normal user can temporarily run administrative commands without logging in directly as `root`.

### What this command means

- `usermod` modifies an existing user
- `-aG` adds the user to a supplementary group
- `wheel` is the administrator group
- `wu` is the user being modified

**Result:**  
The account `wu` was added to the `wheel` group.

---

### Step 4 — Verify the user group membership

To verify that the new user had admin rights through `wheel`, I checked group membership after logging in as `wu`.

```bash
groups
```

**Why I did this:**  
This confirms that the `wheel` group membership actually applied.

**Result:**  
The output showed that `wu` belonged to the `wheel` group.

**Screenshot placeholder:**  
Group membership for `wu`

---

## Part 3 — Test Basic Connectivity from the Named User

### Step 1 — Sign in as the new user

After creating the account, I switched to the named user and used that account for the rest of the work.

**Why I did this:**  
The deliverable specifically wanted the connectivity test done as the named user and not as `root`.

---

### Step 2 — Ping the firewall, domain controller, and Google

While logged in as `wu`, I tested connectivity.

```bash
ping 10.0.5.2
ping 10.0.5.5
ping google.com
```

**Why I did this:**  
These tests confirmed three important things:

- the Linux system could reach the local firewall
- the Linux system could reach the domain controller and DNS server
- the Linux system could resolve names and reach the internet

### What each ping checked

`ping 10.0.5.2`  
Tested reachability to `fw01`

`ping 10.0.5.5`  
Tested reachability to `ad01`

`ping google.com`  
Tested both DNS name resolution and internet connectivity

**Result:**  
All pings worked successfully.

**Screenshot placeholder:**  
Successful pings from the `wu` account

---

## Part 4 — Create DNS Records on AD01

### Step 1 — Open DNS Manager

On `ad01`, I opened the DNS management tool.

### Step-by-step

1. Log in to `ad01`.
2. Open **Server Manager**.
3. Click **Tools** in the upper-right corner.
4. Click **DNS**.

**Why I did this:**  
DNS Manager is where I create and manage the forward and reverse lookup records for the `wu.local` domain.

**Screenshot placeholder:**  
Opening DNS Manager from Server Manager

---

### Step 2 — Add the new A record

In DNS Manager, I created the host record for the Linux system.

### Step-by-step

1. In the left panel, expand the server name.
2. Expand **Forward Lookup Zones**.
3. Click the zone:

   ```text
   wu.local
   ```

4. Right-click inside the record list.
5. Select **New Host (A or AAAA)...**
6. In the **Name** box, type:

   ```text
   dhcp01-wu
   ```

7. In the **IP address** box, type:

   ```text
   10.0.5.3
   ```

8. Check the box:

   ```text
   Create associated pointer (PTR) record
   ```

9. Click **Add Host**.
10. Click **OK** on the success message.
11. Click **Done**.

**Why I did this:**  
The A record maps the hostname `dhcp01-wu` to the IP address `10.0.5.3`. This allows other systems to resolve the Linux machine by name.

**Result:**  
The record `dhcp01-wu.wu.local` was created successfully.

**Screenshot placeholder:**  
Creating the A record for `dhcp01-wu`

---

### Step 3 — Verify the PTR record in Reverse Lookup Zones

Since I checked the PTR box when I created the A record, I then confirmed the reverse record was also created.

### Step-by-step

1. In DNS Manager, expand **Reverse Lookup Zones**.
2. Click the reverse zone for the `10.0.5.x` network.
3. Look for the record matching host `.3`.
4. Confirm that it points to:

   ```text
   dhcp01-wu.wu.local
   ```

5. If it does not show up right away, click **Refresh**.

**Why I did this:**  
A PTR record maps the IP address back to the hostname. This is used for reverse DNS lookups and was also part of the lab requirement.

### Why checking the PTR box matters

When the **Create associated PTR record** box is checked during A record creation, Windows DNS automatically creates the reverse lookup entry for that IP address. This saves time and prevents forgetting the reverse record.

**Result:**  
The PTR record for `10.0.5.3` was present and pointed back to `dhcp01-wu.wu.local`.

**Screenshot placeholder:**  
PTR record for `10.0.5.3`

---

## Part 5 — Test DNS Resolution from WKS01

### Step 1 — Ping the Linux server by short hostname

From `wks01`, I opened PowerShell and ran:

```powershell
ping dhcp01-wu
```

**Why I did this:**  
This tested more than just connectivity. It confirmed that the DNS record was working and that `wks01` could resolve the Linux host by short name without needing the full FQDN.

### What this proves

If `ping dhcp01-wu` works, then:

- the A record exists
- the DNS server is working
- the client can resolve the short hostname
- the Linux server is reachable

### If it failed, what I would check

If the short-name ping did not work, I would check:

1. whether the A record was created in `wu.local`
2. whether the Linux IP is really `10.0.5.3`
3. whether `wks01` is using the correct DNS server
4. whether I needed to refresh DNS Manager

**Result:**  
The hostname `dhcp01-wu` resolved to `10.0.5.3` and responded successfully.

**Screenshot placeholder:**  
Short-name ping from `wks01`

---

## Part 6 — Connect to Linux with SSH from WKS01

### Step 1 — Open PowerShell on WKS01

On `wks01`, I opened PowerShell to start the SSH session.

---

### Step 2 — Connect using SSH

I ran:

```powershell
ssh wu@dhcp01-wu
```

**Why I did this:**  
SSH is the normal way to remotely manage a Linux system from another machine. This step confirmed that the account worked, the hostname resolved, and the network allowed remote access.

### What happens the first time

The first time connecting to a new SSH server, Windows usually asks whether to trust the host key. When prompted, I typed:

```text
yes
```

Then I typed the password for the Linux user `wu`.

### Detailed step-by-step

1. Log in to `wks01`.
2. Open **PowerShell**.
3. Type:

   ```powershell
   ssh wu@dhcp01-wu
   ```

4. Press **Enter**.
5. If the host fingerprint warning appears, type:

   ```text
   yes
   ```

6. Press **Enter** again.
7. Type the password for the `wu` account.
8. Press **Enter**.
9. If successful, a Linux shell prompt appears.

**Result:**  
I successfully logged in remotely to `dhcp01-wu` as the user `wu`.

**Screenshot placeholder:**  
Successful SSH session from `wks01`

---

## Part 7 — Linux Navigation and Basic Commands

### Step 1 — Show the current directory

```bash
pwd
```

**Why I did this:**  
This shows the present working directory. After login, Linux usually starts the user in their home directory.

---

### Step 2 — Move to `/home` and list contents

```bash
cd /home
ls
```

**Why I did this:**  
This let me see the user home directories stored under `/home`.

---

### Step 3 — Move up one level

```bash
cd ..
```

**Why I did this:**  
`cd ..` moves up one level in the directory tree.

---

### Step 4 — Show a long listing

```bash
ls -l
```

**Why I did this:**  
This shows more detail than a normal `ls`, including permissions, owner, group, size, and date.

---

### Step 5 — Read the Linux file hierarchy manual page

```bash
man hier
```

**Why I did this:**  
This gives more explanation about what the major top-level Linux directories are used for.

---

### Step 6 — Return to the home directory

```bash
cd ~
pwd
```

**Why I did this:**  
The tilde is a shortcut for the current user’s home directory.

---

### Step 7 — Create a `sys255` directory and move into it

```bash
mkdir sys255
cd sys255
pwd
```

**Why I did this:**  
This created a working folder for the lab and practiced making and entering a new directory.

**Result:**  
A new `sys255` directory was created under the user’s home folder.

**Screenshot placeholder:**  
Linux navigation and directory creation

---

## Part 8 — Demonstrate sudo and Package Installation

### Step 1 — Try installing `tree` as a normal user

I first tried to install `tree` without `sudo`:

```bash
yum install -y tree
```

**Why I did this:**  
This was meant to fail. It showed that a normal user does not automatically have permission to install software.

**Result:**  
The install failed because elevated privileges were required.

**Screenshot placeholder:**  
Failed `yum install -y tree`

---

### Step 2 — Install `tree` with sudo

After that, I ran:

```bash
sudo yum install -y tree
```

**Why I did this:**  
Since `wu` was added to the `wheel` group, the account could use `sudo` to temporarily gain administrative privileges.

**Result:**  
The `tree` package installed successfully.

**Screenshot placeholder:**  
Successful `sudo yum install -y tree`

---

### Step 3 — Check the user’s groups

To confirm group membership, I ran:

```bash
groups
```

**Why I did this:**  
This verified that the `wu` account was a member of the `wheel` group.

---

### Step 4 — Open a root shell temporarily

To test extended admin access, I used:

```bash
sudo -i
whoami
pwd
exit
whoami
pwd
```

**Why I did this:**  
`sudo -i` opens a root shell. This is useful when multiple admin commands need to be run in a row.

### What this showed

- `whoami` should show `root` while inside the elevated shell
- after `exit`, `whoami` should show the normal user again

**Result:**  
I successfully entered a root shell and then returned to the normal user session.

**Screenshot placeholder:**  
`sudo -i` and `whoami` output

---

## Part 9 — Command History and Hidden Files

### Step 1 — Show command history

I displayed the command history with:

```bash
history
```

Then I showed only the first 10 entries with:

```bash
history | head -n 10
```

**Why I did this:**  
The lab deliverable asked for the first 10 commands from the shell history.

**Result:**  
The first 10 history entries were displayed.

**Screenshot placeholder:**  
First 10 history commands

---

### Step 2 — Show hidden files in the home directory

To compare normal output and hidden files, I ran:

```bash
cd ~
ls
ls -la
```

**Why I did this:**  
A regular `ls` does not show hidden files. `ls -la` shows files that start with a dot, such as `.bash_history`.

**Result:**  
The hidden files in the home directory became visible.

**Screenshot placeholder:**  
`ls` and `ls -la` comparison

---

### Step 3 — View the `.bash_history` file

I then checked the Bash history file directly:

```bash
ls .bash_history
cat .bash_history
```

**Why I did this:**  
This file stores command history for the Bash shell, and it was needed for the security question in the deliverable.

### Important note

Some students may not see `.bash_history` right away. If that happens, it may not be fully written yet. In that case:

1. exit the shell or log out of SSH
2. reconnect
3. return to the home directory
4. run `ls -la` again
5. open `.bash_history`

**Result:**  
I was able to view the contents of `.bash_history`.

**Screenshot placeholder:**  
Viewing `.bash_history`

---

## Part 10 — Deliverable Answers

### Deliverable 1 — Ping tests from the named user

Commands used:

```bash
ping 10.0.5.2
ping 10.0.5.5
ping google.com
```

**Answer:**  
I logged in as my named Linux user and successfully pinged the firewall at `10.0.5.2`, the domain controller at `10.0.5.5`, and `google.com`. This confirmed local connectivity, DNS resolution, and internet access.

**Screenshot placeholder:**  
Deliverable 1

---

### Deliverable 2 — Ping DHCP01 from WKS01 by short hostname

Command used:

```powershell
ping dhcp01-wu
```

**Answer:**  
From `wks01`, I successfully pinged `dhcp01-wu` by short hostname. The hostname resolved to `10.0.5.3`, which confirmed the DNS A record was working correctly.

**Screenshot placeholder:**  
Deliverable 2

---

### Deliverable 3 — Successful SSH login from WKS01

Command used:

```powershell
ssh wu@dhcp01-wu
```

**Answer:**  
From `wks01`, I successfully opened an SSH session to `dhcp01-wu` using the named Linux user `wu`.

**Screenshot placeholder:**  
Deliverable 3

---

### Deliverable 4 — First 10 commands from history

Command used:

```bash
history | head -n 10
```

**Answer:**  
I used `history | head -n 10` to display the first 10 commands from my shell history as required.

**Screenshot placeholder:**  
Deliverable 4

---

### Deliverable 5 — Security implications of `.bash_history`

**Question:** What security implications does this file represent?

**Answer:**  
One benefit of `.bash_history` is that it helps users remember previous commands and makes troubleshooting easier. One risk is that it may store sensitive information, such as usernames, file paths, or important administrative commands. If an attacker gains access to the user account, they may be able to read this file and learn useful details about the system.

**Question:** What command is used to clear Bash history?

```bash
history -c
```

**Answer:**  
The command `history -c` clears the current shell history.

**Screenshot placeholder:**  
Deliverable 5

---

### Deliverable 7 — Three new Linux commands explored

#### 1. `tree`

```bash
tree
```

**What it does:**  
Displays files and folders in a tree-style layout.

**Why it is useful:**  
It makes directory structures much easier to read.

#### 2. `id`

```bash
id
```

**What it does:**  
Shows the current user’s UID, GID, and group memberships.

**Why it is useful:**  
It is useful for checking identity and permission-related information.

#### 3. `hostnamectl`

```bash
hostnamectl
```

**What it does:**  
Displays and manages hostname and other system identification details.

**Why it is useful:**  
It helps confirm the system hostname and related settings.

---

## Reflection

This lab helped show how Linux systems can be integrated into the same environment as Windows systems. The networking and DNS pieces were especially important because they connected the Linux host to the rest of the lab network. Creating a named user and adding it to the `wheel` group also showed the difference between standard user access and administrative access with `sudo`. The SSH step was useful because it showed how Linux systems are commonly managed remotely. The history and `.bash_history` section was also a good reminder that convenience features can become security concerns if sensitive information is stored in shell history. Overall, this lab connected Linux administration with the DNS, networking, and remote access concepts from the earlier labs.