# OdinPad

[简体中文](README.zh-CN.md)

Turn your **AYN Odin 2 Portal into a Bluetooth Low Energy (BLE) gamepad** for Windows, Android, or another device that accepts BLE HID gamepads. OdinPad sends button and stick input to the connected device. It doesn't stream video or need a companion app.

## Get started

1. Install the **OdinPad** APK from [Releases](https://github.com/Teeimothy/OdinPad/releases) on your Odin.
2. In your target device's **system Bluetooth settings**, add the Odin and confirm the pairing prompts. On Windows, choose **Add device → Bluetooth**. On Android, open Bluetooth settings and choose **Pair new device** or your device's equivalent.
3. In OdinPad, grant **Nearby devices** permission if asked. Tap **Device**, select the paired device, then tap **Connect**. Confirm the device if prompted.
4. Open a game that supports controllers. Press **A** and move and release the right stick. A Bluetooth connection alone doesn't prove the game receives input.

## Compatibility

- **Windows 11:** XInput button and stick input and Steam's **Identify Controller** rumble were verified with an Odin 2 Portal running LineageOS.
- **Android:** An Android device has recognized OdinPad as a Bluetooth gamepad. Input and rumble can vary by device and game.
- **Other hosts:** Try a device that accepts BLE HID gamepads. Recognition, button mapping and rumble are not guaranteed.

## While playing

- **Lights out:** Tap the moon icon once connected to black out the screen while keeping the physical controls active. This is not Android screen lock.
- **Rumble:** Tap the vibration icon to enable game feedback. Enabling it plays a short local preview; disabling it is silent. The preview does not test feedback from the connected device.
- **Language:** English is the default on a fresh install. Under **Settings → Appearance → Language**, choose English, Simplified Chinese, or **System default**. Unsupported system languages fall back to English.

## If input doesn't work

In OdinPad, open **Diagnostics → Restart controller connection (keeps pairing)**, then test A and the right stick again. Check Bluetooth on both devices. Only if the problem persists, remove this specific pairing on both devices, pair again in system settings, and reconnect in OdinPad.

**Windows only:** Windows can identify the Odin as a generic Bluetooth gamepad rather than an XInput controller. OdinPad's **Connected** indicator doesn't tell you which Windows driver is active. Test in the game or Steam before re-pairing.

See [third-party notices](THIRD-PARTY.md). OdinPad is an independent project and is not affiliated with AYN, Microsoft or Valve.

## Contributors

- **Ember** (AI assistant): helped design and implement OdinPad, troubleshoot Bluetooth, and prepare the documentation and releases.
