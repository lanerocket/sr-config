# LaneRocket · Shadowrocket 配置与规则库

一份配置 + 一张全合一模块 + 三张分类规则表，全部链接订阅，小火箭里点「更新」即最新版。规则表每天早上自动重建（北京时间 08:13 首发、08:43 补跑）。

## 配置与模块（整套用这个）

- 配置（v3.2）：https://lanerocket.github.io/sr-config/rocket.conf
- 全合一模块：https://lanerocket.github.io/sr-config/rocket.module

备用直链（Pages 打不开时用）：把上面链接的域名换成 raw.githubusercontent.com/lanerocket/sr-config/main/ 即可，例如 https://raw.githubusercontent.com/lanerocket/sr-config/main/rocket.conf

## 规则库（按需单加到自己的配置里）

| 规则表 | 干什么 | 条数 | 策略 | 链接 |
| --- | --- | --- | --- | --- |
| cn-direct | 国内 App 直连加速：13 个国内 App 规则集合并去重，再加 HTTPDNS、CDN、公共 DNS 直连表 | 829 | DIRECT | https://lanerocket.github.io/sr-config/lists/cn-direct.list |
| splash-block | 开屏广告域名级拦截：广告 SDK 通道（穿山甲、优量汇等），纯域名、零解密零脚本 | 20 | REJECT | https://lanerocket.github.io/sr-config/lists/splash-block.list |
| adblock | 通用广告拦截：上游广告集合并瘦身 | 767 | REJECT | https://lanerocket.github.io/sr-config/lists/adblock.list |

加法：把链接写成自己配置里的一行规则，放在通用规则之前，例如：

```
RULE-SET,https://lanerocket.github.io/sr-config/lists/cn-direct.list,DIRECT
RULE-SET,https://lanerocket.github.io/sr-config/lists/splash-block.list,REJECT
```

小火箭 → 配置 → 对该配置点「更新」，规则表会跟着每天的新版一起拉。

## 为什么不卡

- 三张表全是域名/IP 规则，没有 MITM 解密、没有脚本、没有重写，小火箭按搜索树匹配，行数本身不拖速度。
- 每天重建时自动做三件事：跨来源去重、删掉被父级后缀覆盖的子域名、丢弃无效行。
- 真正拖速度的是大体积解密模块，这套里一个都没有。

<details>
<summary>内容说明</summary>

- 配置 v3.2：22 个策略组（AI 固定美国、TikTok 新加坡、苹果服务直连、苹果 AI 走美国组）；36 个规则集按国内高频重排，GEOIP 提前；DNS 为阿里 DoH + 阿里/腾讯 UDP，回退阿里；UDP 兜底直连。
- 全合一模块：直连 Pro v1.1（234 条全国 App 直连）+ 开屏 v1.5（购物提速版）+ Discord 翻译，顺序已固定：开屏拦截 → Discord → 直连表。
- splash-block 只能拦走独立广告域名/SDK 通道的开屏；App 自营推广位（塞在主接口里返回的那种）域名级拦不住，要靠全合一模块里的接口级拦截配合。
- 文件中不含任何节点、订阅地址或密码，节点信息只存在小火箭 App 内。

</details>

<details>
<summary>版本记录</summary>

- 2026-11-28：规则库上线，三张分类表 + 每日自动重建。
- 2026-11-27：LaneRocket 仓库建立，v3.2 配置 + 全合一模块发布。
- 2026-11-24：v3.2 修复策略名大小写对齐、规则集重排、DNS 回退改阿里。
- 2026-11-25：全合一模块合并（Pro v1.1 + 开屏 v1.5 + Discord 翻译）。

</details>
