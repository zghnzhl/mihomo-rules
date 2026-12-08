# 风哥 Mihomo 分流规则

公开通用规则，不含个人节点、机场订阅、Emby 地址或访问凭据。

## 文件与订阅地址

所有 rules/*.yaml 均为 Mihomo `behavior: classical`、`format: yaml` 的远程规则集，只有 payload，不是节点订阅。

|分类|Raw URL|
|---|---|
|AI（ChatGPT、Claude、Gemini）|https://raw.githubusercontent.com/zghnzhl/mihomo-rules/main/rules/ai.yaml|
|Telegram（域名和 IP）|https://raw.githubusercontent.com/zghnzhl/mihomo-rules/main/rules/telegram.yaml|
|海外服务（Google、GitHub、YouTube 等）|https://raw.githubusercontent.com/zghnzhl/mihomo-rules/main/rules/overseas.yaml|
|国内常用服务（含荣耀云）|https://raw.githubusercontent.com/zghnzhl/mihomo-rules/main/rules/cn-direct.yaml|

## 接入现有 Mihomo 配置

1. 打开 `mihomo-merge.yaml`，合并 `rule-providers` 到现有配置，不要覆盖节点和订阅。
2. 将示例中的 AI、Telegram、PROXY 改成你现有的策略组名。例如：AI → 🤖 OpenAI，Telegram → 📲 Telegram，PROXY → 🚀 节点选择。名字必须逐字相同；也可以三个全部指向现有主代理组。
3. 保留个人精确例外在最前面（例如自己的 Emby 直连规则），然后接入 AI → Telegram → 海外服务 → 国内服务 → GEOIP CN → MATCH 的顺序。
4. 原有规则必须检查、合并；不要在第一条 MATCH 后再添加规则，后面的不会生效。GEOIP CN 依赖已有 GeoIP 数据库。
5. 客户端若支持“远程规则集”，按表中地址逐个添加，类型选 classical/yaml，再绑定策略组。

**不要把规则集 URL 当成完整机场订阅导入。** 本项目不提供节点，`mihomo-merge.yaml` 是合并片段，不是独立可联网配置。

### Ly

Ly 的“全局策略组与分流文本”使用 `policy-groups / rule-sets / rules` 自有结构，与标准 Mihomo `rule-providers` 不同，不能整份粘贴。本项目提供标准 Mihomo 规则集；若 Ly 的远程规则集界面支持 Clash YAML，可逐个添加 rules/ 地址并绑定现有组。未在 Ly 完成导入验证。

## DNS（可选）

`dns-optional.yaml` 是独立可选片段，不包含在规则集里；规则集本身不会修复 DNS 超时。

- Fake-IP + 黑名单过滤；关闭 DoH H3。
- 阿里/腾讯负责代理节点域名和直连目标解析。
- 海外通用 DNS 用 `#PROXY` 明确经代理访问，导入前将 PROXY 改成实际可用组名。
- 启用 respect-rules，并显式提供 proxy-server-nameserver 避免节点解析依赖代理自身。
- IPv6 DNS 默认关闭；此项不是关闭全部 IPv6，也不代表已验证 IPv6 防泄漏。
- `+.cn` 与荣耀云使用国内解析策略；其余直连目标由 direct-nameserver 解析。

没有可用代理节点时不要直接应用此 DNS 片段。DNS 超时仍需核查上游可达性、网络环境和节点。

## 验证记录

2026-12-08：Mihomo v1.19.34 原生 `-t` 通过（本地 provider、占位 REJECT 策略组、合并可选 DNS；校验时移除 GEOIP 规则，未下载数据库）。8 项域名首命中回归通过：ChatGPT、Gemini、Google AI API、Telegram、GitHub、YouTube、荣耀云、Bilibili。

验证范围为格式、配置解析、规则优先级，不代表节点可用、服务解锁、实际 DNS 解析或客户端导入均已实测。

本仓库是人工维护的常用服务规则，不宣称覆盖整个互联网；interval=86400 仅代表客户端每天检查更新，不代表仓库每日自动更新。不默认启用广告拦截，避免误杀登录、支付与播放链路。
