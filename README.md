# Raspberry Pi NAS & Private Cloud ☁️

A personal Network Attached Storage (NAS) and private cloud solution built using Raspberry Pi, external storage, Nextcloud and ZeroTier.

## 📌 Project Overview

This project uses a Raspberry Pi as a personal cloud server to store, manage and access files remotely.

An external hard drive provides additional storage, while Nextcloud provides a private cloud platform for file management and synchronisation.

ZeroTier enables remote network connectivity.

## 🖥️ Hardware

| Component             | Specification  |
| --------------------- | -------------- |
| Single Board Computer | Raspberry Pi 5 |
| RAM                   | 4GB            |
| External Storage      | WD 1TB HDD     |
| Filesystem            | ext4           |

## 🛠️ Technologies Used

- Raspberry Pi
- Linux
- Nextcloud
- ZeroTier
- External HDD
- ext4 Filesystem

## ⚙️ Implementation

### 1. Raspberry Pi Setup

Configured Raspberry Pi as the central server for personal storage.

### 2. External Storage Configuration

Connected a 250GB WD external HDD and configured it with the ext4 filesystem.

### 3. Nextcloud Deployment

Installed Nextcloud using Snap and configured the data directory:

`/mnt/nas/nextcloud-data`

### 4. Remote Connectivity

Configured ZeroTier to enable remote access to the private network.

## 🎯 Project Objectives

- Build a personal cloud storage solution.
- Centralize file storage using Raspberry Pi.
- Integrate external storage.
- Access personal files remotely.
- Maintain control over personal data.

## 📚 Key Areas Demonstrated

- Linux Administration
- Storage Management
- Filesystem Configuration
- Self-Hosted Cloud Services
- Network Connectivity
- Managed user access to the private cloud
- Controlled access to files and folders through permissions
- Restricted access to authorized users.



## 👨‍💻 Author

**Prashanth Saravanan**

GitHub: [https://github.com/PrashaSara](https://github.com/PrashaSara)

LinkedIn: [https://www.linkedin.com/in/prashanth-saravanan-068646172/](https://www.linkedin.com/in/prashanth-saravanan-068646172/)
