# 腕上导航（wanav）

把手机上 **高德地图** 的步行 / 骑行导航，同步到 **小米手表 / 手环** 的独立导航页：大箭头、距下一转向的距离、路名，换向时震动。手机锁屏后继续工作，高德开始导航时手表页自动打开，结束后自动退出。

> **本项目基于 [laizhixingxingdeli/MiNavigateRing](https://github.com/laizhixingxingdeli/MiNavigateRing) 扩展**（MIT 许可，原版权归原作者所有）。
> 原项目只支持小米手环 9；本版在其基础上适配了小米手表 S5 / S4、手环 9/10 Pro、Redmi Watch 4/5/6、小米手环 11，
> 并增加了蓝色主题、提醒方式与震动节奏、手表常亮开关、设备管理权限按钮、使用说明、检查更新等（见「相对原项目的改动」）。
>
> 非官方项目，与小米、高德无关，也未获得其认可。给手表安装第三方应用有风险，请先阅读
> [小米官方 Vela 文档](https://iot.mi.com/vela/quickapp/)。仅供个人学习和自用，使用风险自负。

## 下载

全部文件在 [Releases](https://github.com/jcn910910/wanav/releases/latest)。**手机端 APK 所有机型通用**，手表 / 手环按机型各装一个 RPK：

| 安装到 | 文件 | 说明 |
|---|---|---|
| 安卓手机 | [wanav-phone.apk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-phone.apk) | 导航桥，所有机型通用 |
| 小米手表 S5 46mm | [wanav-S5.rpk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-S5.rpk) | 480×480 圆屏 |
| 小米手表 S4 / S4 41mm | [wanav-S4.rpk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-S4.rpk) | 466×466 圆屏 |
| 手环 9 Pro / 10 Pro | [wanav-bandPro.rpk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-bandPro.rpk) | 336 方屏，箭头放大 |
| Redmi Watch 5 / 6 | [wanav-redmiWatch5-6.rpk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-redmiWatch5-6.rpk) | 432 方屏，箭头放大 |
| Redmi Watch 4 | [wanav-redmiWatch4.rpk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-redmiWatch4.rpk) | 390×450 方屏 |
| 小米手环 11 | [wanav-band11.rpk](https://github.com/jcn910910/wanav/releases/latest/download/wanav-band11.rpk) | 192 竖条屏 |

也可以下载按机型打好的压缩包（对应 RPK + 最新手机端 APK）：
`MiNavigateRing-S5-1.7.3.zip`、`MiNavigateRing-S4-1.7.3.zip`、`MiNavigateRing-手环Pro-1.7.3.zip`、
`MiNavigateRing-RedmiWatch5-6-1.7.3.zip`、`MiNavigateRing-RedmiWatch4-1.7.3.zip`、`MiNavigateRing-手环11-1.0.5.zip`。
文件与版本的完整对照见 [机型对照.md](机型对照.md)。

## 怎么用

1. 手机装 `wanav-phone.apk`，手表 / 手环装对应机型的 `.rpk`（用「小米运动健康」或手表上的安装入口）。
2. 打开手机上的「腕上导航」：
   - 清单里点「高德通知读取 → 允许」，在系统设置里打开本应用的通知使用权；「后台运行不受限」建议也允许。
   - 打开导航桥。
   - 若一直显示「连接中」或手表没反应：点主页的「请求设备管理权限」，手表或小米运动健康弹「允许」时点允许。
3. 打开高德地图，开始步行或骑行导航 → 手表页自动打开；导航结束后自动退出。
4. 提醒方式、震动节奏、**手表常亮** 在手机主页直接改，改完立刻同步到手表。
5. 遇到问题：主页底部「连接诊断与测试」里能看链路、节点、最近回执；顶部「使用说明」有完整步骤。

> 权限已经允许却仍提示要授权时：到系统设置 → 通知使用权里，把「腕上导航」关掉再打开一次。

## 应用内检查更新

手机端主页底部有「**检查更新**」，打开应用时也会每天自动查一次（发现了才弹窗）。
它读取本仓库根目录的 [`update.json`](update.json)（国内走 jsDelivr 镜像，失败再走 GitHub raw），
有新版本就弹窗，点「下载更新」由系统下载器下载 APK，下载完成后点通知安装。

主页底部还有「**下载手表端**」，按机型列出各 RPK 的下载链接，点一下用浏览器下载。

`update.json` 字段：`versionCode` / `apkUrl` 必填，`versionName` / `notes` / `sha256` / `sizeBytes` 选填；
`apkUrl` 固定指向 `releases/latest/download/wanav-phone.apk`，所以发新版时只需更新版本号与说明，地址不用改。

## 相对原项目（MiNavigateRing）的改动

- **多设备**：在原来的手环 9 之外，新增手表 S5 / S4、手环 9/10 Pro、Redmi Watch 4/5/6、手环 11 的界面适配与专用包。
- **手表页面**：顶部时间、蓝 / 绿两套主题（点屏幕中心切换）、大箭头与图标重绘。
- **提醒**：纯震动 / 震动+通知两种；震动节奏（1–3 次、长 / 短）可调，立即下发到手表。
- **手表常亮**：应用运行期间临时常亮，退出自动恢复系统息屏设置；可在手机端开关（默认开）。
- **时间大小**：顶部时间大小可用滑条调（默认 44，最大 68），手机端改完手表立刻同步。
- **拉起手表端**：主页按钮可随时请求手表打开导航页（不依赖自动拉起策略）。
- **连接**：自动拉起手表页；主页显示手表真实回执（已确认 / 等待回执）；失联计时；未发现手表时给出排查指引。
- **上手指引**：主页「使用说明」、主页「请求设备管理权限」按钮、连接诊断与测试页。
- **检查更新**：应用内检查新版本并下载；应用内按机型下载手表端 RPK。

## 致谢与许可

- 原项目：[laizhixingxingdeli/MiNavigateRing](https://github.com/laizhixingxingdeli/MiNavigateRing)（MIT License，Copyright (c) 2026 laizhixingxingdeli）。
- 本仓库沿用同一 MIT 许可，完整许可文本见 [LICENSE](LICENSE)。
- 通信走小米官方穿戴 SDK 与小米运动健康，不逆向蓝牙协议；只读取高德（`com.autonavi.minimap`）的通知文本，不读其他应用的通知。

## 免责声明

本项目为个人自用修改版，与小米、高德地图官方无关。导航信息由高德通知文本解析而来，可能不准确，
请以实际道路与导航提示为准，骑行 / 步行时注意安全。
