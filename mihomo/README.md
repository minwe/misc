# Mihomo / ClashX Meta 配置说明

上游规则模板来源：[qichiyuhub/rule - config/mihomo/config](https://github.com/qichiyuhub/rule/tree/main/config/mihomo/config)

## 文件说明

| 文件 | 定位 | 防 DNS 泄露 | 适用场景 |
| :--- | :--- | :---: | :--- |
| [config-clashx.yaml](./config-clashx.yaml) | **ClashX Meta 定制版（推荐）** | 是 | 兼容 ClashX Meta 与 OpenClash（Meta 内核），已优化菜单栏可读性与编辑顺序 |

---

## 快速上手（`config-clashx.yaml`）

1. **填写订阅地址**
   - 在 `proxy-providers.HH.url` 中填入机场订阅链接。
   - 如需添加多个订阅，取消 `Airport2` 行的注释并填入链接，即可通过 `<<: *P` 复用相同健康检查与节点过滤参数。
2. **添加自定义规则**
   - 在 `rules` 顶部的 `# 自定义规则` 区域增删。
   - 纯 IP 规则建议带上 `no-resolve`（例如 `IP-CIDR,1.2.3.4/32,DIRECT,no-resolve`），避免在域名请求阶段提前触发 DNS 解析。
3. **关于 `proxy: 直连` 与 `DIRECT`**
   - Mihomo 原生内置 `DIRECT` 与 `REJECT`。配置中 `proxies:` 里定义的 `直连` 节点主要用于策略组界面中文化与占位；`proxy-providers` 里的 `proxy: 直连` 可按需改为 `proxy: DIRECT` 或直接省略（默认直连）。

---

## 相对上游 `mihomo.yaml` 的定制改动

- **策略组加分类 Emoji 并修正菜单排序**：为业务分流、地区手动、地区故转（`🔁`）、地区自动（`⚡`）、全部组添加统一风格 Emoji，解决 ClashX Meta 原生菜单栏不显示 `icon:` 导致纯文字难以区分的问题；`🚀默认代理` 刻意不加空格以兼容 DNS URL 的 `#` 片段引用；移除手动 `GLOBAL` 策略组（由 Mihomo 按书写顺序自动生成），确保菜单栏严格按 YAML 顺序排列并将 `🚀默认代理` 置顶。
- **用户配置前置**：将 `proxy-providers`、`proxies`、基础参数、`tun`、`rules` 挪到文件前部，把 `rule-anchor` 放到 `proxy-groups` 与 `rule-providers` 之前，日常修改无需翻到底部。
- **移除默认代理鉴权**：已去掉上游的 `authentication` 与 `skip-auth-prefixes`。因 `allow-lan: true` 且监听 `*`，请仅在可信局域网下使用。
- **稳定性与细节优化**：订阅定时更新改为 `86400`（每 24 小时），关闭 `ntp.write-to-system`，删除未被引用的 `延迟辅助` 策略组。
- **DNS 与节点筛选修正**：`default-nameserver` 与 `fallback` 补充备用 DoH 上游；修正 `SG` 大小写/排除项与 `Exclude` 误杀 `GB` 节点的问题。
- **默认启用 `mips` 协议栈**：`tun.stack` 默认切换为 `mips`（若用于旧内核 `<= v1.19.31` 或遇兼容问题可改回 `mixed`）。

---

## OpenClash 使用说明

[config-clashx.yaml](./config-clashx.yaml) 可直接导入 OpenClash 使用，注意以下 5 点：

1. **使用 Meta（Mihomo）内核**：配置依赖 `mrs` 规则集与 `rule-set:` DNS 策略等 Mihomo 特性，请确认已启用 Meta 内核（如改用 `stack: mips`，内核版本需 `> v1.19.31`）。
2. **关闭 DNS 覆写**：在 OpenClash「覆写设置 → DNS 设置」中，不要勾选“自定义上游 DNS 服务器”和“NameServer-Policy”等会覆盖配置 DNS 的选项；运行模式选 **Fake-IP（增强）模式**。
3. **接管与绕过大陆 IP**：`mixed-port`、`external-controller`、`secret`、`external-ui` 与 `tun` 会由 OpenClash 自动接管；绕过大陆 IP 建议以 OpenClash 自身的开关统一管理，避免重复。
4. **首次拉取规则集**：`rule-providers` 指向 GitHub；如软路由直连较慢或失败，可在「插件设置 → 常规设置」中开启 **GitHub 地址修改（镜像加速）**。
5. **安全提醒**：配置中 `secret` 与 `authentication` 均留空，请确保路由器不要将 `7890` / `9090` 端口暴露到公网。

---

## 注意事项与进阶优化

- **DNS 性能**：本配置 DNS 分流规则较细；若部署在软路由等常驻设备上，可配合本地 DNS 服务开启乐观缓存以进一步降低延迟。
- **绕过大陆 IP 与 Google Play 更新**：`tun.route-exclude-address-set: [cn_ip]` 开启了绕过大陆 IP，可能导致 Google Play 商店无法更新。如需解决，可二选一：
  1. 在 `dns.nameserver-policy` 中将 `"+.googleapis.cn"` 和 `"+.xn--ngstr-lra8j.com"` 指定走国外 DNS，并在 `rules` 中添加走代理规则；
  2. 注释或删除 `tun.route-exclude-address-set`。
- **TUN 协议栈（`mips` vs `mixed`）**：`config-clashx.yaml` 默认使用自研纯 Go 协议栈 `mips`（需 Mihomo 内核 `> v1.19.31`，例如本机 ClashX Meta `v1.4.48` 内置内核 `v1.19.34`；仅在开启 TUN / 增强模式时生效）。若用于旧内核或遇到个别应用断流/兼容性异常，将 `tun.stack` 改回 `mixed` 即可。
