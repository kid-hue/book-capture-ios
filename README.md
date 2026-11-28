# 书籍拍摄 · iOS

原生 iPhone 书籍拍摄客户端，最低 iOS 17.2，针对 iPhone 12 / 12 Pro。

支持持续取景、音量键/屏幕快门、镜头与数字变焦、比例参考框、定时双机联动、相册导入、HTTPS 原图直传和断线补传。电脑端负责书脊分割、透视、纠偏、排序和导出。

## 源码

完整源码保存在 `BookCapture-source.zip`，包含 `ios/project.yml`、SwiftUI/AVFoundation 源码及单元测试。下载解压即可阅读或使用 XcodeGen 生成工程；仓库不包含书籍照片、配对密钥或 Apple 账号信息。

## 免费构建

打开 **Actions → iOS 拍摄客户端（免费侧载包）→ Run workflow**。使用公开仓库的标准 macOS runner，解压源码、执行模拟器测试、构建 iPhone 版本，并提供 `BookCapture-unsigned-iOS17.2` 成果物。

其中的 IPA 未签名，需要在 Windows 使用支持免费 Apple 账号的侧载工具签名安装，并定期续签。云端不需要 Apple 密码、证书或付费开发者账号。

## 使用

在电脑端书籍扫描工作站打开“手机接入”，同一 Wi-Fi 下分别扫描左、右机位二维码。照片先存本机再上传，保留完整原片；进入后台或断线时定时暂停，需要回到前台后手动恢复。

模拟器无法验证物理镜头、音量键与两台真机的连续拍摄，需要安装后实测。

## 许可证

AGPL-3.0-only，见 `LICENSE`。
