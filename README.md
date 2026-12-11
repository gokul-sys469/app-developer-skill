# app-developer-skill

A Claude Code skill for building Android apps with Kotlin and Jetpack Compose, from a rough idea to an installable APK.

## What it does

- Asks who the app is for, what screens it needs and what it saves, then shows a short plan
- Reads the existing project first and keeps its structure
- Builds one feature at a time and checks the build after each one
- Covers the things that are easy to forget: denied permissions, empty and error states, screen rotation, keys in code
- Tests the app on an emulator or phone, with screenshots
- Says what works, what was not tested and where the APK is

## How to use it

Copy `SKILL.md` into `~/.claude/skills/app-developer/`, then ask Claude Code something like "build me an Android app for tracking expenses".
