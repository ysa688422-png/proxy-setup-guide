# 备选平台 · Google Cloud

[返回首页](../README.md) · [AWS Lightsail 主指南](实操指南.md) · [云厂商方案对比](云厂商方案对比.md) · [服务端模板](../examples/hysteria-server.yaml) · [客户端模板](../examples/flclash.yaml)

如果选择 Google Cloud，用本页的 Compute Engine 和 VPC 防火墙步骤替代主指南的 Lightsail 建机步骤。先在自选区域 A 验证一台 Ubuntu 主机，再按需要添加 B、C 或更多节点。

## 1. 核对项目和预算

首次使用可从 [Google Cloud 试用页](https://cloud.google.com/free) 按提示完成验证，建议启用两步验证。创建独立项目，如 `example-network`，方便核对实例、网络和费用。

- 在 **Billing → Credits** 核对抵用金的有效期和适用服务。分别检查 Compute Engine、磁盘、外部 IPv4 和公网流量。
- 比较所选区域和目标流量方向下 **Standard** 与 **Premium** 的可用性、计费方式及适用额度。
- 在 **Billing → Budgets & alerts** 设置预算提醒。若使用试用计划，核对到期、用尽额度和升级后的处理方式。

## 2. 配置 VPC 防火墙

使用网络标签将 UDP 入站规则限定到对应实例。进入 **VPC network → Firewall → Create firewall rule**，只为要部署的节点创建相应规则。

| 节点 | Name | Target tags | UDP 端口 | 证书名称（SNI） |
| --- | --- | --- | --- | --- |
| 区域 A | `allow-hy2-a-udp-24401` | `hy2-a` | `24401` | `a.example.invalid` |
| 区域 B | `allow-hy2-b-udp-24402` | `hy2-b` | `24402` | `b.example.invalid` |
| 区域 C | `allow-hy2-c-udp-24403` | `hy2-c` | `24403` | `c.example.invalid` |

1. **Direction of traffic** 选 `Ingress`，**Action on match** 选 `Allow`。
2. **Targets** 选 `Specified target tags`，填入表中对应的标签。
3. **Source IPv4 ranges** 填允许接入的公网地址或网段。仅在需要允许任意 IPv4 来源时使用 `0.0.0.0/0`。
4. 在 **Protocols and ports** 勾选 **UDP** 并填写对应端口，选择 **Create**。

## 3. 创建 Compute Engine 实例

进入 **Compute Engine → VM instances → Create instance**。

| 配置项 | 区域 A 示例 |
| --- | --- |
| Name & Region | 为实例命名，选择区域 A，记录区域 ID |
| Machine configuration | E2 系列的 `e2-micro`。核对实例规格、区域可用性和费用 |
| OS and storage → Change | Ubuntu 24.04 LTS（x86/64），Standard persistent disk，示例容量 10～20 GB |
| Networking → Network tags | `hy2-a`，与该节点的防火墙规则一致 |
| Network interfaces → default → External IPv4 address | 可选临时地址（Ephemeral）或预留静态地址（Static）。核对在用与闲置费用，地址变化后同步更新客户端 |
| Network interfaces → Network Service Tier | 本例选择 `Standard`，确认外部地址和网络层级匹配 |

核对月度预估费用后选择 **Create**。在 **VM instances** 记下该实例的 **External IP**。

## 4. 安装服务端并验证

1. 在实例列表选择 **SSH** 打开终端，或使用 `gcloud compute ssh` 或已配置的 SSH 密钥登录。
2. 按[安装 Hysteria 2 服务端](实操指南.md#3-安装-hysteria-2-服务端)生成独立证书和口令，填写服务端模板并验证区域 A 的出口。
3. 如需增加节点，逐台重复上述步骤。每台主机使用对应的网络标签和端口，单独生成证书与口令。
4. 按实际节点数填写一份客户端配置，移除未部署的节点及其分组引用。[导入客户端](实操指南.md#4-导入客户端)后逐一核对出口与实例当前的外部 IPv4，有备用节点时再[验证自动切换](实操指南.md#5-验证出口和自动切换)。

## 5. 查账和停用

在实例详情的 **Network interfaces** 复核 **Network tier**。进入 **Billing → Reports** 按 SKU 分组，检查计算、外部地址、出站流量的目的地和网络层级是否与预期一致。

停止实例后，继续核查磁盘和地址的费用。确认不再需要相关资源并备份数据后，依次检查以下位置。

- **Compute Engine → VM instances**。删除不再使用的实例。
- **VPC network → IP addresses**。释放不再使用的静态 IP。
- **Compute Engine → Disks / Snapshots**。核对保留的磁盘和快照。

仅在项目专用于本次部署、所有资源都可清理时，才考虑通过 **IAM & Admin → Settings → Shut down** 关闭整个项目。
