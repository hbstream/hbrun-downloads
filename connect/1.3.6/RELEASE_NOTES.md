# HBRun Connect 1.3.6

## 音视频与 SDK

- 修复 Android P2P 通话中音频输出设备无法枚举、切换的问题，保留设备偏好与静音状态，切换到中继后继续生效。
- 修复 Android P2P 双向视频的接收方向，独立 Android SDK 宿主可接收专家画面；官方 Android 客户端与 SDK 使用同一份媒体实现。
- 补全 Windows C ABI 媒体来源选择、首帧接入和宿主职责说明，同步简体、繁体、英文 SDK 指南与离线帮助。
- 产品安装包与 Windows、Android、Web 终端 SDK、服务端 SDK 分开交付，统一版本与校验清单。

本版不调整授权权益、容量设置或实测容量口径。Windows 客户端仍使用 SHA-256 校验，未增加 Authenticode 签名。

## 发行组件

```hbrun-connect-release-set-v1
server_linux_x64=1.3.6
connect_admin_linux_x64=1.3.6
expert_windows_x64=1.3.6
field_windows_x64_attended=1.3.6
field_android=1.3.6
web_portal=1.3.6
native_sdk_windows_x64=1.3.6
android_sdk=1.3.6
typescript_sdk=1.3.6
protocol=1.3.6
android_application_id=com.hbr.connect.field
android_version_code=37
```

```hbrun-connect-server-release-set-v1
server_linux_x64=1.3.6
server_linux_arm64=1.3.6
connect_admin_linux_x64=1.3.6
connect_admin_linux_arm64=1.3.6
protocol=1.3.6
```
