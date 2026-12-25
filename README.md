# 🛰️ LFBIBI-CF · 自己的 WARP 订阅 + 自有家宽落地

把 Cloudflare WARP 变成一条能直接粘进 **Mihomo / Clash Meta**（也支持小火箭）的订阅链接，
住宅落地节点只用自己实测过的家宽清单。

> **来源说明**：本仓库代码搬自 [CMToolbox/Warp.yaml](https://github.com/CMToolbox/Warp.yaml)
> （作者 cmliu，原仓库未挂许可证），在此保留署名与致谢。本版改动：
>
> 1. 管理页与端点清单（`admin/ips.json`）改从本仓库拉取，不再依赖原作者仓库；
> 2. 住宅落地池改用自有家宽清单白名单（见下），不再按主机名猜住宅；
> 3. 注册入口可通过环境变量 `REG_PROXIES` 覆盖；
> 4. 品牌名改为 LFBIBI-CF。

---

### 🚀 一键部署（Workers）

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/lfbibi/LFBIBI-CF)

1. 在部署配置页填管理员密码 `ADMIN`，并创建/绑定 KV 命名空间（变量名必须是 `KV`）。
2. 点 **Deploy**，完成后打开给你的 `workers.dev` 地址，输入 `ADMIN` 登录后台。
3. 在「WARP 凭证」卡片点「初始化注册」，自动注册 WireGuard + MASQUE 两套凭证。
4. 复制「订阅分发」里的订阅链接，粘进客户端。

### 🛠 Pages 上传部署

下载本仓库 zip → Cloudflare Pages「上传资产」创建项目并上传 → 设置里添加变量 `ADMIN`、
绑定 KV 命名空间（变量名 `KV`）→ 重新部署 → 打开项目域名登录后台，初始化注册后复制订阅。

---

## 节点池从哪里来

### WARP 节点（106 个）

每次生成订阅时，Worker 实时拉取本仓库的
[`admin/ips.json`](https://raw.githubusercontent.com/lfbibi/LFBIBI-CF/refs/heads/main/admin/ips.json)
（3 秒超时，拉不到回退 `_worker.js` 内置端点 102 个），按「IP × 端口」交叉展开：

| 协议 | 端点 | 端口 | 节点数 |
| --- | --- | --- | --- |
| AmneziaWG | `engage.cloudflareclient.com` + 15 个 /24 网段 | 2408, 500, 1701, 4500 | 64 |
| MASQUE_H2 | `162.159.198.0/24`、`162.159.199.0/24` | 443, 500, 1701, 4500, 4443, 8443, 8095 | 14 |
| MASQUE_H3 | `162.159.198.1/.2`、`162.159.199.1/.2` | 同上 7 个 | 28 |

网段条目每次拉订阅随机抽一个主机 IP，数量不变、地址会变。本质是同一套
Cloudflare WARP 入口的 IP/端口/协议组合，出口都是 WARP；凭证是部署者自己
初始化注册的，存在自己的 KV 里。当前生效数量看公开接口 `GET /stats`。
订阅请求来源是 IPv6 时，还会按 `ips.json` 的 `ipv6s` 追加 IPv6 补充节点。

### 住宅落地（自有家宽白名单）

仅 mihomo YAML 订阅附带「🏠 落地选择」分组，链路为
「客户端 → WARP 载体 → 家宽 OpenVPN 出口」两跳。选点口径：

1. 主来源：拉取家宽流水线与清单同批发布的落地池
   [openvpn.json](https://lfbibi.github.io/lfbibi/openvpn.json)
   （每 3 小时实拨验证、只留住宅出口，与
   [lfbibi 清单](https://lfbibi.github.io/lfbibi/nodes.txt) 同一批节点、同名
   `TG灵风-<国家>-住宅-<序号>`），整批住宅节点的 OpenVPN 配置都在里面，
   直接进订阅（上限 150 个）。mihomo 没有 SSTP 出站，落地走同一台志愿者机的
   OpenVPN TCP 配置；
2. 落地池拉取失败时回退旧路：拉自有清单解析主机名白名单，再与
   [VPN Gate](https://www.vpngate.net/api/iphone/) 公共 CSV 做交集
   （官方接口一次只返回约 97 台轮换子集，交集通常只有几台，只作兜底）；
3. 只收 TCP 且内联 `ca/cert/key` 齐全的配置；最新版写入 KV 库存
   （`vpngate:pool:v3`），上游全失败时只用库存兜底，**不回退到猜住宅口径**。

小火箭订阅不含落地节点。落地节点由志愿者提供，随时可能下线，不要当稳定专线。

### 载体池（WARP + 自有优选节点）

「🚀 节点选择」里同时放 WARP 节点与自有优选节点，手选哪个当载体都行，
落地家宽挂在所选载体后面。「⚡ 自动选择」只测 WARP。

优选节点来自自有 [LFBIBI-JD](https://github.com/lfbibi/LFBIBI-JD) 清单
（每小时测速发布 100 条 Cloudflare 优选入口）。优选入口本身只是 IP，
必须套一个自有 edgetunnel 节点模板才能成节点：把自有节点后台订阅里
任意一条 `vless://` 链接填进环境变量 `JD_TEMPLATE`（只填部署平台变量，
不要写进仓库），订阅生成时逐条把入口换成优选 IP、其余参数用模板的。
未填 `JD_TEMPLATE` 时不并入优选节点，节点选择只有 WARP。

---

## 环境变量与绑定

| 名称 | 必需 | 说明 |
| --- | --- | --- |
| `ADMIN` | ✅ | 管理员密码（机密，不要写进仓库） |
| `KV` | ✅ | KV 命名空间绑定，变量名必须叫 `KV`，存凭证、订阅 token 与落地库存 |
| `ADMIN_RAW_BASE` | 否 | 管理页与 `ips.json` 的拉取基地址，默认本仓库 `admin/` 的 raw 地址 |
| `HOME_POOL_URL` | 否 | 自有家宽落地池地址，默认 lfbibi 落地池 openvpn.json |
| `HOME_LIST_URL` | 否 | 自有家宽清单地址（回退旧路的白名单），默认 lfbibi 清单 |
| `JD_TEMPLATE` | 否 | 自有 edgetunnel 节点模板链接（vless://…），填了才并入 JD 优选节点 |
| `JD_LIST_URL` | 否 | 自有优选清单地址，默认 LFBIBI-JD nodes.txt |
| `REG_PROXIES` | 否 | WARP 注册入口，逗号分隔的 https 地址；不填用代码内置入口 |

## 消息通知设置

管理面板「消息通知设置」区可配两项，配置存 KV、机密不回传前端：

- **Telegram Bot 通知**：填 Bot Token + Chat ID 并启用后，管理员登录成功/失败、
  订阅被拉取（同 IP+UA 每小时最多一条）、订阅链接重置时推送 Telegram。
  先私聊机器人发一条消息，它才能给你推送；面板里有「发送测试通知」。
- **Cloudflare 请求数统计**：填 Account ID + API Token（令牌需
  Account Analytics 读取权限），查询今日（UTC）Workers/Pages 请求数与
  免费额度 100,000 次/天的剩余量，按脚本/项目列明细。

注册说明：WARP 凭证注册经代码内置的注册入口转发到 Cloudflare 客户端接口
（直连在 Worker 里容易被限流）。介意的话用 `REG_PROXIES` 换成自己的代理。

## 文件结构

```
_worker.js         后端唯一入口（Worker 与 Pages 高级模式共用），含 mihomo 订阅模板
wrangler.toml      Workers 部署配置（KV 绑定占位 + 环境变量说明）
admin/login.html   登录页（反代自 ADMIN_RAW_BASE，拉不到时回退内置精简版）
admin/index.html   管理面板
admin/app.css      面板与登录页共用样式
admin/app.js       面板逻辑（原生 JS）
admin/qr.js        订阅链接二维码生成
admin/ips.json     WARP 端点清单（生成订阅时实时拉取，改这里即改节点池）
.dev.vars.example  机密模板：一键部署时提示填 ADMIN
```

## 🙏 致谢

- [CMToolbox/Warp.yaml](https://github.com/CMToolbox/Warp.yaml) 与作者 cmliu（本仓库代码来源）
- [Cloudflare](https://www.cloudflare.com/) / [Cloudflare WARP](https://1.1.1.1/)
- [VPN Gate](https://www.vpngate.net/) 及其公共中继志愿者（含家宽节点提供者）
- [mihomo（Clash Meta）](https://github.com/MetaCubeX/mihomo)
- [AmneziaWG](https://github.com/amnezia-vpn/amneziawg-go) / [WireGuard](https://www.wireguard.com/)

## ⚠️ 免责声明

本项目仅供教育、科学研究及个人安全测试。使用者须遵守所在地区法律法规，
因滥用产生的后果由使用者自行承担。
