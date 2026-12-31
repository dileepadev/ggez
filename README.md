# GGEZ

![GitHub repo size](https://img.shields.io/github/repo-size/dileepadev/ggez?color=red&label=repository%20size)
![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/dileepadev/ggez?color=red)
![GitHub language count](https://img.shields.io/github/languages/count/dileepadev/ggez)
![GitHub top language](https://img.shields.io/github/languages/top/dileepadev/ggez)
![GitHub](https://img.shields.io/github/license/dileepadev/ggez?color=yellow)
![GitHub commit activity](https://img.shields.io/github/commit-activity/m/dileepadev/ggez?color=brightgreen&label=commits)

## ✨ About

The **GGEZ** mobile app is designed for the gaming community to connect, share and participate in gaming events. It provides a platform for gamers to follow gaming communities, join in events, buy merchandise, and stay updated with the latest gaming news. The app integrates with PayHere payment gateway for secure transactions. Gamers can also earn crypto tokens by participating in events and activities within the app. The app is built using Flutter and Firebase, ensuring a smooth and responsive user experience across both Android and iOS devices. This alpha release does not include the complete requirements and interface. **This project has been developed as an open source for educational purposes.**

![Preview Image](https://dileepadev.github.io/images/ggez/preview.png)

## 🎞️ Demo Videos

Click the link or image below to view the demo video on YouTube.

🔗 <https://youtu.be/fXXrps7qlHM>

[![Watch the demo video](https://img.youtube.com/vi/fXXrps7qlHM/0.jpg)](https://youtu.be/fXXrps7qlHM)

## 📦 Release Details

Release Version - 1.0.0  
Initial release date - March 14, 2022

> [!NOTE]
> This repository is a clean re-upload to my new GitHub account. No new features or functionality have been added. Minor compatibility fixes may have been applied to ensure the project runs correctly in the current environment. Please note that the original commit history from the previous account is not preserved. This update is primarily for migration purposes.
>
> **Initial release date:** March 14, 2022  
> **Migration date:** December 30, 2025  
> **First tagged release (v1.0.0):** December 31, 2026  
> **Last review date:** December 31, 2025

## 💻 Built with

- Flutter
- Dart
- Android Studio
- Firebase
- Solidity (Testing)
- Etherium (Testing)

## 📌 Prerequisites

Before you get started, follow these requirements

### Original (Legacy) Version

- Dart SDK >=2.16.1 <3.0.0
- Flutter SDK >=2.0.0
- Android Gradle Plugin Version = 7.0.4
- Gradle Version = 7.0.2
- PayHere account

### Upgraded Versions

| Component                       | Version Used |
| ------------------------------- | ------------ |
| **Flutter SDK**                 | 2.10.5       |
| **Dart SDK**                    | 2.16.2       |
| **Java (JDK)**                  | 11.0.x       |
| **Gradle Wrapper**              | 7.6.1        |
| **Android Gradle Plugin (AGP)** | 7.0.4        |
| **Kotlin**                      | 1.6.21       |

## 💎 Dependencies

### Original (Legacy) Versions

- [Flutter](https://flutter.dev)
- [firebase_auth: ^3.3.7](https://pub.dev/packages/firebase_auth)
- [firebase_core: ^1.12.0](https://pub.dev/packages/firebase_core)
- [cloud_firestore: ^3.1.8](https://pub.dev/packages/cloud_firestore)
- [firebase_analytics: ^9.1.0](https://pub.dev/packages/firebase_analytics)
- [firebase_messaging: ^11.2.6](https://pub.dev/packages/firebase_messaging)
- [firebase_crashlytics: ^2.5.1](https://pub.dev/packages/firebase_crashlytics)
- [intl: ^0.17.0](https://pub.dev/packages/intl)
- [flutter_local_notifications: ^9.3.2](https://pub.dev/packages/flutter_local_notifications)
- [payhere_mobilesdk_flutter: ^2.0.0](https://pub.dev/packages/payhere_mobilesdk_flutter)
- [flutter_native_splash](https://pub.dev/packages/flutter_native_splash)
- [crypto: ^3.0.1](https://pub.dev/packages/crypto)

## 🍃 How to Setup

- Download or clone the repository
- Move the project to the selected directory
- Open it with a code editor (Android Studio, Visual Studio Code)
- Run flutter clean and pub get commands
- Do not update / upgrade gradle and other versions until the app is up and running with built versions
- Create new dart file (payhere_credentials.dart) to save the merchantSecret and merchantId  
  ***payhere_credentials.dart***

  ```dart
  class PayHereAccountCredentials {
      final String merchantId = "Paste YOUR MERCHANT ID";
      final String merchantSecret = "Paste YOUR MERCHANT SECRET";
  }
  ```

  **PayHere Sandbox & Testing Card numbers**

  >[!IMPORTANT]
  > Use these test card numbers only in the **Sandbox** mode of PayHere during the initial development. Do not use real card details. Also, please note that these are no longer valid in 2025.

  | Card Icon                                                      | Card Name  | Card Number      |
  | :------------------------------------------------------------- | :--------- | :--------------- |
  | ![VISA](https://img.icons8.com/color/40/000000/visa.png)       | Visa       | 4916217501611292 |
  | ![VISA](https://img.icons8.com/color/40/000000/mastercard.png) | MasterCard | 5307732125531191 |
  | ![VISA](https://img.icons8.com/color/40/000000/amex.png)       | AMEX       | 346781005510225  |

## 🚀 Flutter Android Setup

### Prerequisites Installation

#### 1. Flutter SDK

Download and extract the Flutter SDK for Windows to a location like `C:\flutter\flutter_windows_2.10.0-stable`, then add it to your PATH:

```powershell
$env:PATH = "C:\flutter\flutter_windows_2.10.0-stable\flutter\bin;" + $env:PATH
flutter --version
```

#### 2. Java JDK 11

Install **Java JDK 11** (not just JRE) and set the environment variables:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-11.0.x"
$env:PATH = "$env:JAVA_HOME\bin;" + $env:PATH
java --version
```

#### 3. Verify Your Environment

Run this to check that everything is set up correctly:

```bash
flutter doctor -v
flutter devices
```

Accept any Android licenses if prompted.

### Project Configuration

#### Update Gradle

Edit `android/gradle/wrapper/gradle-wrapper.properties` and update:

```properties
distributionUrl=https\://services.gradle.org/distributions/gradle-7.6.1-bin.zip
```

Update the Gradle wrapper by running:

```powershell
cd android
./gradlew wrapper --gradle-version 7.6.1
cd ..
```

#### Update Kotlin (if needed)

If you encounter Kotlin errors, ensure `android/build.gradle` has:

```gradle
ext.kotlin_version = '1.6.21'
```

### Run Your App

```bash
flutter clean
flutter pub get
flutter run
```

To target a specific device: `flutter run -d <device-id>`

### Troubleshooting

**Gradle/Java Incompatibility Issues:

If you see errors about **Gradle↔Java incompatibility** (like “Unsupported class file major version…”), then:

- Ensure **Gradle wrapper is updated to 7.6.1**
- Ensure `JAVA_HOME` points to Java 11
- If needed, add this to `android/gradle.properties`:

```properties
org.gradle.java.home=C:\\Program Files\\Java\\jdk-11.0.x
```

This forces Gradle to use the correct JDK.

### 8) Run on a Specific Device

List devices:

```bash
flutter devices
```

Run on a chosen device:

```bash
flutter run -d emulator-5554
```

Replace `emulator-5554` with your device ID.

## 👑 Contributing

If you want to contribute to this project and make it better, your help is very welcome. Just fork the repository and use the dev branch.

## ❤️ Thanks

Thanks to everyone who supported

## 👨‍💻 Developed By

Dileepa Bandara  
[@dileepadev](https://github.com/dileepadev)  
<https://dileepa.dev>

> [!NOTE]
> This repository may contain references to my former GitHub username (`dileepabandara`) and domain (`dileepabandara.dev`), which I no longer use. These identifiers may now belong to other parties. All current development and maintenance are conducted under my new GitHub account [dileepadev](https://github.com/dileepadev) and domain [dileepa.dev](https://dileepa.dev).

## 💬 Contact

If you want to contact me, leave a message via email.

- Email - <contact@dileepa.dev>

## 📜 License

This project is licensed under the MIT License.  
See the license file for more details [LICENSE](./LICENSE)
