#  Hybrid File Sharing Using Azure File Sync

This project demonstrates how to configure **Azure File Sync** to synchronize files between **on-premises Windows servers** and **Azure File Share**, enabling a hybrid cloud file system.

---

##  Project Overview

This setup allows:

- Centralized file storage in Azure
- File synchronization between on-premises servers and cloud
- Multi-region VM integration
- Seamless file access across environments
- Optional cloud tiering for optimized storage

It reflects a real-world **hybrid storage architecture** using Azure File Sync.

---

##  1. Create Virtual Machines

- Created a resource group `rgroup`
- Deployed two Windows VMs:
  - **VM:** `vm` (Region: UK South)
  - **VM:** `vm1` (Region: East US)
- Selected image, size, and credentials
- Disabled **Boot Diagnostics**
- Completed deployment using **Review + Create**

---

##  2. Create Storage Account & File Share

- Navigated to **Storage Accounts → Create**
- Selected:
  - Resource group: same as VMs
  - Region: UK South
  - Storage account name: `myaccount724`
  - Redundancy: LRS
- Opened **Storage Browser → File Shares**
- Created a file share:
  - **Name:** `myfiles`
- Disabled backup and completed creation

---

##  3. Create Azure File Sync Service

- Navigated to **Azure File Sync**
- Created a **Storage Sync Service**
- Selected region and name
- Opened the service and created a **Sync Group**
- Linked:
  - Storage account
  - File share `myfiles`

---

##  4. Prepare On-Premises Windows Servers

- Connected to both VMs via **RDP**
- Disabled **IE Enhanced Security Configuration**
- Created folder:
C:\data

- Downloaded and installed **Azure File Sync Agent**
- Signed in to Azure during installation
- Registered both VMs with the **Storage Sync Service**

---

##  5. Add Server Endpoints

- Opened **Storage Sync Service → Sync Group**
- Added **Server Endpoints** for:
- `vm`
- `vm1`
- Selected folder path:
C:\data

- Enabled **Cloud Tiering**

---

##  6. Test Synchronization

- Uploaded a file to `C:\data` on `vm`
- Verified the file appeared on `vm1`
- Confirmed the file was synced to the Azure File Share

---

##  Project Screenshots

- VM creation  
- Storage account and file share  
- File Sync service and sync group  
- Server endpoint configuration  
- File synchronization test  


---

##  Skills Gained

- Azure File Sync configuration
- Hybrid cloud storage architecture
- Windows Server integration with Azure
- Multi-region VM deployment
- Cloud tiering and file synchronization

---

##  Project Type

Hybrid cloud storage implementation using **Azure File Sync**.

---

##  Status

 Completed — **Hybrid File Sync Successfully Implemented**
