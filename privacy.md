---
title: Privacy Policy
---

# Privacy Policy

**Effective date:** May 21, 2026
**Last updated:** August 17, 2026

This Privacy Policy explains how Turntsol ("we", "us", or "WagerBrah") collects, uses, and protects your information when you use the WagerBrah mobile application (the "App"). By using the App, you agree to the practices described here.

If you do not agree with this Policy, do not use the App.

> **What changed on August 17, 2026:** the App now includes optional ads, an optional Pro subscription, and product analytics. Sections 2.2, 2.3, 3, 4.2, 4.4 and 6 were updated to describe the advertising, subscription, and analytics providers involved and the controls you have over them.

---

## 1. Who we are

WagerBrah is operated by Turntsol, based in California, United States. You can reach us at support@turntsol.com for any privacy-related question.

---

## 2. What we collect

### 2.1 Information you give us directly

- **Account info:** if you sign up with email/password, we collect your email address and a password (stored as a one-way hash by our authentication provider — we never see your plaintext password).
- **Profile info:** display name, username, and a numeric tag we assign to disambiguate identical usernames.
- **Group activity:** the names of groups you create or join, the people you add to those groups (including names you give to "guest" non-user participants), and game session activity (rounds, bets, scores, results).
- **Balances:** running tabs you record between yourself and other group members. These are informational records of agreed IOUs only — see Section 4 of the [Terms of Service](./terms).
- **Friend connections:** people you add as friends within the App, and friend requests you send or receive.

### 2.2 Information collected automatically

- **Account session:** a session token tied to your account, stored locally on your device so you stay signed in.
- **App identifiers:** a random per-install identifier created by our analytics and crash-reporting SDKs. It is not derived from your name or email.
- **Advertising identifier (only when ads are enabled for you):** if you use the free tier, the ad SDK (Google AdMob) may access your device's advertising identifier (IDFA on iOS — only if you allow it in the App Tracking Transparency prompt — or the Android Advertising ID). Pro subscribers do not see ads and this identifier is not used for them.
- **Usage analytics:** which screens you open and which features you use (for example "started a session", "opened the paywall", "settled a tab"), the app version, device model and OS version, country/region, and coarse timing. Amounts are recorded only as numbers — we never send group names, bet terms, display names, usernames, or emails to analytics.
- **Crash diagnostics:** if the App crashes or hits an error, diagnostic information (stack trace, device model, OS version, app version, and a breadcrumb trail of recent screens/actions) is sent to our crash-reporting provider so we can fix bugs. This does not include your name, contacts, or session content.
- **Purchase state:** if you subscribe to Pro, our subscription provider records the subscription's status (active / trial / cancelled / expired) and its expiry date against your account ID. We never receive your card number or store login.
- **Camera (only while you use it):** the "Scan friend QR code" feature uses your camera to read a QR code shown on a friend's phone. Frames are processed on-device and are never uploaded or stored.

### 2.3 What we do NOT collect

- Location, contacts, microphone, photos, calendar, or health data.
- Browsing history or activity on other apps.
- Financial information — we do **not** process payments ourselves. Subscription payments are handled entirely by Apple (App Store) or Google (Google Play). Money settlement between users for the IOUs recorded in the App happens outside the App.

---

## 3. How we use your information

We use what we collect only to provide, maintain, and support the App:

- Authenticate you and keep you signed in across sessions.
- Display your profile, groups, sessions, and friends to you and the people you've connected with.
- Sync your activity across your devices.
- Diagnose bugs and improve App stability.
- Understand, in aggregate, which features people use so we can prioritise improvements.
- Show ads to free-tier users, and verify rewarded-ad completions so we can grant the promised credit.
- Deliver the Pro subscription you purchase (unlock features, honour trials, restore purchases on a new device).
- Communicate with you about account-related matters (e.g., password resets you request).

We do **not** sell your personal information, share it with data brokers, or use it to train AI models. Ad personalisation is performed by Google AdMob under its own policies; you can limit it as described in Section 6.4.

---

## 4. How we share your information

### 4.1 With other users of the App

By design, when you join a group, your display name (or chosen username) is visible to other members of that group, along with your participation in the sessions and balance entries you create with them. Friend connections are visible to the two parties involved.

### 4.2 With service providers

We use the following providers to operate the App. Each handles data only for the purposes described:

- **Google Firebase** — authentication, data storage (Cloud Firestore), Cloud Functions, and **Firebase Analytics** (product usage analytics as described in 2.2). See [Firebase's privacy info](https://firebase.google.com/support/privacy) and [Google's Privacy Policy](https://policies.google.com/privacy).
- **Google AdMob** — serves ads to free-tier users and verifies rewarded-ad completions. AdMob may use the advertising identifier and ad-interaction data to select and measure ads. See [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).
- **RevenueCat** — manages Pro subscriptions across the App Store and Google Play (purchase validation, entitlement status, restore). RevenueCat receives your account ID and store transaction identifiers, never card details. See [RevenueCat's Privacy Policy](https://www.revenuecat.com/privacy).
- **Sentry** — crash and error reporting as described in 2.2. See [Sentry's Privacy Policy](https://sentry.io/privacy/).
- **Apple App Store / Google Play** — process subscription payments under their own terms and privacy policies. We receive only confirmation that a purchase happened.

### 4.3 For legal reasons

We may disclose your information if required by a valid legal process (e.g., subpoena), or to protect against fraud, abuse, or threats to the safety of users.

### 4.4 We do NOT share with:

- Data brokers.
- Marketing partners or list sellers.
- Anyone for purposes other than those in 4.2.

Under some U.S. state privacy laws, allowing an ad network to use an advertising identifier for personalised advertising can count as "sharing" for cross-context behavioural advertising. Section 6.4 explains how to opt out.

---

## 5. Data retention

- **While your account is active:** we keep your data so the App works.
- **When you delete your account:** we delete your profile, friend graph, and pending friend requests within 24 hours. In groups you were a member of, your name is replaced with "Former member" (with a random 4-character suffix) so other members' history remains accurate without exposing your identity. Records that include you (like settlements between you and other members) keep numeric amounts intact but no longer show your name. Your account ID is also logged out of our subscription and analytics providers so future events aren't tied to it.
- **Analytics and crash data:** retained by Firebase Analytics for up to 14 months and by Sentry for 90 days, then deleted or aggregated.
- **Backups:** automated daily backups of our database are retained for 7 days, after which they are permanently deleted. So fully purged within ~7 days of deletion.

---

## 6. Your rights and controls

### 6.1 All users

- **Access and correction:** you can view and edit your profile at any time in the App's Profile screen.
- **Deletion:** you can permanently delete your account from the App's Profile screen → Danger zone → "Delete my account". See [Terms of Service Section 7](./terms) for what this does.
- **Subscriptions:** manage or cancel Pro at any time in your Apple ID or Google Play subscription settings. Cancelling stops renewal; access continues to the end of the paid period.

### 6.2 California residents (CCPA / CPRA)

You have the right to:
- Know what personal information we have about you.
- Request deletion (built into the App as above).
- Opt out of the "sale" or "sharing" of personal information. We do not sell personal information. To the extent personalised advertising counts as "sharing", you can opt out using the controls in 6.4.
- Non-discrimination for exercising these rights — we do not differentiate.

Contact support@turntsol.com to exercise any of these rights.

### 6.3 EU/UK residents (GDPR / UK GDPR)

You have the rights of access, rectification, erasure (deletion), restriction of processing, data portability, and objection. Our lawful bases are: performance of our contract with you (providing the App and any Pro subscription), your consent (advertising identifiers and personalised ads, where consent is required), and our legitimate interest in keeping the App stable and understanding aggregate usage.

Contact support@turntsol.com to exercise any of these rights or to lodge a complaint with your local Data Protection Authority.

### 6.4 Advertising and analytics controls

- **iOS:** decline the App Tracking Transparency prompt (or turn it off later in Settings → Privacy & Security → Tracking) and ads will be served without your IDFA.
- **Android:** Settings → Google → Ads → "Delete advertising ID" or "Opt out of Ads Personalization".
- **Go Pro:** subscribers see no ads and no advertising identifier is used.
- **Analytics:** you can ask us to stop analytics collection for your account by emailing support@turntsol.com; deleting your account also ends it.

---

## 7. International data transfers

The App's backend is operated using Google Firebase, which may store and process data in the United States. Our other providers (Google AdMob, RevenueCat, Sentry) also process data in the United States. If you use the App from outside the United States, your data will be transferred to and processed in the U.S. under those providers' standard contractual safeguards. By using the App, you consent to that transfer.

---

## 8. Children's privacy

WagerBrah is not directed to children under 13 (or under 16 in EEA countries), and the App is rated for older audiences on both stores. We do not knowingly collect information from children under those ages, and we configure our ad provider not to serve child-directed advertising. If you believe a child has provided us with information, contact support@turntsol.com and we will delete it.

---

## 9. Security

We use reasonable security measures to protect your data:
- Encrypted connections (HTTPS / TLS) between the App and our servers.
- Server-side access rules that prevent users from reading data that doesn't belong to their groups.
- Password hashing handled by our authentication provider (Google Firebase Auth).

No system is perfectly secure, however. You are responsible for keeping your account password confidential.

---

## 10. Changes to this Policy

We may update this Policy from time to time. The "Last updated" date at the top reflects the most recent revision. If we make material changes, we will surface a notice in the App. Continued use of the App after the effective date of a revision constitutes acceptance of the updated Policy.

---

## 11. Contact

For privacy questions or to exercise your rights, contact: **support@turntsol.com**

---

[← Back to Legal Index](./)
