# Privacy Policy for PinNote

**Last Updated:** October 2026  
**Developer:** Akshay Suryawanshi  
**Application:** PinNote (Android & Windows)  
**Package Name (Android):** `com.pinnote.app`  

---

## 1. Introduction & Core Philosophy

**PinNote** is an ultra-minimalist, distraction-free daily sticky-note application designed from the ground up with a strict **privacy-by-design architecture**.

We believe that your personal thoughts, daily agendas, meeting notes, and task checklists belong solely to you. **PinNote does not collect, transmit, sell, monetize, or share any personal information or note content with anyone.**

---

## 2. Information We Do NOT Collect

PinNote operates entirely offline without remote server infrastructure or user accounts:

- **No Personal Identifiers:** We do not collect names, email addresses, phone numbers, postal addresses, or user account credentials.
- **No Note Content or User Data:** Your note titles, text, checklists, task priorities, images, and dates never leave your local device.
- **No Device Identifiers or Telemetry:** We do not collect IP addresses, MAC addresses, Android Advertising IDs (AAID), IMEI numbers, or hardware fingerprints.
- **No Analytics or Usage Tracking:** We do not employ Google Analytics, Firebase, Mixpanel, Crashlytics, Facebook SDK, or any behavioral telemetry frameworks.
- **No Advertising or Monetization Tracking:** PinNote contains zero third-party advertising networks and performs zero ad targeting.

---

## 3. How Your Data Is Stored & Protected

All notes, task checklists, and application settings created within PinNote are saved exclusively on your local device:

1. **Local Device Storage:**
   - **Android:** Data is stored within the app's sandboxed local application storage (`localStorage` inside the sandboxed Android WebView). Other applications on your device cannot access this sandbox.
   - **Windows Desktop:** Notes and window preferences are persisted to local application data storage within an isolated Electron sandbox.

2. **Per-Note Archive PIN & Encryption Protection:**
   - When you set a PIN on an archived note, PinNote protects your notes using the hardware-accelerated **WebCrypto API**.
   - PINs are hashed using **PBKDF2** (Password-Based Key Derivation Function 2) with **100,000 iterations**, a cryptographically secure random salt, and **SHA-256**.
   - Your raw PIN is never stored in plain text anywhere on disk or memory.
   - Sensitive notes in Archive remain locked and masked individually; non-protected notes remain accessible.

3. **Data Backups & Portability:**
   - You retain 100% ownership of your data at all times.
   - You can export a full, unencrypted JSON backup of your notes and settings at any time via **Menu &rarr; Export / Backup**.
   - You can restore or merge your notes across devices simply by importing this backup file. PinNote validates the backup structure locally before merging.

---

## 4. Device Permissions

PinNote requests only the absolute minimum permissions required for basic operating system integration:

- **Android Permissions:**
  - `POST_NOTIFICATIONS`: Used strictly for optional task reminders you configure.
  - `SCHEDULE_EXACT_ALARM`, `VIBRATE`, `WAKE_LOCK`: Used to alert you when a scheduled task reminder triggers.
  - `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE`: Not requested. All storage is managed within the app's private sandbox.
  - `CAMERA`, `MICROPHONE`, `LOCATION`, `CONTACTS`: **Zero access.** PinNote does not request or access any of these sensitive hardware or personal data permissions.
- **Windows Desktop Permissions:**
  - Standard user-space execution with no elevated administrative privileges required.

---

## 5. Third-Party Services & Links

PinNote is completely self-contained:
- PinNote does not integrate with any third-party APIs, social login providers, or cloud synchronization servers.
- If you click an external link manually typed into your notes, that link will open in your device's default web browser subject to that third party's privacy policy.

---

## 6. Data Retention & Deletion

- **You Are in Complete Control:** You can delete individual notes or clear note content at any time using the in-app delete buttons. Deleting a note moves it to the Recycle Bin (30-day retention) or permanently deletes it.
- **Uninstalling the Application:** Uninstalling PinNote from your Android device or Windows PC completely removes all local app storage, notes, and cryptographic keys maintained by the operating system sandbox.
- **Local Backup Deletion:** Any JSON backup files exported by the user are saved in the user's chosen directory and can be manually deleted like any other file.

---

## 7. Open Source & Transparency

PinNote is open-source software licensed under the **Apache License 2.0**. You can inspect the application's source code, audit its local storage mechanisms, and verify our zero-tracking policy directly in our public repository.

---

## 8. Contact & Questions

If you have questions, feedback, or concerns regarding this Privacy Policy, please open an issue in our repository:  
https://github.com/imakshaysuryawanshi/pinnote-app/issues
