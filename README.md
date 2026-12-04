# Vapor

Vapor is an offline D&D 5e character sheet for Windows and Android. This repository holds **releases only**. Source code lives in a separate, private repository.

## Windows

- **Installer:** download `Vapor-Setup-x.y.z.exe`, run it, choose a folder, and optionally add a desktop shortcut. After v0.7.0, the installed app checks this repository for updates on launch, downloads them in the background, and will ask you to **Restart to update**.
- **Portable:** download `Vapor-portable-x.y.z.exe` and run it; no install required.
- **Zip:** unzip `Vapor-win-x64-vX.Y.zip`, open the `Vapor-win32-x64` folder, and double-click `Vapor.exe`. Leave the exe next to the other files in that folder.

The portable and zip builds do not auto-install updates. They show an **Update available** banner with a download link back to this page.

Windows SmartScreen may warn because the app is not signed with a Microsoft-issued certificate. Choose **More info → Run anyway**.

## Android

1. Download `Vapor-x.y.z.apk` on the phone.
2. If Android blocks the install, allow **Install unknown apps** for your browser or Files app, then open the APK and install.
3. Play Protect may warn because the APK is not from the Play Store and is signed with our own key. You can install anyway.

Starting with **v0.7.0**, the app can check this repository for updates and offer to install them. If you already installed v0.6.0, install v0.7.0 **manually once**; later versions will update in-app.

Minimum Android version is 7.0.

The sheet itself works fully offline. It only uses the network when you check for or download an update.

## License notes

This work includes material from the System Reference Document 5.1 (“SRD 5.1”) by Wizards of the Coast LLC, available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the Creative Commons Attribution 4.0 International License.
