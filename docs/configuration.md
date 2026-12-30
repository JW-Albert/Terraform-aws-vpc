# 設定

## 變數

在 `terraform.tfvars` 覆寫以下變數。

| 變數 | 說明 | 預設值 |
|---|---|---|
| `aws_region` | AWS 區域 | `ap-northeast-1` |
| `ad_domain_name` | AD 與 DHCP 使用的網域名稱 | 作者環境的值，請自行指定 |
| `ad_domain_netbios` | AD 的 NetBIOS 名稱 | `AD` |
| `ad_admin_user` | AD 管理員帳號 | `Administrator` |
| `ad_admin_password` | Simple AD 管理者密碼 | 無，必填 |
| `ssh_key_name` | SSH Key 名稱 | 作者環境的值，請自行指定 |
| `vpc_cidr` | VPC 的 CIDR 區塊 | `10.0.0.0/16` |
| `public_subnet_cidr` | Public Subnet 的 CIDR 區塊 | `10.0.1.0/24` |
| `private_A_subnet_cidr` | Private Subnet A 的 CIDR 區塊 | `10.0.2.0/24` |
| `private_B_subnet_cidr` | Private Subnet B 的 CIDR 區塊 | `10.0.3.0/24` |
| `vpn_ami_id` | VPN Server 使用的 AMI ID | `ami-00a7d6f3b78d70c5a` |
| `vpn_instance_type` | VPN Server 的 EC2 類型 | `t3.micro` |
| `vpn_server_ip` | VPN Server 的私有 IP | `10.0.1.10` |
| `vpn_client_network` | VPN 用戶端網段 | `10.8.0.0` |
| `vpn_client_netmask` | VPN 用戶端網段遮罩 | `255.255.255.0` |
| `vpn_client_cidr_suffix` | VPN 用戶端網段的 CIDR 長度 | `24` |
| `radius_ami_id` | FreeRADIUS EC2 的 AMI ID | `ami-00a7d6f3b78d70c5a` |
| `radius_instance_type` | FreeRADIUS EC2 的機型 | `t3.micro` |
| `radius_a_private_ip` | FreeRADIUS Server A 的固定私有 IP | `10.0.2.20` |
| `radius_b_private_ip` | FreeRADIUS Server B 的固定私有 IP | `10.0.3.20` |
| `radius_secret` | VPN 與 RADIUS 驗證密鑰 | 僅供測試，請自行指定 |
| `az_a` | 可用區域 A | `a` |
| `az_c` | 可用區域 C | `c` |
| `az_d` | 可用區域 D | `d` |

可用區變數只填字尾，會接在 `aws_region` 後面，例如 `ap-northeast-1` 加 `a`。更換區域時要確認該區域有對應的可用區，並更換兩個 AMI ID。

### 修改 `vpc_cidr` 時

`10.0.0.0/16` 另外寫在 `main.tf` 的安全群組規則，以及 `scripts/install_openvpn.tftpl` 推送給用戶端的路由。只改變數會不一致，這兩處也要一起修改。

## 安全群組

所有群組都允許全部出站流量。

| 群組 | 入站規則 | 來源 |
|---|---|---|
| `vpn-sg` | UDP 1194、TCP 22 | 所有位址 |
| `radius-sg-A`、`radius-sg-B` | UDP 1812 到 1813 | `10.0.0.0/16` |
| `simplead-sg` | TCP 389、636 | `10.0.0.0/16` |

- SSH 對所有位址開放，部署前請把來源縮小到自己的 IP。
- RADIUS 主機沒有開放 SSH，因此無法從 VPN 主機登入檢查。
- `simplead-sg` 沒有套用到任何資源；AWS 會為 Simple AD 自動建立自己的安全群組。
