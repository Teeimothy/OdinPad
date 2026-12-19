# OdinPad

[简体中文](README.zh-CN.md)

Use your **AYN Odin 2 Portal as a Bluetooth controller for a Windows PC**. The game runs on your PC and stays on its monitor. OdinPad sends the handheld’s controls over Bluetooth Low Energy; it does not stream video or require a PC companion app.

## Get started

1. Install the **OdinPad** APK from the [Releases](https://github.com/Teeimothy/OdinPad/releases) section on your handheld. **Layout Debug** is for developers adjusting the interface; you don’t need it to play.
2. For the first connection, pair the handheld and PC in their **system Bluetooth settings**. On Windows, choose **Add device → Bluetooth**, select the handheld, and confirm the pairing prompts on both devices.
3. Open OdinPad, grant **Nearby devices** permission if prompted, tap **Device**, choose the paired PC, and tap **Connect**. Confirm the host if prompted.
4. In your game or Steam’s controller test, **press A, then move and release the right stick**. This verifies that input reaches Windows, not just that Bluetooth is connected.

## While playing

- **Lights out:** once connected, tap the moon icon to use a black screen while the physical controls stay active. This is not Android screen lock.
- **Rumble:** tap the vibration icon to enable game rumble. Enabling it plays a short local preview; disabling it is silent. Steam’s **Identify Controller** can check feedback from the PC.
- **Language:** English is the default on a fresh install. Under **Settings → Appearance → Language**, choose English, Simplified Chinese, or **System default**. Unsupported system languages fall back to English.

## If Windows sees a generic controller

The **Connected** indicator on the handheld cannot tell you which driver Windows loaded. If a game expects XInput but the controller does not respond:

1. In OdinPad, open **Diagnostics → Restart controller connection (keeps pairing)** and test A and the right stick again.
2. If the connection is still stuck, check Bluetooth on both devices. As a last resort, remove **only this PC–handheld pairing** on both ends, pair again in system settings, then reconnect in OdinPad. Do not remove unrelated devices.

**Tested configuration:** Odin 2 Portal running LineageOS, paired with a Windows 11 PC. XInput button and stick input and Steam’s Identify Controller rumble were verified on this setup. Other handhelds, Windows Bluetooth adapters and games have not been validated.


See [third-party notices](THIRD-PARTY.md). OdinPad is an independent project and is not affiliated with AYN, Microsoft or Valve.
