# TPM 2.0 Windows 11 Guide

This repository provides troubleshooting steps and setup instructions for enabling TPM 2.0 on Windows PCs for Windows 11 compatibility and enhanced security features.

## What is TPM 2.0?

Trusted Platform Module (TPM) 2.0 is a hardware security feature required by Windows 11 for advanced protection features such as device encryption and secure boot support.

## Common TPM Issues

* TPM not detected
* Windows 11 compatibility errors
* TPM disabled in BIOS
* Secure Boot disabled
* Unsupported motherboard settings

## How to Enable TPM 2.0

### Step 1: Restart Your Computer

Restart the system and enter BIOS/UEFI setup.

Common BIOS keys:

* DEL
* F2
* ESC
* F10

### Step 2: Locate TPM Settings

Depending on motherboard manufacturer, TPM may appear as:

* TPM
* PTT (Intel Platform Trust Technology)
* fTPM (AMD Firmware TPM)

### Step 3: Enable TPM

Enable the TPM/PTT/fTPM option and save BIOS settings.

### Step 4: Verify TPM Status

In Windows:

1. Press `Windows + R`
2. Type:

   ```
   tpm.msc
   ```
3. Press Enter

You should see TPM version 2.0 detected.

## Additional Requirements for Windows 11

* Secure Boot enabled
* Supported CPU
* Minimum RAM and storage requirements

## Disclaimer

BIOS settings may vary by manufacturer and model. Always review your motherboard or laptop documentation before changing firmware settings.

## About GlobalTechPort

GlobalTechPort provides remote computer repair and IT support services for businesses and home users across the USA and Canada.

Website: https://globaltechport.com
