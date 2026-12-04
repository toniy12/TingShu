# TingShu 1.1.0 拆包分析

分析对象：`TingShu-1.1.0.apk`（31.4 MB，Zip/deflate，2064 个条目）

## 1. 基本信息

| 项 | 值 |
| --- | --- |
| package | `com.fkwmy.fkwmy` |
| versionName / versionCode | 1.1.0 / 10 |
| minSdk / targetSdk / compileSdk | 26 / 34 / 34 |
| Application 类 | `com.funny.wizardnotebook.AudioApp` |
| 启动 Activity | `WelcomeActivity`（竖屏）→ `MainActivity`（singleTask） |
| 屏幕方向 | 全部 activity 锁定 portrait |
| ABI | arm64-v8a、armeabi-v7a |
| classes.dex 数量 | 5 个，解压后合计约 30 MB |

业务代码命名空间统一为 `com.funny.wizardnotebook.*`，与包名 `com.fkwmy.fkwmy` 不一致，说明包名做过替换（渠道/马甲包常见做法）。

## 2. 功能结构（从类名还原）

- `view.WelcomeActivity` / `MainActivity`：启动与首页
- `view.album.AlbumDetailActivity`、`view.player.TrackPlayerActivity`：专辑详情、单曲播放
- `view.search.SearchActivity`：搜索
- `view.mine.*`：登录、注册、资料编辑、公告、反馈、求书（`PleaseAlbumActivity`）、系统设置
- `media_player.*`：`PlaySetting` / `SkipSetting` / `TimePauseSetting`，支持跳过片头、定时暂停、通知栏控制
- `api.*`：`IBusinessApi`、`ICloudApi`、`INoticeApi`、`ISearchApi`、`ITokenApi`、`IUserApi`
- `models.*`：`AlbumDetailInfo`、`AlbumTrackInfo`、`UserInfo`、`CloudUpdateInfo`、`AlertNoticeInfo`
- `database.*`：本地 Room 库，存 token、广告配置
- `ad.*`：`FeedAdLoader`、`InterstitialAdLoader`、`RewardVideoAdLoader`

## 3. 网络与后端

- 主接口为裸 IP + 端口的 HTTP 明文地址：`http://210.16.182.232:11001/`、`:11011/`、`:11025/`、`:12002/`，另有 `http://58.49.146.24:30102/`、`http://58.49.150.186:10202/`
- 清单中 `usesCleartextTraffic` 为 true，并单独配置了 `networkSecurityConfig`
- 其余域名均来自第三方 SDK：穿山甲 `api-access.pangolin-sdk-toutiao.com`、字节 APM `apmplus.volces.com`、友盟 `alogus.umeng.com` / `errlog.umeng.com`

明文 HTTP + IP 直连意味着流量可被中间人读取。

## 4. 权限

| 权限 | 用途推测 |
| --- | --- |
| `READ_PHONE_STATE` | 设备标识、广告归因 |
| `ACCESS_FINE_LOCATION` / `COARSE_LOCATION` | 广告地域定向 |
| `QUERY_ALL_PACKAGES` | 检测已安装应用（广告/风控） |
| `REQUEST_INSTALL_PACKAGES` + `INSTALL_PACKAGES` | 应用内下载并安装 |
| `SYSTEM_ALERT_WINDOW` | 悬浮窗 |
| `WRITE/READ_EXTERNAL_STORAGE`、`READ_MEDIA_AUDIO` | 本地音频扫描 |
| `FOREGROUND_SERVICE(_MEDIA_PLAYBACK)`、`WAKE_LOCK` | 后台播放 |
| `POST_NOTIFICATIONS`、`VIBRATE`、`GET_TASKS`、`REORDER_TASKS` | 通知与任务栈操作 |

另有 `com.fkwmy.fkwmy.openadsdk.permission.TT_PANGOLIN`、`freemme.permission.msa`、`com.asus.msa.SupplementaryDID.ACCESS`（OAID 联盟链）。

## 5. 第三方 SDK

- 广告：穿山甲 Pangle、优量汇 GDT（`assets/gdt_plugin/gdtadv2.jar`）、快手联盟（`libkssdk_*`、`assets/ksad_*`）
- 统计/崩溃：友盟（`libumeng-spy.so`、`libcrashsdk.so`）、字节 APM（`libti-monitor.so`）
- 其它：Glide、QMUI WebView Bridge、RSSupport（RenderScript）

## 6. 签名与完整性

- v1 签名：`META-INF/CERT.RSA` / `CERT.SF`，PKCS#7
- 证书主体：`CN=1, OU=1, O=1, L=1, ST=1, C=1`，自签，有效期 2026-07-14 → 2051-07-08
- 证书 MD5：`48:E6:0E:7C:42:D0:EC:C7:6D:62:BC:CF:B0:FC:1A:5E`
- 未检出 v2/v3 签名块
- APK SHA-256：`6e4c853ef6119916ebb9d4e0a5d8df7c97a0a1c015e98b48d85bce9ca40e33cf`

## 7. 资源与混淆

- `res/` 下资源文件名被整体重命名（`0G.png`、`0x.9.png` 等），使用 AndResGuard 一类资源混淆
- 无 `res/values/` 目录，字符串全部收进 `resources.arsc`
- dex 中类名与字段名未做混淆，业务结构可直接从类名还原

## 8. 风险提示

1. 后端为 IP + 明文 HTTP，账号与收听数据在传输中可被截获。
2. 同时集成三家广告联盟 + 两家统计 SDK，采集 OAID、位置、应用列表等设备信息。
3. 具备 `INSTALL_PACKAGES` 能力，存在引导安装他包的可能。
4. 自签名，不可覆盖安装；建议仅在隔离设备中运行。
