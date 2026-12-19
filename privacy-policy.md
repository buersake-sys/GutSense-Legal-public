# 胃知隐私政策 / GutSense Privacy Policy

For **GutSense（胃知）**, operated by **jiangxiao**

Effective date: 13 December 2026 · Last updated: 19 December 2026

胃知无需注册。日记和回收站保存在设备上。语音输入可能由 Apple 处理，药品查询会把药名或条码发送给美国国家医学图书馆。使用统计默认关闭，开启后可在「设置 → 使用情况统计」中随时关闭。

如需查阅、更正或删除记录，请使用应用内功能。删除全部本地数据不会取消订阅或移除设备备份、已分享的文件。隐私问题请联系 beqnwl@gmail.com，请勿发送病历或日记截图。

## At a glance

- No account or sign-in is required.

- Your food, body-sensation, bowel, medication, temperature, menstrual, note, and attachment records are stored in the app's local storage on your device. GutSense does not upload journal entries to a GutSense server and has no cloud-sync feature.

- If you choose voice input, the app uses Apple's Speech framework. Depending on device, language, and availability, audio may be processed by Apple speech-recognition services; the app does not save a raw audio recording file.

- If you use medicine lookup, the medicine name or barcode you enter is sent to the U.S. National Library of Medicine RxNav/RxNorm service to match medicine information.

- Apple processes App Store subscription payments. GutSense does not receive your payment-card details.

- Optional app-usage analytics are off by default. They are sent to TelemetryDeck only if you enable “Usage Analytics” in Settings. You can turn them off there.

## 问题反馈 / Feedback

在「设置 → 问题反馈与建议」填写表单，阅读并勾选同意后预览邮件。只有在邮件应用中点发送才会提交给 jiangxiao（beqnwl@gmail.com）。请勿附带病历、日记、支付资料或他人的个人信息。

In Settings → Report a problem, describe the issue and review the privacy notice. After consent, check your email before sending. If no email app is configured, you can copy the report and send it manually. Your email address and sender name are visible to the recipient. Device and version details are optional. No journal entries or crash logs are attached automatically. Only attach redacted screenshots or videos if necessary.

日本語 · 設定の「問題の報告とご提案」から、説明を確認して同意し、メールの内容を確認して送信してください。送信者名とメールアドレスは受信者に表示されます。健康情報を含めないでください。

한국어 · 설정의 ‘문제 신고 및 제안’에서 안내를 읽고 동의한 뒤 이메일을 확인하고 전송하세요. 수신자에게 발신자 이름과 이메일 주소가 표시됩니다. 건강 정보는 보내지 마세요.

We use feedback only to respond, troubleshoot and improve features, performance and reliability. We do not use it for marketing, sell, rent or trade it, or publicly identify you without consent. Your email provider and Gmail may process messages abroad. We keep support messages only as long as necessary to resolve the issue or meet legal obligations, then delete them. Your own sent messages and provider backups are separate. Contact beqnwl@gmail.com to request access, correction or deletion. Feedback is independent of optional usage analytics.

## 1. Who is responsible

**Operator** · jiangxiao

**Privacy requests** · beqnwl@gmail.com

Please do not include health records in support requests. We use your email address and the information you provide to respond, and retain correspondence only as needed to resolve the request or meet legal obligations.

## 2. Information the app handles

### Journal entries (stored locally)

Depending on what you enter, the app can store meal and drink names and tags; body area, sensations, intensity, warning-sign selections, notes, dates, and durations; bowel form, color, and related selections; medicine names, form, route, quantity, unit, and barcode; temperature; menstrual period and flow; and coordinates used to place a marker on the illustrative body model. The app can also store photos you choose to attach. The journal and trash are stored in a local file protected by iOS. GutSense does not upload these records to a developer server.

### App preferences

Language, appearance, text size, selected body-model appearance, observation-period settings, reminder settings, frequently used items, and subscription entitlement status are stored locally.

### App usage analytics

Usage analytics are off by default. If you opt in, TelemetryDeck receives an activation event, general screen opens (home, settings, Pro or other), saves and workflow events such as starts, progress and exits. These help us identify where people encounter difficulty. We do not send record categories, step numbers, photos, journal text or other record contents.

TelemetryDeck's SDK also attaches technical app/device context to each event, including the app and build version, operating-system version, device model, language/locale, region, time zone, screen dimensions/orientation, and certain accessibility/calendar settings. The SDK uses a default installation identifier and hashes it on the device before transmission; GutSense does not provide an account ID, email, or custom user identifier. See [TelemetryDeck's privacy information](https://telemetrydeck.com/privacy/) and [user identification documentation](https://docs.telemetrydeck.com/sdk/official-sdk/swift/swift-user-identification/).

Turning analytics off prevents GutSense from queuing new events. Events already queued while analytics was enabled may be delivered later if the device reconnects; they are not journal records. TelemetryDeck controls its service-side retention under its published terms and plan. You can disable future collection at any time in Settings.

### Voice input

When you start dictation, the app captures microphone input temporarily and sends audio buffers to Apple's Speech framework for transcription. The source does not set an on-device-only recognition requirement, so Apple may process speech using its service when needed. The app places the transcript into the entry form; a journal entry is saved only when you save it. Apple's handling is also governed by Apple's applicable terms and privacy information. See [Apple Privacy](https://www.apple.com/legal/privacy/).

### Optional medicine lookup

When you search by medicine name or scan/submit a package barcode, the query is sent over HTTPS to RxNav/RxNorm endpoints operated by the U.S. National Library of Medicine. The lookup is optional; you can enter the medicine manually. The app's code does not send the rest of your journal entry or an app account ID to this API. The provider may receive technical request data such as an IP address. See the [National Library of Medicine privacy information](https://www.nlm.nih.gov/web_policies.html).

### Optional encrypted backup

You can export a password-protected file containing journal entries, attached photos and observation plans. Encryption and decryption occur on your device. GutSense does not store the backup password. You choose where to save the file. Restoring merges entries and plans, keeping the local version when IDs match. Keep the file and password in a trusted place. Exported files may remain after local data is deleted.

### Purchases and subscriptions

Apple processes monthly and yearly subscriptions, one-time purchases and eligible offer codes. GutSense uses verified StoreKit transactions to display purchase history and check access, expiration and refunds. We do not receive your card or bank details.

### Notifications, camera, and photos

Optional daily reminders are scheduled with Apple's local notification framework. Photos are selected with Apple's photo picker or captured with the camera and stored as part of a local journal entry. The app requests microphone and speech-recognition access only for voice entry. It does not request location, contacts, or HealthKit access.

## 3. How information is used

- To create, display, edit, organize, and delete your journal entries on your device.

- To show user-selected pattern summaries and generate a PDF report for you to review and optionally share.

- To transcribe voice input when you choose dictation.

- To look up medicine product information when you choose to submit a name or barcode.

- To schedule reminders when you enable them.

- To process an App Store purchase, restore, or entitlement check through Apple.

Pattern summaries organize your own entries. They are not a diagnosis, do not establish that a food caused a symptom, and are not a treatment recommendation.

## 4. Sharing and recipients

GutSense has no public posting, comments, social profile, or user-to-user messaging. It does not sell or share journal records for targeted advertising. Information leaves the device for a user-initiated optional medicine lookup, Apple's speech recognition when needed, Apple's App Store transaction services, optional TelemetryDeck events when you enable analytics, or when you choose a destination to share a PDF or encrypted backup. Any destination you select handles the shared report under its own terms.

Known service/platform recipients are Apple (Speech and App Store/StoreKit), the U.S. National Library of Medicine RxNav/RxNorm for optional medicine lookups, and TelemetryDeck for usage events only when you opt in. The app does not configure advertising, cross-app tracking, or third-party crash reporting.

## 5. Retention and deletion

- Journal records remain in local app storage until you delete them or remove the app. Deleting an individual record moves it to the in-app trash. You can restore it within seven days. The app purges expired records during cleanup.

- “Delete All Local Data” removes active entries, local photos, the trash, and app preferences. Individual entries moved to the trash can be restored for up to seven days; this full reset immediately removes the trash as well.

- Preferences remain on the device until changed, reset, or the app's local data is removed.

- GutSense does not keep a server-side journal copy. It therefore cannot remotely retrieve or erase local records. Device backup and restore behavior is controlled by Apple and your device settings; exported PDFs and encrypted backups may remain wherever you choose to save or share them.

- Apple and the National Library of Medicine apply their own retention practices to requests processed by their services. Deleting a local record does not delete requests already sent to them.
- If you enable analytics, TelemetryDeck may retain usage events under its published terms and plan. Use the in-app toggle to stop new events; already queued events may still be delivered. Contact beqnwl@gmail.com for questions about analytics associated with the app.

## 6. Your choices and privacy rights

You can use the app without creating an account. You can access and edit entries in the app, delete entries, disable reminders and optional analytics, decline camera/photo/microphone/speech permissions, and use manual text entry instead of voice. You can skip medicine lookup and enter a medicine manually.

Where the GDPR, UK GDPR, California privacy laws, Japan's APPI, Korea's PIPA, or another privacy law applies, you may have rights such as access, correction, deletion, restriction, objection, portability, withdrawal of consent, or appeal. Exact rights and exceptions depend on applicable law and the data holder. To make a request about information held by jiangxiao, contact beqnwl@gmail.com. Because journal entries are stored locally and are not available to the developer, use in-app controls to access, export a report, or delete them. To exercise rights with Apple or RxNav, contact that provider through its privacy channels.

GutSense does not sell journal data or share it for cross-context behavioral advertising.

## 7. Security

GutSense uses iOS Complete File Protection for the journal archive and newly generated PDF reports. The app attempts to remove the temporary PDF after the share sheet closes. Preferences and some recent selections use local app settings. Protect your device with a passcode. GutSense has no separate Face ID lock.

## 8. Children

GutSense is not directed at children. If you believe a child has sent us personal information, please contact us without including the child’s medical details so we can investigate and address the request.

## 9. International transfers

Medicine queries are sent to the United States. Apple and TelemetryDeck may process requests outside your country. You can use manual entry, skip online lookup and leave analytics off.

## 10. Changes and contact

We may update this policy when app behavior or legal requirements change. The current version will be posted at the public URL linked in the App Store listing. For privacy questions, contact beqnwl@gmail.com.

[Support](support.md) · [Terms of Use](terms.md)
