# NXStream 修复与变更记录

每次修复、功能变更都记录在这里，最新在上。

## 2026-12-29

- 默认直达启动台：连接主机成功、应用列表刷新后，若主机有名为「NX2Apple」的应用则自动启动进入启动台，不停留在应用列表（每次选主机只触发一次，有其他应用正在串流时不打断；主机长按菜单可开关「Auto-open NX2Apple」，默认开）。手动选 Desktop 等路径不变。
- 真机验证：已装 iPhone 并与 Mac 上 Sunshine 配对成功，应用列表显示 Desktop/Steam。

- 独立建仓：从 fork 导入为独立公开仓库 Kleindonzz/NXStream，保留完整历史。
- 云编译产物：workflow 新增未签名 IPA 打包（iOS + tvOS）、artifact 上传，并自动发布 Release（tag 按日期时间 `vYYYY.MM.DD-HHMM`）。此前编译成功但无产物，原因是 workflow 缺打包上传步骤。
- README 新增 NXStream 功能说明。

## 2026-12-28

- 云编译修复：上游代码使用 iOS 27.1 API，`macos-26` runner（Xcode 26.6 / SDK 26.5）编译失败；改用 GitHub `xcode-27` runner 后 iOS + tvOS 编译通过。另将一处 iOS 27.1 调用改为动态调用（respondsToSelector/performSelector）增强兼容。
- 第一版改版：显示名 NXStream、Bundle ID `com.kleindonzz.nxstream`、默认 1080p60 / HEVC / 40Mbps / HDR 关闭，新增 NXSTREAM.md 说明；协议核心 moonlight-common 未改动，保留上游署名与 GPL-3.0。
- 本地编译因网络拉不到子模块（enet/nanors）与依赖包，改走 GitHub Actions 云编译。
