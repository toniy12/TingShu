# TingShu

听书类 Android 应用的备份与技术分析仓库。

## 下载

最新安装包：**[Releases · v1.1.0](https://github.com/toniy12/TingShu/releases/tag/v1.1.0)**

| 版本 | 文件 | 大小 |
| --- | --- | --- |
| 1.1.0 (versionCode 10) | `TingShu-1.1.0.apk` | 31.4 MB |

直接地址：https://github.com/toniy12/TingShu/releases/download/v1.1.0/TingShu-1.1.0.apk

安装：`adb install -r TingShu-1.1.0.apk`，或拷到手机点击安装（需允许「安装未知来源应用」）。

## 应用信息

| 项 | 值 |
| --- | --- |
| 包名 | `com.fkwmy.fkwmy` |
| 版本 | 1.1.0 (versionCode 10) |
| minSdk / targetSdk | 26 / 34 |
| 编译 SDK | 34 (Android 14) |
| 启动页 | `com.funny.wizardnotebook.view.WelcomeActivity` |
| Application | `com.funny.wizardnotebook.AudioApp` |
| 原生库 ABI | `arm64-v8a`、`armeabi-v7a` |
| 签名 MD5 | `48:E6:0E:7C:42:D0:EC:C7:6D:62:BC:CF:B0:FC:1A:5E` |

详细拆包结论见 [ANALYSIS.md](ANALYSIS.md)。

## 说明

- 本仓库仅用于个人备份、版本管理与技术分析，与原开发者无关，不含任何授权。
- 该 APK 为自签名构建（证书 `CN=1, OU=1, O=1...`），与任何应用商店上架版本签名不同，覆盖安装会失败，需先卸载旧版。
- 内含穿山甲、优量汇、快手联盟及友盟统计/崩溃上报 SDK，并申请读取手机状态、位置、查询已安装应用等权限，安装前请自行评估。

## License

[MIT](LICENSE)
