# zkDAPP-Census Wallet
[![GitHub license](https://img.shields.io/badge/license-Apache%20License%202.0-brightgreen.svg?style=flat)](LICENSE.txt)

This repository is a fork of [Valera](https://github.com/a-sit-plus/valera), the open-source identity wallet by A-SIT Plus GmbH, extended for [zkDAPP-Census](https://github.com/zkDAPP-Survey). Our changes connect the wallet to our credential issuer (FIIssuer), add zk-friendly Baby Jubjub keys and signing, and let the zkDAPP-Census application request a selective disclosure through a deep link that the user confirms.

The original app is a [Compose Multiplatform](https://www.jetbrains.com/lp/compose-multiplatform/) Identity Wallet for iOS and Android, using [VC-K](https://github.com/a-sit-plus/vck) to load, store and present verifiable credentials. 


## Quick Setup

### Prerequisites

- Java JDK 17+ (for keytool command)
- Android Studio
- Git configured to use symlinks
- Android Emulator or physical device

### Setup Steps

#### 1. Configure Git for Symlinks

```bash
git config --global core.symlinks true
```

#### 2. Clone Repository

```bash
git clone https://github.com/zkDAPP-Survey/valera.git
cd valera
```

#### 3. Open in Android Studio

Open the `valera` folder in Android Studio and wait for Gradle to install dependencies.

#### 4. Configure Android SDK Path

Create `local.properties` in the project root with your Android SDK location:

```properties
sdk.dir=C:\\Users\\<YourUsername>\\AppData\\Local\\Android\\Sdk
```

**To find your SDK path:** Open Android Studio → Settings → Appearance & Behavior → System Settings → Android SDK

#### 5. Configure Signing

**a) Rename or delete existing keystore**

`valera\androidApp\keystore.p12` -> `valera\androidApp\keystore.p12.old`


**b) Create new keystore:**

Run in `/androidApp`:
```bash
"Path\to\JDK\bin\keytool.exe" -genkeypair ^
  -v ^
  -keystore keystore.p12 ^
  -storetype PKCS12 ^
  -storepass myStrongPassword123 ^
  -alias key0 ^
  -keypass myStrongPassword123 ^
  -keyalg RSA ^
  -keysize 2048 ^
  -validity 10000 ^
  -dname "CN=Valera Local,O=Local,L=Bratislava,ST=BA,C=SK"
```

**c) Add password to local.properties:**
```properties
android.cert.password=myStrongPassword123
```

#### 6. Set Up Android Virtual Device

**a) Create emulator:**
- In Android Studio, use Device Manager to create a virtual device with the newest API level
- See [Android documentation](https://developer.android.com/studio/run/managing-avds) for detailed steps

**b) Configure device screen lock:**
- Open the emulator
- Go to Settings → Security and privacy → Device unlock → Screen lock
- Choose a screen lock (PIN, pattern, or password)

**c) Set up fingerprint (required for wallet functionality):**
- In device settings, navigate to add a fingerprint
- In Android Studio, open "Extended Controls" (three dots on emulator panel)
- Choose "Fingerprint" tab
- Use "Touch Sensor" button to simulate fingerprint while following setup steps on device

> **Note:** Screen lock and biometric authentication are required for Valera to function properly.

#### 7. Run the App

Connect your Android device (via USB or WiFi) or start the emulator, then run the app from Android Studio.

Alternatively, use Gradle:
```bash
./gradlew :androidApp:installDebug
```

### Integration with zkDAPP-Census Frontend

To test credential sharing with zkDAPP-Census Frontend, see [zkDAPP-Census Frontend README](../zkDAPP-Census-Frontend/README.md) for setup instructions. Both apps need to run on the same Android emulator.
