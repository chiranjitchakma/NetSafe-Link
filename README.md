# NetSafeLink

**A dedicated Android companion for pairing a consenting device with the NetSafe controller.**

![NetSafeLink project identity](assets/cover.svg)

![Android](https://img.shields.io/badge/Android-API%2026%2B-3ddc84) ![Firebase](https://img.shields.io/badge/Backend-Firebase-dd8b00) ![Hilt](https://img.shields.io/badge/DI-Hilt-4285f4)

## A companion with its own identity

Connecting a second device involves more than adding another dashboard. That device must establish an identity, claim a pairing invitation, explain Android permissions and keep connection state available across its own lifecycle.

NetSafeLink handles those responsibilities in a separate application. Its package, onboarding screens, services and dependency graph differ from NetSafe. It is not a renamed controller or a copy of NetSafeX.

## Setup is the core product journey

| Stage | What the inspected implementation provides |
| --- | --- |
| Welcome and terms | A dedicated companion onboarding flow. |
| Pairing | Numeric-code and QR-oriented setup, using Firebase anonymous authentication. |
| Claim validation | A Firestore transaction checks expiry and prior consumption before claiming a code. |
| Permission setup | Required-permission views and Android permission onboarding. |
| Connected state | Companion status, messages and permission-status synchronization. |
| Protected settings | PIN-gated settings and removal-related screens. |

The pairing claim is atomic; subsequent connection and profile writes are separate steps. End-to-end recovery across a failure between those steps still needs acceptance testing.

## System workflow

```mermaid
sequenceDiagram
    participant C as NetSafe controller
    participant F as Firebase
    participant L as NetSafeLink companion
    C->>F: Create pairing invitation
    L->>F: Establish anonymous identity
    L->>F: Check and claim invitation
    F-->>L: Controller and connection context
    L->>F: Store connection and companion state
    L->>L: Complete Android permission setup
    L->>F: Synchronize permitted device status
```

## Architecture and integrations

Compose screens and ViewModels present the setup and connected experiences. Hilt supplies dependencies; encrypted preferences hold local pairing state. Firebase Authentication and Firestore manage identity and shared connection data. Android location, notification, device-administration and accessibility components support device-management workflows that require explicit grants.

WorkManager and boot/service components support lifecycle continuity. The FCM receiver renders incoming messages; its source explicitly notes that a trusted sender/backend is still needed for automatic server-originated pushes. Having a receiver does not prove that sender infrastructure exists.

## Engineering focus

Expiring, single-consumer pairing codes address a real race: two devices can attempt to claim the same invitation. The repository uses a Firestore transaction for that claim rather than a read-then-write sequence.

Another challenge is maintaining understandable permission and connection state after app or device restarts. The project separates permission listeners, status workers, service bootstrap and the setup ViewModel. Physical-device behavior and vendor-specific Android restrictions remain unverified in this review.

## Security, consent and demonstrations

Device-management permissions can reveal sensitive information or affect device controls. A professional demonstration should show the device owner's informed permission steps, visible connection state and an approved removal workflow. The public showcase excludes personal pairing data, contact information, control PINs and operational configuration.

No reviewed standalone app screenshots were found for this draft. A useful next demonstration is a synthetic setup walkthrough with a fictional controller and companion, followed by a permission-state change.

## Current status and next milestones

The companion source implements onboarding, pairing, connected UI and background components. A root README and project-root Git history were not found. The local directory has wrapper configuration but no Gradle wrapper scripts or wrapper JAR; this is a documented build-environment gap, not silently repaired here. The module targets Java/Kotlin 21 and Android SDK 34.

- Establish a reproducible build environment without changing the preserved source.
- Verify paired-controller compatibility and server-side authorization.
- Test interrupted pairing, grant revocation and device restart behavior.
- Document which push workflows have a deployed sender.

Presented by [chiranjit-chakma](https://github.com/chiranjit-chakma). Credits include Android, Kotlin, Compose, Firebase, Hilt and ZXing. Implementation remains private; this repository is an independent companion-app case study.
