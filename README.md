# sr-rules

每日构建 [Shadowrocket](https://github.com/ShadowrocketADC/shadowrocket) 可用规则，供移动端使用（去广告 + 国内外划分）。

参照 [`wx2020/smartdns-rules`](https://github.com/wx2020/smartdns-rules) 的代码架构（`sources.json` + `convert.py` + 每日 workflow + data 分支 + Release），但**数据源与产物不同**：

- 输入：`smartdns-rules` 每日产出的 `.lst`（ads / cn / not-cn）+ `flyzstu/sing-box-rules` 的 `geosite-gfw.json`
- 输出：`sr-rules.conf`（Shadowrocket 规则）+ 各 `.lst` + sha256 + `manifest.json`，发布到 GitHub 的 `data` 分支与每日 Release
- 发布账户：`lcuwx2016`（仓库 https://github.com/lcuwx2016/sr-rules ，public）

## 四个 job（sources.json）

| job | 输入源 | 产物用途 |
|---|---|---|
| `geosite-category-ads-all` | `wx2020/smartdns-rules@data/geosite-category-ads-all.lst` | 广告 REJECT |
| `cn` | `wx2020/smartdns-rules@data/cn.lst` | 国内域名 DIRECT |
| `not-cn` | `wx2020/smartdns-rules@data/not-cn.lst` | 归档 + not-cn 域名 PROXY（排在 CN 之后） |
| `geosite-gfw` | `flyzstu/sing-box-rules@rule-set-geosite/geosite-gfw.json` | GFW 域名 PROXY |

`ads-custom.lst` 是自定义广告域名清单（395 行），静态纳入仓库，构建时前置叠加在广告段最前。其中 196 行来自上游文件，另 196 行是 sr 侧补充（微信广告域名 `wxsmw.wxs.qq.com` + 头条 byteimg 广告图正则 `^p[0-9]+-` 展开为 `p1~p99` 的具体域名——Shadowrocket 无 `DOMAIN-REGEX` 规则类型，只能展开）。

另有一组 **IP+端口降级规则**存于 `ads-ip-reject.lst`（8 个硬编码 DNS/广告 IP）。上游原规则是 `ip_cidr + port [80,443/8091]` 组合拦截，Shadowrocket 单维度规则无法表达，故降级为全端口 `IP-CIDR,...,REJECT`，在广告段之后、内网直连段之前输出。这些 IP 本就是硬编码 DNS/广告 IP，全拦符合意图；sr 的 `dns-server` 走 DoH，不受影响。纯端口规则（8091）无法表达，已丢弃。

## sr-rules.conf 段序

0. **Tailscale 策略（`TAILSCALE`）** —— 位于 `[Rule]` 最顶部、早于所有 `IP-CIDR DIRECT` 与 `ts.net PROXY`：
   - `IP-CIDR,100.64.0.0/10,TAILSCALE,no-resolve`
   - `DOMAIN-SUFFIX,ts.net,TAILSCALE`（避免被 not-cn 段判成 `PROXY`）
   - `IP-CIDR6,fd7a:115c:a1e0::/48,TAILSCALE,no-resolve`
   - 可选：`--tailscale-route <CIDR>` / 环境变量 `SR_TAILSCALE_ROUTES` 指定的远端宣告子网，按 IPv4/IPv6 输出为 `IP-CIDR`/`IP-CIDR6,<cidr>,TAILSCALE,no-resolve`，同样早于通用 DIRECT 规则。默认不输出任何自定义子网。
1. 广告 REJECT（`ads-custom` 前置 + `geosite-category-ads-all`）
2. 内网/特殊直连（`IP-CIDR DIRECT` + 特殊 IPv6 `IP-CIDR6 DIRECT,no-resolve`：`::1/128`、`fc00::/7`、`fe80::/10`、`ff00::/8`）
3. GFW 域名 PROXY —— **先于国内段**，匹配上游 `geosite-gfw` 早于 `geoip-cn` 的顺序
4. 国内域名 DIRECT —— 含 Apple 根域整体直连（对齐上游 geosite-apple）；同样做遮蔽去重（删被前置宽 DIRECT 覆盖的 69 条窄域名，如被 `itunes.apple.com` 遮蔽的 `play.itunes.apple.com`、被裸 `cn` 遮蔽的 `hospital.pku.edu.cn`）；另外**过滤掉所有 `*.cn` 独立条目**（裸 `cn` 已覆盖整个 .cn 域，`ai.zhaomi.cn`/`app.moegirl.org.cn` 等冗余条目删除后仍命中 `cn,DIRECT`，结果不变）；随后是**中国 IPv6 直连覆盖段**（构建期从 Loyalsoldier/geoip 双栈 CN 列表展开全部 `IP-CIDR6,<cidr>,DIRECT,no-resolve`）；最后 `GEOIP,CN,DIRECT`（**不带 `no-resolve`**：保留对「未收录国内域名」的 GEOIP 兜底）
5. not-cn 域名 PROXY —— 排在**国内段之后**：更窄的 DIRECT 先命中，避免 `apple.com` 这类根域宽规则抢走 `www.apple.com` 等子域；与 cn 重叠的 156 个域名及 Apple 根域已剔除；再做**遮蔽去重**——凡窄域名的真后缀已在前面输出为 PROXY（gfw 段或更早的 not-cn 条目）即跳过（如 `amp.akamaized.net` 被 `akamaized.net` 遮蔽），这类窄域名永远命中不到，删掉不改变结果（本次去掉 570 条）
6. `FINAL,PROXY`

`[General]` 设 `ipv6 = true`、`prefer-ipv6 = false`：前者启用 IPv6/AAAA 解析，后者仅表示不优先 IPv6、**不关闭 IPv6**。由于 GeoIP2-CN 库通常只含 IPv4，仅靠 `GEOIP,CN,DIRECT` 会漏放中国 IPv6，因此构建期拉取双栈 CN 列表（`https://raw.githubusercontent.com/Loyalsoldier/geoip/release/surge/cn.txt`）并把其中 `IP-CIDR6` 展开内嵌到产物中（`IP-CIDR6,<cidr>,DIRECT,no-resolve`），运行期对第三方规则集无外网依赖；数量低于守卫阈值（500）即中止构建。境外域名由 not-cn 段显式 PROXY，不靠全局关闭 IPv6。

`bypass-tun`（Shadowrocket 手册现行键名 `tun-excluded-routes`，两键名含义相同）**不再排除 `100.64.0.0/10` 与 RFC1918 私网**，确保 tailnet 地址及 Tailscale 远端宣告的私网子网留在 TUN 内、由顶部 `TAILSCALE` 规则处理（否则会被排除出隧道而无法访问）。通用内网 DIRECT 规则仍在 Tailscale 规则之后保留。

### Tailscale 使用说明（配置侧限制）

- Shadowrocket 2.2.89+ 内置 Tailscale。`--accept-routes` 的等价开关位于 App 的 **设置 → Tailscale → 使用 Tailscale 子网**，**不在 `.conf` 配置文件里**；管理员后台还需批准 subnet router 宣告的路由。
- 远端宣告子网无法在生成期预知，默认不硬编码；需要用 `--tailscale-route 192.168.50.0/24 --tailscale-route fd7a:.../64`（可重复或逗号分隔）或环境变量 `SR_TAILSCALE_ROUTES` 显式传入，非法 CIDR 会以非零退出码报错。
- 若本地 Wi‑Fi 网段与 tailnet 宣告路由同网段，属路由冲突（需在 UI/网络侧规避）；必要时在 App「设置 → 隧道」开启「包含所有网络」再开「包含本地网络」。

`dns-server` 用国内 DoH，仅服务「直连域名建连 + 代理节点域名」的本地解析；域名类规则按字符串匹配不经 DNS，落到 GEOIP 的域名才触发本地解析。

无法用 Shadowrocket 语法表达的系统层行为（按源 IP 绕 TUN、端口协议直连、fake-ip、cf_alias ip-alias、DoT 经代理等）在 conf 头部逐条注明。

## 守卫

与上游同款：`count < min_lines` 或 `count < 上次 count * ratio_guard(0.5)` 即中止，不发布残缺数据。上次计数从 `data` 分支的 `manifest.json` 读取。

## 获取

- 滚动分支：`https://raw.githubusercontent.com/lcuwx2016/sr-rules/data/sr-rules.conf`
- 每日 Release：`https://github.com/lcuwx2016/sr-rules/releases`

## 本地构建

```sh
python3 convert.py --out-dir dist --sources sources.json
# 传 Tailscale 远端宣告子网（可重复或逗号分隔）
python3 convert.py --out-dir dist --sources sources.json \
  --tailscale-route 192.168.50.0/24,fd7a:115c:a1e0:ab12::/64
# 或环境变量
SR_TAILSCALE_ROUTES=192.168.50.0/24 python3 convert.py --out-dir dist --sources sources.json
```

纯标准库，无第三方依赖。构建产物在 `dist/`（已 gitignore）。

## 来源与许可

数据来自 `wx2020/smartdns-rules`（其上游 `flyzstu/sing-box-rules` / `v2fly/domain-list-community`）与 `flyzstu/sing-box-rules`，遵循各自上游许可。
