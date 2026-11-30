# Mihomo 与 Shadowrocket 分流规则和 DNS 配置

本仓库提供两份分流规则与 DNS 配置，分别用于 **3x-ui 的 Clash / Mihomo 订阅**和 **Shadowrocket（小火箭）**。

[mihomo-rules-dns.yaml](./mihomo-rules-dns.yaml) 包含 `rule-providers`、`rules` 和 `dns`。3x-ui 生成的订阅必须同时包含 `Hysteria2` 和 `Vless-Reality-Vision` 两个同名节点。客户端需使用规则模式。`PROXY` 位于策略组列表首位，自动收录订阅节点，用于手动选择代理。

## 在 3x-ui 中使用

以下两种方法任选一种即可。

### 方法一：通过 GitHub 远程加载

1. 打开「面板设置 → 订阅」，在 Clash / Mihomo 区域启用全局路由。
2. 在「全局路由规则」中填入下面的 Raw 地址。

   ```text
   https://raw.githubusercontent.com/Murasame2333/proxy-rules-dns/refs/heads/main/mihomo-rules-dns.yaml
   ```

3. 开启允许远程配置覆盖 DNS 的选项，让 `dns:` 随规则一起下发。
4. 保存并重启 3x-ui 面板，然后在客户端刷新 Clash 订阅，确认下发的 YAML 包含 `rule-providers`、`rules` 和 `dns`。

### 方法二：粘贴 YAML 内容

1. 打开「面板设置 → 订阅」，在 Clash / Mihomo 区域启用全局路由。
2. 将 [mihomo-rules-dns.yaml](./mihomo-rules-dns.yaml) 的完整内容粘贴到「全局路由规则」并保存。
3. 重启 3x-ui 面板，在 Mihomo 客户端刷新 Clash 订阅。
4. 在客户端启用规则模式。

## 分流规则

Mihomo 按表中顺序匹配。命中规则后，使用对应的出站。

| 顺序 | 匹配范围 | 出站 |
| --- | --- | --- |
| 1 | 私有域名 | `DIRECT` |
| 2 | 私有 IP | `DIRECT`，匹配时跳过额外 DNS 解析 |
| 3 | YouTube、X（Twitter）、TikTok、Instagram、Telegram、GitHub、Netflix 域名，以及 Telegram 和 Netflix IP | `Hysteria2` |
| 4 | 其他已知国外域名 | `PROXY`，跟随客户端手动选择 |
| 5 | 中国大陆域名 | `DIRECT` |
| 6 | 中国大陆 IP | `DIRECT` |
| 7 | 其余未匹配流量 | `PROXY`，跟随客户端手动选择 |

规则集来自 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)，使用 MRS 格式，每 24 小时检查更新。

## DNS 策略

- Mihomo 使用 Fake-IP 模式。局域网、本机以及配置列出的时间同步域名返回真实 IP。
- 中国大陆域名匹配 `cn-domain` 规则集后使用阿里 DoH。直连目标和代理节点域名也配置了阿里 DoH。
- 默认 DNS 上游是 Cloudflare 和 Google 的 DoH，通过 `PROXY` 策略组访问。实际出口取决于客户端在该组中选中的节点。

整机 DNS 接管取决于客户端的 TUN 和 `dns-hijack` 设置，由运行 Mihomo 的设备管理。

## 在 Shadowrocket（小火箭）中使用

1. 先导入节点订阅，确认 Hysteria2 节点的备注是 Hysteria2。HY2 组按这个名称匹配。
2. 用 [Shadowrocket 配置的 Raw 地址](https://raw.githubusercontent.com/Murasame2333/proxy-rules-dns/refs/heads/main/shadowrocket.conf) 导入配置并启用。在首页将「全局路由」设为「配置」，选择普通流量使用的代理节点。

小火箭配置按上表设置分流，使用 [fly-rule 转换的 MetaCubeX 文本规则集](https://github.com/hoobnn/fly-rule)。规则集可能与 MRS 的更新时间不同。小火箭的 PROXY 和代理 DoH 都使用首页所选节点。命中直连域名规则的查询和节点域名使用阿里 DoH。仅由 IP 规则判定为直连的连接，前置查询仍可能使用默认代理 DoH。

[LOWERTOP 的 lazy_group.conf](https://github.com/LOWERTOP/Shadowrocket/blob/main/lazy_group.conf) 中的两条 Host 映射让 *.apple.com 和 *.icloud.com 使用系统 DNS。这两条映射只指定解析服务器，连接仍按分流规则选择出站。
