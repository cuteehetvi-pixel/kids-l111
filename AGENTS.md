# Space Education Mission - Framework & Firebase Rules

## Core Focus
Build a high-quality, offline-accessible, and cloud-synchronized space mathematics educational platform. All core modules must operate seamlessly even when certain cloud features or integrations (like GitHub repository sync) are disabled or unavailable.

---

## 1. Firebase Authentication & DB Sync

### Firebase Anonymous Auth Error bypass
* **No Anonymous dependencies**: The application must not depend solely on Anonymous Authentication.
* **Passcode Account Linkage**: Support authenticated users through the 4-digit passcode login system.
* **Auto User profile creation**: Automatically create a Firebase user profile during child profile registration and link progress logs, quiz scores, achievements, and parent settings to the active account.
* **Offline First Resilience**:
  * If Firebase is offline or has auth restictions: Continue operating in client-local mode (`localStorage`).
  * Seamlessly sync all outstanding data records once connectivity is recovered.

### Firestore Collections in Use
* `/users/`
* `/children/`
* `/progress/`
* `/quiz_scores/`
* `/achievements/`
* `/settings/`
* `/parent_controls/`
* `/payments/`
* `/rewards/`

### Automatically Synced Attributes
* Student progress & quiz scores
* Parent controls & screen time settings
* Galactic achievements, rewards, and supportive donation confirmations

---

## 2. Optional GitHub Sync Policy (Disabled Dependency)

### Non-blocking Integration
* **No mandatory GitHub checks**: GitHub synchronization checks must never block local runs, testing, or production builds.
* **Seamless Local Storage**: All workspace changes are preserved locally in the coding container workspace.
* **Export Flexibility**: Allow manual ZIP export of the codebase as the primary robust deployment/backup mechanism.
* **Quiet Warnings**: Do not show disruptive GitHub authentication alerts during development or student instruction workflows.
* **Build Autonomy**: Allow and support building Web assets, Android APK/AAB files, and executing local lint tasks without requiring active GitHub OAuth sync/repository access permissions.

---

## 3. Build & Completion Checklist

The application and coding milestones are considered completely successful and ready when the following elements are fully functional:

✅ **Aesthetic & Space Theme**: Beautiful UI with Starry Dark ambient elements, clear educational division modules, mathematics challenges, and retro synths.

✅ **Passcode Login & Student Profiles**: Ability to register profiles, authenticate parent controls with a custom passcode, and save child accomplishments.

✅ **Robust Local & Cloud Storage**: Seamless data synchronization with Firestore (or cached offline fallback storage under Anonymous/Custom sessions).

✅ **Screen Time & Progress Tracker**: Active countdown metrics, star awards, unlocked divisions categories, and dashboard charts.

✅ **Optional Source Port**: Completely free of blocks from GitHub OAuth or repository sync errors.
