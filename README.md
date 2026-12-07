<p align="center"><img src="docs/banner.svg" alt="FacePay: a face-payment merchant app prototype for MSMEs" width="100%"></p>

<p align="center">
  <img alt="Swift 5.0" src="https://img.shields.io/badge/Swift-5.0-F05138?style=flat-square&logo=swift&logoColor=white">
  <img alt="iOS 18.5+" src="https://img.shields.io/badge/iOS-18.5%2B-000000?style=flat-square&logo=apple&logoColor=white">
  <img alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-Vision%20%C2%B7%20AVFoundation-0D96F6?style=flat-square&logo=swift&logoColor=white">
  <img alt="Status: hackathon prototype" src="https://img.shields.io/badge/status-hackathon%20prototype-64748b?style=flat-square">
  <img alt="Award: PayHack 2025 Consolation Prize" src="https://img.shields.io/badge/award-PayHack%202025%20Consolation%20Prize-facc15?style=flat-square">
  <img alt="Last commit" src="https://img.shields.io/github/last-commit/JienWeng/FacePay?style=flat-square">
</p>

<p align="center">
  <a href="Payhack2025-FacePay_pitchkey.pdf">Pitch deck</a> ·
  <a href="https://youtu.be/L8VhrB3HuJM">Live presentation video</a> ·
  <a href="https://github.com/xx-3-xx/FacePayMobileApp">Consumer web app</a>
</p>

> "Pay with just your face. No phone. No card. No hassle."

## Overview

FacePay is a contactless payment concept for micro, small and medium enterprises (MSMEs): the customer picks an item, looks at the merchant's device, and pays from a linked bank or DuitNow account. It won a **Consolation Prize at PayHack 2025**. Jien Weng Lai was Project Manager and Team Lead.

This repository holds the **FacePay Merchant** iOS and iPadOS app, written in SwiftUI. It covers merchant onboarding (IC scan and face registration with a liveness check), face sign-in, and a checkout where the merchant enters an amount, scans the customer's face and the customer confirms the payment. The consumer side is a separate Next.js web app in [xx-3-xx/FacePayMobileApp](https://github.com/xx-3-xx/FacePayMobileApp).

![FacePay overview](https://raw.githubusercontent.com/xx-3-xx/FacePayMobileApp/refs/heads/main/face-pay-mvp/public/images/facePay.jpg)

### The problem

- Current digital payment methods are not seamless enough for MSMEs.
- Onboarding MSMEs into digital ecosystems remains a barrier.
- QR and NFC payments need smartphones, apps and action from the customer.
- Payment queues and transaction friction reduce efficiency.

FacePay aims at secure, touchless and low-friction payments, using facial recognition that is private by design and affordable for businesses of any size.

## Highlights

- **Two-step payment.** Pick an item, scan your face. No phone or card at the counter.
- **Merchant onboarding.** IC scan with on-device text recognition, face registration, business name, phone number and email.
- **Liveness check.** Registration only completes when the face shows small, steady movement across 10 frames, a simple guard against holding up a still photo.
- **Face sign-in.** The merchant signs in by matching facial landmarks against the registered face, on the device.
- **Checkout and settlement.** Amount entry, customer face scan, customer confirmation, transaction history, weekly revenue and settlement withdrawals.
- **Designed for scale.** The pitch architecture uses FaceNet for recognition, MediaPipe FaceMesh for liveness and MongoDB for face vectors, with merchant clients on tablets, phones and payment terminals.

## Pictures

| | |
|---|---|
| <img src="docs/images/payment-process.jpg" alt="Two-step payment process: pick item, scan face"><br><sub>The two-step payment process</sub> | <img src="docs/images/onboarding.jpg" alt="Customer onboarding by applying for a bank account"><br><sub>Customers onboard through their bank</sub> |
| <img src="docs/images/architecture.jpg" alt="FacePay infrastructure: core application, API gateway, merchant clients"><br><sub>Planned infrastructure</sub> | <img src="docs/images/face-flow.jpg" alt="Face detection, liveness detection and recognition flow"><br><sub>Face detection, liveness and recognition flow</sub> |

<sub>Slides from the <a href="Payhack2025-FacePay_pitchkey.pdf">PayHack 2025 pitch deck</a>.</sub>

## How it works

### Merchant app (this repository)

```mermaid
flowchart TD
    L[Landing] -->|Get Started| O1[IC welcome]
    O1 --> O2["IC scan<br/>Vision text recognition"]
    O2 --> O3["Face registration<br/>Vision landmarks + liveness check"]
    O3 --> O4[Business name] --> O5[Phone number] --> O6[Email] --> D
    L -->|Sign In| S["Face sign-in<br/>landmark match on device"] --> D

    D[Dashboard] -->|Pay| A[Enter amount]
    A --> C[Scan customer face]
    C --> P[Customer confirms payment]
    P --> R[Processing] --> OK[Payment successful]
    OK -->|transaction saved| D
    D --> T[Transactions]
    D --> W[Settlement and withdrawal]
```

Merchant details, face landmarks and transactions are stored on the device with `UserDefaults`. In this prototype, the customer match at checkout is simulated: the app picks a demo customer once a face has been scanned for long enough.

### Merchant side

- **With a POS terminal:** the FacePay API is embedded into existing smart POS terminals, used like a regular POS but with a face scan instead of a card or QR code.
- **Without a POS terminal (soft POS):** merchants install the FacePay app on their own phone or tablet. They enter the amount and point the camera at the customer; the system recognises the customer and deducts from their linked DuitNow account once the merchant confirms.

### Consumer side

- No extra app is needed. FacePay is built into participating bank apps.
- Customers register their face during bank card sign-up, in their bank's app, or on the FacePay portal.
- Payments come from their linked DuitNow or bank account.

## Planned features

From the pitch, with what this repository implements today:

| Feature | Description | In this repository |
|---|---|---|
| Secure facial recognition | Fast on-device or cloud face matching with encryption | Landmark matching for merchant sign-in; customer match simulated |
| Offline-first mode | Queue transactions offline and sync when back online | Not yet |
| Liveness detection | Anti-spoofing through blink, nod or gesture checks | Movement check during registration |
| Location-aware matching | Prioritise nearby customers in crowded areas | Not yet |
| Merchant confirmation layer | Confirm the right face before payment | Confirmation screen before each payment |
| PDPA compliance | Encrypted embeddings, no raw face images stored | No images stored; landmarks kept in `UserDefaults` |
| Fallback methods | PIN, phone number or OTP if a face scan fails | Not yet |
| Inclusive UX | Designed for elderly, disabled and non-smartphone users | Design goal |

<details>
<summary><strong>Frequently asked questions</strong></summary>

**What if a customer's face changes?**
FacePay allows re-registration and falls back to a PIN or phone number.

**Can FacePay work offline?**
Yes, by design: transactions are queued locally and synced when the connection returns.

**Is it secure?**
The design uses encrypted embeddings, liveness checks and PDPA-compliant practices.

**What if several people are nearby?**
The system highlights each face and the merchant confirms the right one before proceeding.

</details>

## Business model

![FacePay business model](business-model.png)

Two pricing options from the pitch: 0.10% of transaction value, or RM 0.37 plus 0.001% of transaction value, alongside the FPX, JomPAY, DuitNow and MyDebit rails.

## Roadmap

- Bank pilot partnership (DuitNow or digital banks).
- A web-based registration portal for face linking.
- A loyalty system based on returning-customer recognition.
- Integration with financial assistance for MSMEs.
- A POS hardware partner pilot (for example, StoreHub or Qashier).

## Tech stack

| Layer | Technology |
|---|---|
| App | Swift 5, SwiftUI, iOS and iPadOS 18.5+ |
| Camera and vision | AVFoundation, Apple Vision (face landmarks, text recognition) |
| Storage | `UserDefaults` on the device |
| Pitch architecture | FaceNet, MediaPipe FaceMesh, MongoDB, Swift and Kotlin clients, AWS with an on-premises data centre |

## Quick start

Requirements: a Mac with Xcode that supports the iOS 18.5 SDK, and an iPhone or iPad. The camera is needed for the IC scan and face steps, so use a real device.

```bash
git clone https://github.com/JienWeng/FacePay
cd FacePay
open FacePayMerchant.xcodeproj
```

Select your own signing team, choose a device and run. To build from the command line (as in `.vscode/tasks.json`):

```bash
xcodebuild -project FacePayMerchant.xcodeproj -scheme FacePayMerchant \
  -destination 'platform=iOS Simulator,name=iPad Air 11-inch (M3)' build
```

## Project structure

```text
FacePay/
├── FacePayMerchant/
│   ├── FacePayMerchantApp.swift   # App entry
│   ├── LandingView.swift          # Get Started / Sign In
│   ├── OnboardingView.swift       # Six-step merchant onboarding
│   ├── ICScanStep.swift           # IC capture and text recognition
│   ├── ICCameraView.swift
│   ├── FaceRegistrationView.swift # Face capture with liveness check
│   ├── FaceSignInView.swift       # Face sign-in
│   ├── FaceDataManager.swift      # Landmark features and matching
│   ├── DashboardView.swift        # Dashboard, checkout, transactions, settlement
│   ├── UserManager.swift          # Merchant profile and transactions
│   ├── BusinessNameStep.swift, PhoneNumberStep.swift, EmailStep.swift
│   └── Assets.xcassets
├── FacePayMerchant.xcodeproj
├── Payhack2025-FacePay_pitchkey.pdf
├── business-model.png
└── docs/                          # README banner and pitch images
```

## Team

Built by team **OIIA Cats** for PayHack 2025, with **Jien Weng Lai** as Project Manager and Team Lead.

## Licence

This repository has no licence file yet, so all rights are reserved by default.
