# Privacy Policy for MemoryAI

**Effective Date: 2026-03-10**
**Last Updated: 2026-12-04**

Thank you for using MemoryAI! This Privacy Policy explains how we handle your information when you use our mobile application. Your privacy is our top priority, and we are committed to protecting it. This policy is compliant with the General Data Protection Regulation (GDPR) and applicable Italian data protection laws.

This policy is available in [English](index.md) and [Italian](privacy-policy-it.md).

---

## In short

MemoryAI is a private, offline-first application. All your data — including notes, voice recordings, images, and AI interactions — is stored locally on your device by default. **We have no backend infrastructure that receives your information.** The app's network activity is limited to: downloading AI model files from third-party repositories (e.g., HuggingFace) or, on Android, receiving the first one through Google Play; if you choose to enable it, backing up your data to your personal cloud storage (Google Drive on Android, iCloud on iOS); if you turn on Web search and switch on the globe in a chat, sending the words of that message, or the address of a page you paste, to a search service (You.com, or Wikipedia); if you connect the app to a computer of your own and choose one of its models, sending that chat to that computer; if you accept the in-app "Notifications" prompt, registering this device with our notification provider (Google's Firebase Cloud Messaging; OneSignal in versions before 1.0.70), so we can deliver messages to it; sending usage statistics to TelemetryDeck and crash reports to Sentry, neither of which contains the content you create; the technical usage data that Google ML Kit, the library that recognizes text in images, sends to Google (never your images or the recognized text); on Android, asking Google Play whether an app update is available; reading from our site two small settings files, with requests that hold nothing about you; and, on Android versions before 1.0.55 and only with your consent, sending usage data to Google Analytics for Firebase.

---

## 1. Data Controller

The data controller for the MemoryAI app is:

**Facchinits**
Email: postmaster@facchinits.it

Bug Reports & Feature Requests: [github.com/alessandrofacchini/memoryai-feedback](https://github.com/alessandrofacchini/memoryai-feedback/issues)

If you are located in the European Union, you may also contact your local data protection supervisory authority. For users in Italy, this is the **Garante per la protezione dei dati personali** ([www.garanteprivacy.it](https://www.garanteprivacy.it)).

---

## 2. Legal Basis for Processing

We process your data based on the following legal grounds under GDPR Article 6:

- **Your Consent (Art. 6(1)(a)):** When you use our app and grant device permissions (microphone, camera, storage), you consent to the local processing of your data as described in this policy. If you choose to enable the cloud backup feature, you explicitly consent to your data being uploaded to your personal cloud storage account. If you accept the in-app "Notifications" prompt, you consent to the processing by our notification provider (Google's Firebase Cloud Messaging; OneSignal in versions before 1.0.70) described in Sections 3, 5 and 9. On Android versions before 1.0.55, accepting the earlier "Privacy & Notifications" prompt also means consenting to the collection of usage data by Google Analytics for Firebase described in Sections 3 and 9. Section 10 explains how to withdraw this consent.
- **Contractual Necessity (Art. 6(1)(b)):** The processing is necessary to provide the app's core features, such as RAG, local AI model interactions, and voice transcription.

---

## 3. Information We Process

MemoryAI does **not** collect, transmit, or store any of your personal data or user-created content on **our** servers. All data you create and use within the app is processed and stored **on your device** by default. This includes:

- **Text and Document Inputs:** Any text you type or documents you import for the RAG (Retrieval-Augmented Generation) functionality.
- **Voice Inputs:** Voice recordings you create for transcription or to interact with the AI. These are processed entirely on-device.
- **Image Inputs:** Images you select from your device for text recognition or to be included in your notes.
- **AI Model Interactions:** Your conversations and interactions with the local large language models (LLMs), which run entirely on your device.
- **LoRA Adapter Files:** Custom LoRA adapter files (e.g., .gguf format) that you import into the app's local storage to customize AI model behavior.
- **Backup Data:** If you enable the cloud backup feature, the app creates a copy of your data and uploads it to your personal cloud storage account (Google Drive on Android, iCloud on iOS). See Section 5 for details.
- **Web Search (optional, off by default):** If you turn on Web search in Settings and switch on the globe in a chat, the words of your message are sent from your device to a search service (You.com, or Wikipedia when it does not answer), and a page whose address you paste is fetched from its site. These services handle the request under their own privacy policies. We do not receive, log or store these requests. Your chats, files and memories stay on your device. With the globe off, no search is made.
- **A Model on Your Own Computer (optional):** If you connect the app to a computer you choose (for example one running Ollama or LM Studio) and select one of its models, the messages of that chat, with the files attached to them, are sent to that computer over your network, at the address you entered. We do not receive them.
- **Push Notification Data (optional):** If you accept the in-app "Notifications" prompt, the app registers this device with our notification provider, Google's Firebase Cloud Messaging: a push token and a Firebase installation ID are created for this installation of the app, and the device is subscribed to a few delivery lists — all users, the app's language, the platform, and the fact that no AI model has been loaded on the device yet. No identifier of yours, no model name and no usage data are sent. This data is used only to deliver notifications to you in your language. In versions before 1.0.70 the provider is OneSignal, which receives more data (Section 5). See Sections 5 and 9 for details.
- **App Preferences:** Settings and preferences you configure within the app (e.g., language selection, theme).

We collect **minimal usage analytics** through TelemetryDeck, a privacy-first analytics service based in the European Union (Germany). These analytics help us understand how the app is used and improve it. They are keyed to a **random identifier** that the app generates the first time it runs and keeps on your device; TelemetryDeck receives only a **one-way hash** of this identifier, never the identifier itself. The identifier is not linked to your name, account, phone number or your device's hardware identifiers. The data contains no IP addresses and never contains what you write, say or import. Examples of signals include: "the app was opened," "a model was loaded," "a message was sent" (never the message itself). For more details, see Section 9. You can learn more about TelemetryDeck's privacy practices at [telemetrydeck.com/privacy](https://telemetrydeck.com/privacy/).

We also use **Sentry** for crash and error diagnostics. Sentry is used only to help us detect, investigate, and fix app failures; it is **not** used for product analytics. We configure Sentry to minimize the data sent, disable default personally identifiable information collection, and filter or redact diagnostic payloads before submission. We do **not** intentionally send your prompts, messages, document contents, backup contents, or authentication tokens to Sentry. No user-created content is sent to any server owned or operated by MemoryAI unless you explicitly choose to back up to your personal cloud storage or share content via the Share feature (see Section 5).

**Reporting a reply (from version 1.0.73).** Under every AI reply there is a flag with which you can report to us a reply that is offensive, dangerous or wrong. A report leaves the phone only when you send it, and it travels through Sentry: it holds the reason you choose, the note you may write, the name of the AI model that gave the reply (never that of a model on your own computer), whether Kid Mode was on, and the technical metadata of an error report (the phone's model, the operating system's version, the app's version and sanitised technical context). It does **not** hold the reply's text, your question or the chat. Through TelemetryDeck we also count that a report was sent, with its reason and the model's name.

**Check for important updates (Android, from version 1.0.73).** When Google Play has an update for your phone, the app reads from our site (hosted on GitHub Pages, GitHub, Inc., United States) a file with a single number: the lowest version of the app we mean to keep in use. The request holds nothing about you or your device; as with any web page, the service that hosts the site sees the IP address it comes from. If your version is older than that number, the app asks you to update through Google Play before you go on. From version 1.0.84 the app reads the same file once more before it asks you to rate it on the store: a line of the file can switch that request off. This request too holds nothing about you or your device.

**The first AI model through Google Play (Android, from version 1.0.83).** On a new installation the first AI model can reach your phone through Google Play, the service that installed the app, instead of a third-party repository: Google Play sends the file that suits the phone's memory, when the app asks for it at its first opening on Wi-Fi, or on some phones together with the installation. The delivery is Google Play's own, carried out by the Play Store on your phone under Google's privacy policy ([policies.google.com/privacy](https://policies.google.com/privacy)), as for the installation and the updates of the app: the app adds nothing about you to it. Before asking, the app reads from our site (hosted on GitHub Pages, GitHub, Inc., United States) a small settings file that says whether this delivery is switched on. The request holds nothing about you or your device; as with any web page, the service that hosts the site sees the IP address it comes from.

**Check for a newer version (iPhone).** When it opens, the iPhone version asks Apple's App Store which is the latest version of the app, to tell you when an update is there. The request holds the app's identifier, a country code and a language code, and nothing about you; as with any request, Apple sees the IP address it comes from.

On **Android versions before 1.0.55 only**, if you accepted the earlier in-app "Privacy & Notifications" prompt, we also use **Google Analytics for Firebase**, provided by Google. Those versions switch collection off when the app starts and switch it on only if you have accepted. Once you accept, the app turns collection on and, through Google Consent Mode, tells Google that you have granted consent for analytics storage, ad storage, ad user data and ad personalization (the signals analytics_storage, ad_storage, ad_user_data and ad_personalization). The app records two events — that you completed onboarding, and that you sent a message (only the first message of each session, never its content) — and the app language, in addition to the app events that Firebase records automatically. We use this data to measure the effectiveness of our advertising campaigns on Google Ads (conversion tracking). **Version 1.0.55 and later do not contain Google Analytics for Firebase** and do not use the advertising ID: updating the app ends this collection. Google Analytics for Firebase is not used on iOS. See Sections 5, 7, 8 and 9 for details.

---

## 4. Device Permissions

To provide its core features, MemoryAI may request the following device permissions:

| Permission | Purpose |
|---|---|
| **Microphone** | To record voice inputs for transcription and AI interactions. |
| **Camera** | To capture images for text recognition and note-taking. |
| **Storage / Photos** | To access images from your gallery, to import LoRA adapter files, and to store app data locally. |
| **Network / Internet** | To download AI model files from third-party repositories (e.g., HuggingFace); if enabled, to back up and restore your data via cloud storage; to send the usage statistics, crash reports and notification data described in Section 3; and for the technical data that Google ML Kit sends to Google (Section 9). No data is sent to MemoryAI servers. |
| **Google Account (Android)** | Required only if you enable the Google Drive backup feature. Used to authenticate with your Google account and access your Google Drive storage. |
| **Notifications** | Required only if you choose to enable push notifications. Used by the operating system to display messages we send via our notification provider (Google's Firebase Cloud Messaging; OneSignal in versions before 1.0.70). You can revoke this permission at any time without affecting any other feature of the app. |

You can revoke any of these permissions at any time through your device's system settings. Revoking a permission may disable the corresponding feature but will not affect the rest of the app.

---

## 5. How We Use Your Information

All AI processing of your content happens **locally on your device**. We use the data you provide to:

- Enable the core features of the app, such as note-taking, RAG, and interacting with local AI models.
- Transcribe your voice recordings on-device.
- Recognize and extract text from your images on-device.

The content you create in the app is never used for advertising or profiling. The usage statistics and crash reports described in Section 3 serve only to improve the app. On Android versions before 1.0.55, if you have given your consent, Google Analytics for Firebase is also used to measure the effectiveness of our advertising campaigns.

### Cloud Backup and Restore

MemoryAI offers an **optional** cloud backup and restore feature to help you safeguard your data or transfer it between devices:

- **On Android**, your data is backed up to your personal **Google Drive** account.
- **On iOS**, your data is backed up to your personal **iCloud** account.

This feature is **not enabled by default** — you must explicitly choose to create a backup or restore from one. When you initiate a backup, a copy of your app data (notes, conversations, preferences, and related content) is uploaded to your personal cloud storage account. MemoryAI does not have access to your cloud storage account and cannot read, modify, or delete your backups. Your backed-up data is subject to the privacy policies and security practices of Google or Apple, respectively.

You can delete your cloud backups at any time through Google Drive or iCloud directly.

### Sharing and Exporting

When you use the **Share/Export feature**, your conversation data is passed to your device's native share functionality (via the operating system's share sheet). From there, the data may be sent to other apps or services that you choose. MemoryAI has no control over how those third-party apps handle your data.

### Push Notifications

MemoryAI offers **optional** push notifications to inform you about new features, model updates, and app improvements. This feature is **not enabled by default** — it starts only if you accept the in-app "Notifications" prompt, and messages are shown only if you also allow notifications when the operating system asks.

From version 1.0.70 we use **Firebase Cloud Messaging**, a service of Google (Google LLC, United States, and Google Ireland Limited), as our notification delivery provider. When you accept the prompt:

- The app registers this device with Firebase Cloud Messaging: Google creates a push token and a Firebase installation ID for this installation of the app, and Google's library sends the technical data a registration needs (such as the app's package name and version and the version of the operating system). As with any connection, Google's servers see the device's IP address. On iOS the token is linked to the one issued by Apple Push Notification service (APNs).
- The app subscribes the device to a few delivery lists ("topics"), so that we can send you relevant and localized notifications: one for all users, one for the app's language, one for the platform (Android or iOS), and one that means that no AI model has been loaded on the device yet — the app leaves it the first time you load a model.
- We do **not** share with Google, through this service, any of your notes, conversations, voice recordings, images, documents, backup contents, or any other content you create within the app; nor any identifier of yours, the name of the AI model you use, or what you do in the app. The random identifier used for usage statistics (see Section 3) is not sent to Firebase.

In this processing, MemoryAI acts as the **data controller** and Google acts as a **data processor** on our behalf, under the Firebase Data Processing and Security Terms.

**Versions before 1.0.70** (on the date of this page, the iPhone version is one of them) use **OneSignal** (OneSignal, Inc., based in the United States) instead, as a data processor under a Data Processing Agreement (DPA) compliant with GDPR. In those versions, when you accept the prompt, OneSignal receives: a device push token issued by Apple Push Notification service (APNs) on iOS or Firebase Cloud Messaging (FCM) on Android, if you allow notifications; a random identifier generated by the app — the same one used for usage statistics (see Section 3), sent as is, not hashed; tags with your app version (app_version) and the name of the AI model you last loaded (preferred_model); a record of your first completed chat and of your first imported document (never their content); and limited technical metadata such as app version, platform/OS version, language preference, country (derived from the IP address at registration) and timezone. When a device is updated to version 1.0.70 or later, the app removes OneSignal's push registration from the device, so that OneSignal can no longer reach it, and sends OneSignal nothing further. The record OneSignal holds for the device remains until we delete it: you can ask us to delete yours (Section 10), and we will delete all of them when the versions that use OneSignal are no longer in use.

You can disable push notifications at any time:

- in the app's Settings → Notifications, which also withdraws your consent (Section 10);
- through your device's system settings (iOS Settings → Notifications, or Android Settings → Apps → Notifications).

Turning notifications off in the app's Settings deletes this device's push token and withdraws your consent: our notifications can no longer be delivered to the device. In versions before 1.0.70 it unsubscribes your device from OneSignal's delivery list, and OneSignal then receives nothing further from the app. Turning notifications off in your device settings stops push messages from being shown. If you accepted the earlier "Privacy & Notifications" prompt, the app asks you once more with the new wording; if you decline, notifications are turned off in the same way. Notifications are off while Kid Mode is active (Section 11).

For more information, see:

- Privacy and security in Firebase: [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy)
- For versions before 1.0.70, OneSignal's privacy policy: [onesignal.com/privacy_policy](https://onesignal.com/privacy_policy) and GDPR documentation: [documentation.onesignal.com/docs/gdpr](https://documentation.onesignal.com/docs/en/gdpr-compliance)

---

## 6. Data Storage and Security

All your data is stored in a local database on your device by default. It is not encrypted by the app by default, but it benefits from your device's built-in security features (e.g., device encryption, lock screen).

If you use the cloud backup feature, your data is additionally stored in your personal Google Drive or iCloud account. The security of your backed-up data is governed by Google's or Apple's security practices, including their encryption standards for data in transit and at rest.

We recommend that you:

- Keep your device's operating system up to date.
- Use a strong device passcode or biometric lock.
- Do not install apps from untrusted sources.
- Secure your Google or Apple account with a strong password and two-factor authentication if you use the backup feature.

We take reasonable measures in app design to protect your data, but we cannot guarantee absolute security of your device or third-party cloud storage services.

---

## 7. Data Retention and Deletion

Your data is retained on your device for as long as you choose to keep it. You have full control over your data:

- **In-App Deletion:** You can delete individual notes, recordings, images, and conversation histories at any time from within the app.
- **Full Data Deletion:** Uninstalling the app will remove all app data from your device.
- **Cloud Backup Deletion:** If you have created cloud backups, uninstalling the app does **not** automatically delete those backups. You must delete your backups manually through Google Drive or iCloud. MemoryAI does not retain or have access to your cloud backups.
- **Notification Data:** If you accepted the in-app "Notifications" prompt (or the earlier "Privacy & Notifications" prompt), the push token and the Firebase installation ID are kept by Google on our behalf until they are deleted. Turning notifications off in the app's Settings deletes the token; Google removes deleted data from its systems within 180 days; on Android a token of a device that no longer connects expires by itself after 270 days. For versions before 1.0.70, your OneSignal record (the random identifier, the tags and milestones described in Section 5 and, if you allowed notifications, the push token) is retained by OneSignal on our behalf; you can ask us to delete it (Section 10), and we will delete all these records when those versions are no longer in use.
- **Google Analytics for Firebase (Android versions before 1.0.55):** If you accepted the earlier in-app "Privacy & Notifications" prompt on one of those versions, the usage data described in Section 3 is kept by Google for the period set in our Google Analytics settings.

We do not retain any copy of your data on our own servers, as we do not operate any.

---

## 8. International Data Transfers

MemoryAI does not transfer any of your data to its own servers, as we do not operate any.

However, if you choose to use the cloud backup feature, your data will be stored on servers operated by Google (for Google Drive) or Apple (for iCloud). These companies may store your data in data centers located outside your country of residence, including outside the European Economic Area (EEA). Google and Apple have their own mechanisms for ensuring compliance with international data transfer requirements, including Standard Contractual Clauses and other safeguards. For more information, please refer to their respective privacy policies:

- Google: [policies.google.com/privacy](https://policies.google.com/privacy)
- Apple: [apple.com/legal/privacy](https://www.apple.com/legal/privacy/)

Additionally, the downloading of AI model files from third-party repositories (e.g., HuggingFace) involves network requests to servers that may be located internationally. No personal data is transmitted during this process.

If you accept the in-app "Notifications" prompt, the data described in Section 5 is transmitted to **Google** (Firebase Cloud Messaging), which may process it in the United States and in the other countries where Google or its sub-processors have facilities. These transfers outside the European Economic Area take place under the EU-U.S. Data Privacy Framework, under which Google is certified, and under the Standard Contractual Clauses included in the Firebase Data Processing and Security Terms. In versions before 1.0.70 the data is transmitted to **OneSignal**, which is based in the United States, under the Standard Contractual Clauses adopted by the European Commission and the additional safeguards described in OneSignal's GDPR documentation: [documentation.onesignal.com/docs/gdpr](https://documentation.onesignal.com/docs/en/gdpr-compliance). On iOS the delivery of the notification itself also relies on Apple's APNs, which may route messages through servers located outside the EEA under its own compliance framework.

On Android versions before 1.0.55, if you accepted the earlier in-app "Privacy & Notifications" prompt, the usage data collected by Google Analytics for Firebase (see Section 3) is transmitted to **Google LLC**, which is based in the United States. The technical usage data that Google ML Kit sends to Google (see Section 9) is processed by Google as well. These transfers rely on Google's own mechanisms for international data transfers, described above.

---

## 9. Third-Party Libraries and Services

MemoryAI is built using third-party libraries. The majority operate **on-device** and do not transmit your data to external servers. Key third-party components include:

- **Flutter:** The cross-platform framework used to build the app. Flutter itself does not collect user data.
- **Google ML Kit (On-Device Text Recognition):** Used for recognizing text in images. The recognition runs entirely on-device: your images and the recognized text are **not** sent to Google's servers. Like all ML Kit libraries, it does send Google technical data about its use and performance — device information (such as manufacturer, model, OS version and the machine-learning hardware available), the app's package name and version, the version of the ML Kit feature, a per-installation identifier that is not meant to identify you or your device, latency and settings such as image format and resolution, the size of the input and output, event types and error codes — which Google uses for diagnostics and usage analytics; Google may also download model updates in the background. Google's ML Kit data disclosure: [developers.google.com/ml-kit/android-data-disclosure](https://developers.google.com/ml-kit/android-data-disclosure). Google's privacy policy: [policies.google.com/privacy](https://policies.google.com/privacy).
- **Google Drive (Android Backup):** If you enable the backup feature on Android, the app uses the Google Drive API to upload and download backup files to/from your personal Google Drive account. This requires authentication with your Google account. Only your app backup data is stored; MemoryAI does not access any other files in your Google Drive. Google's privacy policy: [policies.google.com/privacy](https://policies.google.com/privacy).
- **iCloud (iOS Backup):** If you enable the backup feature on iOS, the app uses Apple's iCloud storage to upload and download backup files to/from your personal iCloud account. Only your app backup data is stored; MemoryAI does not access any other files in your iCloud. Apple's privacy policy: [apple.com/legal/privacy](https://www.apple.com/legal/privacy/).
- **HuggingFace Model Downloads:** The app downloads AI model files from third-party repositories (e.g., HuggingFace). These downloads require a network connection and may involve sending an authentication token to the repository provider. **No personal data or user-created content is transmitted during this process.** Only the model files are downloaded to your device. HuggingFace's privacy policy: [huggingface.co/privacy](https://huggingface.co/privacy).
- **LoRA Adapter Files:** The app allows you to import custom LoRA adapter files (e.g., .gguf format) from your device's storage. These files are copied into the app's local storage and are processed entirely on-device.
- **On-Device LLMs:** The AI models used for conversations and RAG run locally. No queries or responses are transmitted externally.
- **Share/Export (share_plus):** When you use the Share feature to export conversations, the app uses your device's native share sheet (via the share_plus library). The data is handed off to the operating system and then to whichever app you select. MemoryAI does not control or monitor this data once it leaves the app.
- **TelemetryDeck (Usage Analytics):** We use TelemetryDeck to collect usage statistics. TelemetryDeck is a privacy-first analytics service based in Germany (EU). It does **not** collect IP addresses. The statistics are keyed to a random identifier that the app generates the first time it runs and keeps on your device; TelemetryDeck receives only a one-way hash of this identifier, which lets us count distinct users. The identifier is not linked to your name, account, phone number or your device's hardware identifiers, and the statistics never contain what you write, say or import. All data is processed and stored in the European Union. TelemetryDeck's privacy policy: [telemetrydeck.com/privacy](https://telemetrydeck.com/privacy/).
- **Sentry (Crash and Error Diagnostics):** We use Sentry to receive crash reports and error diagnostics so we can identify bugs, fix stability issues, and improve reliability. Sentry is **not** used for product analytics. We configure it to minimize data collection, keep `sendDefaultPii` disabled, and filter or redact diagnostic payloads before they are sent. We do **not** intentionally send prompts, conversations, document contents, backup contents, or authentication tokens to Sentry. Depending on the nature of an error, diagnostic events may include technical metadata such as app version, build number, platform, stack traces, the native device memory state at the time of the crash, and sanitized error context. Sentry's privacy policy: [sentry.io/privacy](https://sentry.io/privacy/).
- **Google Firebase Cloud Messaging (Push Notifications, from version 1.0.70):** If you accept the in-app "Notifications" prompt, we use Firebase Cloud Messaging (Google LLC, United States, and Google Ireland Limited) to deliver notifications. In this processing, MemoryAI is the data controller and Google acts as a data processor on our behalf under the Firebase Data Processing and Security Terms. The data is limited to the push token and the Firebase installation ID that Google creates for this installation of the app, the technical data a registration needs (such as the app's version and the version of the operating system), and the delivery lists the device is subscribed to (all users, the app's language, the platform, and the fact that no AI model has been loaded yet). We do **not** share any notes, conversations, voice recordings, images, documents, backup contents, or other user-generated content, nor any identifier of yours. You can turn notifications off in the app's Settings, which deletes the push token and withdraws your consent, or in your device settings. Privacy and security in Firebase: [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy).
- **OneSignal (Push Notifications, versions before 1.0.70):** In versions before 1.0.70, if you accept the in-app "Notifications" prompt, we use OneSignal (OneSignal, Inc., United States) to deliver notifications. In this processing, MemoryAI is the data controller and OneSignal acts as a data processor on our behalf under a GDPR-compliant Data Processing Agreement. The data shared with OneSignal is limited to a device push token, if you allow notifications (issued by APNs on iOS or FCM on Android); a random identifier generated by the app; tags with your app version (app_version) and the name of the AI model you last loaded (preferred_model); a record of your first completed chat and your first imported document (never their content), used to measure the effect of our notifications; and technical metadata used to deliver and localize notifications (app version, platform/OS version, language preference, country derived from IP at registration, and timezone). We do **not** share with OneSignal any notes, conversations, voice recordings, images, documents, backup contents, or other user-generated content. The identifier is random and is not tied to your name, account, phone number or hardware identifiers, but it is a persistent app identifier, the same one used for usage statistics, and OneSignal receives it as is, not hashed. You can turn notifications off in the app's Settings, which unsubscribes your device and withdraws your consent, or in your device settings. OneSignal's privacy policy: [onesignal.com/privacy_policy](https://onesignal.com/privacy_policy). OneSignal's GDPR documentation: [documentation.onesignal.com/docs/gdpr](https://documentation.onesignal.com/docs/en/gdpr-compliance).
- **Google Analytics for Firebase (Android versions before 1.0.55 only):** On those versions, if you accepted the earlier in-app "Privacy & Notifications" prompt, we use Google Analytics for Firebase to measure the effectiveness of our advertising campaigns on Google Ads (conversion tracking). The app switches collection off when it starts and switches it on only if you have accepted. Once you accept, the app signals your consent to Google through Google Consent Mode (analytics_storage, ad_storage, ad_user_data and ad_personalization, all granted) and records two events — onboarding completed and the first message sent in each session (never its content) — and the app language, in addition to the app events that Firebase records automatically. Version 1.0.55 and later do not contain it, and it is not used on iOS. Google's privacy policy: [policies.google.com/privacy](https://policies.google.com/privacy).

If we integrate any new third-party service in the future, we will update this policy accordingly.

---

## 10. Your Rights Under GDPR

As a user in the European Union, you have the following rights under GDPR. Since your content is stored locally on your device (and optionally in your personal cloud storage), you can exercise most of these rights directly:

- **Right to be Informed (Art. 13–14):** This privacy policy fulfills our obligation to inform you about data processing.
- **Right of Access (Art. 15):** All your data is accessible to you directly within the app and, if backed up, within your Google Drive or iCloud account.
- **Right to Rectification (Art. 16):** You can edit any data within the app at any time.
- **Right to Erasure (Art. 17):** You can delete individual items within the app, remove all data by uninstalling, and delete cloud backups through Google Drive or iCloud.
- **Right to Restrict Processing (Art. 18):** You can revoke device permissions to restrict specific processing activities.
- **Right to Data Portability (Art. 20):** You can export your conversations as text or Markdown using the Share feature within the app.
- **Right to Object (Art. 21):** You can stop the local processing at any time by revoking permissions or uninstalling, and you can object to the processing by the service providers described in Section 3 by contacting us.
- **Right to Withdraw Consent (Art. 7(3)):** Where processing is based on your consent — the in-app "Notifications" prompt ("Privacy & Notifications" in earlier versions) — you may withdraw it at any time in the app's Settings → Notifications, which also deletes this device's push token (in versions before 1.0.70 it unsubscribes your device from OneSignal), by writing to postmaster@facchinits.it, or by uninstalling the app. Turning notifications back on in Settings gives your consent again. On Android, updating to version 1.0.55 or later also ends the Google Analytics for Firebase collection of earlier versions. Withdrawal does not affect the lawfulness of processing based on consent before its withdrawal.
- **Rights Related to Automated Decision-Making (Art. 22):** The AI features in the app assist you but do not make decisions that produce legal or similarly significant effects on you.
- **Right to Lodge a Complaint:** You have the right to lodge a complaint with a supervisory authority. In Italy, this is the **Garante per la protezione dei dati personali** ([www.garanteprivacy.it](https://www.garanteprivacy.it)).

To exercise any right that requires our assistance, please contact us at **postmaster@facchinits.it**.

---

## 11. Children's Privacy

As with all users, we do not collect, transmit, or store any conversations or user-created content on our servers. All AI processing and content filtering, including Kid Mode, happen entirely locally on your device.

We offer a PIN-protected **Kid Mode** designed to help parents provide a safer, restricted experience for children. When Kid Mode is active, all AI processing and content filtering still happen completely locally on the device. We do not record or transmit what your child writes or says. The usage statistics and crash reports described in Section 3, which never contain content, may also be collected while Kid Mode is active (and, on Android versions before 1.0.55, so may Google Analytics for Firebase if the earlier prompt was accepted). Notifications are off while Kid Mode is active: this device's push token is deleted (in versions before 1.0.70 the device is unsubscribed from OneSignal), nothing is sent to it, and the notifications prompt is not shown; turning Kid Mode off restores the parent's choice. As a parent or guardian, you retain full control and can delete the app data at any time by uninstalling the app from the device and removing any cloud backups from Google Drive or iCloud.

---

## 12. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. When we do:

- We will update the "Last Updated" date at the top of this page.
- For significant changes, we will provide an in-app notification before the changes take effect.

We encourage you to review this Privacy Policy periodically.

---

## 13. Contact Us

If you have any questions, concerns, or requests related to this Privacy Policy or your data, please contact us:

- **Email:** postmaster@facchinits.it

We aim to respond to all inquiries within 30 days, as required by GDPR.
