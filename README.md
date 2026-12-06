# AtomPass
**Your Mac is the Cloud.**
*The Zero-Cloud, Privacy-First Local File Bridge for macOS.*

> **Note:** This is a public showcase repository. The core source code for AtomPass is proprietary, closed-source, and protected by an RSA-2048 licensing engine.

## 🚀 What is AtomPass?
AtomPass is a premium, local-first file transfer engine. It allows you to seamlessly transfer files between your Mac, your USB drives, and any device on your local Wi-Fi network—without ever touching the internet. 

Unlike WeTransfer or Dropbox, **your files never leave your local network.** There is no cloud, no external authentication, and no telemetry.

## 🛡️ The 3 Pillars of AtomPass
1. **Zero-Cloud:** Everything runs locally on the Mac. Files are transferred directly over local Wi-Fi using TLS 1.3.
2. **Privacy First:** Strict path-jails, SHA-256 hashing, and rate-limiting protect against local network threats. 
3. **Delete & NO Trace:** When a guest link expires, the files in the quarantine folder are physically deleted from the disk using AES-256 encryption at rest.

## 💎 Premium Features (RSA-2048 Licensed)
AtomPass uses a fully offline, cryptographically signed license system (RSA-2048) to unlock Pro and Ultimate tiers:
*   **WebAuthn Biometrics:** Require physical TouchID/YubiKey approval to accept files.
*   **Panic Button:** Instantly kill all active guest links and lock the UI (`Cmd + Shift + X`).
*   **Hardware Binding:** Lock the license to a specific Mac's UUID to prevent piracy.
*   **12-Word Seed Phrase:** Zero-Knowledge account recovery.

## 🏗️ Enterprise Architecture
AtomPass is built using a strict 3-layer architecture to maintain security and separation of concerns:
1. **Transport & Validation** (Express, Node.js, strict CORS/path-jail)
2. **Transfer & Quarantine** (Chokidar watchers, auto-expiring cleanup workers)
3. **Storage & Crypto** (Node.js `crypto`, RSA-2048, AES-256-GCM streaming encryption)

## 📄 License
Copyright (c) 2026 AtomPass. All Rights Reserved.
