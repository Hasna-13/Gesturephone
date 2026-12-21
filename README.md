# GesturePhone

An Android app that recognizes hand gestures through the front camera and uses them to control phone functions hands-free, even while the app runs in the background. It can also send a command to an ESP32 module to toggle a smart light.

> Built as a college project by [Hasna Sherin K](https://github.com/Hasna-13).


## Features

| Gesture | Action |
|---|---|
| Open Palm | Toggle a smart light (sends a request to an ESP32 web server) |
| Victory (V sign) | Open the camera app |
| Thumb Up | Toggle the flashlight |
| Pointing Up | Open WhatsApp |
| Thumb Down | Open Google Assistant |

Other features:
- **Background service:** runs as an Android Accessibility Service, so gestures work without keeping the app open.
- **Firebase authentication:** email and password signup and login.
- **Biometric login:** fingerprint or face unlock on supported devices.
- **Gesture guide:** an in-app screen with a text-to-speech walkthrough of every gesture.
- **Throttling:** one action per 2 seconds, so a held gesture doesn't trigger repeated launches.

## How it works

```
Front camera (CameraX)
        |
        v
MediaPipe Gesture Recognizer (hand landmarks + gesture classification)
        |
        v
Confidence check (score > 0.7) + 2-second throttle
        |
        v
Phone action: camera / flashlight / WhatsApp / Assistant
        or
HTTP request to ESP32 web server (smart light)
```

## Tech stack

- **Language:** Kotlin
- **Platform:** Android (minSdk 24, targetSdk 34), built with Android Studio
- **Gesture recognition:** MediaPipe Tasks Vision (pre-trained gesture recognizer model)
- **Camera:** CameraX
- **Backend and auth:** Firebase Authentication, Cloud Firestore
- **Security:** AndroidX Biometric
- **Hardware (optional):** ESP32 module running a small web server

## Getting started

### Prerequisites
- Android Studio (recent version)
- A physical Android device running Android 7.0 (API 24) or higher. The camera features need a real device.

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Hasna-13/<your-repo-name>.git
   ```
2. Open the project in Android Studio and let Gradle sync.
3. **Add your own Firebase config.** The `google-services.json` file is not included in this repository.
   - Create a project in the [Firebase console](https://console.firebase.google.com/).
   - Add an Android app with the package name `com.google.mediapipe.examples.gesturerecognizer`.
   - Enable **Email/Password** authentication and **Cloud Firestore**.
   - Download `google-services.json` and place it in the `app/` folder.
4. Make sure the model file `gesture_recognizer.task` is in `app/src/main/assets/`. The Gradle script downloads it on the first build if it is missing.
5. Connect your phone with USB debugging enabled and press **Run**.

### Enable the background service
Open **Settings > Accessibility**, find **Gesture Phone**, and turn it on. Grant the camera permission when asked.

### ESP32 smart light (optional)
The app sends `GET http://<ESP32_IP>/toggle_light` when it sees an Open Palm.
1. Set the ESP32's IP address in `GestureAccessibilityService.kt` (`ESP32_IP`).
2. Make sure the phone and the ESP32 are on the same Wi-Fi network.
3. The ESP32 firmware is kept separate from this app. Your ESP32 must serve the `/toggle_light` endpoint and switch the light.

## Project structure

```
app/src/main/java/.../gesturerecognizer/
  LoginActivity.kt                 email and biometric login
  SignupActivity.kt                account creation
  GestureGuideActivity.kt          gesture guide with text-to-speech
  MainActivity.kt                  live camera screen
  GestureAccessibilityService.kt   background gesture service and actions
  GestureRecognizerHelper.kt       MediaPipe setup and recognition
  fragment/                        camera, gallery and permission screens
```

## Limitations and future work

- The ESP32 is a separate module and has only been tested as a prototype.
- Gesture recognition uses MediaPipe's pre-trained model. Accuracy depends on lighting and camera angle, and it has not been formally benchmarked.
- Planned improvements: user-configurable gesture-to-action mapping, more gestures, ESP32 discovery without a fixed IP, and tests.

## Acknowledgements

This project is built on top of Google's open-source
[MediaPipe Gesture Recognizer Android example](https://github.com/google-ai-edge/mediapipe-samples/tree/main/examples/gesture_recognizer/android),
licensed under the Apache License 2.0. Some files (such as `OverlayView`, `PermissionsFragment` and the results adapter) come from that example and keep their original license headers.

Added in this project: the background accessibility service, gesture-to-action mapping, ESP32 control, Firebase login and signup, biometric login, and the gesture guide.

## License

The original MediaPipe example code is licensed under the Apache License 2.0. See the headers in the individual source files. Add a `LICENSE` file to this repository (Apache-2.0 is a good default, since it matches the base project).
