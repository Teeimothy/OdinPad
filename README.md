# OdinPad

[简体中文](README.zh-CN.md)

**One controller short? Grab your Android phone and play together.**

OdinPad turns a compatible Android phone, tablet, or handheld into a Bluetooth gamepad for another device. Use the on-screen controls in **Touch Mode**, or use the built-in physical controls on an **AYN Odin 2 Portal**.

**Pair and play.** Install OdinPad only on the Android device you want to use as a controller. On a compatible PC or other receiving device, pair it in system Bluetooth settings and use it like a regular Bluetooth controller such as an Xbox Wireless Controller. No receiver-side app or plug-in is required. This sends controller input, not video.

## Choose your build

| What you want to use | Download |
| --- | --- |
| A phone or tablet as a touchscreen gamepad, or Touch Mode on a handheld | [OdinPad v0.2.0-rc.1 · Touch Preview](https://github.com/Teeimothy/OdinPad/releases/tag/v0.2.0-rc.1) |
| Odin 2 Portal's physical controls on the stable release | [OdinPad v0.1.1 · Daily](https://github.com/Teeimothy/OdinPad/releases/tag/v0.1.1) |

Touch Preview is a separate app and can sit alongside Daily. Use only one OdinPad build to connect at a time. The RC has been built and signature-verified, but this exact build hasn't completed hardware testing.

## Get started

1. Install OdinPad on the device you want to **use as a controller**. In the receiving device's system Bluetooth settings, add that device and confirm the pairing prompts on both sides.
2. Open OdinPad and grant **Nearby devices** permission if asked. Select the paired receiver. In Daily, tap **Connect** if shown. Confirm the device if prompted.
3. In the RC, open **Touch Mode** and hold the screen in landscape. Test **A** and the right stick in a controller tester or in the game **on the receiver** before playing. You can also open **Touch preview** while disconnected to try the layout locally.

The touchscreen controller supports multitouch, Xbox- and PlayStation-style layouts, and saved custom positions. Switching layouts changes the on-screen controls, not the Bluetooth controller type.

## Compatibility and troubleshooting

- **Sender:** Android 9+ with support for a BLE GATT server and connectable advertising. An Android version number alone doesn't guarantee support. Physical input is intended for the Portal's built-in controller, not arbitrary external gamepads.
- **Receiver:** Windows, Android, or another device that accepts BLE HID gamepads. Earlier builds were tested for XInput input and Steam's **Identify Controller** rumble on Windows 11 with an Odin 2 Portal running LineageOS. Some Android receivers have recognized OdinPad as a gamepad; input and rumble depend on the device and game.
- **Connected but no input?** Try **Restore connection** if shown, or restart the controller connection from **Diagnostics** without removing the pairing. Windows can recognize a generic HID gamepad rather than an XInput controller. Test actual input first; re-pair only if recovery fails.

On the Portal, **Lights out** keeps the app active on a black screen; it isn't Android's screen lock. Touch feedback is separate from game rumble. The app defaults to English; change language in **Settings → Appearance → Language**.

See [third-party notices](THIRD-PARTY.md). OdinPad is an independent project and is not affiliated with AYN, Microsoft, Sony or Valve.

## Contributors

- **Ember** (AI assistant): helped design and implement OdinPad, troubleshoot Bluetooth, and prepare the documentation and releases.
