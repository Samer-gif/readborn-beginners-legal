---
layout: default
title: Privacy Policy
---

# Privacy Policy

**ReadBorn: Learn to Read**
**Effective Date: April 24, 2026**

## Introduction

Welcome to ReadBorn: Learn to Read ("the App"), a phonics-first reading app for children ages 4–6 available on iOS and as a web app at [theaiconveyor.com/readborn-beginners](https://theaiconveyor.com/readborn-beginners/). Your child's privacy is important to us. This Privacy Policy explains how we collect, use, and protect information when you use either version of our App.

This App is designed for children and families. We are committed to complying with the Children's Online Privacy Protection Act (COPPA). An adult parent or guardian (18+) must create the account used by the child, confirm a parental attestation at signup, and clear a parental gate (an arithmetic challenge) before purchasing a subscription or opening any external link.

## Information We Collect

### iOS Version — On-Device Only

The iOS version stores all game data locally on your device using an on-device database. This includes game progress, unlocked biomes, word mastery, collected creatures, and settings. This data never leaves your device and is not transmitted to any server operated by us.

### Web Version — Account & Progress

The web version requires a parent or guardian to create an account with an email address and password. We store the following on our servers:

- Parent/guardian email address and a hashed password (never the plaintext password)
- Parent's date of birth, used once at signup to confirm age 18+ and then discarded (we do not persist the DOB)
- Parental attestation flag and timestamp (the checkbox confirming you are the parent or guardian)
- Game progress, unlocked biomes, completed stories, word mastery, collected creatures, daily streak
- Settings (voice speed, font size, tap-only mode)

We do **not** collect information directly from children. The account is a parent's account that the child uses under supervision.

### Voice Recognition (Web Version Only)

When your child sounds out a word, the web version uses the browser's built-in **Web Speech API** to transcribe the audio. In Chrome and Chromium-based browsers, this audio is transmitted to **Google's speech recognition service** for processing. Google acts as a service provider under their standard data processing terms and does not retain the audio for advertising or model training. If you prefer not to use cloud-based voice recognition, you can enable **tap-only mode** in Settings, which disables the microphone entirely and lets the child advance through words by tapping letters instead.

The iOS version uses on-device speech recognition and does not transmit audio anywhere.

### Camera (Optional — "See creature walk around")

Both versions include an optional AR feature that briefly uses your device camera to show a hatched creature walking over the camera feed. The camera stream is processed entirely on-device and is never stored or transmitted. You can skip this feature on any story.

### Subscription Information

The App offers optional premium subscriptions ($3.99/month or $27.99/year):

- **iOS version** — managed entirely through Apple's App Store. We receive no payment details from Apple, only an entitlement flag that the subscription is active.
- **Web version** — managed through **Stripe**. Stripe collects and stores payment information according to their own privacy policy; we receive only a subscription identifier, status, and renewal date.

Please refer to:

- [Apple's Privacy Policy](https://www.apple.com/legal/privacy/)
- [Stripe's Privacy Policy](https://stripe.com/privacy)
- [Google's Privacy Policy](https://policies.google.com/privacy) (relevant for Web Speech API)

## Information We Do NOT Collect

- We do **not** collect personal information directly from children
- We do **not** use analytics or tracking SDKs
- We do **not** display advertisements
- We do **not** share any data with third parties for marketing purposes
- We do **not** collect location data
- We do **not** collect photos, contacts, or any device sensor data (other than microphone audio that you grant when sounding out words, and camera frames during the optional AR animation — both described above)
- We do **not** use behavioral profiling on minors

## Data Storage and Security

iOS progress is stored locally on the device. Web progress is stored in a PostgreSQL database on our VPS, isolated from other tenants by Unix-level ownership and per-database roles. Connections use TLS. Passwords are stored as bcrypt hashes.

If you delete the iOS App, all locally stored data is removed. If you delete your web account (contact us at the email below), we remove your account row and every progress record associated with it. Stripe subscription data is retained by Stripe per their own retention policy.

## Children's Privacy (COPPA Compliance)

We take children's privacy seriously. The App:

- Does not collect personal information directly from children under 13
- Does not include third-party advertising
- Does not include social media integration accessible to children
- Uses a parental gate (arithmetic challenge) to protect access to external websites, subscription purchases, account-destructive actions, and (on web) the tap-only toggle
- Requires a parental attestation and age-18+ confirmation at web signup

## Parental Controls

Parents can access settings through a parental gate that requires solving an arithmetic problem (two two-digit addends). This ensures children cannot accidentally:

- Access external websites
- Make subscription purchases
- Clear pet collection or reset all progress
- Toggle between voice and tap-only modes

## Third-Party Services

The App uses the following third-party services:

| Service | Purpose | Version | Privacy Policy |
|---|---|---|---|
| Apple App Store | iOS app distribution and payments | iOS | [Link](https://www.apple.com/legal/privacy/) |
| Stripe | Subscription management for web | Web | [Link](https://stripe.com/privacy) |
| Google (Web Speech API) | Voice recognition for sounding out | Web (default mode) | [Link](https://policies.google.com/privacy) |

## Changes to This Policy

We may update this Privacy Policy from time to time. We will notify users of any material changes by updating the "Effective Date" at the top of this policy.

## Contact Us

If you have any questions about this Privacy Policy, or to delete your web account, please contact us at:

**Email**: convoyeurapp@gmail.com
