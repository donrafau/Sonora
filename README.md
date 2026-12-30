<p align="center">
  <img src="media/sonora.png" width="104" alt="Sonora app icon">
</p>

<h1 align="center">Sonora for Sony WH-1000XM6</h1>

<p align="center">
  <strong>Control your Sony headphones from the macOS menu bar.</strong><br>
  Steruj słuchawkami Sony WH-1000XM6 z paska menu na Macu.
</p>

<p align="center">
  <a href="https://github.com/donrafau/Sonora/releases/download/v1.6.2/Sonora-1.6.2-arm64.dmg"><strong>Download Sonora 1.6.2 for Mac ↓</strong></a> ·
  <a href="INSTALL.md">Installation guide</a> ·
  <a href="README.pl.md"><strong>Po polsku</strong></a> ·
  <a href="INSTALACJA.md">Jak zainstalować</a>
</p>

<p align="center">macOS 26+ · Apple silicon · English &amp; Polish · 11.8 MiB</p>

<p align="center"><a href="https://github.com/donrafau/Sonora/releases/tag/v1.7.1">Mac preview 1.7.1</a> · <a href="TESTING.md">Testing guide</a> · 1000X THE COLLEXION, WH-1000XM5 &amp; WH-1000XM4 · <a href="TESTY.md">Testy po polsku</a></p>

<p align="center"><a href="https://github.com/donrafau/Sonora/releases/tag/windows-v1.1.0-preview.4"><strong>Windows 11 x64 preview · 1.1.0-preview.4 ↓</strong></a><br>Test release · unsigned · native Windows and physical headset testing pending</p>

<p align="center">
  Sonora works with <a href="https://github.com/donrafau/Fala"><strong>Fala</strong></a> · <a href="GUIDE.md#fala">Set up both apps</a><br>
  Hold one shortcut to quiet Mac audio and hear the room. Release it to restore your settings.
</p>

![Sonora for Mac showing Sony WH-1000XM6 battery, AAC codec, Ambient Sound, Focus on Voice, Cinema and DSEE Extreme](media/sound.png)

**Sonora** is an independent Mac app for the Sony WH-1000XM6 over-ear headphones. Switch from noise cancelling to Ambient Sound, adjust the equalizer or pin a Bluetooth source without reaching for your phone. The app reads settings directly from the headphones, works locally and requires no account.

**Po polsku** · Sonora to aplikacja na macOS do obsługi słuchawek Sony WH-1000XM6. Zmienisz redukcję hałasu ANC, tryb otoczenia, korektor i źródło dźwięku bez sięgania po telefon. [Opis po polsku](README.pl.md) · [Instalacja krok po kroku](INSTALACJA.md)

## Speak-to-Chat without interruptions

In **1.6.2** for WH-1000XM6 and **1.7.1** for preview users, Sonora stays quiet when your headphones detect speech and temporarily switch to Ambient Sound. It discards pending announcements when the conversation ends. Manual changes outside conversations can still be announced. [Test results and listening check](SPEAK-TO-CHAT.md#english)

Screenshots from earlier releases show product photos. Current Mac downloads use original illustrations.

## Test release · Sonora 1.7.1 (16)

**Have a 1000X THE COLLEXION (WH-1000XX), WH-1000XM5 or WH-1000XM4?** The [Mac preview](https://github.com/donrafau/Sonora/releases/tag/v1.7.1) selects a profile and shows the controls reported by your headphones. Start with the model and battery. You can [share a result](https://github.com/donrafau/Sonora/issues/new?template=test-1-7.md) without changing a setting. Reports are public and optional. Leave out personal data, serial numbers, Bluetooth addresses and logs.

All three new profiles are **experimental**. We checked them with simulations and available device reports. Physical testing is still needed. We confirmed Speak-to-Chat on WH-1000XM6 using a local build of 1.7.1 with the same executable code. The preview has an ad hoc signature and lacks Apple notarization. [Read the installation steps, model differences and test limits](TESTING.md) · [Instrukcja po polsku](TESTY.md).

**Stable download and instructions below · [Sonora 1.6.2 for WH-1000XM6](https://github.com/donrafau/Sonora/releases/latest)**

## Roadmap

[Windows 11 x64 · 1.1.0-preview.4](https://github.com/donrafau/Sonora/releases/tag/windows-v1.1.0-preview.4) is the latest separate test release (portable ZIP and installer EXE, changelog, first-run guide, feedback guide, licenses and SHA-256). It retains EQ charts, profile confirmation, improved connection cards and tray controls, local voice announcements, optional audio ducking (off by default), and local headphone photo customization. Preview.4 also stops queued and playing Sonora announcements during confirmed Speak-to-Chat conversations, silently handles automatic Ambient and return to ANC, and preserves manual announcements outside conversations when status is reliable. WH-1000XX, XM5 and XM4 profiles are experimental; all four models including XM6 require physical Windows tests. The app and installer are unsigned. Keep OS protections enabled. Mac instructions below do not apply to Windows.

## Get started

1. Open **Apple menu → About This Mac**. You need an Apple M-series chip, macOS 26 or later and the **WH-1000XM6**. Our hardware checks used XM6 firmware 3.1.5. See [test coverage by version](SPEAK-TO-CHAT.md#english).
2. Download [Sonora-1.6.2-arm64.dmg](https://github.com/donrafau/Sonora/releases/download/v1.6.2/Sonora-1.6.2-arm64.dmg). Open it in Finder and drag **Sonora** into **Applications**. Eject the disk image.
3. Open the installed copy. Allow Bluetooth access if you want to control your headphones, then connect them in **System Settings → Bluetooth**. Keep the default name `WH-1000XM6`.

> [!IMPORTANT]
> This independent build has a local ad hoc signature and has not been notarized by Apple. macOS may block the first launch. Read [the step-by-step installation and security guide](INSTALL.md) before deciding whether to open it. No developer account or Terminal commands are required for installation.

## What you can do

| | |
| --- | --- |
| **Noise control** | Choose ANC, Ambient Sound or Off. Set Ambient level 1–20, automatic adjustment, sensitivity and Focus on Voice. Sonora can pause Speak-to-Chat in voice-focused Ambient and remember your choice for ANC. |
| **Listening modes** | Switch between Standard and Cinema. Check DSEE Extreme activity, edit a 10-band EQ and save curves on this Mac. Some listening modes limit processing options. |
| **Multipoint** | See connected devices. Switch or pin the audio source, release the pin or disconnect one device while keeping it paired. Check the codec reported for the current stream. |
| **Menu bar** | See battery percentage, control playback and check the connection summary. Hover to keep a popup open. Closing the main window keeps Sonora available. |
| **Stereo & calls** | Get a warning when the Mac drops to a low-quality headset format. Switch to the built-in mic from the alert when available. Choose a separate microphone for calls. |
| **Usage** | Track time worn, playback by mode and the last seven days. Statistics reflect activity observed by Sonora. Battery health and lifetime counters are unavailable. |
| **Appearance & speech** | Match macOS or adjust Liquid Glass opacity. Choose a theme, an app icon and optional voice prompts. Polish Sonora announcements play locally on the active XM6. |

| [10-band equalizer](media/equalizer.png) | [Light mode and Liquid Glass](media/appearance.png) |
| --- | --- |
| ![Custom headphone EQ](media/equalizer.png) | ![Liquid Glass settings](media/appearance.png) |

[View all screenshots](media/README.md) · [Usage tips, keyboard shortcuts and troubleshooting](GUIDE.md) · [Privacy and release verification](SECURITY.md)

## Using a phone, TV or another Mac audio app

The Mac must remain connected to the XM6. You can adjust sound settings while another paired device plays. Some changes produce a headset tone. Switching or disconnecting a source may interrupt playback. The headphones report one current codec, with no live bitrate.

**Sony | Sound Connect** on a phone can temporarily take over control. Sonora waits and reads the settings again when the channel becomes available. Use the [Sony WH-1000XM6 Help Guide](https://helpguide.sony.net/mdr/2984/v1/en/) for pairing, firmware updates and features tied to the mobile app.

## Sonora + Fala

[Fala](https://github.com/donrafau/Fala) lets you set separate priorities for headphones, speakers and microphones. For example, your **WH-1000XM6** can take over when they reconnect while the MacBook microphone stays selected.

With **Click to Chat**, hold your shortcut to lower app audio on the Mac and switch the headphones to Ambient Sound at 20/20. You hear the room through the headphones’ own microphones. Release the keys to return to your previous volume and listening mode. Sonora keeps control of the headphones over Bluetooth throughout.

Both apps work independently. [Download Fala](https://github.com/donrafau/Fala/releases/latest) · [Set up Sonora and Fala](GUIDE.md#fala)

## Releases and support

- [Sonora 1.6.2 · build 15](https://github.com/donrafau/Sonora/releases/tag/v1.6.2) · [SHA-256 checksum](https://github.com/donrafau/Sonora/releases/download/v1.6.2/SHA256SUMS.txt) · [Report an issue](https://github.com/donrafau/Sonora/issues/new/choose)
- This repository distributes the finished app and documentation. GitHub’s automatic **Source code** archives contain the documentation and screenshots. The Mac app is in the **DMG**; the Windows preview is in the **ZIP** or **EXE** under Releases.
- Describe reproducible issues in English or Polish. Remove personal names, song titles and device addresses from screenshots before posting.

Sonora is independent of Sony and Apple. Product names and trademarks belong to their respective owners. [Credits](SECURITY.md#credits)
