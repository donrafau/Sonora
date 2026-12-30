[← Sonora for Mac](README.md) · [Installation](INSTALL.md) · [Poradnik po polsku](PORADNIK.md)

# Using Sonora with the Sony WH-1000XM6

## Start with the menu bar

Click the headphones to see battery, source, volume and noise controls. Right-click for the full window. Closing the window keeps the menu bar panel available. If macOS moves the icon out of sight, open Sonora from Applications and check **Settings → Menu bar**. You can Command-drag the icon in its connected and disconnected states.

| Shortcut in Sonora | Opens or runs |
| --- | --- |
| ⌘1 · ⌘2 · ⌘3 · ⌘4 | Sound · Equalizer · Device · Statistics |
| ⌘, | Settings |
| ⌘R | Read the settings again |
| ⌘0 · ⌃⌘F | Open window · Toggle full screen |
| ⌘W · ⌘Q | Close window · Quit Sonora |

**When connected** in Settings lets you independently enable a summary, switch audio output to the XM6 and keep your previous microphone. If macOS briefly selects the XM6 mic, Sonora tries to restore the previous one. Sonora can return to the previous output at disconnect if it is still available and you have not switched manually. These rules apply to the next connection while the app runs.

Choose 5, 8, 12 or 20 seconds for the summary and audio warning. Hover to pause the timer. Click × to dismiss.

## Sound

- **ANC, Ambient or Off.** In Ambient, adjust the level from 1 to 20, enable Focus on Voice or choose automatic adjustment and its sensitivity. The displayed value is the setting reported by the headphones. Actual amplification can vary as your surroundings change.
- **Speak-to-Chat.** With the default rule, Sonora switches it off when Ambient and Focus on Voice are both active. Back in ANC, your last ANC choice is restored. **Settings → Speak-to-Chat** lets you change or reset this rule. Other modes stay under manual control.
- **Announcements during conversation.** With Speak-to-Chat enabled, a manual selection in Sonora can still be announced. When the headphones detect speech, Sonora stops any prompt and skips automatic Ambient Sound and the return. When the speech status is unavailable, Sonora may also skip a change made on your phone. [Listening check and limits](SPEAK-TO-CHAT.md#english)
- **Standard and Cinema.** If the EQ or DSEE controls are unavailable, try Standard. Some processing options are mutually exclusive. Background mode also depends on the voice assistant configuration in Sony | Sound Connect.
- **Equalizer.** Change the 10 bands and save a curve locally. Review it before clicking **Apply**. This changes the headphones’ Custom preset. Custom 1 and Custom 2 remain intact. If another device changes the preset, review the new settings before applying.
- **Voice prompts.** Enable Sonora announcements in Settings. The headphones must be worn, this Mac must be the current source, and the same XM6 must be its stereo output. Sonora skips prompts during calls and stops them if the route changes. Optional lowering of other audio depends on macOS support. The Polish recordings play from your Mac and leave the Sony firmware unchanged.

## Phone, TV and multipoint

Enable the two-device option in Sony | Sound Connect. Keep the Mac connected. Open **Device → Bluetooth connections**.

| Choose | What happens |
| --- | --- |
| Switch | Select a source and allow automatic switching again. |
| Pin | Hold the chosen source until you unpin it. Calls can still take priority. |
| Disconnect | Confirm which device should leave the connection. Pairing is preserved. Reconnect from that device when needed. |
| Reconnect | Briefly reconnect this Mac to the same headphones. The other device is not asked to disconnect. |
| Use phone controls → Release | Let Sound Connect use the control channel for two minutes while the audio link remains up. |

Pause playback before switching or disconnecting. Audio may move to speakers. Switching sources can stop playback. If a source holds on to the stream, pause it, switch and press play on the intended device. The power button turns the **headphones** off after confirmation. Turning them on again requires the physical power button.

Hover over a codec for details. The current codec is reported by the headset for a single stream. During a call or while the source changes, the readout can be unavailable. A missing title may simply mean the source does not send metadata.

## Why did stereo turn into mono?

When an app uses the headset microphone, Bluetooth may switch to a lower-bandwidth voice format. Sonora checks the Mac’s output format. It cannot measure radio reception, packet loss or the audio format on a TV.

1. Outside a call, look for the warning under the menu bar, in the panel or in Sonora’s main window.
2. If available, click **Use MacBook Microphone** or **Use Built-in Microphone**. This changes the Mac’s default input only.
3. Give the Mac a few seconds. A visible alert confirms recovery once it detects stereo. If another app still uses the XM6 mic, set that app’s input to the Mac or the system default.

<p align="center"><img src="media/stereo.png" width="382" alt="Stereo restored after the Mac confirmed two-channel audio"></p>

## Calls on Mac and iPhone

In **Device → Calls and microphone**, choose a call microphone. A built-in or USB mic can help preserve stereo. Use the system audio settings inside FaceTime or your calling app where possible.

For a call on Mac, select **Use Mac for this call** or enable the optional Phone and FaceTime rule. The automatic rule uses local audio activity and can make mistakes. Initial audio may come from the previous output. After the call Sonora tries to restore the previous devices, respecting manual changes. **Restore Mac audio** ends the profile manually.

For a call on iPhone, leave routing to the phone. Sonora cannot force a hands-free connection away from another device.

## Fala

[Fala](https://github.com/donrafau/Fala/releases/latest) is an optional, separate app. With both apps installed in Applications or your account’s Applications folder, start them in either order. Look for **Connected to Fala** under **Settings → When connected**.

1. In Fala, select the WH-1000XM6 as the Mac’s stereo output. Pause playback on your second device.
2. Under **Click to Chat**, select **Otoczenie Sony**. Start monitoring. Fala lowers app audio and Sonora asks for Ambient 20/20 with automatic adjustment and Focus on Voice temporarily off.
3. Stop monitoring or release the held shortcut. Sonora restores the previous settings if possible. A manual change takes priority. If a call or disconnect interrupts restoration, check **Sound → Noise control** for **Restore** or **Keep current**.

If you want Fala to select XM6 automatically, set its output rule to **Priorytety** and move WH-1000XM6 to the top. **Po odłączeniu** can keep the speakers selected on reconnect. Input is a separate choice. Selecting **Ręcznie** for one direction lets Sonora manage that direction. The call profile takes priority.

## Background, accessibility and battery

**Settings → Appearance → Liquid Glass** follows macOS or lets you adjust the glass with **Custom**. Increased contrast limits the adjustment. Reduce Transparency takes priority. Motion pauses when the window is hidden and when the system requests reduced motion. Five app icon options are at the bottom of Settings. The Finder icon stays the same.

**Statistics** counts time connected, worn and playing while data is available. The battery estimate requires a first drop followed by at least four more percentage points over 30 minutes or more. Charging or reconnection can reset the estimate. You can pause saving or reset the counters for this pair.

## If readings stop

Check **Privacy & Security → Bluetooth**, the exact model name and the Mac’s Bluetooth connection. Close other headset controllers, let Sonora resync and use **⌘R**. If necessary, pause playback before reconnecting. Firmware updates and phone-based activity rules remain in Sony | Sound Connect.

[Report a reproducible problem](https://github.com/donrafau/Sonora/issues/new/choose) · [Privacy and safe reporting](SECURITY.md)
