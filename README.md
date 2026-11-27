# LaneRocket · Shadowrocket 配置

定制配置 + 全合一模块，链接订阅，在小火箭里点「更新」即最新版。

## 订阅链接

- 配置（v3.2）：https://lanerocket.github.io/sr-config/rocket.conf
- 全合一模块：https://lanerocket.github.io/sr-config/rocket.module

备用直链（Pages 打不开时用）：

- https://raw.githubusercontent.com/lanerocket/sr-config/main/rocket.conf
- https://raw.githubusercontent.com/lanerocket/sr-config/main/rocket.module

## 使用方法

1. 小火箭 → 配置 → 右上角 + → 粘贴配置链接 → 下载，切换到该配置。
2. 小火箭 → 配置 → 模块 → 右上角 + → 粘贴模块链接 → 启用。
3. 以后更新：对配置/模块点「更新」即可，不用再传文件。

<details>
<summary>内容说明</summary>

- 配置 v3.2：22 个策略组（AI 固定美国、TikTok 新加坡、苹果服务直连、苹果 AI 走美国组）；36 个规则集按国内高频重排，GEOIP 提前；DNS 为阿里 DoH + 阿里/腾讯 UDP，回退阿里；UDP 兜底直连。
- 全合一模块：直连 Pro v1.1（234 条全国 App 直连）+ 开屏 v1.5（购物提速版）+ Discord 翻译，顺序已固定：开屏拦截 → Discord → 直连表。
- 文件中不含任何节点、订阅地址或密码，节点信息只存在小火箭 App 内。

</details>

<details>
<summary>版本记录</summary>

- 2026-11-27：LaneRocket 仓库建立，v3.2 配置 + 全合一模块发布。
- 2026-11-24：v3.2 修复策略名大小写对齐、规则集重排、DNS 回退改阿里。
- 2026-11-25：全合一模块合并（Pro v1.1 + 开屏 v1.5 + Discord 翻译）。

</details>
