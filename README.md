# Active Directory (AD) Setup

This document walks through a basic Active Directory lab: installing AD DS and DNS, designing OUs, creating users and groups, applying Group Policy and securing departmental file shares. It then covers the problems I ran into and how I fixed them, and ends with how these skills map to Microsoft Entra ID as the next step toward the AZ-104 exam.

## Contents

- [Prerequisites](#prerequisites)
- [What is Active Directory?](#what-is-active-directory)
- [Setting Up AD](#setting-up-ad)
- [Joining a Client to the Domain](#joining-a-client-to-the-domain)
- [Designing the Organization](#designing-the-organization)
- [Group Policy](#group-policy)
- [File Shares and Permissions](#file-shares-and-permissions)
- [Issues Encountered](#issues-encountered)
- [Next Step: From Active Directory to Azure (AZ-104)](#next-step-from-active-directory-to-azure-az-104)

## Prerequisites

- A Windows Server installation
- Two client virtual machines (VMs)

## What is Active Directory?

Active Directory (AD) is a directory service developed by Microsoft. It stores, organizes and manages network resources, user accounts, security credentials and devices in Windows domain networks.

### Benefits and Core Functions

1. **Authentication:** Verifies a user’s or device’s identity when they log in to the network.
2. **Authorization:** Controls which files, printers, servers or applications a user is allowed to access.
3. **Centralized administration:** Lets IT administrators manage thousands of user accounts, passwords and security settings from a single location instead of configuring each computer individually.

## Setting Up AD

### Installing the roles

Open **Server Manager**. On the Dashboard, click **Add roles and features**. For the installation type, choose **Role-based or feature-based installation**, then under Server Selection choose **Select a server from the server pool**.

Under Server Roles, select **Active Directory Domain Services** and **DNS Server**, then continue to the confirmation page and install.

> [!NOTE]
> Active Directory Lightweight Directory Services (AD LDS) is a separate role and is not required for a standard domain controller.

When the installation finishes, promote the server to a domain controller: click the notification flag in Server Manager, choose **Promote this server to a domain controller**, select **Add a new forest**, enter your domain name, set the Directory Services Restore Mode (DSRM) password and let the server restart.

![Server Manager Dashboard: Add roles and features](images/01-server-manager-add-roles.png)

*Server Manager Dashboard: Add roles and features*

### DNS and IP configuration

This step is important because it is how client machines find the server. Give the server a static IP address and static DNS server addresses.

The domain controller’s preferred DNS server should point to itself (in my lab, 192.168.0.11, as shown below). The client machines must use the domain controller’s IP address as their DNS server, otherwise they cannot locate the domain.

![Server Manager: Local Server](images/02-local-server.png)

*Server Manager: Local Server*

![Network Connections: Ethernet status](images/03-network-connections.png)

*Network Connections: Ethernet status*

![Ethernet Properties: select Internet Protocol Version 4 (TCP/IPv4)](images/04-ethernet-properties.png)

*Ethernet Properties: select Internet Protocol Version 4 (TCP/IPv4)*

![Static IPv4 address and DNS server settings](images/05-static-ip-dns.png)

*Static IPv4 address and DNS server settings*

### Renaming the default site

Open **Active Directory Sites and Services** and rename **Default-First-Site-Name** to something that reflects your organization or location.

## Joining a Client to the Domain

Once the domain controller is ready, join each client VM to the domain.

1. On the client, set the preferred DNS server to the domain controller’s IP address (192.168.0.11 in my lab) and confirm the client can reach the server, for example with `ping`.
2. Open **Settings → System → About → Domain or workgroup**, or run `sysdm.cpl`, and click **Change**.
3. Select **Domain**, enter the domain name and click **OK**.
4. When prompted, enter the credentials of a domain account that is allowed to join computers to the domain.
5. Restart the client. At the sign-in screen choose **Other user** and sign in as `DOMAIN\username`.

> [!NOTE]
> Windows Home editions cannot join a domain. If the join fails, check the client’s DNS setting first, because it is the most common cause.

## Designing the Organization

This is where the real Active Directory work begins. For this scenario, assume an organization with a Finance team, an IT team and an HR team. The first step is to design the Organizational Unit (OU) structure of the company.

### Organizational Units

**What is an OU?** An Organizational Unit (OU) is a container in Active Directory used to organize users, computers and groups for easier management and delegation.

**How to create an OU**

1. Click **Tools** and select **Active Directory Users and Computers**.
2. Right-click your domain name (or the parent OU), then click **New → Organizational Unit**.

The first OU you create bears your organization’s name. Create the department OUs (Finance, IT and HR) inside it.

![Active Directory Users and Computers: New → Organizational Unit](images/06-new-ou-menu.png)

*Active Directory Users and Computers: New → Organizational Unit*

### Users

**What is a user?** A user is an individual account that allows a person to sign in and access resources.

**How to create a user**

1. Click **Tools** and select **Active Directory Users and Computers**.
2. Right-click the OU the user belongs to, then click **New → User**.

![The same New menu is used to create users and groups](images/06-new-ou-menu.png)

*The same New menu is used to create users and groups*

### Groups

**What is a group?** A group is a collection of users used to manage permissions easily.

**How to create a group**

1. Click **Tools** and select **Active Directory Users and Computers**.
2. Right-click the OU where the group should live, then click **New → Group**.

## Group Policy

### Group Policy and GPOs

**Group Policy** is a feature used to centrally configure and enforce security and operating system settings. These settings are defined within **Group Policy Objects (GPOs)**.

A GPO is a collection of policy settings that is linked to an Active Directory container, such as a domain or an OU, and is applied automatically to the targeted users and computers.

Each GPO is structured into two nodes:

- **Computer Configuration** enforces machine-level policies at system startup, regardless of the logged-on user.
- **User Configuration** applies user-specific policies and preferences at sign-in, regardless of which workstation the user uses.

### GPO with Computer Configuration: Password Policy

Passwords are one of the most important parts of computer security, so this GPO configures the password policy. First decide the level at which the policy should apply. I am applying it at the **domain** level, because password policies only take effect for all domain users when they are linked at the domain root.

**Steps**

1. Open **Group Policy Management**, right-click the domain and select **Create a GPO in this domain, and Link it here**.
2. Right-click the GPO and click **Edit**.
3. Go to **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy**.
4. Double-click a policy (for example, Minimum password length) and edit it.
5. Make sure the GPO is linked, then run a Group Policy update on the client with `gpupdate /force`.

![Password Policy settings in the Group Policy Management Editor](images/07-password-policy.png)

*Password Policy settings in the Group Policy Management Editor*

### GPO with User Configuration: Restricting Control Panel

This policy prevents users from opening Control Panel. Create a lab (test) user first, so you do not tamper with real users in the OU while testing.

**Steps**

1. Create a test OU (for example, Lab) and move the lab user into it. GPOs link to OUs, domains and sites, not to individual users.
2. Right-click the test OU and select **Create a GPO in this domain, and Link it here**.
3. Right-click the GPO and click **Edit**.
4. Go to **User Configuration → Policies → Administrative Templates → Control Panel**.
5. Enable **Prohibit access to Control Panel and PC settings**.
6. Run `gpupdate /force` on the client, confirm the GPO is linked, then sign in as the lab user to verify.

![Prohibit access to Control Panel and PC settings](images/08-control-panel-policy.png)

*Prohibit access to Control Panel and PC settings*

**Why is this policy important?**

- It limits users’ ability to change system settings, including security-related ones such as Windows Defender options.
- It reduces unauthorized changes and software installation through the Settings interface, lowering the risk of malware.

> [!NOTE]
> This policy alone is not a complete safeguard. For stronger protection, pair it with removing local administrator rights and with application control such as AppLocker.

## File Shares and Permissions

1. Create a **Shares** folder on the C drive (`C:\Shares`), then create a folder for each department under it.

![The Shares folder on the C drive](images/09-shares-folder.png)

*The Shares folder on the C drive*

2. For the Finance folder, right-click it and open **Properties → Sharing → Advanced Sharing → Permissions**. Remove **Everyone**, then click **Add** and add **Authenticated Users**.
3. Go to the **Security** tab and add the department’s group (mine is **Finance-Team**). Assign **Modify**, **Read & execute**, **List folder contents**, **Read** and **Write**.

![Finance folder: Security tab with the department group added](images/10-finance-security-tab.png)

*Finance folder: Security tab with the department group added*

4. Repeat these steps for the other departments’ folders.
5. On a client machine, press **Win + R** and enter the network path, for example `\\SERVER-NAME\Finance`.

![Sharing tab: the shared folder and its network path](images/11-sharing-tab.png)

*Sharing tab: the shared folder and its network path*

> [!NOTE]
> The share permissions are kept broad (Authenticated Users), while the NTFS permissions on the Security tab control who actually gets access. When both apply, the most restrictive permission wins. See the inheritance issue below.

## Issues Encountered

### Client could not reach the server

The Proxmox server was on 192.168.1.200 while my Windows Server was on 192.168.0.11, so they were on different subnets and could not communicate. In addition, the client VM was running on VirtualBox, so I changed its network adapter to **Bridged** and configured a default gateway on the Windows Server so the machines could connect.

### Trust relationship failure

After fixing the IP issues, the client reported that the trust relationship between the workstation and the primary domain had failed. I fixed it by running the following command in PowerShell on the affected client:

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

Then restart the computer.

### Departments could still access each other’s folders

Even after adding only the specific department group on the Security tab, all departments could still open the folder. The cause was inheritance: for example, the Finance folder was inheriting the permissions of the parent Shares folder, which included **Users** and **Authenticated Users**. Those entries were there on purpose, because every user needs to reach the Shares folder, which is the parent of all the department folders.

**The fix was to disable inheritance on each department folder:**

1. Right-click the department folder and open **Properties → Security → Advanced**.
2. Click **Disable inheritance** and choose **Convert inherited permissions into explicit permissions**.
3. Remove the **Users** and **Authenticated Users** entries, leaving only the department group, Administrators, SYSTEM and CREATOR OWNER.
4. Click **Apply**, then test from a client by signing in as a user from a different department.

![Advanced Security Settings for the HR folder after disabling inheritance](images/12-hr-advanced-security.png)

*Advanced Security Settings for the HR folder after disabling inheritance*

After fixing the inheritance issue, I signed in with an HR account on the client VM and tried to open the Finance folder. Access was denied, as shown below. This confirms that each Security tab now contains only the appropriate groups, and the same result applies in reverse for the other departments.

![Network Error: an HR user is denied access to the Finance folder](images/13-access-denied.png)

*Network Error: an HR user is denied access to the Finance folder*

## Next Step: From Active Directory to Azure (AZ-104)

With the on-premises AD lab complete, the next step is the Azure Administrator exam (AZ-104). Its identity and governance domain builds directly on what I practised here, but the tooling changes: Microsoft Entra ID (formerly Azure AD) is a cloud identity service, not a replacement for a domain controller.

### How the AD lab maps to Azure

| **In Active Directory (this lab)**                       | **In Azure / Microsoft Entra ID**                                                                                                                                                                                                             | **Why it matters for AZ-104**                                            |
|----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Domain and forest                                        | Entra tenant (the directory). Each Azure subscription trusts one tenant for identity.                                                                                                                                                         | Understand tenants, subscriptions and how they relate.                   |
| Users and groups in Active Directory Users and Computers | Entra users, groups (assigned or dynamic membership) and guest (external) users.                                                                                                                                                              | Create and manage users, groups, licenses and external users.            |
| Organizational Units                                     | No OUs. Use groups and administrative units for identities; management groups, subscriptions and resource groups for Azure resources.                                                                                                         | Organize and govern resources at scale.                                  |
| GPOs (password policy, Control Panel restriction)        | No GPOs. Password and authentication settings (such as self-service password reset), Conditional Access and Intune cover users and devices; Azure Policy governs resources.                                                                   | Configure SSPR; use Azure Policy for governance.                         |
| NTFS and share permissions (Finance-Team access)         | Azure role-based access control (RBAC): role assignments at management group, subscription, resource group or resource scope.                                                                                                                 | Built-in roles, scopes and reading access assignments.                   |
| Domain controller, Kerberos and LDAP                     | A managed cloud service with no domain controller to run. Sign-in uses modern protocols such as OAuth 2.0, OpenID Connect and SAML. Microsoft Entra Domain Services offers managed domain join, LDAP and Kerberos when legacy apps need them. | Compare Entra ID with AD DS and know when Entra Domain Services applies. |
| On-premises directory                                    | Microsoft Entra Connect can sync on-premises AD accounts to Entra ID (hybrid identity).                                                                                                                                                       | Good to know for hybrid environments.                                    |

### What to focus on

The AZ-104 domain “Manage Azure identities and governance” is the one closest to this lab. It covers:

- **Microsoft Entra users and groups:** creating users and groups, managing their properties, licenses, external users and self-service password reset (SSPR).
- **Access to Azure resources:** built-in roles, assigning roles at different scopes and understanding access assignments.
- **Subscriptions and governance:** Azure Policy, resource locks, tags, resource groups, management groups and cost management.

> [!NOTE]
> Exam skills are updated periodically, so check the official AZ-104 study guide on Microsoft Learn before you start and again before you book the exam.

### Hands-on practice

- Create a user and a group in the Microsoft Entra admin center (mirror **Finance-Team**) and add the user to the group.
- Assign the group the **Reader** role at resource group scope, then sign in as the test user and confirm what it can and cannot do. This is the Azure version of the Finance folder permissions.
- Enable self-service password reset for a test group.
- Create a management group and a resource group, add tags, and apply an Azure Policy such as requiring a tag.
- Optional: read the Microsoft Learn module that compares Microsoft Entra ID with Active Directory DS and covers Entra Domain Services.
