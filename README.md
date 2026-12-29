# SshRemote (Android)

Android 端 Windows SSH 远控工具 / Android APK for SSH remote control of Windows PCs.

## 平台标记

- 客户端（本仓库软件）：**Android APK**，包名 `com.tongqu.sshremote`，minSdk 26 / targetSdk 31，签名 debug 自签（可直接覆盖升级）。
- 被控端：**Windows**（Win10 1809+ 用系统自带 OpenSSH；Win7/8/8.1 走第三方 SSH）。
- 实测机：Android 10，华为 TAS-AL00。

## 功能

- 五栏界面：快捷 / 命令 / 用户 / 设备 / 设置，悬空胶囊底部栏（拖动手势选栏）。
- 部署：无人值守脚本 / 确认版脚本，HTTP 局域网、蓝牙、存文件三种投递。
- 协议：`SSR1` 报文，AES-256-CBC + HMAC-SHA256，端口 19527。
- 脚本产物：`C:\SSH` 下分阶段日志（.txt，UTF8 BOM + CRLF）与 `rollback.bat` 撤回脚本，一遍两次 Y 确认。
- 外观：深浅色、液态玻璃（高斯模糊壁纸底）、自定义壁纸、HSV 取色盘自定义主题色。
- 多语言：简体中文 / English，默认跟随系统。

## 版本线

| versionName | versionCode | 内容 |
| --- | --- | --- |
| 2.0 | 4 | 五栏 UI、部署全链路、内置 SSH、加密协议、seed 脚本 |
| 2.1 | 5 | 自定义壁纸、灰底、玻璃卡片、可拖动底部栏 |
| 2.2 | 6 | 底部栏放大、HSV 取色盘 + 颜色码 |
| 2.4 | 8 | 悬空 Apple Music 风格胶囊、图标文字 |
| 2.5 | 9 | 多语言（中文 / English） |
| 2.6 | 10 | 滑块横向放大并限制在胶囊内、纵向排版重排 |

## 构建

手工工具链 `build.ps1`：aapt2 link（`-A assets` 必带）→ javac `--release 8` → d8 → zipalign → apksigner。
依赖：Android SDK build-tools、javac 17、`libs/jsch-0.2.16.jar`。产物 `build/sshremote-debug.apk`。
