# External TestFlight testing

Internal testers get a build as soon as it finishes processing. External testers only get a build after TestFlight App Review has approved it, and App Store Connect needs some extra information before you can submit one. This page lists what the project already does, what you set in App Store Connect, and text you can paste into it.

## Already set in the project

- **Export compliance:** `ITSAppUsesNonExemptEncryption = NO` (the app uses no encryption of its own), so App Store Connect doesn't ask about encryption for each build.
- **Permission prompts:** `NSMicrophoneUsageDescription` (all platforms) and `NSAudioCaptureUsageDescription` (macOS, in `Info.plist`).
- **macOS App Sandbox:** audio input and user-selected files only, with no network access.
- **Privacy manifest:** `Transcripta/PrivacyInfo.xcprivacy` says the app doesn't track and collects no data. The app's own code uses none of the APIs that need a reason (UserDefaults, file timestamps, boot time, disk space), so the manifest leaves out `NSPrivacyAccessedAPITypes`: App Store Connect treats an empty list there as an invalid manifest (ITMS-91056). It also leaves out `NSPrivacyTrackingDomains`, which Apple's TN3181 says to remove when tracking is off. If you use one of those APIs later, add `NSPrivacyAccessedAPITypes` with its reason, or uploads get an ITMS-91053 warning.
- **App category:** Productivity.

## Before the first external build

1. **Upload a build that isn't internal-only.** A build uploaded as *TestFlight Internal Only* can't be added to an external group.
   - From Xcode: choose **TestFlight & App Store** in the Organizer's Distribute App sheet (or, under Custom › App Store Connect, leave *TestFlight internal testing only* unchecked).
   - From Xcode Cloud: in the workflow's Archive action, set Deployment Preparation to **TestFlight and App Store**, not *TestFlight (Internal Testing Only)*. Then start a new build.
2. **Fill in Test Information** (TestFlight › Test Information) with the text below.
3. **Create an external group** (TestFlight › External Testing › +). App Store Connect asks for an internal group first; you already have one.
4. **Add the build to the group**, enter *What to Test*, and click **Submit Review**. The first build of each version gets a full review; later builds of the same version often go out without one.
5. **Invite testers** by email or with a public link. A public link can be limited to certain devices and OS versions, which is useful here because the app needs macOS 26 or iOS, iPadOS and visionOS 27.

## Text for App Store Connect

### Beta App Description

> Transcripta transcribes speech on your device in English and Japanese. Transcribe live from the microphone or, on a Mac, from everything the Mac is playing or one app such as Zoom. You can also transcribe audio and video files. On devices with Apple Intelligence, it writes short recaps during a live session and a summary at the end. Transcripts and recaps are saved in History on the device, and audio never leaves it.

### Feedback Email

Use an address you're happy to show to testers: TestFlight shows it in the app and uses it as the reply-to address on invitations.

### Beta App Review Information

- **Contact information:** your name, phone number and email (seen by Apple only).
- **Sign-in required:** No. The app has no accounts.
- **Review notes:**

> Transcripta needs no account and no network access of its own. Everything runs on the device.
>
> Requirements: macOS 26 or later, or iOS / iPadOS / visionOS 27 or later, on hardware that supports Apple's on-device Speech models. The Speech models download on first use, with a progress bar. They aren't available in the Simulator, so please test on a device.
>
> How to test: choose English or Japanese, select Live, press Start and speak. Text appears as you talk. On a Mac you can also turn on System audio (all audio or one app) and play a video, or turn on Microphone and System audio together for a call. To transcribe a file, select File, press Open File… and choose an audio or video file.
>
> Recaps and the end-of-session summary use Apple Intelligence. On a device without it, or with it turned off, the Recap panel explains why and transcription works as usual.
>
> Permissions: the microphone prompt appears when you first start the Microphone source. On macOS, the system audio prompt appears when you first start System audio.

### What to Test (first external build)

> Thanks for testing Transcripta! Please try:
> - Live transcription from the microphone, in English and in Japanese.
> - On a Mac: system audio, both all audio and a single app, and microphone plus system audio together during a call (use headphones).
> - Transcribing an audio or video file.
> - Recaps during a session of 10 minutes or more, and the summary when you press Stop (needs Apple Intelligence).
> - History: search, open, copy, share, export and delete saved sessions.
>
> Send feedback with a screenshot from the TestFlight app. Tell us your device and OS version, and which source and language you were using.

## Later, for the App Store

TestFlight doesn't need these, but the App Store will: a privacy policy URL, the App Privacy answers in App Store Connect (*Data Not Collected* matches the privacy manifest), screenshots, and a support URL.
