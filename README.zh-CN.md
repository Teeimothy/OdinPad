# OdinPad

[English](README.md)

把 **AYN Odin 2 Portal 当作 Windows 电脑的蓝牙手柄**。游戏仍在电脑上运行，画面留在显示器上。OdinPad 通过低功耗蓝牙发送掌机按键和摇杆输入，不串流画面，也不需要在电脑上安装配套软件。

## 首次连接

1. 在本仓库的 [Releases](https://github.com/Teeimothy/OdinPad/releases) 中下载 **OdinPad** APK，安装到掌机。**Layout Debug** 用来调整界面布局，日常游玩不用装。
2. 先在掌机和电脑的**系统蓝牙设置**中配对。在 Windows 选择「添加设备 → 蓝牙」，选中掌机，并核对两端的配对提示。
3. 打开 OdinPad；如果系统询问，授予「附近的设备」权限。点「连接设备」，选中已配对的电脑，再点「连接」。如果出现确认提示，请核对目标设备。
4. 打开游戏或 Steam 的手柄测试，**按一下 A，再拨动右摇杆并松开**。看到按键和摇杆有响应，才能确认 Windows 收到了输入。

## 游玩时

- **熄灯：**连接后点月亮图标，屏幕变黑，实体按键和摇杆仍然可用。这不是 Android 锁屏。
- **震动：**点震动图标开启游戏震动。开启时掌机会短震一次，关闭时不震；要验证来自电脑的震动，可用 Steam 的「识别控制器」（Identify Controller）。
- **语言：**首次安装默认英文。进入 **Settings → Appearance → Language**，选择「简体中文」即可。也可选择跟随系统；遇到不支持的系统语言时会显示英文。

## Windows 只识别为普通手柄怎么办？

掌机显示「已连接」，不等于 Windows 已加载 Xbox 手柄驱动。如果游戏需要 XInput，而按键没有反应：

1. 在 OdinPad 打开「诊断 → 重启手柄连接（保留配对）」，再试 A 键和右摇杆。
2. 若仍连不上，检查两端的蓝牙状态。最后才考虑重配：**只在两端移除这台电脑与这台掌机之间的配对**，重新在系统设置中配对，再回到 OdinPad 连接。不用清除其他蓝牙设备。

**实测范围：**运行 LineageOS 的 Odin 2 Portal 与一台 Windows 11 电脑。在这套配置上已验证 XInput 按键、摇杆输入和 Steam「识别控制器」震动。其他掌机、Windows 蓝牙适配器及游戏尚未验证。


[第三方许可说明](THIRD-PARTY.md)。OdinPad 为独立项目，与 AYN、Microsoft 或 Valve 无隶属关系。
