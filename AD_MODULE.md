# TingShu 1.1.0 广告模块逆向分析

分析对象：`com.funny.wizardnotebook.ad.*`（37 个类）及其调用方。

## 1. 模块结构

| 类 | 职责 |
| --- | --- |
| `AdManager` | 单例入口。拉取云端广告配置、初始化 Pangle、持有 4 个 loader |
| `AdSetting` / `AdSettingKey` | 配置聚合体，10 个广告位键值，存本地 Room + SharedPreferences |
| `AdSettingEntity` | 单个广告位字段：`adType`、`codeId`、`psign`、`show`、`showInterval`、`maxShowCount`、`preloadInterval`、`freeTime`、`rewardDuration` |
| `InterstitialAdLoader` | 插屏/全屏视频（`showWithLoad`） |
| `FeedAdLoader` | 信息流（`loadFeedAd`，预加载 + 逐条 `remove(0)` 消费） |
| `RewardVideoAdLoader` | 激励视频（`load` + `show`） |
| `SplashActivity` / `ResumeSplashActivity` | 冷启动开屏 / 回前台开屏 |
| `TokenSetting` | 听书凭据（token）管理，激励后刷新 |
| `UIUtils` | 刘海屏适适配、屏幕尺寸，为开屏广告寄生服务 |

## 2. 广告位与触发点

| 广告位 key | 类型 | 触发位置 |
| --- | --- | --- |
| `KEY_AD_SETTING_SPLASH` | 开屏 | `SplashActivity`（冷启动） |
| `KEY_AD_SETTING_RESUME_SPLASH` | 开屏 | `ResumeSplashActivity`，`TrackPlayerActivity.onResume` 等 |
| `KEY_AD_SETTING_BOOKSHELF_INTERSTITIAL` | 插屏 | `BookshelfFragment.loadInterstitialAd` |
| `KEY_AD_SETTING_MEDIA_PLAYER_FEED` | 信息流 | `TrackPlayerActivity.loadFeedAd` |
| `KEY_AD_SETTING_MEDIA_PLAYER_REWARD` | 激励 | `TrackPlayerRewardAdDialog` |
| `KEY_AD_SETTING_PURE_MODE_REWARD` | 激励 | `PureModeRewardAdDialog`（看广告换“纯净模式”） |
| `KEY_AD_SETTING_GLOBAL` | 全局 | 开关 + Pangle `appId`/`appName` |
| `KEY_AD_SETTING_FREE_TIME` / `REWARD_TIME` / `PURE_TIME` | 本地状态 | 免费时长 / 激励解锁时间 / 纯净模式到期时间 |

## 3. 初始化：广告主体由服务端下发

`AdManager.init(application)` 流程：

1. `loadAdInfos()` → `ICloudApi.getAdInfo(appKey, channel)`，失败降级为 `getAdInfo(appKey)`，再无则用本地缓存
2. `AdSetting.setUp(list)` 写入 Room，`AdSetting.load()` 读回
3. 若 `globalAd.show == false` **直接 return，整个广告模块不初始化**（服务端一键关广告）
4. 否则：

```kotlin
TTAdSdk.init(context, TTAdConfig.Builder()
    .appId(adSetting.globalAd.codeId)      // 穿山甲 appId 来自云端配置
    .appName(adSetting.globalAd.name)
    .useMediation(true)                     // GroMore 融合
    .debug(false)
    .supportMultiProcess(false)
    .build())
TTAdSdk.start(callback)
```

关键点：**Pangle appId 不是硬编码，而是 `globalAd.codeId`，由 `http://210.16.182.232:11001/` 的 `getAdInfo` 接口明文返回**。相当于广告账户可远程更换。

## 4. 聚合形态

- 主通道穿山甲 `openadsdk`（字符串中出现 6.8.1.6），`useMediation=true` 即 GroMore
- 优量汇：`assets/gdt_plugin/gdtadv2.jar`（4.680.1550），通过 `MediationAdSlot.setExtraObject("key_gdt_video_option", VideoOption)` 注入自动播放/静音策略
- 快手联盟：`libkssdk.so`、`assets/ksad_*`
- 所有 loader 均走 `TTAdSdk.getAdManager().createAdNative()` + `AdSlot.Builder().setMediationAdSlot(...)`，具体展示哪家由 GroMore 竞价决定

## 5. 频控与判定（字节码还原）

**书架插屏**（`BookshelfFragment.loadInterstitialAd`）同时满足才展示：

1. `AdManager.show`（全局开关，来源 `globalAd.show`）
2. `bookshelfInterstitialAd.show == true`
3. 若 `pureModeRewardAd.show == true`，则要求 `pureTime <= now`（纯净模式已过期）
4. `now - resumeBookshelfTime > bookshelfInterstitialAd.showInterval`

**播放页信息流**（`loadFeedAd`）：全局开关 + `mediaPlayerFeedAd.show` + 纯净模式已过期；加载时 `AdSlot.setAdCount(preloadSize)`，`setExpressViewAcceptedSize(宽,0)`，并 `setUserID(userManager.userId)`；另将 `DeviceUtils.getDeviceUUID()` 传入，用于广告归因。

**回前台开屏**（`TrackPlayerActivity.onResume`）：全局开关 + `resumeSplashAd.show` + `now - enterTime > resumeSplashAd.showInterval` + 纯净模式已过期 → `NavigationUtils.toResumeSplashAd()`。

**开屏超时**：`AD_TIME_OUT = 6000ms`，`totalTimeout = 20000ms`，另建 `waitAdInitJob` 等 Pangle 初始化；超时文案“开屏广告加载超时，请点击超时按钮进入app~”。

## 6. 激励视频与听书权限绑定

`MediaPlayerManager`：

- `playAlbumTrack()` → `TokenSetting.isExpired()`，过期即 `navigateToRewardCheckPage()`
- `mediaRequestInterceptor` / `startJobs` 周期检查 token，日志 `"Token expired"`

`TokenInfoEntity`：`token`、`expireTime`、`createTime`、`updateTime`，本地持久化。

**看广告解锁逻辑**：

- 播放页：`RewardAdVerifyEvent(type=MEDIA_PLAYER)` → `TokenSetting.refreshAfterReward(type)` → 循环 `requestAndSaveToken()`（失败 1s 重试，最多 3 次）→ 重新拉 token，延长可听时长
- 纯净模式：`RewardAdVerifyEvent(type=PURE_MODE)` → `pureTime = min(now + pureModeRewardAd.rewardDuration, getEndOfDayTimestamp())`，即**每天最多只能买到当天 24 点**，且提示“已为你开启纯净模式~”
- 纯净模式生效时，插屏、信息流、回前台开屏均被跳过（仅剩开屏与激励入口）

## 7. 反作弊痕迹

- 激励加载/展示超时文案：“请关闭跳广告软件重启app试试”——存在广告拦截检测
- `QUERY_ALL_PACKAGES` + `GET_TASKS` 与上述文案结合，呼应“检测跳广告/代理类 App”的行为
- `UIUtils` 专门处理华为/小米/OPPO/vivo 刘海屏与状态栏高度，开屏广告按真实屏高铺满

## 8. 结论与风险

1. **广告配置全链路明文 HTTP**：`getAdInfo` 走 `http://210.16.182.232:11001/`，返回 `codeId`（广告位 ID 甚至 Pangle appId）、`show`、频控参数。中间人可篡改 `codeId` 换成自己的广告位（典型广告变现劫持），或直接关广告。
2. **appId 服务端下发**：`globalAd.codeId` 同时充当 Pangle appId 和 appName，一套代码可批量换马甲包投放。
3. **强制广告门槛**：听书播放需要 token，token 过期只能靠看激励视频刷新；纯净模式也要看激励且封顶到当日 24 点。
4. **设备标识上报**：信息流请求里带 `userId` + `deviceUUID`，配合 `READ_PHONE_STATE`、OAID 联盟链可做跨应用追踪。
5. **广告拦截对抗**：存在超时引导与“关闭跳广告软件”提示，属于对用户主动拦截的对抗性设计。
