# Muse16 — iOS 15/16 的 Muse 网页壳

一个极简的 WKWebView 外壳，打开官方网页版 muse.ai，让 iOS 15 / 16 的设备也能像 App 一样用 Muse（官方 App 需要 iOS 18）。

- 最低系统：**iOS 15.0**（iPhone / iPad 都可以）
- 登录状态会保留，下次打开不用重新登录
- 支持下拉刷新、左右滑动返回、相机/麦克风/相册权限（语音和发图用）
- 图标是 WenDz 的白土松

> 这是非官方的个人自用外壳，与 Meta 无关，里面跑的仍然是官方 muse.ai 网页版。如果 muse.ai 在你的 Safari 里本身就打不开或白屏，这个壳也救不了——先在 Safari 里测试一下。

## 有巨魔（TrollStore）的话

不用 Sideloadly、不用 Apple ID、没有 7 天过期。只需要先按下面方法一的第 1–5 步在 GitHub Actions 打包出 `Muse16-unsigned.ipa`，然后把 IPA 传到手机（文件 App、隔空投送或下载链接都行），在巨魔里点右上角 + 选择这个 IPA 安装即可，装上就是永久的。

## 方法一：没有 Mac，用 GitHub Actions 打包 IPA（推荐）

1. 在 GitHub 新建一个仓库，把这个文件夹里的全部文件传上去（包括隐藏的 `.github` 文件夹）。
2. 打开仓库的 **Actions** 页，点 **Build unsigned IPA** → **Run workflow**。
3. 等几分钟跑完，在这次运行的页面底部下载 **Muse16-unsigned-ipa**，解压得到 `Muse16-unsigned.ipa`。
4. 用电脑上的 **Sideloadly** 或 **AltStore**，用你自己的 Apple ID 签名并安装到手机。
5. 手机上打开「设置 → 通用 → VPN 与设备管理」，信任你的 Apple ID 开发者证书。
6. 打开主屏幕上的 Muse，登录你的 Meta 账号。

免费 Apple ID 签名的 App **7 天后过期**，过期后用 Sideloadly/AltStore 重新签一次即可，登录状态一般还在。AltStore 可以在同一 Wi-Fi 下自动刷新。

## 方法二：有 Mac，用 Xcode 直接装

1. 用 Xcode 打开 `Muse16.xcodeproj`。
2. 选中 Muse16 target → **Signing & Capabilities**，勾选 Automatically manage signing，Team 选你自己的 Apple ID。如果 Bundle ID 冲突，把 `com.wendz.muse16` 改成别的。
3. 数据线连接手机，顶部选择你的手机，点运行（⌘R）。
4. 同样需要在「设置 → 通用 → VPN 与设备管理」里信任开发者证书。

## 常见问题

- **打开白屏 / 一直转圈**：先确认 Safari 能打开 muse.ai 并登录；再检查网络。壳里下拉可以刷新。
- **登录弹窗跳不回来**：关掉 App 重开再登录一次；弹窗已处理为在 App 内打开。
- **7 天后打不开**：免费签名过期，重新签名安装即可，不要卸载（卸载会清掉登录状态）。
- **系统低于 iOS 15**：这个工程装不了，告诉我你的确切版本再想办法。
