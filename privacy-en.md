---
layout: default
---

# Privacy Policy

**App**: Anti-Stalker Detector (`com.nove_infinity.anti_stalker_detector`)
**Applies to**: v2.63.0 and later
**Effective**: August 30, 2026 (full revision of the February 12, 2026 version)

---

## 1. Who we are

| | |
|---|---|
| Provider | Yoshifumi Kawaguchi |
| Address | 629-1 Kunitake, Yame, Fukuoka 836-0046, Japan |
| Contact | mymikiyuuzi@pm.me |

---

## 2. Core principle — by default, nothing leaves your device

This app detects tracking devices (GPS/BLE tags) and stalkerware.
**All data it collects for that purpose is stored only on your device by default and is never
transmitted to us or to any third party.**

Data leaves the device only through the features listed in Section 5, and only if **you explicitly enable them.**

---

## 3. What we collect and where it is stored

| Data | Why | Stored | Sent externally by default |
|---|---|---|---|
| Bluetooth (BLE) identifiers (MAC address), device names, signal strength, manufacturer data, timestamps | To identify tracking devices and to judge whether the same device follows you | On device | **No** |
| Wi-Fi access point identifiers (BSSID/SSID), signal strength | Same | On device | **No** |
| **Location, including background location** | Multi-location analysis — whether the same device is seen at several distant places. This is the core detection logic and **cannot work without location** | On device | **No** |
| ~~Microphone audio~~ | **The Google Play build does not use the microphone.** Audio features (ultrasonic detection, voice analysis, conversation recording) are not included, and `RECORD_AUDIO` is not declared | — | — |
| **List of installed apps** | Stalkerware screening — matched against a known list entirely on your device | On device (matching only; the list itself is not transmitted) | **No** |
| Device information (model, Android version, Android ID) | To associate detection history with the device | On device | **No** |
| Accelerometer/gyroscope readings | To tell movement from rest (reduces false positives) | On device | **No** |

The app does **not** collect your name, phone number, e-mail address, contacts, or advertising ID.
It contains **no advertising SDK and no analytics SDK.**

---

## 4. Retention and deletion

- Detection history stays on your device.
- **Free use**: records older than 30 days are deleted automatically (once a day).
- **With the paid feature**: automatic deletion is disabled. Records stay until you delete them.

> ⚠️ **Corrected 2026-09-01**: an earlier version said history stayed "until you delete it".
> In fact the app has deleted records older than 30 days since the first release.
> The two lines above are the correct description.
- You can delete history from the app's settings. **Uninstalling the app removes the data on the device.**
- You may export the history database to device storage for evidentiary purposes.
  **Exported files contain location data** — handle them with care.

---

## 5. When data does leave the device (all disabled by default)

| Feature | Destination | What is sent | Default |
|---|---|---|---|
| External sync (cloud backup) | Google Firebase Realtime Database operated by us | Detection history, location, device information | **Off**. The Play build ships without any endpoint, so it cannot be enabled |
| Vendor lookup | `api.macvendors.com` (third party) | **Only the first 3 bytes** of a MAC address (the manufacturer part). The device-identifying second half is never sent | **Off** |
| Notification relay | `ntfy.sh` | Alert text | **Off** (family build only; the public build contains no endpoint) |

> 🔒 **The Google Play build contains no external-sync endpoint at all.**
> Endpoints are supplied only at build time and are empty in the Play build. When empty,
> the app connects to no server (enforced by regression tests).

### 5.1 Cross-border transfer

If you enable external sync, data is stored with **Google LLC (United States)** on Firebase.
- Destination country: **United States**
- Safeguards: Google's [Data Processing Terms](https://firebase.google.com/terms/data-processing-terms)

**Enabling external sync is treated as your consent to this transfer.**
If you do not consent, leave it disabled (it is disabled by default). **All detection features work with it disabled.**

---

## 6. Data collected by Google Play

If you obtain the app from Google Play, **Google collects crash and ANR records**, which we view as
aggregate statistics. This is a Google Play mechanism, not a collection performed by us.

If you use the in-app purchase (evidence report export and history retention),
**the purchase and payment are handled entirely by Google Play.**
This app never receives card numbers or any payment details.
The only thing the app stores on your device is a boolean: whether the purchase is active.

---

## 7. Security

- Data is stored in the app's private storage on the device.
- If external sync is enabled, traffic is encrypted with TLS.
- Access to the sync destination is restricted to our administrator.

---

## 8. Your rights

You may request disclosure, correction, suspension of use, or deletion of your personal data.
Contact us at the address in Section 1.
**If you have not enabled external sync, we hold none of your data** — all of it is on your device.

---

## 9. Children

This app is not directed at children under 13.

---

## 10. What this app cannot do (important)

- It **cannot detect every tracking device.** Devices that emit no radio signal, or that actively hide,
  are undetectable in principle.
- Results are **informational** and do not establish the presence or absence of danger.
- **If you feel you are in danger, contact the police and specialist support services.**
  This app is not a substitute for emergency services.

---

## 11. Changes

We will announce changes in the app and on this page.

**Last updated: August 30, 2026**
