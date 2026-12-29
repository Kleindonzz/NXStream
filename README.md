# NXStream

NXStream 是为 [NX2Apple-Stream](https://github.com/Kleindonzz/NX2Apple-Stream) 配套的局域网串流客户端：游戏在 macOS 启动台上运行，画面和声音串流到 iPhone / Apple TV，手柄可连接手机/电视把控制信号传回电脑，也可直连电脑、客户端只负责音视频。

基于 [Moonlight iOS/tvOS](https://github.com/moonlight-stream/moonlight-ios)（GPL-3.0）改版，协议核心未改动。改动包括：

- 显示名 NXStream（iOS + tvOS），Bundle ID `com.kleindonzz.nxstream`
- 默认串流参数：1920×1080、60fps、HEVC、40Mbps、HDR 关闭（新安装生效）
- GitHub Actions 云编译：手动触发即编译 iOS + tvOS、打包未签名 IPA 并自动发布 Release（需自签后安装）
- 修复记录见 [CHANGELOG.md](CHANGELOG.md)，每次修复都会记录

主机端使用 [Sunshine](https://github.com/LizardByte/Sunshine)（建议 2026.914 或更新），在 NX2Apple-Stream 启动台的「设置 → 常规 → 串流」里启停和配对。

---

# Moonlight iOS/tvOS

[![CI](https://github.com/moonlight-stream/moonlight-ios/actions/workflows/ci.yml/badge.svg)](https://github.com/moonlight-stream/moonlight-ios/actions/workflows/ci.yml)

[Moonlight for iOS/tvOS](https://moonlight-stream.org) is an open source client for [Sunshine](https://github.com/LizardByte/Sunshine) and NVIDIA GameStream. Moonlight for iOS/tvOS allows you to stream your full collection of games and apps from your powerful desktop computer to your iOS device or Apple TV.

Moonlight also has a [PC client](https://github.com/moonlight-stream/moonlight-qt) and [Android client](https://github.com/moonlight-stream/moonlight-android).

Check out [the Moonlight wiki](https://github.com/moonlight-stream/moonlight-docs/wiki) for more detailed project information, setup guide, or troubleshooting steps.

[![Moonlight for iOS and tvOS](https://moonlight-stream.org/images/App_Store_Badge_135x40.svg)](https://apps.apple.com/us/app/moonlight-game-streaming/id1000551566)

## Building
* Install Xcode from the [App Store page](https://apps.apple.com/us/app/xcode/id497799835)
* Run `git clone --recursive https://github.com/moonlight-stream/moonlight-ios.git`
  *  If you've already clone the repo without `--recursive`, run `git submodule update --init --recursive`
* Run `python3 setup-deps.py` from within `moonlight-ios/` to download prebuilt dependencies
  * Perform `git submodule update --init --recursive` and `python3 setup-deps.py` each time you pull new changes from the Git repository
* Open Moonlight.xcodeproj in Xcode
* To run on a real device, you will need to locally modify the signing options:
    * Click on "Moonlight" at the top of the left sidebar
    * Click on the "Signing & Capabilities" tab
    * Under "Targets", select "Moonlight" (for iOS/iPadOS) or "Moonlight TV" (for tvOS)
    * In the "Team" dropdown, select your name. If your name doesn't appear, you may need to sign into Xcode with your Apple account.
    * Change the "Bundle Identifier" to something different. You can add your name or some random letters to make it unique.
    * Now you can select your Apple device in the top bar as a target and click the Play button to run.
