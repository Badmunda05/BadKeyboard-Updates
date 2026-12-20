# Bad Keyboard privacy policy

**Pbx Studio · Android version 1.0.0 · 20 December 2026**

This policy covers Bad Keyboard (com.badkeyboard.app). You can use the keyboard without enabling Smart Copy Pro or automatic update checks.

## Typing and local storage

The keyboard processes key presses and text around the cursor on your device to provide suggestions, corrections and transliteration. Text you enter goes to the app you are typing in. That app handles the text under its own policies.

Settings, learned words, shortcuts, custom images and vault entries can be stored locally. The private vault stores encrypted entries. Content you copy from the vault can leave the vault through the system clipboard.

## Clipboard history

While the keyboard service is running, it listens for clipboard changes. When Android allows access, Bad Keyboard can automatically save copied text and images in local history, even before you paste them. This can include sensitive information. Older unpinned items are removed as history fills up. Pinned items remain until removed. Avoid copying secrets you do not want saved.

## Optional features and permissions

- **Smart Copy Pro** uses Android Accessibility to read accessible screen text, copy selections or pages, and take screenshots for text recognition when requested. Smart Auto Clicker uses the same service to perform taps and swipes you configure. The service can check which app is open to stop tools in supported payment apps. With full payment protection enabled it can check window changes even when the tools are idle. Turning both tools off can leave the service enabled. To revoke access, turn off Smart Copy Pro in Android Accessibility settings.
- **Image to text** processes images on the device. The last screenshot used for recognition can remain in local app storage until replaced or cleared. Copied results can appear in clipboard history.
- **Voice typing** uses your phone’s speech recognition provider. The keyboard requests offline recognition, but the provider may send audio to its servers under its own privacy policy.
- **Calendar** features can request access to read or create events. Your calendar provider may sync events according to your account settings.

## Updates and external services

When you check for updates, the app fetches a public version file from GitHub over HTTPS. If you enable update notifications, the app also checks on activation and roughly once a day. Android schedules checks and can keep them scheduled across restarts. You can switch off update notifications under About.

GitHub receives the request, including your IP address and technical connection information. The update request does not include typed text, clipboard contents, screenshots, vault entries or a unique device identifier. See [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Opening the store link takes you to Uptodown, which handles that visit under its own policies.

## Your controls and contact

You can change permissions in Android settings. Clearing Bad Keyboard’s app storage or uninstalling the app removes its local data, including saved shortcuts and vault entries. Save anything you need first. This does not remove copies already pasted, shared or stored by other apps.

For privacy questions, contact Pbx Studio using the support email on the Bad Keyboard listing on Uptodown. Please do not send passwords, private messages or vault contents.
