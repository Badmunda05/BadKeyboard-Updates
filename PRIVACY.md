# Bad Keyboard privacy policy

**Pbx Studio · Android version 1.0.1 · 25 December 2026**

This policy covers Bad Keyboard (`com.badkeyboard.app`). Typing, themes, fonts, shortcuts, snippets and local clipboard history work without requiring automatic update checks or optional tools.

## Typing and local storage

The keyboard processes key presses and text around the cursor on your device to provide suggestions, corrections and transliteration. Text you enter goes to the app you are typing in. That app handles the text under its own policies.

Settings, learned word pairs, shortcuts, snippets, favourites, custom images and vault entries are stored locally on your device. The private vault stores encrypted entries. Biometric paste uses a temporary in-memory transfer protected by your device biometrics.

## Clipboard history

When Clipboard history is enabled in settings and Android allows access, Bad Keyboard saves copied text and images locally on your device. Turning Clipboard history off stops saving new copies while keeping existing entries until you remove them. Older unpinned items are removed as history fills up. Avoid copying sensitive secrets you do not want stored locally.

## Optional features and permissions

- **Image to text (Offline OCR)** processes images locally on your device using an offline recognition engine. Copied results can appear in clipboard history.
- **Voice typing** uses your phone’s speech recognition provider. The keyboard requests offline recognition, but the provider may send audio to its servers under its own privacy policy.
- **Translate** sends only the reviewed text to your chosen HTTPS server when you explicitly tap **Translate**.
- **Calendar** features request access only when you choose to read or create events. Your calendar provider may sync events according to your account settings.

## Updates and external services

Update checks contact GitHub over HTTPS only when you tap **Update your app** under Settings. GitHub receives the request, including your IP address and technical connection information. No typed text, clipboard contents, screenshots, vault entries or unique device identifiers are included in this request. See [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Your controls and contact

You can manage or revoke permissions at any time in Android settings. Clearing Bad Keyboard’s app storage or uninstalling the app removes all its local data, including saved shortcuts, snippets and vault entries. Save anything you need first. This does not remove copies already pasted, shared or stored by other apps.

For privacy questions or support, contact **Pbx Studio** via the repository at [BadKeyboard-Updates](https://github.com/Badmunda05/BadKeyboard-Updates). Please do not send passwords, private messages or vault contents.
