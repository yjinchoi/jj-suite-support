---
layout: default
lang: en
title: "Privacy Policy — Easy NAS Download Manager"
permalink: /en/torrent/privacy/
alt: /torrent/privacy/
app: torrent
kind: privacy
description: "What information Easy NAS Download Manager handles, where it is stored and who it talks to."
---

# Privacy Policy

**Applies to**: Easy NAS Download Manager (iOS)
**Last updated**: 2026-12-16 **Version**: 3.0

---

## 1. Summary

The developer does not collect any user data.

There is no developer-operated server, and the app has no network connection to the developer. Your data moves between your device and the servers or websites you choose to connect to. The developer has no access to it.

Every feature is free. The app shows a full-screen Google AdMob ad right before certain actions, and the advertising SDK built into the app (Google Mobile Ads) may send some information to Google to serve ads (§6.1). If you buy Remove Ads in Settings › Remove Ads, no ads appear; payment is processed by Apple's App Store (§6.2). Your files, photos, server details and the websites you visit are never passed to the advertising SDK.

## 2. Principles

- **One advertising SDK only.** Ads are shown with the Google Mobile Ads SDK (including Google's UMP consent form). The app contains no other analytics or tracking SDKs (§6.1).
- **No analytics or crash-reporting SDKs.** The app does not include any third-party analytics or crash-reporting libraries.
- **No data is sent to the developer.** Usage history, device information, error reports, and purchase details are never transmitted to the developer.
- **No sale of user data.** The developer does not hold any user data at all. What the advertising SDK sends to Google is described in §6.1.

## 3. What the app stores on your device

### 3.1 iOS Keychain

The app uses the iOS Keychain to store sensitive data securely. The specific items stored vary by app and are detailed in the per-app section below.

All three apps apply the same security rules:

- Items are saved with the `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` accessibility setting.
  - `ThisDeviceOnly`: Items are not synced via iCloud Keychain and are excluded from device backups. They remain strictly on the device.
  - `AfterFirstUnlock`: The app can read these items while the screen is locked, provided the device has been unlocked at least once after a reboot.
- Credentials and certificate trust settings are isolated per app. Each app writes to its own dedicated Keychain access group, preventing one app from reading another app's passwords, accounts, or trusted certificates.
- iOS does not always remove Keychain items automatically when an app is deleted. If you want to ensure your saved credentials are completely removed, please delete them within the app before uninstalling it (§9).

### 3.2 App preferences (UserDefaults)

General preferences such as appearance (light/dark), sort order, and display options are stored in standard local storage (UserDefaults) and are accessible only to the app itself.

### 3.3 Files on the device

Files created by the app or saved by you remain on your device, either in the app's sandbox or, depending on the app, in a shared container used by this developer's apps (see the per-app section). The app reads file creation and modification timestamps within its own container to sort and display files and to rotate diagnostic logs.

## 4. What goes to iCloud — settings only

The app uses Apple's iCloud Key-Value Store to sync select preferences across your devices.

- Synced data: preference values such as feature toggles, selected options (e.g., appearance or search engine), numeric settings, default folder path strings, and the active profile identifier (UUID).
- Excluded data: passwords and other credentials, the contents of photos, videos, or documents, browsing history, bookmarks, and diagnostic logs.
- Each app uses its own isolated iCloud store and cannot overwrite another app's settings.
- Syncing is managed by Apple. Your settings remain in your personal iCloud account, and the developer has no access to them.
- There is no in-app switch for iCloud sync, but you can disable it at any time by turning off iCloud for the app in iOS Settings.

The exact list and number of synced preference keys vary by app and are detailed in the per-app section.

## 5. Diagnostic log

The app maintains a local diagnostic log on your device to assist with troubleshooting.

- Location: saved as per-session text files in `Documents/diagnostics/` inside the app container. Only the 10 most recent session files are retained.
- No automatic transmission: logs are never sent automatically. They leave your device only if you manually export them using the share sheet in Settings.
- What may be logged: operation timestamps and results, error messages, the addresses and request paths of servers contacted by the app, and target URLs of failed requests. At the start of each session, one line records the device model, iOS version, and app version to help reproduce issues; this does not include any unique device identifier.
- What is excluded: passwords and two-factor authentication seeds are never logged, and server session keys are masked before being written to disk.

If you attach a diagnostic log to a support email, please note that the information above will be included. You may always contact support without attaching a log.

## 6. Who the app talks to

The app makes network connections only to destinations that you configure or open yourself, to Google for ads (§6.1), and to Apple's App Store for processing Remove Ads purchases (§6.2). User-configured destinations vary by app and are listed in the per-app section.

Across all three apps, there is no developer-operated server, and the app never sends requests to the developer.

### 6.1 Ads and tracking — Google AdMob

- **Where ads appear**: A full-screen ad (interstitial) appears right before you start certain actions. Which actions is explained in the per-app section. No ad appears when you open the app. When you close the ad, the action continues; if no ad can be loaded (for example, when offline), the action goes ahead without an ad.
- **What Google receives**: To show ads, the Google Mobile Ads SDK may send Google the following: the advertising identifier (IDFA — only if you allow tracking), device and OS information, approximate location inferred from the IP address, ad impressions and clicks, and diagnostic and performance data. Your files, photos, server addresses, accounts and the websites you visit are never sent.
- **Tracking permission (ATT)**: At first launch, iOS asks whether to allow tracking. If you allow it, ads may use the advertising identifier to be more relevant; otherwise non-personalized ads are shown without it. The number of ads and the app's features are the same either way. You can change this at any time in Settings › Privacy & Security › Tracking.
- **Consent (e.g. EEA/UK)**: Where required by law (the European Economic Area, the United Kingdom, Switzerland, etc.), Google's consent form appears first; you can change your choice in the app's Settings › Remove Ads › "Ad Privacy Choices".
- Information Google receives is handled under the [Google Privacy Policy](https://policies.google.com/privacy) and [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).

### 6.2 Remove Ads (in-app purchases) — Apple App Store

- Every feature is free. In Settings › Remove Ads you can buy Remove Ads for 1 Month or 1 Year (auto-renewable subscriptions) or Forever (one-time purchase) to turn ads off. While Remove Ads is active, the ad SDK does not request ads.
- Payment, renewal and cancellation are handled by Apple's App Store. You can manage or cancel a subscription in your device's Settings › Apple Account › Subscriptions. Neither the app nor the developer receives your payment details, credit card number or Apple ID.
- The app checks your purchase only on the device with StoreKit and does not record it separately in the Keychain or iCloud. Remove Ads applies only to the app in which you bought it.

## 7. Security

- **Encrypted connections by default**: Whenever supported by the destination server, the app communicates over standard HTTPS (TLS).
- **Plain HTTP exceptions**: All three apps set `NSAllowsArbitraryLoads = true` so they can connect to destinations that only support unencrypted HTTP. The specific scenarios where plain HTTP is used, and the reasons for them, are explained in the per-app section. In all cases, the destination is either a website you opened directly or a personal server whose address you entered yourself; no traffic ever goes to the developer (§6).
- **Encryption and export compliance**: The app relies solely on standard encryption protocols (TLS, plus SSH and SMB 3 in applicable apps) and completes Apple's App Store export compliance declarations in accordance with U.S. export regulations. App-specific declarations are noted in the per-app section.
- **Credential storage**: Login credentials are stored in the iOS Keychain as outlined in §3.1.
- **Certificate verification**: When you explicitly choose to trust a host with a self-signed or untrusted certificate, the app saves that certificate's fingerprint and verifies it on subsequent connections. Certificate errors for unapproved hosts are blocked.

## 8. Children's privacy (COPPA)

The developer does not collect personal information from anyone, including children under the age of 13, and the app is not directed at children. Your files and server details remain on your device and the servers you connect to. What the advertising SDK sends is described in §6.1.

## 9. Your control and how to delete data

- **Uninstalling the app**: Deleting the app removes its local sandbox files and preferences. If the app uses a shared storage container with another app from this developer, files in that shared container remain on the device as long as any sibling app using it stays installed (see the per-app section). For Keychain retention details, see §3.1.
- **Clearing data within the app**: You can delete stored data directly from the app's Settings screen. Available deletion options and their menu locations are listed in the per-app section.
- **Disabling iCloud settings sync**: Open iOS Settings > [your name] > iCloud, and turn off iCloud access for this app.
- **Ad tracking and consent**: You can turn off tracking in your device's Settings › Privacy & Security › Tracking; in consent regions you can change your consent in the app's Settings › Remove Ads › "Ad Privacy Choices".

Because the developer does not store any personal data, there are no user records held by the developer to access, correct, or delete. Your rights regarding ad information received by Google are governed by the Google Privacy Policy (§6.1).

## 10. Changes to this policy

If material changes are made to this policy, they will be noted in the App Store "What's New" release notes for the updated version, and the "Last updated" date at the top of this document will be revised.

## 11. Contact

- Email: [yjinchoi0623@gmail.com](mailto:yjinchoi0623@gmail.com)
- Support page: [Easy NAS Download Manager Support]({{ '/en/torrent/support/' | relative_url }})

---

## App-specific details — Easy NAS Download Manager

### A. What this app stores in the Keychain (common policy §3.1)

This app stores three types of items in its dedicated Keychain group, none of which ever leave your device:

1. **NAS connection profiles** (`nas.profiles.v2`): For each saved profile, this includes the profile name, server address or QuickConnect ID, port, HTTPS setting, DSM username and password, two-factor authentication preference and optional one-time password (OTP) seed, the trusted-device token and expiration issued by DSM, and your default and recently used destination folders.
2. **NAS certificate trust** (`certtrust.nas.v1`): Fingerprints of self-signed NAS certificates you have approved.
3. **Website certificate trust** (`certtrust.browser.v1`): Fingerprints of website certificates you have approved in the in-app browser. This store is completely isolated from the NAS certificate trust store in item 2.

### B. Settings synced through iCloud (common policy §4)

This app syncs 6 preference keys via iCloud, all of which are general settings rather than credentials: appearance, default search engine, JavaScript enabled/disabled, pop-up blocking enabled/disabled, the UUID identifier of the active NAS profile (excluding its address, username, and password), and the default destination folder path string.

Bookmarks, cookies, diagnostic logs, download task lists, and items in the "Waiting to be added" queue are not synced.

### C. What this app connects to (common policy §6)

This app connects only to two types of user-selected destinations, along with Google for ads (common policy §6.1) and Apple's App Store for Remove Ads purchases (common policy §6.2), as shared across all three apps:

1. **Your configured Synology NAS**: Used to sign in, view your task list, and create, pause, resume, or delete tasks. If you connect using a QuickConnect ID, the app contacts Synology's QuickConnect service to resolve the server's address; this occurs only when QuickConnect is enabled.
2. **Websites you open in the in-app browser**: You enter the URLs yourself. The app does not preload any default websites or provide site directories or recommendations. Searches entered into the address bar are sent to the search engine selected in Settings (Google, DuckDuckGo, or Bing).

This app does not download media or content files (such as videos or music) to your device. The only file the app ever fetches directly is the `.torrent` metadata file (typically a few tens of kilobytes) to pass to your NAS, and only when a site requires a login that prevents your NAS from fetching the URL on its own. That metadata file is uploaded straight to your NAS without being retained or shared with any third party. All actual content downloads are carried out by Download Station on your NAS.

**Where ads appear**: In this app, a full-screen ad appears **right before a download task is added** (after you tap "Done" in "Add Download Task"). No ad appears when you open the app. The ad SDK is never given your NAS address, account, task links or the websites you visit. Remove Ads bought in this app applies only to this app.

There is no developer-operated server.

### D. Permissions the app requests

This app requests two permissions:

- **Local Network access**: iOS prompts once when connecting to a NAS located on your local network (a private IP address). The app does not scan or browse your network for devices; it connects strictly to the address you entered in NAS settings.
- **Tracking (ATT)** (`NSUserTrackingUsageDescription`): asked once at first launch, while the app is on screen. If you allow it, ads may be more relevant; otherwise non-personalized ads are shown. The number of ads and the app's features are the same (common policy §6.1).

The app does not request access to your photos, camera, microphone, location, contacts, notifications, health data, or calendar. None of these usage-description keys exist in the app's `Info.plist`, and the corresponding APIs are not called.

### E. Third-party libraries

The only external libraries this app links are Google's two SDKs for ads:

- **Google Mobile Ads SDK 13.13.0**: full-screen ads (common policy §6.1).
- **Google User Messaging Platform (UMP) 3.1.0**: the ad consent form in regions where the law requires it.

What these SDKs send to Google is described in common policy §6.1. The app contains no analytics or crash-reporting SDKs.

### F. What you can delete inside the app (common policy §9)

| Data type | Location | What is removed |
|---|---|---|
| Web data | Settings > Browser > Clear web data | Browser cookies, cache, and active website logins (NAS profiles and bookmarks are kept). |
| Browser certificate trust | Settings > Browser > Reset browser certificate trust | Approved website certificate fingerprints (`certtrust.browser.v1`); NAS certificate trust is kept. |
| NAS profile | Settings > NAS > NAS profiles > [profile] > Delete this profile | The profile's server address, username, password, OTP seed, and trusted-device token. |
| Device trust | NAS connection settings > Security > Revoke trust for this device | The trusted-device token issued by DSM. |
| Diagnostic log (on-screen) | Settings > About > Diagnostics > Clear on-screen log | In-memory log entries (session log files on disk remain). |

Uninstalling the app removes all of the data above, along with any `.torrent` files queued in "Waiting to be added". Keychain items follow the retention rules in common policy §3.1. Queued items can also be deleted individually, and older items expire automatically.

### G. When plain HTTP is used, and why (common policy §7)

Unencrypted HTTP connections occur in only two situations:

1. **Your NAS does not use HTTPS**: Home NAS devices typically run on a local network where Synology DSM defaults to plain HTTP on port 5000. If you have not enabled HTTPS on your NAS, the app connects over HTTP; if HTTPS is enabled, the app uses HTTPS and never downgrades the connection.
2. **A website you open in the in-app browser uses HTTP**: Because the built-in browser is a general-purpose web browser, it allows you to open websites that do not yet support HTTPS.

In both cases, the connection goes only to your own NAS at the address you provided or to a website you opened directly. No traffic is ever sent to the developer. Invalid or self-signed certificates are blocked unless you explicitly approve the host, and certificate trust records for your NAS and the browser are kept in separate Keychain stores as described in §A.

---

### H. Encryption and export compliance (common policy §7)

This app uses only the standard HTTPS (TLS) encryption built into the operating system. It qualifies for the standard encryption exemption under Category 5 Part 2 of the U.S. Export Administration Regulations and declares this in its App Store configuration (`ITSAppUsesNonExemptEncryption = false`).

---

*This document is available in English and Korean. In case of interpretive divergence, the
English version prevails.*
