# ACL4SSR（Mihomo 零 DNS 泄露规范版）

[![License: CC BY-SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh)

本仓库基于上游 [ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) 维护，面向现代 **Mihomo（Clash.Meta）** 客户端（Clash Party / Mihomo Party / Clash Verge Rev / FlClash / v2rayN-Mihomo）做了全面规范化与 **零 DNS 泄露** 改造，同时保留上游每日自动同步的 GFWList 与 `.mrs` 二进制规则集构建能力。

---

## 核心改进

- **彻底修复 DNS 泄露**：废弃旧版 Clash `nameserver(国内) + fallback(海外)` 的并发查询写法，改用 `respect-rules: true` + `direct-nameserver` / `proxy-server-nameserver` 隔离 + 海外加密 DoH 强制走代理。
- **开箱即用的 Mihomo 模板**：新增 [`Clash/Mihomo_NoLeak_Template.yaml`](Clash/Mihomo_NoLeak_Template.yaml)，内置完整 `sniffer`、`tun`、零泄露 `dns` 与本仓库自托管 `rule-providers`。
- **精简无冗余分流配置**：新增 [`Clash/config/ACL4SSR_Online_Full_NoLeak.ini`](Clash/config/ACL4SSR_Online_Full_NoLeak.ini)，用于 `subconverter` 订阅转换，默认关联零泄露基础配置，精简冗余国家分组与流媒体分组。
- **完全兼容上游同步**：保留 `Acl/`、`Clash/*.list`、`Clash/Ruleset/`、`Clash/mrs/` 及 `.github/workflows/update.yml` 自动更新流程，无冲突合并。

---

## 快速使用

### 1. Mihomo / Clash 客户端直接使用完整模板

- 零 DNS 泄露完整模板（填入 `proxies` 或挂载 `proxy-providers` 即可使用）：
  ```text
  https://raw.githubusercontent.com/huidegit2/ACL4SSR/master/Clash/Mihomo_NoLeak_Template.yaml
  ```
- 零 DNS 泄露通用基础配置（可作为覆写模板或 `clash_rule_base`）：
  ```text
  https://raw.githubusercontent.com/huidegit2/ACL4SSR/master/Clash/GeneralClashConfig.yml
  ```

### 2. 订阅转换（subconverter）外部配置链接

- **推荐 · 零 DNS 泄露精简完整版**（无冗余国家分组、无奈飞/巴哈姆特，内置防泄露规则与基础模板）：
  ```text
  https://raw.githubusercontent.com/huidegit2/ACL4SSR/master/Clash/config/ACL4SSR_Online_Full_NoLeak.ini
  ```
- 原版兼容配置仍保留在 [`Clash/config/`](Clash/config/) 目录下（如 `ACL4SSR_Online_Full.ini`、`ACL4SSR_Online_Mini.ini` 等）。

---

## 零 DNS 泄露架构说明

| 项目 | 旧版 ACL4SSR 写法（会泄露） | 本仓库修复后写法（0 泄露） |
| :--- | :--- | :--- |
| 默认 `nameserver` | 国内 DNS + `fallback` 并发海外 DNS | **纯海外 DoH**（`1.1.1.1` / `8.8.8.8` 强制 `#🚀 节点选择`） |
| 未知 / 检测站域名 | 并发向阿里/腾讯 DNS 发出查询 → **必然泄露** | 仅经代理发往海外 DoH → **不触碰国内 DNS** |
| 国内直连域名 | 与境外混用 | 严格交由 `direct-nameserver` 与 `nameserver-policy(geosite:cn,private)` |
| 节点服务器域名 | 混用明文 UDP | 独立由 `proxy-server-nameserver`（国内加密 DoH）解析 |
| 流量嗅探与劫持 | 未配置 | 开启 `sniffer` 域名嗅探与 `tun.dns-hijack` |

> **客户端复测建议**：导入配置后开启客户端 **TUN 模式**，并在浏览器设置中关闭自带的“安全 DNS（DoH）”，然后前往 `ipleak.net` 或 `browserleaks.com/dns` 检测，即可确认无国内 DNS 泄露。

---

## 仓库目录结构

```text
ACL4SSR/
├── Clash/
│   ├── GeneralClashConfig.yml                # 零 DNS 泄露通用 Mihomo 基础配置
│   ├── Mihomo_NoLeak_Template.yaml           # 开箱即用的 Mihomo 零泄露完整模板
│   ├── config/
│   │   ├── ACL4SSR_Online_Full_NoLeak.ini    # 推荐：零 DNS 泄露精简订阅转换配置
│   │   └── ...                               # 上游原版 subconverter 配置集合
│   ├── Ruleset/                              # 细分服务规则集（AI / OpenAi / YouTube / Steam 等）
│   ├── mrs/                                  # Mihomo 高性能二进制规则集（由 Action 自动构建）
│   ├── Providers/                            # Rule Provider 格式规则
│   └── *.list                                # 通用 Classical 规则碎片（去广告 / 直连 / GFWList 等）
├── Acl/                                      # 传统 SS / SSR ACL 规则文件
├── scripts/                                  # GFWList 自动解析脚本
└── .github/workflows/update.yml              # 每日自动更新 GFWList 与构建 .mrs 规则
```

---

## 常用规则碎片索引

| 规则文件 | 用途 | 直连 RAW 地址 |
| :--- | :--- | :--- |
| `LocalAreaNetwork.list` | 局域网与保留地址直连 | `.../Clash/LocalAreaNetwork.list` |
| `BanAD.list` | 常见广告域名拦截 | `.../Clash/BanAD.list` |
| `BanProgramAD.list` | 常用应用广告拦截 | `.../Clash/BanProgramAD.list` |
| `Ruleset/AI.list` & `OpenAi.list` | AI 平台（ChatGPT / Claude / Gemini 等） | `.../Clash/Ruleset/AI.list` |
| `Telegram.list` | Telegram 专用规则 | `.../Clash/Telegram.list` |
| `Ruleset/YouTube.list` | YouTube 专用规则 | `.../Clash/Ruleset/YouTube.list` |
| `ProxyGFWlist.list` | 全量 GFW 代理列表 | `.../Clash/ProxyGFWlist.list` |
| `ChinaDomain.list` | 国内常用域名直连 | `.../Clash/ChinaDomain.list` |
| `ChinaCompanyIp.list` | 国内大厂与云厂商 IP 段直连 | `.../Clash/ChinaCompanyIp.list` |

*(完整前缀均为 `https://raw.githubusercontent.com/huidegit2/ACL4SSR/master`)*

---

## 致谢与许可

- 上游规则来源：[ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)
- 本项目继续遵循 **[CC-BY-SA-4.0](LICENCE)** 开源协议发布。
