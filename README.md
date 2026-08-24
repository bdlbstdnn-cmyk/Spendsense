# Payvo

**Track every rupee, automatically.**

Payvo is an Android expense tracker that captures your transactions the moment they happen — no manual entry, no spreadsheets. It reads payment notifications from apps like Easypaisa and NayaPay, parses the amount and merchant, and logs them straight into your spending history.

---

## ✨ Features

- **Automatic transaction capture** — Uses Android's Notification Listener to detect payment notifications in real time, so you never have to type in an expense manually.
- **Multi-app support** — Currently supports Easypaisa and NayaPay, with JazzCash integration on the way.
- **Local-first & private** — Your financial data stays on your device. No cloud sync, no third-party servers.
- **Clean, modern UI** — Built with Jetpack Compose for a smooth, native Android experience.
- **Reliable persistence** — Transactions are parsed and stored in a local Room database, so your history is always accurate and available offline.

## 📱 How It Works

1. Grant Payvo notification access permission.
2. Payvo listens for incoming notifications from supported payment apps.
3. When a transaction notification arrives, Payvo parses out the amount, merchant, and transaction type using app-specific pattern matching.
4. The parsed transaction is saved to your local database and instantly reflected in your spending dashboard.

## 🛠️ Built With

- **Kotlin**
- **Jetpack Compose** — declarative UI
- **Room** — local persistence
- **NotificationListenerService** — real-time transaction capture

## 🗺️ Roadmap

- [ ] JazzCash notification parsing
- [ ] Generic, app-agnostic parsing engine (package-name whitelist instead of per-app templates)
- [ ] Spending insights & category breakdowns
- [ ] Budget goals and alerts

## 🔒 Privacy

Payvo only reads notifications from the payment apps you use — it never accesses your messages, contacts, or other unrelated notifications. All parsed data is stored locally on your device.

## 📦 Installation

### Option 1: Download the APK
Grab the latest APK from the [Releases](../../releases) page and install it on your Android device. You'll need to grant notification access permission during setup for automatic transaction capture to work.

### Option 2: Build from source

**Prerequisites**
- [Android Studio](https://developer.android.com/studio) (Giraffe or newer recommended)
- JDK 17+
- An Android device or emulator running API 26+

**Clone the repository**
```bash
git clone https://github.com/basitadnan/payvo.git
cd payvo
```

**Open and run**
1. Open the project folder in Android Studio.
2. Let Gradle sync finish (this may take a few minutes on first run).
3. Connect a device (or start an emulator) and hit **Run** ▶️, or build a debug APK directly:
   ```bash
   ./gradlew assembleDebug
   ```
4. The generated APK will be in `app/build/outputs/apk/debug/`.

**Grant permissions**
On first launch, Payvo will prompt you to enable Notification Access under Android Settings → Apps → Special app access → Notification access. This is required for automatic transaction capture.

## 📄 License

[Add your license here]

---

*Payvo — expense tracking that keeps up with you.*
