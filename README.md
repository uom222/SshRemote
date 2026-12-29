# SshRemote · Android 端 Windows SSH 远控工具

一个装在 **Android 手机** 上、用来远程操作 **Windows 电脑** 的 SSH 客户端与部署工具。
被控端是 Windows PC，控制端是 Android APK（不是桌面程序，也不是 Web 面板）。

- 平台：Android（客户端）/ Windows（被控端）
- 包名：`com.tongqu.sshremote`
- 兼容：Android 8.0 及以上（minSdk 26，targetSdk 31），实测 Android 10 / 华为 TAS-AL00
- 语言：简体中文 / English（可跟随系统，也可在设置里手动切换）
- 当前版本：2.6（versionCode 10）

## 功能

- **设备管理**：多台 Windows 主机分组保存，名称、地址、端口、账号、备注一目了然，支持搜索与快速切换。
- **快捷操作**：把常用命令做成按钮（关机、重启、锁屏、截图、自定义命令），一次点击直接下发。
- **自由命令**：内置终端样式的命令面板，支持连续会话、输出回显、历史记录。
- **远程用户**：查看/切换登录用户、注销会话、发消息等账户级操作。
- **一键部署被控端**：App 内置投递通道（HTTP 发放 + 局域网扫描），在 Windows 上执行一条脚本即可完成 SSH 服务与开机自启部署，无需手动配置 sshd。
- **网络唤醒（WOL）**：关机状态可先发魔术包唤醒，再连 SSH。
- **界面**：Apple Music 风格悬空胶囊底部栏，选中项滑块高亮，支持深色模式、液态玻璃背景、自定义壁纸与主题取色。
- **多语言**：界面文案 zh/en 双语，切换后即时生效，无需重装。

## 版本记录

| 版本 | 说明 |
| --- | --- |
| 2.6 | 悬空胶囊底部栏 + 滑块横向加宽，双语切换完善 |
| 2.5 | 新增多语言层（简体中文 / English），设置页可切换 |
| 2.4 | 底部栏改为悬空胶囊、宽滑块吸附动画 |
| 2.2 | 主题取色盘、底部栏大字显示 |
| 2.1 | 自定义壁纸与可拖动底部栏 |
| 2.0 | 五栏 UI 重构：快捷 / 命令 / 用户 / 设备 / 设置 |

APK 均在 `apk/` 目录，可直接覆盖安装升级（签名一致，无需卸载）。

## 目录说明

```
java/com/tongqu/sshremote/   客户端源码（MainActivity、NavBar、SshManager、DeployActivity、L 多语言层等）
res/                         布局、颜色、样式、图标
assets/                      seed.ps1（被控端部署脚本）
libs/jsch-0.2.16.jar         SSH 协议实现依赖
AndroidManifest.xml
build.ps1                    构建脚本（aapt2 + d8 + zipalign + apksigner，无 Gradle）
apk/                         已构建的 2.0 / 2.1 / 2.2 / 2.4 / 2.5 / 2.6 安装包
```

## 构建

工程不依赖 Gradle，使用 Android SDK Build-Tools 手动构建（Windows PowerShell）：

```powershell
# 需要：Android SDK build-tools、platform android-34 的 android.jar、JDK 17
.\build.ps1 -Sdk "D:\AndroidToolbox\Sdk" -Jdk "D:\AndroidToolbox\JDK\jdk-17" `
            -KeyStore "sign\sshremote.jks" -StorePass "******" `
            --version-code 10 --version-name 2.6
```

产物：`build\sshremote-debug.apk`。

## 免责声明

本工具仅用于远程管理**你本人拥有或被明确授权**的电脑。请勿用于未授权访问他人设备；因使用不当造成的后果由使用者自行承担。
