# How to Fix Multi-Factor Authentication (MFA) Push Notification Delays

* **Article ID:** `KB-IAM-204`
* **Last Updated:** December 2026
* **Applies To:** iOS and Android Mobile Authenticator Apps
* **Target Audience:** End Users and IT Helpdesk Agents

---

## Problem Summary

When signing in to Single Sign-On (SSO) applications, the Multi-Factor Authentication (MFA) push prompt either arrives several minutes late or does not appear on your mobile device until you manually open the authenticator app.

### Common Causes

* Aggressive mobile battery optimization or background data restrictions blocking push notifications
* Unstable Wi-Fi to cellular network handoffs
* Device clock drift causing time-based verification tokens to fall out of sync

---

## Quick Workaround (Sign In Immediately)

If you need to sign in right away while troubleshooting push notifications, use a **6-digit verification code** instead:

1. On the desktop sign-in screen, click **Verify with something else** (or **Enter a verification code**).
2. Open the **Authenticator App** on your mobile device.
3. Locate your corporate account and enter the **6-digit code** displayed on screen before the 30-second timer resets.

---

## Step-by-Step Resolution

Follow the steps below for your mobile operating system to restore instant push notifications.

### Option A: Fix Push Delays on iOS (iPhone)

1. **Enable Notifications:**
   * Open **Settings** > **Notifications** > **Authenticator**.
   * Confirm **Allow Notifications** is turned **On** and set Banner Style to **Persistent**.
2. **Allow Background App Refresh:**
   * Open **Settings** > **General** > **Background App Refresh**.
   * Verify that Background App Refresh is enabled for both **Wi-Fi and Cellular Data** and toggled **On** for the Authenticator app.
3. **Disable Low Power Mode:**
   * Open **Settings** > **Battery** and toggle **Low Power Mode** to **Off** (Low Power Mode pauses background push listeners).
4. **Sync Device Time Automatically:**
   * Open **Settings** > **General** > **Date & Time** and confirm **Set Automatically** is turned **On**.

---

### Option B: Fix Push Delays on Android

1. **Remove Battery Restrictions:**
   * Open **Settings** > **Apps** > **Authenticator** > **Battery**.
   * Select **Unrestricted** (do not use *Optimized* or *Restricted*, which delay background push services).
2. **Allow Background Data Usage:**
   * Open **Settings** > **Apps** > **Authenticator** > **Mobile data & Wi-Fi**.
   * Turn **On** both **Background data** and **Unrestricted data usage**.
3. **Sync Time Inside the App:**
   * Open the **Authenticator App** > tap the **Menu icon (three dots)** > **Settings** > **Time correction for codes** > **Sync now**.

---

## Verify the Fix

1. Open a private/incognito browser window and navigate to your corporate SSO portal (`https://example-identity.com`).
2. Enter your username and password, then click **Send Push**.
3. Confirm that the approval prompt arrives on your locked phone screen within **3 to 5 seconds**.

---

## When to Contact IT Support

If push notifications still fail after completing the steps above—or if you recently replaced your mobile device and no longer have access to your previous phone—contact the IT Service Desk to reset your MFA enrollment:

* **Self-Service Ticket Portal:** `https://example-corp.com`
* **Information to Include:** Your corporate email address, phone model, OS version, and any error code displayed on screen

---

## Related Documentation

* [Quickstart: Integrate OAuth 2.0 SSO in 10 Minutes](./02-developer-quickstart.md)
* [Getting Started with Enterprise AI Copilot](./07-end-user-onboarding-guide.md)
