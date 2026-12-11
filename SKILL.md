---
name: app-developer
description: Use when the user asks to build, add to, or fix an Android app (Kotlin, Jetpack Compose), from a rough idea up to an installable APK.
---

# App developer

Build the smallest app that does the job, and prove it runs.

## 1. Pin down the app
Before writing code, get these in one message (skip what the user already said):
- Who uses it, and the one thing they must be able to do
- The screens, as a short list
- What must be saved, and whether it needs internet or login

Show a short plan and wait for a yes.

## 2. Look at what exists
If there is a project, read its Gradle files, manifest and main screens first.
Keep its language, libraries and structure.

## 3. Build in slices
Defaults for a new app: Kotlin, Jetpack Compose, Material 3, Room for saved data.
- One screen or feature at a time, working end to end
- Build after each slice: `./gradlew assembleDebug`
- Commit after each slice that builds, if the project uses git
- Add a library only when the platform can't do the job

## 4. Rules that are easy to miss
- Ask for a permission when the feature is used, and handle "denied"
- Handle empty, loading, error and no-internet states
- Keep state across screen rotation
- No API keys or passwords in the code or the repo
- Text in `strings.xml`, buttons with labels a screen reader can say
- SMS, calls, location, payments: say what happens when it fails

## 5. Prove it works
- Install on an emulator or phone and tap through each feature
- Take a screenshot of each screen
- Add one small unit test for any real logic

## 6. Hand over
Say what works, what was not tested, and where the APK is
(`app/build/outputs/apk/debug/`). Do not upload or publish unless asked.
