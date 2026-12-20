# Cacads 侧载源 · GitHub Releases

这是我自己的 AltStore 格式软件源，数据来自 2026-12-20 用 `pymobiledevice3 apps list` 查到的本机证书侧载 App 清单。**只收录有作者/官方 GitHub Release、可直接取得 IPA 的 26 个 App**；另外 12 个没有官方 GitHub IPA 的 App 不在此源中（仅保留在调研报告里）。

## 订阅地址

```text
https://raw.githubusercontent.com/cacads/For-own-use/refs/heads/master/AltStore/source.json
```

适用于支持 AltStore Source 格式的客户端（AltStore Classic / SideStore / LCSign 等）。国内访问 raw 不稳定时可用 jsDelivr：

```text
https://cdn.jsdelivr.net/gh/cacads/For-own-use@master/AltStore/source.json
```

> jsDelivr 有缓存；刚推送的更新可能不会立即生效。

## 注意

- 源里只保存**元数据与 Release 直链**，不转存任何 IPA；下载来自每个 App 自己的 GitHub Release。
- 多数资产是未签名 IPA（文件名常带 `unsigned` / `ios_no_sign`），添加源后仍需用你自己的证书签名/安装。
- `Pure Live` 的官方资产名带 `trollstore`；`StikDebug`、`iCTRL Runner` 按各自项目要求安装。
- 版本为 2026-12-20 的快照；与手机已装版本对照见下表。
- App 名称、图标、介绍和更新说明版权归各应用作者所有；图标取自各作者仓库 / AltGallery 索引并转成 PNG 自托管。

## 收录清单（26 个）

| 应用 | Bundle ID | 本机已装 | 源内版本 | 发布仓库 | IPA 资产 |
|---|---|---|---|---|---|
| Aidoku | `app.aidoku.Aidoku` | 0.9 | **0.9.1** | [Aidoku/Aidoku](https://github.com/Aidoku/Aidoku) | `Aidoku.ipa` |
| AirBeep | `com.linkpass888.airbeep` | 3.0.4 | **3.0.8** | [LinkPass888/AirBeep](https://github.com/LinkPass888/AirBeep) | `airbeep-v3.0.8-unsigned.ipa` |
| AirCard-iOS | `com.mak5er.aircard` | 1.3.2 | 1.3.2 | [Mak5er/AirCard-iOS](https://github.com/Mak5er/AirCard-iOS) | `AirCard-iOS.ipa` |
| CarWithin | `com.hanlinzhou.SameDeviceCarPlayPoC` | 1.0.2 | **1.2.0** | [xmz28/CarWithin](https://github.com/xmz28/CarWithin) | `CarWithin-1.2.0-unsigned.ipa` |
| EhPanda | `app.ehpanda` | 2.8.1 | **3.1.0** | [EhPanda-Team/EhPanda](https://github.com/EhPanda-Team/EhPanda) | `EhPanda-AltStore.ipa` |
| Erosion-CN | `com.jbdotparty.Erosion` | 1.0.9 | **1.0.11** | [Kianuni/Erosion-CN](https://github.com/Kianuni/Erosion-CN) | `Erosion_v1.0.11_Bilingual.ipa` |
| Feather | `thewonderofyou.Feather` | 2.9.0 | **2.10.1** | [claration/feather](https://github.com/claration/feather) | `Feather.ipa` |
| GestaltX | `com.huami.gestultx` | 1.1.1 | 1.1.1 | [huami1314/GestaltX](https://github.com/huami1314/GestaltX) | `GestaltX_1.1.1.ipa` |
| Getipa | `com.sngx.getipa` | 1.5.6 | 1.5.6 | [sngxpro3/Getipa](https://github.com/sngxpro3/Getipa) | `Getipa-unsigned.ipa` |
| HGhubX | `com.hghubx.app` | 2.1.2 | **3.8.2** | [zxsos/HGhubX](https://github.com/zxsos/HGhubX) | `HGhubX_3.8.2_ios.ipa` |
| iCTRLUITests-Runner | `com.openminis.ictrl.uitests.xctrunner` | 1.0 | 1.98.16 | [OpenMinis/iCTRL](https://github.com/OpenMinis/iCTRL) | `iCTRLUITests-Runner.ipa` |
| iPadn | `app.local.iPadn` | 2.3.5 | 2.3.5 | [mengangs/ipadn](https://github.com/mengangs/ipadn) | `iPadn-2.3.5-lite-unsigned.ipa` |
| Kumone | `sb.moe.kumone-ios` | 0.3.37 | **0.4.2** | [missuo/kumone](https://github.com/missuo/kumone) | `Kumone-iOS-0.4.2.ipa` |
| MiniWatts | `org.zhaohe.MiniWatts` | 1.7.1 | 1.7.1 | [ResistanceTo/MiniWatts](https://github.com/ResistanceTo/MiniWatts) | `MiniWatts-unsigned.ipa` |
| Mori | `com.mori.downloader` | 4.8.0 | **4.9.0** | [coflyn/Mori](https://github.com/coflyn/Mori) | `Mori-v4.9.0-iOS-Unsigned.ipa` |
| PiliPlus | `com.example.piliplus` | 2.2.0 | **2.2.1** | [bggRGjQaUbCoE/PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus) | `PiliPlus_ios_2.2.1+5655.ipa` |
| Pixiv-SwiftUI | `org.eu.eslzzyl.Pixiv-SwiftUI` | 0.16.3 | **0.17.0** | [Eslzzyl/Pixiv-SwiftUI](https://github.com/Eslzzyl/Pixiv-SwiftUI) | `Pixiv-SwiftUI.ipa` |
| Placard | `me.ssus.placard` | 2.0.2 | **2.0.3** | [frs0n/placard](https://github.com/frs0n/placard) | `placard-v2.0.3-unsigned.ipa` |
| PureLive | `com.mystyle.purelive.liu` | 3.1.19 | 3.1.19 | [liuchuancong/pure_live](https://github.com/liuchuancong/pure_live) | `PureLive-3.1.19-4108-ios-arm64-trollstore.ipa` |
| Simple Live | `com.xycz.simple-live` | 1.13.2 | **1.13.4** | [June6699/dart_simple_live](https://github.com/June6699/dart_simple_live) | `ios_no_sign.ipa` |
| StikDebug | `com.stik.stikdebug` | 3.4.0 | 3.4.0 | [StikDebug/StikDebug](https://github.com/StikDebug/StikDebug) | `StikDebug-3.4.0.ipa` |
| WQ Files | `cz.kolbi.wqfiles` | 0.9.73 | **0.9.75** | [kolbicz/WQFiles](https://github.com/kolbicz/WQFiles) | `WQFiles.ipa` |
| WQManager | `mumu.pduola.WQManager` | 0.7.1 | 0.7.1 | [hseons/WQManager](https://github.com/hseons/WQManager) | `WQManager-0.7.1.ipa` |
| WCLab | `com.huami.wclab` | 2.0.5 | 2.0.5 | [huami1314/WCLab](https://github.com/huami1314/WCLab) | `WCLab_2.0.5.ipa` |
| DouDuo | `me.rrmm.douduo` | 3.1.0 | 3.1.0 | [81199000/DouDuo](https://github.com/81199000/DouDuo) | `DouDuo-3.1.0-unsigned.ipa` |
| ZhihuMinusMinus | `com.huamurui.ZhihuMinusMinus` | 0.10.1 | **0.10.3** | [huamurui/zhihu-minus-minus](https://github.com/huamurui/zhihu-minus-minus) | `zhihu-minus-minus-v0.10.3-unsigned.ipa` |

> 加粗版本表示 GitHub Release 比手机已装更新。`iCTRL Runner` 的 App 版本是 1.0，而 GitHub Release 标签是 v1.98.16，两者编号体系不同。

## 文件结构

```text
AltStore/
├── source.json            # AltStore 源本体（26 个 App）
├── icons/                 # 26 个 App 的 PNG 图标（自托管）
├── assets/source-icon.png # 源自己的图标
└── README.md
```

## 数据维护

- 清单来源：2026-12-20 `pymobiledevice3 apps list --type Any`，38 个 `SignerIdentity = iPhone Distribution: Nicholas Walton (96L2SX5NY7)` 的证书侧载 App。
- 仓库映射：GitHub 搜索 + [bebound/AltGallery](https://github.com/bebound/AltGallery)（commit `1407fba`）的 Release 元数据；额外补齐 `OpenMinis/iCTRL` 与 `frs0n/placard`。
- 每个 App 的 `versions[0].downloadURL` 为对应 GitHub Release 的直链，`size` 为资产字节数，`date` 为 Release 日期。
- 更新某个 App：修改 `source.json` 对应条目的 `version` / `date` / `localizedDescription` / `downloadURL` / `size` / `minOSVersion` 即可。
