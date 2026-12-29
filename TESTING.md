[Sonora](README.md) · [Po polsku](TESTY.md) · [Stable 1.6.1](https://github.com/donrafau/Sonora/releases/tag/v1.6.1)

# Test Sonora 1.7.0 on a Mac

**Build 14 · macOS 26 or later · Apple silicon · English and Polish**

Do you have **1000X THE COLLEXION (WH-1000XX)**, **WH-1000XM5** or **WH-1000XM4** headphones? A useful first result takes just a minute. Check the detected model and battery, then compare them with your headphones. You can report the result without changing any settings. If you rely on the WH-1000XM6 every day, [1.6.1 is still the stable release](INSTALL.md).

[**Download the test DMG**](https://github.com/donrafau/Sonora/releases/download/v1.7.0/Sonora-1.7.0-arm64.dmg) · [Release notes](https://github.com/donrafau/Sonora/releases/tag/v1.7.0) · [Share a test result](https://github.com/donrafau/Sonora/issues/new?template=test-1-7.md)

![Simulated WH-1000XX in Sonora showing five listening modes and DSEE Ultimate](media/preview-1.7-en.png)

*Simulated readings in the English interface. The public app uses original illustrations. Colour and shape are illustrative. Check the model code under Device.*

## Which controls should appear?

Sonora looks for a connected headset, checks the Sony control service and compares identification data with supported commands. Controls depend on firmware, connection type and the current listening mode. A missing control can mean the headset has yet to confirm support. A dimmed one is temporarily unavailable.

| Profile | What to check |
| --- | --- |
| [1000X THE COLLEXION · WH-1000XX](https://helpguide.sony.net/mdr/2998/v1/en/) | **Experimental.** Look for Standard, Music, Cinema, Game and Background Music. Check for DSEE Ultimate, automatic Ambient, voice focus and ten EQ bands. Battery care appears only if confirmed by the headset. |
| [WH-1000XM5](https://helpguide.sony.net/mdr/wh1000xm5/v1/en/) | **Experimental.** Manual Ambient with Focus on Voice, DSEE Extreme, Clear Bass and five EQ bands. No Cinema or automatic Ambient controls in this profile. |
| [WH-1000XM4](https://helpguide.sony.net/mdr/wh1000xm4/v1/en/) | **Experimental.** Similar EQ and manual Ambient to the XM5, with a wind noise reduction option. The older protocol limits source controls and cannot reliably report calls on a second device. Avoid changes during calls. |
| [WH-1000XM6](https://helpguide.sony.net/mdr/2984/v1/en/) | Existing profile. Automatic Ambient, DSEE Extreme, ten EQ bands and listening modes including Cinema. Fala Click to Chat can control Sony Ambient on the XM6 only. |

The three new profiles have been checked with simulations and available device reports. **We have no physical validation for them.** Previous physical XM6 tests were on earlier versions of Sonora. This build passed 4,076 automated checks plus 109 interface checks across 54 simulated views. Coverage includes model selection, dropped connections, delayed replies, malformed packets and settings read-back. The tests cannot establish how a real firmware version behaves or how an effect sounds.

## Install the preview

1. Open **Apple menu → About This Mac**. Check for an Apple M-series chip and macOS 26 or later. This DMG cannot run on Intel Macs or Windows.
2. Get `Sonora-1.7.0-arm64.dmg` from **Assets** on the [1.7.0 release](https://github.com/donrafau/Sonora/releases/tag/v1.7.0). The automatic source archives contain documentation and graphics. The app is in the DMG.
3. Check that the download is **21,309,827 bytes**. You can compare the [published SHA-256](https://github.com/donrafau/Sonora/releases/download/v1.7.0/SHA256SUMS.txt) with the value below. If you use Terminal, run `shasum -a 256 "$HOME/Downloads/Sonora-1.7.0-arm64.dmg"` for a file saved in Downloads.

```text
af845a570a15a403b640359839002e29723b24f2734f7263f0cc065d2c3eceeb
```

> [!WARNING]
> The app and DMG have local ad hoc signatures. There is no Apple Developer ID signature or Apple notarization. A matching checksum confirms the bytes only. If the hash differs, macOS reports damage or malware, or you have doubts about the source, stop. Keep Gatekeeper enabled.

4. If Sonora is running, quit with **⌘Q**. Closing its window leaves it in the menu bar. Keep the stable installer for rollback. Open the new DMG and drag **Sonora** to **Applications**. If updating, replace the copy in the same folder. Eject the Sonora disk in Finder.
5. Open **Applications → Sonora**. If macOS only says the developer cannot be verified or Apple cannot check the app, review [Apple’s guidance](https://support.apple.com/en-us/102445). Only if you trust this specific download, open **System Settings → Privacy & Security**, find Sonora under Security, choose **Open Anyway** if available and confirm. Respect any management restrictions on your Mac.
6. Allow Sonora to use **Bluetooth** so it can read the headphones. You can review this under **Privacy & Security → Bluetooth**. A new build can prompt again.

## Try it without changing settings first

1. Pause playback and finish any calls. Connect one supported pair in **System Settings → Bluetooth**. Keep the original name. For WH-1000XX choose **1000X THE COLLEXION**. Use regular Bluetooth Classic. Entries beginning with `LE_` and WF earbuds are outside these profiles.
2. Open **Device**. Check the model, firmware and battery. If identification is wrong, stop here. If another app holds the control connection, briefly close Sony Sound Connect or other controllers and refresh once. Keep pairing intact.
3. Compare the controls with the table. Two supported headsets on the same Mac pause control. One headset shared with a phone or TV is fine. The displayed codec refers to the current stream when the headphones report it.
4. Optionally, note your current mode in a quiet place. Switch once between ANC and Ambient, wait for the headset to confirm, then restore the original mode. If you use the physical button, check whether Sonora follows it. Never test while driving or during a call.

## Share a result if you like

[Open the test form](https://github.com/donrafau/Sonora/issues/new?template=test-1-7.md) with a GitHub account. A successful test is useful too. Include the model, firmware if known, macOS version, what appeared and what you tried. **Device → Compatibility report → Copy report** copies a short report locally. Read and redact it before pasting. Sonora does not submit it.

Issues are public. Leave out serial numbers, Bluetooth addresses, names of people and devices, account details, media titles, screenshots showing personal information, recordings and raw logs. Keep security details private. See [Security](SECURITY.md).

## Go back to the stable version

Restore any headphone settings you changed while testing. Quit with **⌘Q**, replace the app with [Sonora 1.6.1](INSTALL.md) and open it again. The stable profile supports WH-1000XM6 only. Reinstalling an app does not undo changes stored by your headphones. To stop testing without reinstalling, quit Sonora and move the application to the Trash.

