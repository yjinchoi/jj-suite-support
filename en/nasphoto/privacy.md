---
layout: default
lang: en
title: "Privacy Policy — Easy NAS Photo Viewer"
permalink: /en/nasphoto/privacy/
alt: /nasphoto/privacy/
app: nasphoto
kind: privacy
description: "What information Easy NAS Photo Viewer handles, where it is stored and who it talks to."
---

# Privacy Policy

**Applies to**: Easy NAS Photo Viewer (iOS)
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
- Support page: [Easy NAS Photo Viewer Support]({{ '/en/nasphoto/support/' | relative_url }})

---

## App-specific details — Easy NAS Photo Viewer

### Keychain items in this app (common §3.1)

This app uses the Keychain service name `com.jjnasphoto.keychain` and stores credentials in its dedicated access group (`$(AppIdentifierPrefix)com.jjnasphoto.app`). These credentials are not shared with sibling apps.

Two types of items are stored exclusively for this app:

1. **Server profiles** (`nas.profiles.v2`): Stores connection details for each registered server. Synology NAS, SMB, and SFTP servers share this store.
   - Common fields: server type, address, port, username, password (SFTP can use a private key instead), folder settings (default folder and recent folders), and a profile identifier (UUID).
   - Synology NAS: QuickConnect ID and HTTPS preferences, two-factor authentication (TOTP) seed, and the trusted-device token and expiration issued by DSM.
   - SMB servers: share name and domain.
   - SFTP servers: starting path, authentication method (password or private key), the imported OpenSSH private key (Ed25519 or RSA) and its passphrase, and the server host-key fingerprint (`SHA256:…`) approved on first connection.
2. **NAS certificate trust fingerprints** (`certtrust.nas.v1`): Stores the fingerprint of any self-signed certificate you explicitly approve in an alert, which is verified on future connections.

As described in common §3.1, these items are stored for this device only; they do not sync via iCloud Keychain and are excluded from device backups.

### What goes to iCloud (common §4)

This app syncs 14 preference keys via the iCloud Key-Value Store:

- Synced keys: appearance (light/dark), grid column count, default upload folder path, NAS sort field, sort direction, folder view mode (grid/list), automatic renaming on filename conflict, active profile identifier (UUID), video skip interval (seconds), default playback engine, whether to show the playback engine picker, autoplay next video, slideshow interval, and slideshow layout (one at a time or collage).
- Not synced: passwords and other credentials, the contents of photos, videos, or documents, video resume positions, last browsed folder, recent folder history, and diagnostic logs (the last browsed location and recent folders are device-specific states and are intentionally excluded).

The iCloud Key-Value Store container identifier is `$(TeamIdentifierPrefix)com.jjnasphoto.app`, which is isolated to this app.

### Who this app talks to (common §6)

This app connects to the servers you configure in server settings, which may be a Synology NAS, an SMB file server (such as a shared folder on Windows, macOS, or a NAS), or an SFTP server over SSH. In addition, like all three apps, it connects to Google for ads (common §6.1) and to Apple's App Store to process Remove Ads purchases (common §6.2).

- **Where ads appear**: In this app, a full-screen ad appears **right before a slideshow starts** (after you tap "Start" in the slideshow sheet) and **right before an upload to your NAS starts**. No ad appears when you open the app. The ad SDK is never given your server addresses, accounts, photos or file names. Remove Ads bought in this app applies only to this app.

- You enter the server address yourself (a local network IP, public domain or IP, or Synology QuickConnect ID) and choose the port and HTTPS setting.
- Only when you use a QuickConnect ID does the app query Synology's QuickConnect resolution service to resolve that ID into a connectable address.
- The app does not scan or discover devices on your network. It contains no Bonjour/mDNS browsing, subnet scanning, or automatic device discovery code.
- This app does not include a web browser and has no code path to open general websites.
- File uploads are supported only for Synology NAS servers. When you upload files from the iPhone Folder or select items from your photo library, the app writes the upload payload to a temporary local file and hands the transfer to the iOS background transfer service. This allows iOS to continue uploading to your NAS even if you lock the screen or switch apps. Temporary files are deleted once the transfer completes. SMB and SFTP servers are used only for browsing, downloading, and media playback.
- SFTP host-key pinning (Trust On First Use): The first time you connect to an SFTP server, the app displays the server's host-key fingerprint and connects only after you approve it. The fingerprint is saved to the server profile, and future connections are blocked if the server's key changes.
- Video playback from a Synology NAS uses unencrypted HTTP (explained below). Videos on an SMB server are streamed directly over SMB by the built-in VLC player, while videos on an SFTP server are read over SFTP by the app and piped to the built-in VLC player. URLs containing credentials are never passed to external apps.

### When unencrypted transfer is used, and why (common §7)

Unencrypted transfers occur in only three situations, and in all of them the destination is your own server at an address you entered:

1. **Your NAS does not use HTTPS**: Home NAS devices typically run on a local network where Synology DSM defaults to plain HTTP on port 5000. If you have not enabled HTTPS on your NAS, the app connects over HTTP. If HTTPS is enabled, the app uses HTTPS and never downgrades the connection.
2. **Video playback**: Media playback engines (MobileVLCKit, AVPlayer, and external VLC) each maintain their own network stack and cannot share the self-signed certificate trust stored by the app, causing HTTPS playback to fail silently. As a result, playback URLs use the NAS's HTTP port, matching the behavior of Synology's official DS file app.
3. **SMB servers**: The app uses SMB signing and authentication but does not enable SMB 3 transport encryption. File contents transferred over SMB are therefore unencrypted on the network, and SMB support is intended for trusted networks such as a home or office LAN.

SFTP connections are not affected by these exceptions; SFTP runs over SSH, encrypting both authentication and file contents in transit.

In all three cases, traffic goes solely to your own server and crosses the internet only if you have configured your server for remote access. No connection is ever made to the developer. This requirement is also noted in the Requirements section of the App Store description.

### Permissions this app requests

| Permission | Info.plist key | What it is actually for |
|---|---|---|
| Photos (add only) | `NSPhotoLibraryAddUsageDescription` | Used when saving the photo you are viewing in the viewer into the iPhone Photos app. |
| Photos (read and write) | `NSPhotoLibraryUsageDescription` | Used when you open the Photos "Library" or "Albums" under "This iPhone" to view your photos and videos and upload the ones you choose to your NAS, and when you download NAS photos into an album you choose. iOS asks once the first time; if you allow only selected photos, only those are shown. The app never deletes or edits items in Photos. |
| Local Network | `NSLocalNetworkUsageDescription` | Used to connect to a NAS, SMB, or SFTP server on a private IP address (e.g., 192.168.x.x). iOS prompts once the first time a local network address is contacted. |
| Tracking (ATT) | `NSUserTrackingUsageDescription` | Asked once at first launch, while the app is on screen. If you allow it, ads may be more relevant; otherwise non-personalized ads are shown. The number of ads and the app's features are the same (common §6.1). |

No other permissions—such as location, contacts, microphone, camera, or health—are requested.
For notifications the app asks only for **quiet (provisional) delivery**, which shows no permission prompt. It is used only to leave the result of a bulk upload from Photos to the NAS in Notification Center when the upload finishes or is suspended (for example "Upload suspended · n / N done"). The notification text is created on the device and is not sent anywhere. You can turn it off in Settings › Notifications.

**Bulk upload from Photos to the NAS (added in 1.2.1)**:
- **The running job file (on the device)**: so that an upload can resume after the app is closed or the screen is locked, the one running job is kept in the app's own storage (`Application Support/PhotoUploadJobs/`). It holds, for each photo to upload, the Photos identifier, the iCloud identifier, the file name, the size, the progress state and any failure reason, plus the destination NAS folder path. It is deleted when the job is closed and is not synced to iCloud.
- **The upload record in the NAS folder (your NAS)**: in each NAS folder that photos are uploaded to, the app keeps a hidden file `.easynas-uploads.json`, so the same photo is not uploaded twice and "Find Missing Photos" can tell which photos are not there yet. Each entry holds the iCloud identifier (or, if there is none, that device's Photos identifier), the original file name in Photos, the name written on the NAS, the file size, a SHA-256 hash, the upload time and the uploading device's name (the device name, model and iOS version that iOS gives the app). This file is stored **only on your NAS** and is never sent to the developer or any third party. Anyone else who can see that NAS folder (for example other accounts on the NAS) can see this file too. Deleting it in DSM File Station removes only the record; the photos stay.
- **Upload folder per album (on the device)**: to offer it as the default folder in "Find Missing Photos", the NAS folder an album was first uploaded to is kept with the album identifier in this device's app settings (not synced to iCloud).
- **"Find Missing Photos"**: without downloading any originals, it compares only Photos identifiers and file names with the NAS folder listing and the upload record, on the device.
- **Continuing in the background**: on iOS 26 or later the app uses iOS continued processing (`BGContinuedProcessingTask`) so the upload goes on after you leave the app. Progress appears on the Lock Screen and in the Dynamic Island; the app sends no information to Apple or the developer through it.

**Slideshow and collage (added in 1.2.1)**: when a slideshow starts, a sheet asks for the interval and the layout (one at a time or collage); the choice is remembered as one of the synced preferences above. A collage is laid out in the device's memory from photos scaled to the screen; collage images are never saved or sent anywhere.

**Photos library and albums (added 2026-10-28)**: photos and videos in the Photos app are read only on your device, and only the items you choose are uploaded, to **the NAS you configured**. For an upload the original (downloaded by iOS if it is only in iCloud) is written to a temporary local file, handed to the background upload and deleted when the transfer ends. No photo, album name, location or other Photos content is sent to the developer or any third party; thumbnails are kept only briefly in memory. Downloading NAS photos into an album adds new items to Photos (items in an album are also in your Library).

When you choose "Upload from Photo Library…" on a folder screen, the app opens the standard iOS photo picker (PHPicker), which runs as a separate system screen and passes the app only the photos and videos you select. Selected items are copied unmodified to a temporary local folder for upload to your NAS and deleted immediately afterward.

### Third-party libraries

This app uses the following libraries.

- **Google Mobile Ads SDK 13.13.0** and **Google User Messaging Platform (UMP) 3.1.0** (Google): full-screen ads and, in regions where the law requires it, the ad consent form. What they send to Google is described in common §6.1.

- **MobileVLCKit 3.7.3** (VideoLAN, LGPL v2.1 or later): Decodes media in the "Built-in VLC" playback mode and streams videos from SMB servers.
- **AMSMB2 4.0.3** (including libsmb2, LGPL v2.1 or later): Used only when connecting to SMB servers.
- **SFTP networking stack**: Used only when connecting to SFTP servers, comprising Citadel 0.12.1 (MIT), swift-nio-ssh (Citadel fork), swift-nio, swift-asn1, swift-log, swift-atomics, swift-collections, swift-system (Apache 2.0), swift-crypto (Apache 2.0, including BoringSSL under OpenSSL / SSLeay / ISC licenses), and BigInt (MIT).

Apart from the ad SDKs, none of the open-source libraries include data collection, analytics, or advertising features. The two LGPL libraries (MobileVLCKit and AMSMB2) are linked as dynamic frameworks. Full license texts, copyright notices, and source repository links are available in the app under Settings > Open Source Licenses. No analytics or crash-reporting SDKs are included.

### Shared storage — the "iPhone Folder" shared with the Web Image app (common §3.3, §9)

This app's "iPhone Folder" uses a shared on-device container (`Files/` inside the App Group `group.com.jjsuite.shared`) alongside the developer's sibling app, Easy Web Image Collector.

- Files downloaded from your NAS, files received via the iOS share sheet, images saved by Easy Web Image Collector, and folders you create are all stored in this single shared folder and appear in both apps.
- Both apps can read and delete files in this folder. Files leave the device only when you manually upload them to your NAS.
- This shared container does not appear under "On My iPhone" in the iOS Files app. Any files placed into the app's folder via Finder or the Files app, as well as files stored in legacy app folders (`Documents/` or earlier subfolders like Received, Downloads, and Web Images), are automatically migrated to this shared folder on the next launch (excluding diagnostic logs).
- If you uninstall this app while Easy Web Image Collector remains on your device, the files in the shared folder are retained. They are deleted by iOS once all apps sharing the container have been uninstalled.

### What you can delete inside the app (common §9)

Under Settings > Data, you can clear three types of cached data:

- **Clear image cache**: Removes in-memory thumbnails (which are also cleared automatically when the app closes).
- **Clear original image cache**: Removes full-resolution cached bitmaps generated by the image viewer.
- **Clear resume history**: Deletes saved playback positions for all videos without deleting the video files themselves.

Other data can be managed as follows:

- **Files in the iPhone Folder**: Select and delete items directly on the folder screen.
- **Server profiles and credentials**: Open Manage profiles on the home screen (the NAS profile list) and swipe left on a profile to delete it. This removes the server address, account credentials, and recent folder history from the Keychain, without affecting any files on your server.
- **Diagnostic logs**: Go to Settings > Diagnostics > Diagnostic log to view logs, export the current session file via the share sheet, or clear the on-screen log. Only the 10 most recent session files are kept on disk; older ones are deleted automatically.

### Encryption and export compliance (common §7)

In addition to standard HTTPS (TLS), this app includes SSH encryption for SFTP and SMB 3 encryption. Accordingly, rather than claiming the standard encryption exemption key, export compliance is fulfilled by submitting export compliance documentation in App Store Connect (including the French encryption declaration). All encryption is used strictly for connections to servers that you own and configure yourself.

---

*This document is available in English and Korean. In case of interpretive divergence, the
English version prevails.*
