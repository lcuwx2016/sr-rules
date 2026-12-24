# sr-rules 项目记忆

## 定位

每日构建 Shadowrocket 规则，供移动端使用（去广告 + 国内外划分）。**GitHub 公开仓 `github.com/lcuwx2016/sr-rules`**（账户 lcuwx2016；main 源码，data 产物分支），工作区 `~/workspaces/sr-rules`。2026-11-20 立项。

同日用户要求从 Gitea 私库 `git.wx2020.cn/wx2020/sr-rules` 迁到 GitHub：workflow 从 `.gitea/workflows/` 改为 `.github/workflows/`，`prev_manifest_url` 改 GitHub raw。
**2026-12-24 核实并清理**：Gitea 旧仓当时仍保留 `.gitea/workflows/daily.yml`、Gitea Actions 每天 03:30 照常构建发布旧代码（停在 11-20 `52d2195`，不含 IPv6/Tailscale），且为 **public**、描述含内网代号「GW」。经用户确认已用 Gitea API `DELETE /repos/wx2020/sr-rules` 彻底删除（API 404、`git ls-remote` 失败）。此后**唯一仓库为 GitHub `lcuwx2016/sr-rules`**。

## 架构（参照 wx2020/smartdns-rules，但源与产物不同）

- `sources.json`：4 个 job + `min_lines` + `ratio_guard=0.5` + `prev_manifest_url`（指向 GitHub data 分支 manifest，public 可裸读）。
- `convert.py`：纯标准库；`.lst` 源直接读行，`ruleset-json` 源解析 sing-box rule-set 的 `domain`/`domain_suffix`；归一化（复用上游 ALLOWED/BAD_CHARS）、去重排序；输出 `<name>.lst` + `.sha256` + `manifest.json` + `sr-rules.conf`。
- `ads-custom.lst`：自定义广告域名清单，上游文件 196 行 + sr 侧补充 196 行（微信 `wxsmw.wxs.qq.com` + 头条 byteimg 正则 `^p[0-9]+-` 展开 `p1~p99`），共 395 行；静态入库，构建时归一化后前置叠加广告段。
- `ads-ip-reject.lst`：上游三条 IP+端口手写规则的降级清单（8 个硬编码 DNS/广告 IP），因 Shadowrocket 无法表达 `ip_cidr + port` 组合，降为全端口 `IP-CIDR,...,REJECT`；`convert.py --ip-reject` 读入，输出在广告段之后、内网直连之前。纯端口 8091 规则丢弃。
- `.github/workflows/daily.yml`：cron `30 19 * * *`（UTC，比上游 smartdns-rules 的 19:20 晚 10 分钟）→ checkout → setup-python 3.12 → convert → `peaceiris/actions-gh-pages@v4` 发布到 data 分支（force_orphan）→ `softprops/action-gh-release@v2` 建 Release 上传 11 个资产（沿用上游同款 action）。

## 关键设计

- **GFW 段排在 CN 段之前**：匹配上游 `geosite-gfw` 早于 `geoip-cn` 的顺序，套 CF 但命中 gfw 的域名（如 `*.pages.dev`）仍走代理。
- **ipv6=true + not-cn 参与生成（2026-11-20 用户纠正后定案）**：早先 `ipv6=false` 是错误推导（用户从未要求全局关 IPv6，且与上游「IPv6 开、仅抑制境外 AAAA」语义相反——会误关国内域名 IPv6）。现改为 `ipv6=true` 保留国内 IPv6 直连；not-cn.lst 参与规则生成，写成 `DOMAIN-SUFFIX,...,PROXY`，**排在 CN 段之后**（更窄的 DIRECT 先命中）。剔除与 cn 重叠的 156 个域名 + Apple 根域，避免误伤。
- **Apple 根域整体直连（2026-11-20）**：上游 sing-box 用 DNS 规则 `geosite-apple → dns_local` + route.rules `geosite-apple → direct` 让 apple 全家直连（但其 DNS 模块在该机未监听端口、链路实为 dnsmasq→smartdns，apple 直连真正靠 cn.lst 国内解析 + geoip-cn + sniff）。sr 对齐做法：`APPLE_DIRECT_ROOTS`（apple.com/icloud.com/mzstatic.com/itunes.com/me.com/aaplimg.com/apple-dns.net/apple-mapkit.com/apple-cloudkit.com）显式写 DIRECT，并从 not-cn 段剔除。段序对调后 apple 子域（www/itunes/music/a1.mzstatic）也各自命中 cn 的 DIRECT，不再被根域 PROXY 抢走。`DOMAIN-SUFFIX` 是后缀匹配（含裸域本身+所有子域），「更窄的写更前」是 Shadowrocket 官方原则。
- **GEOIP,CN,DIRECT 不加 no-resolve（稳妥方案）**：加 no-resolve 会失去对「未收录国内域名」的 GEOIP 捞回兜底，使其掉进 FINAL 走代理；境外漏网域名由上一段的 not-cn 显式 PROXY 解决，误判风险可控。`dns-server` 在国外分流阶段不参与（域名类规则不经 DNS，仅 GEOIP 需要本地解析），不会走运营商 DNS。
- **CF anycast 直连段按用户要求不生成**。
- **gfw 段保留且不与 not-cn 合并（2026-11-20）**：gfw 段（4434）有 111 个不在 not-cn 的独有域名（如 api.steampowered.com）+ 36 个 gfw∩cn 冲突域名（富途系列，靠 gfw 段压过 cn 直连，对齐上游 gfw 早于 cn 的设计），故不能删；但 not-cn 段与 gfw 重复的 4287 条已去重（gfw 在前已命中，去重后两段 PROXY 并集恒 27339、first-match 不变）。当前 gfw 4434 / not-cn 22335 条。
- **not-cn 遮蔽去重（2026-11-20）**：DOMAIN-SUFFIX 是后缀匹配，not-cn 段内若窄域名的真后缀已在前面输出为 PROXY（gfw 段或更早 not-cn 条目），该窄域名永远命中不到。convert.py 按 first-match 顺序维护 `proxy_emitted` 集合并跳过这类窄域名（如 `amp.akamaized.net` 被 `akamaized.net` 遮蔽）。本次去掉 570 条，被删者 0 例外均可由前置 PROXY 后缀解释，段内剩余遮蔽=0，first-match 结果不变。
- **cn 遮蔽去重（2026-11-20）**：同法用于 cn 段，`direct_emitted` 集合跳过被前置 DIRECT 宽域遮蔽的窄域名，本次去掉 69 条（59 条被 itunes.apple.com/aliyun.com 等正常宽域遮蔽，10 条被裸 `cn` 遮蔽如 hospital.pku.edu.cn），0 例外、段内遮蔽=0、无重复。注：cn.lst 里 `*.cn` 域名仅 12 条（主体是 .com），裸 `cn` 在第 22767 位。
- **过滤 `*.cn` 独立条目（2026-11-20）**：cn 段生成时直接跳过所有以 `.cn` 结尾的域名（裸 `cn` 已覆盖整个 .cn 域）。实际只删 2 条（`ai.zhaomi.cn`/`app.moegirl.org.cn`，之前排在裸 cn 前保留独立条目），删后仍命中 `cn,DIRECT`，first-match 结果不变。其余 10 条 `*.cn` 早被遮蔽去重删除。
- 跨策略重复（域名既在广告 REJECT 又在 GFW PROXY / CN DIRECT）是按 first-match 优先级命中的预期设计。

## GitHub Actions 要点

- workflow 放 `.github/workflows/`；`permissions: contents: write` 才能推 data 分支。
- `actions/setup-python@v5` 用 `"3.12"`（ubuntu-latest 已切 26.04，3.8 缓存被移除会失败）。
- tag 用 `data-YYYYMMDD`（重名时加时分秒后缀），Release 用 `softprops/action-gh-release@v2`，避免手工 curl。
- 凭据：GitHub OAuth token 在 `~/.config/openchamber/github-auth.json` 的 `credentials[]`（`lcuwx2016` = `github.com#31233561`），用 curl API 建仓/触发 dispatch；本地 push 用 token 经 HTTPS（gh 当前登录的是 wx2020，不能直接用于 lcuwx2016）。
- **公开仓不写设备/部署代号**：所有入库文件（含产物 conf 头部）禁用「GW」等内网设备名，统一用「上游分流体系 / 上游规则」——2026-11-20 用户明确要求。

## 已验证（2026-11-20）

- 本地 `convert.py` 构建通过：4 job 计数 ads 200374 / cn 110199 / not-cn 27357 / gfw 4434，`sr-rules.conf` 315233 行，语法自检 0 error（FINAL 唯一末条、段序 gfw@200568 < cn@205002）。
- Gitea 时期（迁移前）Actions 手动触发跑通：data 分支 11 个产物、Release 11 个资产；期间修掉两个坑（产物落根目录需先移 dist、Release 资产不能再用 dist/*）。
- GitHub 侧（2026-11-20）：`github.com/lcuwx2016/sr-rules`（public）；按用户要求清除旧历史（wx2020 身份的提交、旧 data 分支/Release/tag 全删），现为 lcuwx2016 身份单提交 `c0a8f8f`。重新触发的 GitHub Actions（run `44697735387`）**success**：data 分支 12 个文件（11 产物 + `.nojekyll`）、Release `data-20261120` 11 个资产，manifest 四 job 计数与本地一致；产物 conf 头部已无 `openwrt-gw` 字样。

## Shadowrocket 专项调查（2026-12-24，只读未改 convert.py）

- **国内 IPv6 放行**：`[General] ipv6 = true` 只是启用 IPv6/AAAA（`prefer-ipv6 = false` 仅表示优先 IPv4，不关闭 IPv6）；它不是分流规则，且当前配置没有任何 `IP-CIDR6` 国内规则，只靠 `GEOIP,CN,DIRECT` 兜底。社区实测/维护配置（v2ex t/842881；PeterLooper/rules-config README 明确「启用 IPv6 不等于已覆盖中国 IPv6 网段」，GeoIP2-CN 库仅 IPv4）表明国内 IPv6 地址可能落不到 `GEOIP,CN` → 命中 `FINAL,PROXY`。放行方式：保留 `ipv6=true`，在 `GEOIP,CN,DIRECT` 前加双栈 CN 规则（如 `RULE-SET,https://raw.githubusercontent.com/Loyalsoldier/geoip/release/surge/cn.txt,DIRECT`，当前含 1293 条 `IP-CIDR6`，或本地展开 `IP-CIDR6,<cn v6 cidr>,DIRECT,no-resolve`）；另可补 `::1/128、fc00::/7、fe80::/10、ff00::/8` DIRECT。`prefer-ipv6=true` 才是全局 IPv6 优先，非放行必需。
- **Tailscale `--accept-routes`**：Shadowrocket 2.2.89+ 内置 Tailscale；其等价开关是 App 的 **设置 → Tailscale → 使用 Tailscale 子网**（对应 Tailscale use-tailscale-subnets/accept-routes），**不在 `.conf` 配置文件里**（手册把 Tailscale 各项列在「设置页面」，`.conf` 只有规则策略 `TAILSCALE`；issue #28 也确认「与配置文件本身关系不大」）。管理员后台还需批准 subnet router 宣告的路由。
- **`.conf` 侧要配合（当前 sr-rules 有 4 处冲突）**：① `DIRECT_CIDRS` 顶部含 `192.168.0.0/16/10.0.0.0/8/100.64.0.0/10` 等，先于任何 Tailscale 规则把 tailnet IP/远端私网判 DIRECT；② `BYPASS_TUN`（输出的 `bypass-tun`，手册现行键名 `tun-excluded-routes`）含 `100.64.0.0/10` 与 RFC1918 私网，手册明确警告 `tun-excluded-routes` 含 `100.64.0.0/10` 会影响 Tailscale（issue #20 实测），远端宣告私网若被 exclude 也进不了内置 Tailscale；③ not-cn 含 `ts.net`，当前产物生成 `DOMAIN-SUFFIX,ts.net,PROXY`，会把 MagicDNS 域名送代理；④ 无 `TAILSCALE` 策略规则。修法应为：宣传子网/`100.64.0.0/10`/`ts.net` 在 generic DIRECT 之前写 `IP-CIDR,<subnet>,TAILSCALE,no-resolve`/`DOMAIN-SUFFIX,ts.net,TAILSCALE`（模块规则优先于配置文件），并从 `bypass-tun` 移除 `100.64.0.0/10` 与目标私网；UI 侧必要时在 设置 → 隧道 开启「包含所有网络」再开「包含本地网络」。已知限制：本地 Wi‑Fi 网段与 tailnet 宣告路由同网段时会路由冲突（issue #28，非配置可解）。

## Shadowrocket 专项实施（2026-12-24）

按上方调查结论落地，未改动无关规则/去重逻辑/既有数据源：
- **国内 IPv6**：`convert.py` 构建期拉取 `Loyalsoldier/geoip` 双栈 CN 列表（`release/surge/cn.txt`），仅展开 `IP-CIDR6`（本次 1293 条）为 `IP-CIDR6,<cidr>,DIRECT,no-resolve` 内嵌到 `GEOIP,CN,DIRECT` 之前，运行期不依赖第三方 RULE-SET；数量 < 500 即 `[guard] cn-ipv6 ... abort`，拉取失败按既有源失败行为退出。另新增特殊 IPv6 直连 `::1/128`、`fc00::/7`、`fe80::/10`、`ff00::/8`。`[General]` 保持 `ipv6 = true` 并显式 `prefer-ipv6 = false`。
- **Tailscale**：`[Rule]` 顶部（任何 IP-CIDR DIRECT 与 ts.net PROXY 之前）固定输出 `IP-CIDR,100.64.0.0/10,TAILSCALE,no-resolve`、`DOMAIN-SUFFIX,ts.net,TAILSCALE`、`IP-CIDR6,fd7a:115c:a1e0::/48,TAILSCALE,no-resolve`；not-cn 段仍生成 `DOMAIN-SUFFIX,ts.net,PROXY` 但被顶部规则先命中，first-match 为 TAILSCALE。新增 `--tailscale-route`（可重复/逗号分隔，支持 IPv4/IPv6 CIDR）与 `SR_TAILSCALE_ROUTES` 环境变量，输出 `IP-CIDR`/`IP-CIDR6,...,TAILSCALE,no-resolve` 在通用 DIRECT 之前；非法 CIDR 以非零退出并报 `[tailscale-route] invalid Tailscale route CIDR`。
- **TUN 排除**：`BYPASS_TUN`（`bypass-tun`，手册现行键名 `tun-excluded-routes`）移除 `100.64.0.0/10` 与 RFC1918（`10/8`、`172.16/12`、`192.168/16`），保证 tailnet 与远端宣告私网留在 TUN 内交给 TAILSCALE 规则；`DIRECT_CIDRS` 移除 `100.64.0.0/10`，通用 RFC1918 DIRECT 保留在 TAILSCALE 规则之后。
- **文档/工作流**：README 更正 `ipv6=false` 旧文案并补段序、Tailscale UI 开关不在 `.conf`、CLI/环境变量与限制；`daily.yml` Release 文案同步更新并去掉内网代号；`.gitignore` 加 `.tmp/`。
- **验证（2026-12-24 本地构建）**：manifest jobs 217932/108118/26750/4474、cn_ipv6=1293、conf 354588 行；TAILSCALE 位于 30–32 行、首条 `IP-CIDR,...,DIRECT` 在 218359 行、首条 `ts.net PROXY` 在 351525 行；CN IPv6 DIRECT 段紧邻 `GEOIP,CN,DIRECT`（332271 行）之前；`bypass-tun` 无 `100.64.0.0/10`/RFC1918；自定义路由/环境变量/非法 CIDR 与 `py_compile` 均通过。
