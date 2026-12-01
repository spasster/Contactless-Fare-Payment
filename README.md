# Contactless-Fare-Payment

Android app (Java) that prototypes contactless fare payment between two phones. Made in the Kvantorium IT program in 2023.

## Features

- Registration, login and an account screen backed by Firebase Authentication and Realtime Database.
- Device discovery and connection over Wi-Fi Direct (Wi-Fi P2P).
- QR code generation with ZXing.
- Balance handling between two users.
- Theme choice and a settings screen.

## Tech stack

Java, Android (`minSdk 29`), Firebase (Auth, Realtime Database, Analytics), ZXing, Google Play Services Wallet, Braintree card-form, Gradle.

## Getting started

Open the project in Android Studio and sync Gradle. The app needs a Firebase project: add your own `google-services.json` for it. Run the `app` module on a device with Wi-Fi Direct support.

## Structure

```
app/src/main/java/com/example/kvantproject/
  Login, Registr, MyAccount, User      accounts
  wif_p2p_iSearch, WiFiDirectBroadcastReceiver   Wi-Fi Direct
  ver_qr_code                           QR code
  ActivityTwoSettings, ChooseTheme      settings
```
