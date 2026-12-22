# jp-home-pool

日本家庭宽带节点池订阅，由 [vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)（MIT）从 [VPN Gate](https://www.vpngate.net/) 公开志愿者清单自动生成，每 6 小时刷新一次。

筛选口径：日本、TCP、ip-api 判定 `proxy=false` 且 `hosting=false` 的干净池，不含机房备胎和公共中继段。

## 订阅链接

完整 Mihomo 订阅（国内导入优先用 jsDelivr）：

- https://cdn.jsdelivr.net/gh/Rostiute-W/jp-home-pool@main/jp-home.yaml
- https://raw.githubusercontent.com/Rostiute-W/jp-home-pool/main/jp-home.yaml

节点提供者文件（给合并配置的 proxy-provider 用）：

- https://cdn.jsdelivr.net/gh/Rostiute-W/jp-home-pool@main/jp-home-provider.yaml
- https://raw.githubusercontent.com/Rostiute-W/jp-home-pool/main/jp-home-provider.yaml

## 使用须知

- 客户端内核需 Mihomo ≥ 1.19.34，否则不认 OpenVPN 节点。
- 在中国大陆直连 OpenVPN 握手会被干扰，需挂机场/Worker 等境外前置链式连接，最终出口才是日本家宽。
- 节点是志愿者家里的电脑，说下线就下线，靠池子自动切换；注册登录前手动选定一个节点全程不换。
- 重要账号、密码、支付不要走这条线；它只适合侦察、比价、地区内容和注册前线这类短活。
- 仓库只含公开节点数据，不含任何私人订阅凭据。
