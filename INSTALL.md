[← Sonora for Mac](README.md) · [Instalacja po polsku](INSTALACJA.md)

# How to install Sonora on a Mac

**Sony WH-1000XM6 · Sonora 1.6.2 (15) · macOS 26 or later**

Already using Sonora? [Update the existing copy](#update-or-uninstall). For WH-1000XX, WH-1000XM5 or WH-1000XM4, see the [preview guide](TESTING.md). Both builds include the [Speak-to-Chat fix](SPEAK-TO-CHAT.md#english).

Allow a few minutes. You can install Sonora using Finder and System Settings. You do not need a GitHub account, an Apple Developer membership, Xcode or Terminal.

## 1. Check your Mac and headphones

1. Click the Apple logo in the top-left corner of the screen and choose **About This Mac**.
2. Look for an **Apple M-series chip**, such as M1, M2, M3 or M4. This build cannot run on an Intel Mac.
3. Check that the macOS version is **26 or later**.
4. Check the model on the headphones. Sonora supports the **WH-1000XM6** over-ear headphones. The similarly named WF earbuds are a different model.

## 2. Get the installer

[**Download Sonora-1.6.2-arm64.dmg ↓**](https://github.com/donrafau/Sonora/releases/download/v1.6.2/Sonora-1.6.2-arm64.dmg)

Alternatively, go to the [1.6.2 release page](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) and expand **Assets** at the bottom.

| File on GitHub | What it contains |
| --- | --- |
| **Sonora-1.6.2-arm64.dmg** | Choose this file to install Sonora on your Mac. |
| SHA256SUMS.txt | Optional [download verification](SECURITY.md#verify-the-download). |
| Source code (zip) or (tar.gz) | GitHub automatically bundles the documentation and screenshots. These archives contain no installer. |

Start your download at `github.com/donrafau/Sonora`. If you are unsure where your copy came from, stop here.

## 3. Copy the application

1. Open **Finder**, the smiling face in your Dock.
2. Select **Downloads** in the sidebar. If your browser saved the file elsewhere, open the browser’s downloads list and choose **Show in Finder**.
3. Double-click **Sonora-1.6.2-arm64.dmg**. macOS checks the disk image and opens a Finder window. If it does not open, look for **Sonora** under **Locations** in the Finder sidebar.
4. Drag the Sonora icon on the left onto the **Applications** folder on the right. Wait for the copy to finish.

   <p align="center"><img src="media/sonora.png" alt="Sonora app icon" width="70">　→　📁 <strong>Applications</strong></p>

5. If macOS requests permission to copy into Applications, confirm in the system dialog. On a managed Mac, you may need help from your administrator.
6. Click eject ⏏ next to the **Sonora** disk in Finder. The copy in Applications remains on your Mac.
7. In Finder press **⇧⌘A** to open **Applications**. Double-click **Sonora**. If it opens, go straight to section 5, “Connect your WH-1000XM6”.

## 4. If macOS cannot verify the developer

This release is signed locally with an ad hoc signature. It has no Developer ID signature or Apple notarization. Your Mac cannot verify the identity of the publisher. If in doubt, the safest choice is to leave the app closed.

> [!WARNING]
> **Stop** if macOS reports malware, says the app will damage your computer or is damaged, or if the checksum differs. Remove the download and check its source. The steps below apply only to an unidentified developer or unavailable notarization.

If you obtained this release here, trust its publisher and accept the risk, macOS may allow an exception for Sonora alone. [Read Apple’s guidance first](https://support.apple.com/en-us/102445).

1. Dismiss the initial warning with **Done** or **OK** if available. Keep your copy of Sonora in Applications.
2. Open **Apple menu → System Settings → Privacy & Security**.
3. Scroll to **Security** and find the message that specifically names **Sonora**.
4. Choose **Open Anyway** beside Sonora. Some macOS versions first show **Open**.
5. Check the name again and confirm opening in the next dialog. If macOS asks, use Touch ID or your Mac password in the system dialog. Do not enter your password in a browser or GitHub issue.

**No button?** Try to open the installed copy from Applications again, then immediately return to Privacy & Security. The option appears only for a limited time. Managed Macs may restrict this. Contact your administrator if necessary. Leave Gatekeeper and other system protections on. [Apple’s instructions](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac)

## 5. Connect your WH-1000XM6

1. Choose **Allow** when macOS asks whether Sonora may use Bluetooth if you want to control your headphones. If you previously declined, open **System Settings → Privacy & Security → Bluetooth**, enable Sonora and reopen the app.
2. Turn on the headphones. In **System Settings → Bluetooth**, make sure Bluetooth is on.
3. **Already paired to this Mac?** Click **Connect** beside WH-1000XM6. If it already says Connected, skip the next item.
4. **New to this Mac?** Brand-new headphones may enter pairing mode automatically. If already paired to a phone or another device, hold the Bluetooth button on the headphones for about five seconds. Listen for “Pairing” or look for the double blue flash. Click **Connect** beside **WH-1000XM6** on your Mac. [Sony’s guide to the pairing button](https://helpguide.sony.net/mdr/2984/v1/en/contents/TP1001856849.html)
5. Open Sonora. Keep the standard **WH-1000XM6** name. After a few seconds the app should show the battery and current mode. A dash means the headset has yet to confirm that value.
6. If audio is still coming from the speakers, click **Control Center → Sound** in the menu bar and select **WH-1000XM6**. Starting Sonora with the headphones already connected preserves your current output.

## 6. Check the result

Click the headphones icon in the menu bar. You should see your battery level and listening mode. To switch between Polish and English, open **Settings → Appearance → Language**. The red window button leaves Sonora running in the menu bar. Press **⌘Q** to quit the app.

**Connected, but no readings?** Close Sony | Sound Connect on your phone and other Mac headphone controllers briefly. Allow Sonora to sync again. Keep your devices paired. [More troubleshooting](GUIDE.md)

## Update or uninstall

- **Update** — Quit Sonora with **⌘Q**, open the new DMG and drag the app into the same folder as your current copy. Choose **Replace**. If you installed it in your own account’s Applications folder, replace that copy there. Preferences live separately. macOS may request Bluetooth permission again.
- **Uninstall** — Turn off launch at login in Sonora if enabled. Quit the app, then move it from Applications to the Trash. Local preferences may remain. This preserves Bluetooth pairing and settings stored in the headphones.
