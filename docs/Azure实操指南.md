# 备选平台 · Microsoft Azure

[返回首页](../README.md) · [AWS Lightsail 主指南](实操指南.md) · [云厂商方案对比](云厂商方案对比.md) · [服务端模板](../examples/hysteria-server.yaml) · [客户端模板](../examples/flclash.yaml)

如果选择 Azure，用本页的虚拟机和网络安全组步骤替代主指南的 Lightsail 建机步骤。先在自选区域 A 验证一台主机，再按需要添加 B、C 或更多节点。

## 1. 核对订阅和预算

首次使用可从 [Azure 注册页](https://azure.microsoft.com/free/) 按提示完成验证并启用多重身份验证（MFA）。已有订阅可直接登录 [Azure Portal](https://portal.azure.com/)。

在 **Cost Management + Billing** 核对订阅类型、抵用金期限、适用规格和消费上限。按所选规格逐台计算虚拟机运行费用，单独核对托管磁盘、公网 IPv4 和出站流量。在 **Cost Management → Budgets** 设置预算提醒。切换为按量付费前，重新确认优惠和消费上限是否变化。

## 2. 创建虚拟机

进入 **Virtual machines → Create → Azure virtual machine**，依次选择以下设置。

| 配置项 | 区域 A 示例 |
| --- | --- |
| Resource group | 新建独立资源组，如 `rg-demo-a`，便于核对费用和清理资源 |
| Region | 选择区域 A，记下控制台显示的区域名称 |
| Image | Ubuntu Server 24.04 LTS - x64 Gen2 |
| Size | 比较 `Standard_B1s` 和 `Standard_B2ats_v2` 在该区域的可用性、价格和适用优惠 |
| Authentication type | SSH public key。生成新密钥对或使用已有公钥，私钥保存在本地私有目录 |
| Disks → OS disk type | 选择 Standard SSD，核对容量及价格 |
| Networking → Public IP | 创建公网 IPv4，核对地址类型和费用 |
| NIC network security group | 使用 Basic 或独立的网络安全组（NSG）。放行 SSH（TCP 22），建议将来源限制为管理端的公网 IP |

核对预估费用后选择 **Review + create → Create**。

## 3. 配置 UDP 入站规则

在虚拟机页面选择 **Networking → Network settings → Create port rule → Inbound port rule**。

| 节点 | Destination port ranges | Name 示例 | 证书名称（SNI） |
| --- | --- | --- | --- |
| 区域 A | `24401` | `Allow-Hysteria2-UDP-24401` | `a.example.invalid` |
| 区域 B | `24402` | `Allow-Hysteria2-UDP-24402` | `b.example.invalid` |
| 区域 C | `24403` | `Allow-Hysteria2-UDP-24403` | `c.example.invalid` |

每台主机只添加自己的规则，端口与该主机的服务端配置一致。**Protocol** 选 `UDP`，**Action** 选 `Allow`。**Source port ranges** 填 `*`，**Destination** 选 `Any`。固定来源可在 **Source → IP Addresses** 填入客户端公网 IP。仅在确实需要允许任意来源时选 `Any`。

选择 **Add** 保存，在 **Overview** 页记下该实例的 **Public IP address**。

## 4. 安装服务端并验证

用本地私钥、创建虚拟机时指定的登录名和公网地址连接主机。

   ```bash
   chmod 600 /path/to/your-azure-key.pem
   ssh -i /path/to/your-azure-key.pem azureuser@YOUR_AZURE_PUBLIC_IP
   ```

1. 按[安装 Hysteria 2 服务端](实操指南.md#3-安装-hysteria-2-服务端)生成独立证书与口令，填写服务端模板。启用了 UFW 时，同步放行该节点的 UDP 端口。
2. 核对区域 A 的出口与该虚拟机的公网 IPv4 是否一致。如需增加节点，逐台重复上面的步骤，使用各自的证书、口令和对应端口。
3. 按实际节点数填写一份客户端配置，移除未部署的节点及其分组引用。[导入客户端](实操指南.md#4-导入客户端)后分别核对出口，有备用节点时再[验证自动切换](实操指南.md#5-验证出口和自动切换)。

## 5. 查账和停用

在 **Cost Management + Billing → Cost analysis** 按资源组和计费项（Meter）查看 **Bandwidth（Data Transfer Out）**、**Virtual Machines**、**Managed Disks** 和 **IP Addresses**。

停止虚拟机后，继续核查磁盘和公网 IP 的费用。若要删除整组资源，先在 **Resource groups** 确认组内虚拟机、网卡、磁盘、公网 IP 和 NSG 均可删除，备份所需数据后再选择 **Delete resource group**。若资源组与其他项目共用，只清理本次不用的资源。
