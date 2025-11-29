# HandBrake Application Installation Guide

> **Quick Access**  
> 📄 **Download Document (.docx):**  
> [HandBrake Installation Guide](YOUR-DOCX-LINK-HERE)  
>
> 🎥 **YouTube Tutorial:**  
> [Watch Video](YOUR-YOUTUBE-LINK-HERE)

---

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Step 1: Download HandBrake](#step-1-download-handbrake)
- [Step 2: Install HandBrake on Windows](#step-2-install-handbrake-on-windows)
- [Step 3: Install HandBrake on macOS](#step-3-install-handbrake-on-macos)
- [Step 4: Install HandBrake on Linux](#step-4-install-handbrake-on-linux)
  - [Install using Flatpak (recommended)](#install-using-flatpak-recommended)
  - [Install on Debian/Ubuntu](#install-on-debianubuntu)
  - [Install on Fedora](#install-on-fedora)
- [Step 5: Verify Installation](#step-5-verify-installation)
- [Troubleshooting](#troubleshooting)
- [Version History](#version-history)
- [Downloads](#downloads)

---

## Overview
HandBrake is an open-source video transcoder that converts videos from nearly any format to modern, widely supported codecs.

This document provides step-by-step instructions for downloading, installing, and verifying HandBrake on Windows, macOS, and Linux.

---

## Prerequisites
Before starting, ensure the following:

- Stable internet connection  
- Administrator or superuser privileges  
- Minimum system requirements:
  - Windows: Windows 10 or later (64-bit)
  - macOS: macOS 10.13 or later
  - Linux: A modern distribution with Flatpak or package manager support
- At least **200 MB free disk space**

---

## Step 1: Download HandBrake
1. Open your browser and go to the HandBrake official download page.  
2. Locate the installer for your operating system:
   - **Windows:** `HandBrake-<version>-x86-64-Win_GUI.exe`
   - **macOS:** `HandBrake-<version>-x86-64.dmg` or `arm64.dmg`
   - **Linux:** Flatpak and repository instructions  
3. Download the correct installer.  
4. Verify download:
   - Check your browser’s Downloads panel  
   - Ensure file size matches the website  

---

## Step 2: Install HandBrake on Windows
1. Open your **Downloads** folder.  
2. Double-click the `.exe` installer. Allow UAC if prompted.  
3. Select **Next** in the Setup Wizard.  
4. Accept the license agreement (**I Agree**).  
5. Choose installation location (default recommended).  
6. Keep default components selected.  
7. Click **Install**.  
8. Click **Finish** to complete installation.  

---

## Step 3: Install HandBrake on macOS
1. Open the downloaded `.dmg` file.  
2. Drag **HandBrake.app** into the **Applications** folder.  
3. If you see an unidentified developer warning:
   - Open **System Preferences → Security & Privacy → General**  
   - Select **Open Anyway**  
4. Confirm HandBrake is now in Applications.  

---

## Step 4: Install HandBrake on Linux

### Install using Flatpak (recommended)
1.	Open a terminal window.
2.	Run this command:  
*`flatpak install flathub fr.handbrake.ghb`*


---

### Install on Debian/Ubuntu

1.	Open a terminal window.
2.	Run these commands:  
*`sudo apt-get update`*
*`sudo apt-get install handbrake`*

---
### Install on Fedora
1.	Open a terminal window.
2.	Run this command:  
*`sudo dnf install HandBrake`*
---

## Step 5: Verify Installation
1. Launch HandBrake:  
   - **Windows:** Search *HandBrake* in Start menu  
   - **macOS:** Applications → HandBrake  
   - **Linux:** Run `ghb` in terminal or open from app launcher  
2. Ensure the main HandBrake interface opens.  

---

## Troubleshooting

### ❗ Windows blocks the installer
**Solution:**  
Right-click the `.exe` → Properties → check **Unblock** → Run again.

### ❗ macOS “Unidentified developer” error
**Solution:**  
System Preferences → Security & Privacy → **Open Anyway**

### ❗ Linux package not found
**Solution:**  
Update repositories first:


---

## Version History

| Version | Date     | Author      | Description           |
|--------|----------|-------------|------------------------|
| 1.0    | Sep 2025 | Vinoj John  | Initial draft created |

---

## Downloads
📄 **Download the full document (.docx):**  
[HandBrake Installation Guide](YOUR-DOCX-LINK-HERE)

🎥 **YouTube Tutorial:**  
[Watch Video](YOUR-YOUTUBE-LINK-HERE)

---


