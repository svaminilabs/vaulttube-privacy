# Privacy Policy for VaultTube

**Last Updated:** October 19, 2026  
**Effective Date:** October 19, 2026  

VaultTube ("we", "our", or "us") is dedicated to protecting the privacy and safety of children, parents, and families who use the VaultTube mobile application ("App"). This Privacy Policy explains our practices regarding the collection, use, and disclosure of information when you use our App.

---

## 1. Information We Collect

### A. Email Address (Account Verification)
- **What We Collect:** When you first open VaultTube, you are prompted to provide a valid email address.
- **Why We Collect It:** We collect this email address solely for account verification, subscription access, and essential developer announcements.
- **How It Is Stored:** Stored securely in Google Cloud Firestore (Firebase).
- **Sharing:** We **do not sell, rent, or share** your email address with third parties or advertisers.

### B. Local Watchlist & Settings
- Curated video links, parental PINs, and sensory slate configurations are saved locally on your device (`AsyncStorage`). This data never leaves your device and is not accessible to us.

---

## 2. Accessibility Service API Disclosure

VaultTube utilizes Android's `AccessibilityService` API strictly to power the **Parental Control Kids Mode Lockdown** feature.

- **Purpose:** To detect when a child attempts to leave VaultTube or switch applications, immediately displaying the Parental PIN screen to keep the child inside the safe video environment.
- **Data Accessed:** The service only monitors window state change events to identify whether VaultTube is currently in the foreground.
- **Privacy & Security Guarantee:**
  - VaultTube **does NOT** read, collect, record, or transmit user keystrokes, personal messages, passwords, screen content, or audio.
  - The accessibility service is optional and only activated when the parent explicitly enables "Kids Mode" and grants the permission in Android System Settings after viewing a prominent in-app disclosure.

---

## 3. Children's Privacy (COPPA & Family Policy Compliance)

VaultTube is specifically designed as an autism-friendly, safe, distraction-free environment for children.
- We **do not** collect personal data from children.
- We **do not** show advertisements.
- We **do not** employ third-party tracking, profiling, or behavioral analytics SDKs.
- The initial email collection is intended to be performed by a parent or legal guardian during app setup.

---

## 4. Third-Party Services

### A. Google Firebase (Firestore)
We use Google Cloud Firestore to securely store subscriber email records. Firebase complies with rigorous industry data protection standards (ISO 27001, SOC 1/2/3).

### B. YouTube Embeds
When playing approved videos, VaultTube uses YouTube's official iframe embedded player. Interaction with YouTube video content is governed by the [YouTube Terms of Service](https://www.youtube.com/t/terms) and [Google Privacy Policy](https://policies.google.com/privacy). VaultTube does not transmit child viewing habits or watch history to third parties.

---

## 5. Data Retention & Deletion Rights

You have the right to request the deletion of your email address from our database at any time.

To request data deletion:
- Contact us at: `svaminilabs@gmail.com` with the subject "Data Deletion Request".
- Upon receiving your request, your email record will be permanently deleted from our database within 30 days.

---

## 6. Security

We implement standard administrative and technical safeguards (including HTTPS / TLS 1.3 encryption in transit) to protect information submitted through the App.

---

## 7. Contact Us

If you have any questions or concerns regarding this Privacy Policy, please contact us at:
- **Email:** `svaminilabs@gmail.com`
- **Application:** VaultTube (Android: `com.vaulttube`)

