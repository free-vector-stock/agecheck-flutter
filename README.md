# Age check with liveness (Flutter)

Confirms a live person is present before an age-gated sale. I put this together in Dart for Flutter.

Liveness only, one capture. Only a pass or fail goes back to the app.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

Feel free to copy any of this into your own project.
