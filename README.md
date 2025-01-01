# shift-start-selfie

## The problem

Workers start a shift on a shared handheld by showing their face rather than typing a badge number. Gloves, helmets and hi-vis hoods are normal. Test with the real PPE before you pick a threshold.

## What this does

Compares a live capture with one reference photo for the picker and says pass or fail, with the reason.

Both images go through `FaceDetector.detect`, each must contain exactly one face, the live one has to clear the liveness limit, and then the two templates are compared with `FaceDetector.similarity`. Liveness is checked before the match on purpose, so a spoof never gets a similarity score.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## Try it

- [ ] `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- [ ] Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
- [ ] Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24.
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Pick a reference photo and a live photo; the result shows up under the buttons.

## FAQ

**Can this run on rugged handhelds?**
Anything arm64 with a usable front camera and Android 7 or newer. Budget devices with slow cameras need a longer frame gap.

**Is the score comparable between phones?**
Roughly, but camera quality shifts it. Tune your threshold on the handsets you will really deploy.

## More from FaceOnLive

If a face check is only one step in your onboarding (ID scan, liveness, then match), the [idv-agent](https://github.com/faceonlive/idv-agent) repo chains those together on the server side. More on-device and server SDKs are at https://solutions.faceonlive.si.
