Privacy Policy for PawGuard AI

Effective Date: November 29, 2026
Last Updated: November 29, 2026

PawGuard AI ("PawGuard AI," "we," "us," or "our") respects your privacy. This Privacy Policy explains how we collect, use, share, and protect information when you use the PawGuard AI mobile application (the "App") and our website at https://pawguard.ai (collectively, the "Services").

1. Summary — Privacy-First Design
No Email or Social Login Required: PawGuard AI uses privacy-first anonymous authentication. You do not need to provide your name, email address, phone number, or home address to use the App.
No Cross-App Ad Tracking: We do not sell your personal data, and we do not track you across third-party apps or websites for targeted advertising.
You Control Your Data: You can permanently delete your account and all local and cloud data at any time directly inside the App (My Pet → Delete Account & All Data).
2. Information We Collect
A. Pet Profile & App Activity Data (Provided by You)

When you create pet profiles or use App features, you may enter:

Pet details (name, species — dog, cat, or bird — breed/sub-species, weight, age/birthday, sex, spay/neuter status, activity level, optional pet photo stored locally on your device).
Safety preferences (known food allergies, medical/dietary conditions such as kidney/CKD or pancreatitis, saved bowl brands, pantry bags, care reminders, and scan history).

This data is stored locally on your device and, when cloud sync is enabled, associated with a random anonymous user identifier (UUID) in our database so your safety settings and recall alerts stay synchronized.

B. Camera & Photos (Only When You Trigger a Scan)
Barcode Scanning: Performed on-device using your camera. Barcode images are not uploaded to our servers; only the scanned UPC/EAN barcode digits are used to look up product ingredients.
Vision AI Photo Scans (Snap Label / Snap Food or Plant): Only when you explicitly take or select a photo for Vision AI analysis, the image is transmitted over HTTPS to our backend Edge Function and processed by Google Gemini Vision AI strictly to extract ingredient lists or assess pet toxicity.
We do not use your photos to train AI models or associate them with your personal identity. When a pet food label scan succeeds with high confidence for a public retail barcode, only the structured public product text (product name, brand, and ingredient text — never the photo) may be cached to improve scan speed for all pet owners.
C. In-App Purchase & Subscription Records

Subscriptions and one-time purchases are processed entirely by Apple App Store or Google Play. We never receive or store your credit card number or billing address. To verify and maintain your PawGuard Pro access across app restarts and restores, we store:

Your anonymous user ID, subscription status, product ID, expiration date, and store verification tokens/transaction IDs received from Apple StoreKit 2 or Google Play Billing.
D. Push Notification Tokens (Optional)

If you opt in to Recall Radar Push Alerts, we store your device push notification token and your monitored pet food brand names solely to alert you when an official US FDA, UK FSA, or Canada CFIA recall matches a brand in your pet's bowl. You can disable notifications at any time in the App or your device settings.

E. Usage Quotas & Basic Diagnostics

To protect service reliability and enforce daily free Vision AI scan limits, we store a numeric counter of daily and lifetime Vision AI requests tied to your anonymous user ID.

3. How We Use Information

We use the information described above exclusively to:

Deliver personalized 0–100 pet food safety scores, allergen alerts, clinical dietary guardrails, WSAVA calorie estimates, pantry depletion tracking, and 7-day transition guides.
Process barcode lookups and on-demand Vision AI label/toxicity photo requests.
Monitor official US openFDA, UK FSA, and Canada CFIA pet food recall feeds and notify you if a saved bowl brand is recalled.
Verify your PawGuard Pro subscription entitlements directly with Apple App Store and Google Play servers.
Prevent abuse, maintain server security, and comply with legal obligations.
4. Third-Party Service Providers & External Links

We only share the minimum data required with trusted infrastructure providers that power the App:

Supabase (Database, Anonymous Auth & Edge Functions): Hosts anonymous accounts, synced pet profiles, entitlements, and recall data encrypted in transit (TLS) and at rest.
Google Gemini API (Vision AI): Processes user-submitted photos on demand solely to return ingredient OCR or pet toxicity assessments.
Open Pet Food Facts / Open Food Facts: Receives public product barcode numbers (no user or pet personal data) to retrieve public ingredient labels.
Apple App Store & Google Play: Processes in-app purchases, subscription renewals, refunds, and receipt verification.
Official Government Recall Feeds (US FDA, UK FSA, Canada CFIA): Public read-only data feeds; no personal user data is sent to these agencies.
Optional Rewarded Ads (Android / Supported Regions): If you voluntarily choose to watch a rewarded ad to unlock a bonus scan, the ad network (e.g., Google AdMob) may receive standard device information under its own privacy policy.
Affiliate Links (Amazon / Chewy): Tapping a "Cleaner Swap" shopping link opens an external retailer website that may include an affiliate referral tag. We may earn a small commission at no extra cost to you. Those external sites operate under their own privacy policies.
Emergency Links: Tapping Poison Control hotlines or the 24/7 Vet Map opens your device's Phone or Maps app directly; PawGuard AI does not collect or track your GPS location.

We never sell, rent, or trade your personal information to data brokers or marketers.

5. Data Retention & Permanent Account Deletion
Retention: We retain your anonymous account and synced pet/entitlement records only as long as your account remains active or as necessary to verify active store subscriptions and comply with accounting/legal requirements.
In-App Deletion (Immediate): Open My Pet → Delete Account & All Data to immediately wipe all local device storage, delete all cloud tables (pets, pantry_items, scan_history, device_push_tokens, user_usage_quotas, user_entitlements), and permanently delete your anonymous authentication account.
Web Deletion Request: If you have uninstalled the App and wish to request data deletion, email us at khansultan1@gmail.com with subject line "Account Deletion Request" (note: because accounts are anonymous, deleting directly inside the App is the fastest way to remove all records).
Important Note on Subscriptions: Deleting your account inside PawGuard AI does not automatically cancel an active Apple App Store or Google Play subscription. Please cancel your subscription in your Apple ID or Google Play account settings to stop future renewals.
6. Children's Privacy

PawGuard AI is intended for pet owners and general audiences and is not directed to children under 13 (or under 16 in the EEA/UK). We do not knowingly collect personal information from children. If you believe a child has submitted personal data to us, please contact us and we will delete it promptly.

7. Your Privacy Rights (GDPR, UK GDPR & CCPA/CPRA)

Depending on where you live (including the European Economic Area, United Kingdom, and California), you have the right to:

Access and export the information stored in your account (available inside the App via Health Passport).
Correct inaccurate pet profile information directly inside the App.
Delete your account and associated data at any time (My Pet → Delete Account & All Data).
Withdraw consent for optional permissions (Camera, Photo Library, Notifications) at any time in your iOS or Android device settings.
Lodge a complaint with your local data protection authority.

We do not "sell" or "share" personal information as defined under the California Consumer Privacy Act (CCPA/CPRA).

8. Security

We use industry-standard safeguards including HTTPS/TLS encryption in transit, Row-Level Security (RLS) isolating each user's cloud records, zero-trust server-side receipt verification, and strict separation of API secrets from client apps. However, no electronic transmission or storage method is 100% immune to risk.

9. Educational Safety Notice

PawGuard AI provides educational pet nutrition and toxicology information only and is not a veterinary clinic, medical device, or substitute for licensed veterinary care.

10. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. If we make material changes, we will update the "Last Updated" date at the top of this page and, where appropriate, provide notice inside the App.

11. Contact Us

If you have questions or requests regarding this Privacy Policy or your data, please contact us:

Publisher: Sultan Khan (PawGuard AI)
Email: khansultan1@gmail.com
Website: https://ujglobal.tech
