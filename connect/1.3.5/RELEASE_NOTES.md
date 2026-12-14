# HBRun Connect 1.3.5

## 错误反馈

- Windows、Web、Android 和 SDK 按稳定错误码区分用户提示与技术诊断。三语提示集中维护；未知错误使用通用提示，诊断保留原 HTTP 状态、错误码和消息。
- 创建满额后保留输入和幂等键，恢复操作按钮。结束部分协助后可重试；满额不触发无限自动创建。
- 保留当前和历史容量错误合同，不调整授权权益、服务器容量设置或实测容量口径。
- 随包使用帮助、SDK 指南及接口文档同步更新。

- Android 离场时在后台清理 TLS 连接池，避免主线程网络异常；逻辑关闭和旧回调隔离仍同步完成。

## 发行组件

```hbrun-connect-release-set-v1
server_linux_x64=1.3.5
connect_admin_linux_x64=1.3.5
expert_windows_x64=1.3.5
field_windows_x64_attended=1.3.5
field_android=1.3.5
web_portal=1.3.5
native_sdk_windows_x64=1.3.5
android_sdk=1.3.5
typescript_sdk=1.3.5
protocol=1.3.5
android_application_id=com.hbr.connect.field
android_version_code=36
```

```hbrun-connect-server-release-set-v1
server_linux_x64=1.3.5
server_linux_arm64=1.3.5
connect_admin_linux_x64=1.3.5
connect_admin_linux_arm64=1.3.5
protocol=1.3.5
```
