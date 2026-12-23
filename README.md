# MShare

MShare plays the music and films you keep on your own server: an [MShare server](https://mshare.ad-piece.com/server) you run yourself, a NAS or any WebDAV or SMB share, or files already on your device.

This repository holds the downloadable apps. The apps are free to use; they are not open source.

## Download

Get the newest version from the [latest release](https://github.com/AdPiece-app/mshare-releases/releases/latest):

| Device | File | Needs |
| --- | --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6847029205) | iOS 15 or later |
| Android phones and tablets | `MShare-android-arm64-v8a.apk` | Android 9 or later |
| Older 32-bit Android devices, TV boxes | `MShare-android-armeabi-v7a.apk` | Android 9 or later |
| Android on x86_64 | `MShare-android-x86_64.apk` | Android 9 or later |
| Windows | `MShare-windows-x64-setup.exe` (installer) or `MShare-windows-x64.zip` (portable) | Windows 10 or 11, 64-bit |
| Mac | `MShare-macos.dmg` | macOS 10.15 or later |

`SHA256SUMS.txt` in each release lists the files' checksums.

## Installing

- **Android**: open the APK and allow your browser or file manager to install apps when Android asks. Later versions install over it and keep your settings.
- **Windows**: run the installer (no administrator rights needed). The app is not code-signed yet, so Windows may say "Windows protected your PC": choose *More info → Run anyway*. The zip needs no installing: unpack it and start `MShare.exe`.
- **Mac**: open the disk image and drag MShare to Applications. The app is notarized by Apple.

Then add your server or share in the app. Help: [mshare.ad-piece.com/support](https://mshare.ad-piece.com/support) · Privacy: [mshare.ad-piece.com/privacy](https://mshare.ad-piece.com/privacy) · Contact: contact@ad-piece.com

## 中文说明

MShare 播放你自己服务器上的音乐和电影：自己架设的 [MShare 服务端](https://mshare.ad-piece.com/server)、NAS、WebDAV 或 SMB 共享，以及设备上已有的文件。

到[最新版本](https://github.com/AdPiece-app/mshare-releases/releases/latest)下载：

- iPhone 和 iPad：[App Store](https://apps.apple.com/app/id6847029205)（中国大陆商店暂未上架）。
- Android：一般手机下载 `MShare-android-arm64-v8a.apk`；老的 32 位设备和电视盒子下载 `armeabi-v7a`。需要 Android 9 以上。
- Windows：`MShare-windows-x64-setup.exe` 是安装包，不需要管理员权限；`MShare-windows-x64.zip` 是免安装版。程序还没有代码签名，Windows 可能提示"Windows 已保护你的电脑"，点"更多信息 → 仍要运行"。
- Mac：打开 `MShare-macos.dmg`，把 MShare 拖进"应用程序"。已经过苹果公证。

## Licences

The apps contain open-source libraries under their own licences, among them FFmpeg and mpv under the LGPL. Each app lists them under *Me → About → Open-source licenses*; the Windows downloads also carry `THIRD-PARTY-NOTICES.txt`. Each release carries `MShare-<version>-third-party-sources.zip`: the source code of these libraries as used in that release's apps, and the scripts they were built with.

© 2026 ADPIECE TECHNOLOGY LIMITED
