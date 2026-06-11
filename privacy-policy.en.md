---
title: Privacy Policy
---
# Privacy Policy — Ichigyo

Operator: **Rekid Inc. (Rekid株式会社)**
Last updated: 2026-06-11

Ichigyo ("the app") is a one-line journaling app for people who have never managed to keep a diary going. Your diary belongs to you. The app is built so that this is true in its mechanics, not just its promises. This policy explains, in plain language, what we collect, what we deliberately do not collect, and how your data is handled.

---

## 1. What we do not collect

We want to start with what we leave alone.

- **Your diary entries.** The lines you write are never stored on our servers.
- **Your photos.** Photos attached to an entry are never stored on our servers.
- **Your mood values.** Your five-level mood selections are never stored on our servers.
- **Accounts and email.** There is no sign-up. We never ask for your name or email address.

This is a design choice and also a technical one. Sending diary text, mood values, or photo data to our analytics is made impossible at the level of the code's type definitions.

## 2. Data on your device

Your journal — entries, moods, photos, and settings — lives only in a database (SQLite) on your device. That is the single source of truth. The app works fully offline.

**Backup (optional, manual):** When you choose to create a backup, the app bundles your on-device data into a file and opens your operating system's share sheet. You can then save that file to your own iCloud Drive (iOS), Google Drive, or any destination you like. You choose the destination; we cannot access the file.
> In the current version, backup is a manual action. Automatic sync is being considered as a future feature.

## 3. How data is handled when generating AI reflection letters

The app can generate a weekly "letter" in which an AI reflects on your past week. This feature deserves a careful explanation.

- **Opt-in is required.** It is off by default. It only runs after you explicitly enable it on screen. Until you do, nothing leaves your device for this purpose.
- **Data is sent only at the moment of generation.** When a letter is generated, the entries for the period (text, date, mood) are sent through a relay we operate (a proxy running on Cloudflare Workers) to the AI provider's API (OpenAI).
- **Our relay does not retain anything (zero-retention).** The proxy receives the request, forwards it to the API, and returns the result. It does not log or store your diary text or the generated letter on the server.
- **Your content is not used for training.** We use the provider's API in a configuration where submitted content is not used to train models.
- **The result is stored on your device.** The finished letter is saved only in your device's database.
- **You can stop at any time.** Choosing not to use this feature is always yours. If you never enable it, nothing leaves your device for letter generation.

## 4. Analytics (PostHog)

To improve the app, we may collect anonymous usage data (via PostHog).

- We collect **behavioral metadata only** — for example, that an entry was saved, that a letter was opened, that the paywall was shown, plus minimal context such as whether a photo was attached.
- It **never includes** your diary text, mood values, or photos. As noted above, this is enforced at the type level in the code.
- In any build where the analytics key is not configured, this collection is **fully disabled** — the analytics client is never even created.

## 5. Purchase information (RevenueCat)

We use RevenueCat to manage Premium (an annual subscription).

- Billing happens through the App Store / Google Play. The app never touches your credit card details.
- RevenueCat handles the purchase and receipt information issued by the store, together with an anonymous identifier it assigns, in order to manage your subscription state. None of this is tied to your name or email.

## 6. Notifications

Notifications are **local only**, scheduled on your device. There is no push server, and we send nothing identifying you to our servers for the purpose of notifications.

## 7. Taking your data with you, and deleting it

- **Markdown export:** You can export all entries as date-ordered Markdown files in a zip that **includes your attached photos**. It is a deliberate, lock-in-free exit for moving your data elsewhere.
- **Backup:** You can save your on-device data as a file to any destination you choose (see Section 2).
- **Deletion:** Uninstalling the app removes all on-device data. Because your diary text never existed on our servers in the first place, there is no separate deletion request to make. Backup files you placed in your own storage (iCloud/Drive, etc.) should be deleted there by you.

## 8. GDPR (for users in the EU/EEA)

Because the app does not retain diary text on our servers, the personal data we process is limited. With that in mind:

- **Legal basis for processing:** The temporary transmission of data for AI letter generation relies on your **consent** (opting into the feature). Purchase processing relies on **performance of a contract** (providing the service).
- **Data portability:** Markdown export lets you take your data in a machine-readable format at any time.
- **Erasure (right to be forgotten):** Uninstalling the app erases on-device data. Because we do not retain your content, no further action is needed.
- **Right to lodge a complaint:** You have the right to lodge a complaint with the data protection supervisory authority in your place of residence or where an alleged infringement occurred.

## 9. Children's privacy

The app is not directed to children under 13. We do not knowingly collect personal data from children under 13.

## 10. Changes to this policy

We may revise this policy as needed. For significant changes, we will give notice in the app or on this page. The revision date appears at the top of this page.

## 11. Contact

For questions about this policy, please contact us.

Email: **contact@rekid.co.jp**
Operator: Rekid Inc. (Rekid株式会社)
