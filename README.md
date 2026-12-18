# CloudWard 地区与协议可达性实测表

CloudWard 自营节点地区与协议可达性的公开实测数据镜像。官网数据页：
https://cloudward.net/data/region-protocol-reachability.html

## 数据说明

- 覆盖：8 城（香港、东京、洛杉矶、西雅图、阿姆斯特丹、伦敦、法兰克福、新加坡）× 6 个目标服务（ChatGPT、Claude、Gemini、Figma、YouTube、TikTok），共 48 条样本。
- 协议：VLESS-Reality。
- 测试日期：2026-12-09。
- 方法：从各地区节点出口访问目标服务首页/登录页，记录 HTTP 状态、页面标题与登录/地区提示；不登录账号、不验证付费功能。东京两台节点合并为一行，取保守结果，不一致处在失败项注明。
- 结果分级：可达 / 需登录验证 / 地区受限 / 不可达 / 未测。页面可达不保证服务可用。

## 文件

- `reachability-2026-12-09.csv` — 48 条样本（地区、公开节点数、协议、目标服务、测试日期、可达结果、失败项、判定依据）。
- `reachability-2026-12-09.json` — 同上，JSON 格式。

## 关于 CloudWard

CloudWard 是纯付费会员制节点订阅服务：自营 VLESS-Reality 节点在 8 城，另有精选备用节点（每 6 小时复测）作备份。试用 ¥9.9/月 30GB（限速 200Mbps），正式套餐 ¥22/月 200GB 起，Stripe 与 USDT/USDC 支付。

- 官网：https://cloudward.net/
- 节点状态：https://cloudward.net/status.html
- 价格：https://cloudward.net/pricing.html

本仓库由 CloudWard 官方维护，数据随官网数据页更新同步。

## 授权 / License

本数据集采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权，引用请注明 CloudWard 与原始链接 https://cloudward.net/data/region-protocol-reachability.html 。
