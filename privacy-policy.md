# Privacy Policy

For **[App Name]**, operated by **[Developer Name]**

Effective date: [Effective Date] · Last updated: 13 December 2026

> Release draft:

> Replace every bracketed field and verify the data-controller details, provider retention, and legal bases before publishing. This policy describes the GutSense source code reviewed on 13 December 2026. It is not legal advice.

## At a glance

- No account or sign-in is required.

- Your food, body-sensation, bowel, medication, temperature, menstrual, note, and attachment records are stored in the app's local storage on your device. The reviewed app does not upload journal entries to a GutSense server and has no cloud-sync feature.

- If you choose voice input, the app uses Apple's Speech framework. Depending on device, language, and availability, audio may be processed by Apple speech-recognition services; the app does not save a raw audio recording file.

- If you use medicine lookup, the medicine name or barcode you enter is sent to the U.S. National Library of Medicine RxNav/RxNorm service to match medicine information.

- Apple processes App Store subscription payments. GutSense does not receive your payment-card details.

- Optional app-usage analytics are off by default. They are sent to TelemetryDeck only if you enable “Usage Analytics” in Settings. You can turn them off there.

## 1. Who is responsible

**Controller/operator:** [Developer Name], [Business or mailing address]. 
 **Privacy contact:** [Contact Email] 
 **EU/EEA or UK representative, if required:** [Name and contact details or “not applicable after assessment”].

The identity, address, contact details, and any required representative must be completed by the publisher before release. For information kept only on your device, you control the device and the app's local deletion actions; the developer does not have a server copy.

## 2. Information the app handles

### Journal entries (stored locally)

Depending on what you enter, the app can store meal and drink names and tags; body area, sensations, intensity, warning-sign selections, notes, dates, and durations; bowel form, color, and related selections; medicine names, form, route, quantity, unit, and barcode; temperature; menstrual period and flow; and coordinates used to place a marker on the illustrative body model. The app can also store photos you choose to attach. These records are serialized in the app's local UserDefaults storage. They are not sent to a GutSense backend in the reviewed version.

### App preferences

Language, appearance, text size, selected body-model appearance, observation-period settings, reminder settings, frequently used items, and subscription entitlement status are stored locally.

### App usage analytics

Optional analytics use TelemetryDeck SwiftSDK 2.14.3 and are disabled until you turn on **Settings → Usage Analytics**. If enabled, GutSense sends allowlisted events for feature opens, record categories, and clear-mode flow starts, completed steps, saves, and cancellations. Event parameters contain only fixed feature/category names and step numbers. They do not include the text or details of any journal entry.

TelemetryDeck's SDK also attaches technical app/device context to each event, including the app and build version, operating-system version, device model, language/locale, region, time zone, screen dimensions/orientation, and certain accessibility/calendar settings. The SDK uses a default installation identifier and hashes it on the device before transmission; GutSense does not provide an account ID, email, or custom user identifier. The SDK privacy manifest declares Product Interaction and Device ID for analytics and declares no tracking. The App Privacy answers must still identify these categories according to Apple's definitions and the final SDK configuration. See [TelemetryDeck's privacy information](https://telemetrydeck.com/privacy/) and [user identification documentation](https://docs.telemetrydeck.com/sdk/official-sdk/swift/swift-user-identification/).

Turning analytics off prevents GutSense from queuing new events. Events already queued while analytics was enabled may be delivered later if the device reconnects; they are not journal records. TelemetryDeck controls its service-side retention under its published terms and plan. You can disable future collection at any time in Settings.

### Voice input

When you start dictation, the app captures microphone input temporarily and sends audio buffers to Apple's Speech framework for transcription. The source does not set an on-device-only recognition requirement, so Apple may process speech using its service when needed. The app places the transcript into the entry form; a journal entry is saved only when you save it. Apple's handling is also governed by Apple's applicable terms and privacy information. See [Apple Privacy](https://www.apple.com/legal/privacy/).

### Optional medicine lookup

When you search by medicine name or scan/submit a package barcode, the query is sent over HTTPS to RxNav/RxNorm endpoints operated by the U.S. National Library of Medicine. The lookup is optional; you can enter the medicine manually. The app's code does not send the rest of your journal entry or an app account ID to this API. The provider may receive technical request data such as an IP address. [Developer: verify and describe the provider's current request-log retention and applicable terms before publication.]

### Subscriptions

Monthly and yearly Pro products are purchased and restored through StoreKit. Apple processes payment and account billing. The app reads verified StoreKit transaction/entitlement state to unlock Pro features and stores a local entitlement flag. The developer does not receive payment-card or bank information through the app. Apple's App Store and privacy terms apply to the purchase.

### Notifications, camera, and photos

Optional daily reminders are scheduled with Apple's local notification framework. Photos are selected with Apple's photo picker or captured with the camera and stored as part of a local journal entry. The app requests microphone and speech-recognition access only for voice entry. It does not request location, contacts, or HealthKit access in the reviewed source.

## 3. How information is used

- To create, display, edit, organize, and delete your journal entries on your device.

- To show user-selected pattern summaries and generate a PDF report for you to review and optionally share.

- To transcribe voice input when you choose dictation.

- To look up medicine product information when you choose to submit a name or barcode.

- To schedule reminders when you enable them.

- To process an App Store purchase, restore, or entitlement check through Apple.

Pattern summaries organize your own entries. They are not a diagnosis, do not establish that a food caused a symptom, and are not a treatment recommendation.

## 4. Sharing and recipients

GutSense has no public posting, comments, social profile, or user-to-user messaging in the reviewed version. It does not sell or share journal records for targeted advertising. Information leaves the device for a user-initiated optional medicine lookup, Apple's speech recognition when needed, Apple's App Store transaction services, optional TelemetryDeck events when you enable analytics, or when you choose a destination in the iOS share sheet to share a PDF. Any destination you select handles the shared report under its own terms.

Known service/platform recipients are Apple (Speech and App Store/StoreKit), the U.S. National Library of Medicine RxNav/RxNorm for optional medicine lookups, and TelemetryDeck for usage events only when you opt in. The app does not configure advertising, cross-app tracking, or third-party crash reporting. TelemetryDeck states that its SDK event service does not store IP addresses; review its current privacy terms for service location and retention details.

## 5. Retention and deletion

- Journal records remain in local app storage until you delete them or remove the app. Deleting an individual record moves it to the in-app trash for up to seven days, after which the app purges it. You can restore it from trash before purge.

- “Delete All Local Data” removes active entries, local photos, the trash, and app preferences. Individual entries moved to the trash can be restored for up to seven days; this full reset immediately removes the trash as well.

- Preferences remain on the device until changed, reset, or the app's local data is removed.

- GutSense does not keep a server-side journal copy in the reviewed version. It therefore cannot remotely retrieve or erase local records. Device backup and restore behavior is controlled by Apple and your device settings; exported PDFs may remain wherever you choose to save or share them.

- Apple and RxNav control retention of information they receive under their own policies. The developer must verify RxNav request logging before publication.
- If you enable analytics, TelemetryDeck may retain usage events under its published terms and plan. Use the in-app toggle to stop new events; already queued events may still be delivered. Contact [Contact Email] for questions about analytics associated with the app.

## 6. Your choices and privacy rights

You can use the app without creating an account. You can access and edit entries in the app, delete entries, disable reminders and optional analytics, decline camera/photo/microphone/speech permissions, and use manual text entry instead of voice. You can skip medicine lookup and enter a medicine manually.

Where the GDPR, UK GDPR, California privacy laws, Japan's APPI, Korea's PIPA, or another privacy law applies, you may have rights such as access, correction, deletion, restriction, objection, portability, withdrawal of consent, or appeal. Exact rights and exceptions depend on applicable law and the data holder. To make a request about information held by [Developer Name], contact [Contact Email]. Because journal entries are stored locally and are not available to the developer, use in-app controls to access, export a report, or delete them. To exercise rights with Apple or RxNav, contact that provider through its privacy channels.

For California residents, the reviewed code contains no sale or sharing of journal data for cross-context behavioral advertising. If this changes, the publisher must update this statement, App Privacy answers, and opt-out tools before release.

## 7. Security

Records are stored in the app's local container using UserDefaults serialization. The reviewed app does not implement encrypted database storage or a Face ID lock, and does not offer cloud sync. Use your device passcode and keep your operating system updated. Do not treat the app as a secure medical-record system.

## 8. Children

[Developer: state the intended minimum age and how requests involving children are handled under each market's law.] The app is a personal wellbeing journal and is not designed as a child-directed service.

## 9. International transfers

Optional medicine lookups are sent to RxNav/RxNorm in the United States. Apple's speech and App Store services may process information in locations described by Apple. When enabled, TelemetryDeck receives usage events; TelemetryDeck currently states that its service runs in European data centers. The publisher should confirm provider roles, transfer mechanisms, and required notices for users in the EEA/UK, Japan, and Korea before release.

## 10. Changes and contact

We may update this policy when app behavior or legal requirements change. The current version will be posted at the public URL linked in the App Store listing. For privacy questions, contact [Contact Email].

Publisher checklist

Before publishing: replace all bracketed fields; replace the contact email placeholder; verify RxNav logging, Apple Speech behavior, and TelemetryDeck's current retention/processing terms; specify lawful bases, retention, and age; confirm the final event schema and App Store privacy answers; publish this policy in the public GutSense-Legal-public repository; and add its URL to App Store Connect and the app.

© [Developer Name] · [App Name] ·

Support

·

Terms
