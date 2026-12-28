# NXStream

NXStream 是 [moonlight-stream/moonlight-ios](https://github.com/moonlight-stream/moonlight-ios)
的 fork 改版，用作本地网络串流客户端：游戏在 macOS Mac 上运行（NX2Apple 启动台 +
Sunshine 主机端），画面和声音串流到 iPhone / Apple TV；手柄可连客户端回传，
也可直连 Mac、客户端只负责音视频。

- 上游基线：moonlight-ios `adb8372`（2026-12-26）
- 许可证：GPL-3.0，与上游相同。原 `LICENSE.txt` 和上游署名保留不动；
  公开发布二进制时须按 GPL-3.0 提供完整源码。
- 本仓库不是 Moonlight 官方项目，与 Moonlight Stream 团队无隶属关系。

## 与上游的差异（第一版）

只动 UI / 默认值层，不改 `moonlight-common` 协议核心，不删任何上游功能
（手动添加主机等保留），图标资源未改（待设计）。

1. **App 名**：`PRODUCT_NAME` 改为 `NXStream`（iOS + tvOS，Debug + Release
   共 4 处，target 名保留以减小 diff）；tvOS `Info.plist` 写死的
   `CFBundleDisplayName` 改为 `NXStream`；两个 target 的本地网络权限说明
   文案改为 NXStream。
2. **Bundle ID**：`com.moonlight-stream.Moonlight` →
   `com.kleindonzz.nxstream`（project.pbxproj 全部 4 处）。
3. **默认设置**（本地网络串流基线）：1080p / 60 fps / HEVC / 40 Mbps /
   HDR 关。
   - tvOS：`Moonlight TV/Settings.bundle/Root.plist` 的 DefaultValue：
     bitrate 20000 → 40000（选项表新增 40 Mbps 一档），
     preferredCodec 0 (Auto) → 2 (HEVC，枚举见
     `Limelight/Database/TemporarySettings.h`)；streamResolution 本就是
     1 (1080p)、framerate 本就是 60、enableHdr 本就是关，未动。
   - iOS：`Limelight/Database/DataManager.m` 的 `retrieveSettings`
     在首次创建 Settings 记录时种子上述默认值（上游模型默认是
     1280×720 / 60 / 10000 / preferredCodec=YES / HDR 关）。只对新装
     生效，已有设置记录原样返回；不改 Core Data 模型，避免模型版本迁移。
   - 注意：iOS 设置页里手动改分辨率/帧率时，上游的 `updateBitrate`
     公式仍会按其表重算码率（1080p60 算出 20 Mbps），第一版未动此逻辑，
     改完分辨率记得把码率滑杆拉回 40 Mbps。

## 构建

需要 Mac + Xcode（Linux 无法编译，本改版尚未编译验证）。

```bash
git clone --recursive <本仓库地址>
cd moonlight-ios
python3 setup-deps.py   # 下载预编译依赖（moonlight-mobile-deps，含 SHA256 校验）
open Moonlight.xcodeproj
```

在 Xcode 里把两个 target（Moonlight / Moonlight TV）的 Signing Team
改成自己的 Apple ID / 开发者账号，分别选 iPhone 和 Apple TV 真机运行安装。
免费证书签名 7 天过期，付费开发者账号 1 年；Apple TV 需先在 Xcode 里配对。

主机端配套：Mac 上装 Sunshine（本地网络使用，不要开路由器端口转发），
客户端首次连接时输入 PIN 配对。
