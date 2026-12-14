# Drivers and faces: step-up check

Asks a driver for a face check only when a risk rule fires, so most sessions are never interrupted.

Usable as a starting point; not hardened for production.

## Recipes

### 1. Run it

Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync. Run it on a real arm64 phone. The emulator camera is not good enough for liveness. Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.82 and liveness is 0.60. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own driver flow

A driver proves it is really them at the start of a shift, before they can take trips. Change the strings and the decision callback; the engine calls stay the same. Drivers will try to let a friend take the shift. Liveness matters more here than the match threshold.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android
