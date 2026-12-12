# HBRun Connect 1.3.4

## Linux 安装与首次配置

- 统一从 `tools/connect-install.sh` 进入。先选择是否安装录像并检查依赖，再安装程序，通过本机网页配置证书、端口、管理员和授权；保留 `--headless` 无界面安装。
- 无录像安装无需 Docker。启用录像时检查 Docker Engine、Compose v2 和资源，录制镜像内置 `certutil`，宿主机无需单独安装该工具。
- 安装选择在中断和重启后保留。未提交配置自动恢复，已提交配置沿用已有身份恢复启动；ACME 签发中断也会恢复临时 Nginx 站点。

## 协助时限

- 服务器可为新建协助设置最大时长，默认自创建起算 2 小时。开启不限时后，仍须在加入有效期内开始指导。
- 超时或管理员结束协助时撤销音视频和远控授权。时限触发、等待超时和管理员关闭各有明确提示。管理员可选填参与者可见的说明。
- 客户后端可在创建协助时指定 `max_duration_seconds`，Server SDK 参数为 `maxDurationSeconds`。值须符合部署上限，重复提交沿用原幂等键和时限。

## 发行组件

```hbrun-connect-release-set-v1
server_linux_x64=1.3.4
connect_admin_linux_x64=1.3.4
expert_windows_x64=1.3.4
field_windows_x64_attended=1.3.4
field_android=1.3.4
web_portal=1.3.4
native_sdk_windows_x64=1.3.4
android_sdk=1.3.4
typescript_sdk=1.3.4
protocol=1.3.4
android_application_id=com.hbr.connect.field
android_version_code=35
```

```hbrun-connect-server-release-set-v1
server_linux_x64=1.3.4
server_linux_arm64=1.3.4
connect_admin_linux_x64=1.3.4
connect_admin_linux_arm64=1.3.4
protocol=1.3.4
```
