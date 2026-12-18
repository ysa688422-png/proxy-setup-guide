# 双节点代理配置指南

以两台 Ubuntu 云主机为例，在 FlClash 中导入一份 Hysteria 2 配置，就能手动选择区域 A 或 B 的出口，也能在首选节点不可用时自动切换。

**[服务端 YAML](examples/hysteria-server.yaml) · [FlClash 双节点 YAML](examples/flclash.yaml) · [Shadowrocket 导入示例](docs/实操指南.md#shadowrocket)**

仓库只提供教程和空白模板。请把模板复制到仓库外再填写。含口令的配置、分享链接和二维码请勿公开。

## 选择起点

| 你要做什么 | 从这里开始 |
| --- | --- |
| 比较费用、计划迁移 | [云厂商方案对比](docs/云厂商方案对比.md) |
| 新建两台云主机 | [AWS Lightsail](docs/实操指南.md) · [Microsoft Azure](docs/Azure实操指南.md) · [Google Cloud](docs/GCP实操指南.md) |
| 已有支持公网 IPv4 和 UDP 的 Ubuntu 主机 | [安装 Hysteria 2 服务端](docs/实操指南.md#3-安装-hysteria-2-服务端) |
| 已部署节点，准备连接设备 | [导入客户端](docs/实操指南.md#4-导入客户端) · [验证出口和自动切换](docs/实操指南.md#5-验证出口和自动切换) |
| 只需一个出口，打算用 WireGuard | [WireGuard 单节点指南](docs/WireGuard.md) |
| 由 AI 协助部署或检查 | [执行手册](AI-RUNBOOK.md) · [故障排查](AI-RUNBOOK.md#6-故障排查) |

## 核对两端配置

区域 A 和 B 代表自选的两个地区。先验证一台主机，再部署另一台。每个节点单独生成口令和证书，服务端、云防火墙和客户端使用一致的端口。

| 节点 | 示例 UDP 端口 | 证书名称（SNI） | 在客户端模板中填写 |
| --- | --- | --- | --- |
| 区域 A | `24401` | `a.example.invalid` | `NODE_A_` 开头的公网 IPv4、口令和证书指纹 |
| 区域 B | `24402` | `b.example.invalid` | `NODE_B_` 开头的公网 IPv4、口令和证书指纹 |

在备用设备上分别选择两个节点，核对出口 IP，再单独测试自动切换。Shadowrocket 的两条分享链接只包含节点信息，自动切换策略需在客户端另行设置。
