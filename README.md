# Terraform AWS VPC with OpenVPN and RADIUS

用一份 Terraform 設定，在 AWS 建立跨三個可用區的 VPC、Simple AD、OpenVPN 與兩台 FreeRADIUS 主機。

**目前狀態：VPN 還沒有接上 RADIUS 驗證，整體部署結果尚未驗證。** 詳見 [限制](#限制)。

## 為什麼做這個

目標是讓使用者以目錄服務的帳號登入 VPN，再存取私有子網路。
這需要同時處理公有與私有子網路、對外連線、目錄服務和驗證伺服器。
用 Terraform 描述後，整套環境可以重複建立，也能一次刪除。

## 會建立的資源

共 23 個 AWS 資源，預設區域是 `ap-northeast-1`：

| 類別 | 資源 | 數量 |
|---|---|---|
| 網路 | VPC、DHCP 選項與關聯、Internet Gateway | 4 |
| 子網路 | 公有 1 個、私有 2 個 | 3 |
| 對外連線 | NAT Gateway、Elastic IP | 2 |
| 路由 | 路由表與關聯各 3 個 | 6 |
| 防火牆 | 安全群組 | 4 |
| 主機 | EC2 `t3.micro`：OpenVPN 1 台、FreeRADIUS 2 台 | 3 |
| 目錄服務 | Simple AD（Small） | 1 |

**費用：** Simple AD、NAT Gateway、EC2 與公有 IPv4 位址會持續計費，沒有流量時也一樣。尚未統計實際金額，部署前請用 [AWS Pricing Calculator](https://calculator.aws/) 估算。

## 架構

```mermaid
flowchart TB
    C[VPN 用戶端] -->|UDP 1194| V
    subgraph VPC[VPC 10.0.0.0/16]
        subgraph P[公有子網路 可用區 a]
            V[OpenVPN]
            N[NAT Gateway]
        end
        subgraph A[私有子網路 A 可用區 c]
            RA[FreeRADIUS A]
        end
        subgraph B[私有子網路 B 可用區 d]
            RB[FreeRADIUS B]
        end
        AD[Simple AD 跨 A 與 B]
    end
    V -.尚未接通.-> RA
    V -.尚未接通.-> RB
    RA --> AD
    RB --> AD
    RA --> N
    RB --> N
    N --> I[Internet]
```

`main.tf` 定義全部資源，`scripts/` 是兩種主機第一次開機時執行的安裝腳本。

## 快速開始

需要 Terraform、已設定憑證的 AWS CLI，以及目標區域中已存在的 EC2 key pair。

1. 取得專案：

   ```bash
   git clone https://github.com/JW-Albert/Terraform-aws-vpc.git
   cd Terraform-aws-vpc
   ```

2. 建立 `terraform.tfvars`。這個檔案已被 `.gitignore` 排除：

   ```hcl
   ad_admin_password = "<目錄管理員密碼>"
   radius_secret     = "<RADIUS 共用密鑰>"
   ad_domain_name    = "ad.example.com"
   ssh_key_name      = "<key pair 名稱>"
   ```

3. 先檢查計畫，再部署：

   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

4. 用 `terraform output` 查看 VPN 主機的公有 IP、各子網路 ID 與目錄服務資訊。

全部變數見 [設定](docs/configuration.md)。

## 刪除資源

```bash
terraform destroy
```

這會刪除全部資源，包含目錄服務中的帳號，以及 VPN 主機上的 CA 與用戶端憑證，而且無法復原。
完成後請到 AWS 主控台確認沒有殘留的 NAT Gateway 與 Elastic IP，避免繼續計費。

## 關鍵設計決策

- **RADIUS 放在兩個可用區。** 單一可用區故障時，仍有另一台可以驗證。代價是多一台主機的費用，而且 VPN 主機本身只有一台，仍是單點故障。
- **兩個私有子網路共用一個 NAT Gateway。** 費用較低。代價是可用區 a 故障時，兩個私有子網路都無法對外連線，跨可用區流量也會計費。
- **以開機腳本安裝軟體。** 不需要另外製作映像檔。代價是安裝失敗時 `terraform apply` 仍會顯示成功，需要登入主機查看紀錄。

## 限制

以下除了特別標示外，都是由設定檔內容確認。

- **VPN 沒有使用 RADIUS。** 腳本產生了 `radiusplugin.cnf`，但沒有安裝外掛，`server.conf` 也沒有載入它，目前只用憑證驗證。
- OpenVPN 設定檔放在 `/etc/openvpn/server/`，啟動的服務卻是 `openvpn@server`。依 Debian 的服務慣例，該服務讀取的是另一個路徑，可能無法啟動（未實測）。
- RADIUS 主機沒有等待 Simple AD 與 NAT Gateway 建立完成，第一次開機時安裝套件或加入網域可能失敗（未實測）。
- 用戶端憑證 `client1` 留在 VPN 主機上，沒有自動取出的流程。
- Simple AD 的安全群組有建立，但沒有套用到任何資源。
- 管理員密碼與 RADIUS 密鑰會出現在 Terraform state 與主機的 user data，請限制兩者的存取。
- 預設的 AMI ID 只適用於 `ap-northeast-1`，也可能已被新版取代。
- 沒有鎖定 Terraform 與 AWS provider 的版本。

## 文件

- [設定：變數與安全群組](docs/configuration.md)
