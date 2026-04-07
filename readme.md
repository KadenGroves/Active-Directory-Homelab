# Active Directory Home Lab — DC01

A hands on Windows Server 2022 Active Directory lab built with VirtualBox, simulating a real enterprise environment with a domain controller, organizational units, user accounts, group memberships, and enforced security policies.

---

## Overview

This project sets up a fully functional Active Directory domain (`lab.local`) from scratch inside a virtual machine. It covers the full lifecycle of standing up a domain controller:

- OS installation  
- Network configuration  
- AD DS role deployment  
- Domain promotion  
- OU / user / group management  
- Group Policy hardening  

---

## Lab Environment

| Component              | Details                                  |
|----------------------|------------------------------------------|
| Hypervisor           | Oracle VirtualBox                        |
| OS                   | Windows Server 2022 Standard Evaluation  |
| VM Name              | DC01 (Domain Controller 01)              |
| RAM                  | 4096 MB                                  |
| CPU                  | 2 processors                             |
| Storage              | 50 GB                                    |
| Domain               | lab.local                                |
| Forest Functional Level | Windows Server 2025                 |
| Static IP            | 192.168.10.10                             |
| Default Gateway      | 10.0.0.1                                 |
| DNS (Primary)        | 127.0.0.1 (self)                         |
| DNS (Fallback)       | 10.0.0.1                                 |

---

## 1. Virtual Machine Creation

Created a VirtualBox VM named **DC01** following enterprise naming conventions.  

- Allocated **4 GB RAM**  
- Assigned **2 vCPUs**  
- Configured a **50 GB virtual disk**  

This ensures sufficient resources to support Active Directory services.

---

## 2. OS Installation

Installed **Windows Server 2022 Standard (Desktop Experience)**.

- allows for the use of the Windows Server GUI

---

## 3. Static IP & DNS Configuration

Assigned a static IP:

- **IP Address:** 192.168.10.10  
- **Gateway:** 10.0.0.1  
- **Primary DNS:** 127.0.0.1  

This allows the server to resolve its own Active Directory records.

### Issue Encountered

- Could not create a static IP for the server enviroment

### Fix

- Had to Set the Original Adapter to NAT
- Set secondary adapter to internal network

---

## 4. Active Directory Domain Services Installation

Using **Server Manager → Add Roles and Features**, installed:

- Active Directory Domain Services (AD DS)  
- DNS Server  
- Group Policy Management  

**Note:** DNS is required because Active Directory relies on **SRV records** for domain controller discovery by clients.

---

## 5. Domain Controller Promotion

Promoted **DC01** to a domain controller for a new forest:

- **Domain:** lab.local  
- **Forest Functional Level:** Windows Server 2016+  
- **NetBIOS Name:** LAB  

---

## 6. Organizational Units (OUs)

Created a mock OU structure in Active Directory Users and computers:

```text
lab.local
- IT (IT department)
    - Computers 
    - Servers
    - Users
- Financial (Finance department)
    - Computers 
    - Servers
    - Users
- Faculty (Faculty department)
    - Computers 
    - Servers
    - Users
```
OUs allow departmental Group Policy application and permission delegation, mirroring real enterprise structure. Created addiotonaly sub OUs within each for further abstraction

## 7. Groups

Created groups for the different Organization Units specifically for the lab it was the users OU within IT.

```text
lab.local
- IT (IT department)
    - Computers 
    - Servers
    - Users
        - HelpDesk    (Security Group)
        - Networking  (Security Group)
        - IT-ITAdmins (Distribution Group)
```

These groups were created to simulate role-based access control (RBAC) within the organization. Security groups such as **HelpDesk** and **Networking** are used to assign permissions, while distribution groups like **IT-ITAdmins** are used for communication purposes. This structure mirrors how enterprises manage access by assigning permissions to groups rather than individual users.

## Users and Group Membership

created user accounts and assigned them to their respective groups

---

### Group Assignments

| User         | Group      |
|--------------|-----------|
| John Doe     | Networking |
| Kaden Groves | HelpDesk   |

Group membership drives role-based access control (RBAC) users inherit policies and permissions from the groups they belong to.

## 8. GPOs

### Password Policy (Group Policy)

Configured the default domain policy to enforce a minimum length of 12 characters. Additionally ensured that Password must meet complecity requirements.

```text
Default Domain Policy
└── Computer Configuration
    └── Windows Settings
        └── Security Settings
            └── Account Policies
                └── Password Policy
                    └── Minimum password length: 12
                    └── Password Must Meet Complexity Requirements
```

This policy applies automatically to all user accounts in the domain, making brute-force attacks significantly harder.

### Account Lockout Policy (Group Policy)

Configured the default domain policy to enfore an Account lockout policy. If the client does not succesfully sign in 5 times, it will lock their account for 24 hours.

```text
Default Domain Policy
└── Computer Configuration
    └── Policies
        └── Windows Settings
            └── Security Settings
                └── Account Policies
                    └── Account Lockout Policy
```

### Restrict Control Panel

Configured the Default Domain Policy to restrict user access to the Control Panel, preventing unauthorized system changes and enforcing a controlled environment.

```text
Default Domain Policy
└── User Configuration
    └── Policies
        └── Administrative Templates
            └── Control Panel
                └── Prohibit access to Control Panel and PC settings
```


### Disable USB Devices

Configured the Default Domain Policy to disable removable storage access, preventing users from connecting USB devices and reducing the risk of data exfiltration or malware.

```text
Default Domain Policy
└── Computer Configuration
    └── Policies
        └── Administrative Templates
            └── System
                └── Removable Storage Access
                    └── All Removable Storage classes: Deny all access
```

## 9.Setting up Client

I installed the Windows 11 enterprise software to conduct testing witth the active directory, and I launched this in a secondary VM. One issue that I ran into with the configuration is making sure they could connect to teach other the static wifi adapter settings for the client are


---

## Client Environment

| Component              | Details                                  |
|----------------------|------------------------------------------|
| Hypervisor           | Oracle VirtualBox                        |
| OS                   | Windows 11 Enterprise                    |
| VM Name              | Computer01                               |
| RAM                  | 4096 MB                                  |
| CPU                  | 2 processors                             |
| Storage              | 20 GB                                    |
| Domain               | lab.local                                |
| Static IP            | 192.168.10.20                            |
| Default Gateway      | 192.168.10.10                            |
| DNS (Primary)        | 192.168.10.10                            |
| DNS (Fallback)       | 10.0.0.1                                 |

---


- **IP Address:** 192.168.10.20  
- **subnet mask:**: 255.255.255.0
- **Gateway:** 192.168.10.10  
- **Primary DNS:** 192.168.10.10  

To ensure thier was a connection to the Server I ran
```text
- nslookup lab.local
```
## 10. Adding Computer to Domain

On the client machines go to System > Within the Rename thiis PC field if you scroll down their should be a related link to Domain or Workgroup. I added the domain lab.local. When rebooting the device I was able to login to my previous user accounts.

## 11. Testing the GPOs

After joining the Windows 11 client to the domain, multiple Group Policy Objects were tested to ensure they were properly applied.

### Password Policy Testing

Attempted to create passwords that did not meet the required complexity and length.

- Passwords shorter than 12 characters were rejected  
- Passwords without complexity requirements (uppercase, lowercase, numbers, symbols) were denied  

This confirmed that the password policy was successfully enforced.

---

### Account Lockout Testing

Tested account lockout behavior by intentionally entering incorrect credentials multiple times.

- After 5 failed login attempts, the account was locked  
- The lockout duration was confirmed to be 24 hours  

This validated that the account lockout policy was functioning correctly.

---

### Verification Commands

Used the following command on the client machine to verify applied Group Policy:

```powershell
gpresult /r
