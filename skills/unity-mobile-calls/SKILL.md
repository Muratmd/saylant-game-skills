---
name: unity-mobile-calls
description: Make the right technical calls for a Unity mobile game, using lessons from real Android builds. Covers stutter and frame rate, blurry or jagged graphics, quality settings, APK size, Android build failures, emulator problems, save loss and testing. Use whenever a Unity phone game lags, looks pixelated, is too large, fails to build, loses progress, or is about to get a visual upgrade.
---

# Unity mobile calls

Measure first, then change one thing. Most of our bad decisions here came from guessing the cause.

## Answer in this shape

1. **Verdict:** the change to make first.
2. **Why it is the likely cause,** and whether that is measured or assumed.
3. **How to confirm it** on a real phone.
4. **What it may cost** in sharpness, size, battery or build time.

Engine and store tooling changes often. Check version-specific advice against the project and current documentation.

## Smoothness against sharpness

The common path on a detailed 3D game:

| Settings | Usual result on a phone |
|---|---|
| Full resolution, 4x MSAA, upscaling, 120 FPS | Stutters and heats up |
| Low resolution, anti-aliasing partly off | Smooth, but players call it pixelated |
| 60 FPS default, anti-aliasing always on, slightly reduced resolution, automatic steps down to a fixed floor | A good balance to start from |

So:

- **Do not remove anti-aliasing first.** Thin lamps, wires and lines break into dots. Save on resolution, bloom, shadows and reflections instead.
- **Set a floor for automatic quality.** Without one, slow phones fall to a resolution that looks broken. Around 700 lines is a sensible starting floor.
- Default to 60 FPS and offer 120 as a setting unless the owner wants otherwise. 120 leaves half the time per frame.
- Treat every sharpness upgrade as a performance risk and test it on a mid-range phone before release.
- Measure GPU cost by switching features off in shuffled order, several times. Single readings misled us.

## Usual suspects for stutter

Check in this order, because these are common and easy to miss:

1. A full-screen procedural shader, such as an animated sky. Bake it to a texture. It can stay hidden while you "fix" everything else.
2. Physics rate and solver iterations set too high, with unlimited catch-up. Cap `Time.maximumDeltaTime`.
3. Real-time reflection probes refreshed during transitions. Refresh once at the end.
4. UI text rebuilt every frame, or one large canvas. Update on change and split canvases.
5. Mirrored or reflected copies of the scene. They draw much of the world twice.
6. Full-detail models for distant objects and rivals.

## App size

Read the build report and start with the largest assets. In 3D games, big savings often come from sharing identical vertices, dropping unused tangents, compressing meshes and shrinking reflection textures. Do not cut textures blindly.

## Android builds

- **Build from a separate copy or clean checkout** in batch mode. The open Editor stays usable, and dialogs cannot freeze the build.
- A dependency resolver can open a window mid-build and block everything. If you disable automatic resolution, write library versions in the Gradle template and update them with the ad package.
- If the Editor stops answering commands, suspect a modal dialog before suspecting your code.
- "Up to date" can describe an older compile. Prove new code is loaded by reading a new type or value.
- After a scripted install, check the installed version. An offline emulator can fail quietly while you test the old build.
- Raise the version code for every store upload.
- An intro video crashed one game's emulator under Vulkan, and OpenGL ES 3 worked. That is one case: compare both APIs on real devices before choosing.
- An emulator proves that a build starts. It does not prove speed, sound or touch feel.

## Saves and signing

- **Back up the save before testing.** Play Mode with cloud save on can overwrite the owner's real progress.
- Store builds and side-loaded builds usually have different signatures. Switching means uninstalling, and an anonymous account may not come back. Tell testers which channel to stay on, and offer a sign-in before progress becomes valuable.
- Google sign-in needs an OAuth client for each signing certificate. If it works from the store but not from an APK, check this first.
- When a list grows, old progress indexes can mark new content as done. Version the save and migrate it.
- Append to lists that are saved by index. Never reorder them.

## Building scenes from code

Scene-building scripts make big changes repeatable, but a rebuild erases manual edits. Say so before running one, and add small rebuild commands for single rooms or screens.

## Before calling it done

State which of these happened: compiled, ran in the Editor, ran on an emulator, ran on a real phone, tried with an old save. "It compiles" is not "it works".
