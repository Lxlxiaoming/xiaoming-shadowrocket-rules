# 小明的 Shadowrocket 分流配置

[主配置直链](https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/main/shadowrocket.conf) · [查看规则](./shadowrocket.conf) · [回到上一版](https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/9198405f88ea552c9f30025c018773581f70bbad/shadowrocket.conf)

## 更新和使用

1. 已有本仓库的远程配置，在「配置」中点 `shadowrocket.conf` →「更新配置」→「使用配置」。本地改动会被覆盖，改过配置请先备份。
2. 首次使用，点「配置 → ＋」，粘贴下面的主配置链接，下载后选「使用配置」。在首页选择一个可用节点，将「全局路由」设为「配置」，重新连接。
3. 在首页下拉查看代理分组。已有分组可能保留上次的选择，想用自动策略时，请检查「🌍 海外服务」是否选中「⚡ 自动测速」。

```text
https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/main/shadowrocket.conf
```

主配置内置 APNs 推送规则。请停用重复的 APNs 模块，以免覆盖分组选择。此仓库不提供节点、订阅凭据、脚本或解密证书。

## 流量走哪条线路

| 服务 | 初始选择 | 使用说明 |
| --- | --- | --- |
| 抖音、快手、B站、斗鱼、虎牙的主要直播域名 | 固定直连 | 直播和点播共用的域名也直连 |
| 国内银行、支付、中国华能 | 固定直连 | 优先于广告拦截，切换「国内日常」不会改变这些规则 |
| 📺 国内影音、🏠 国内日常、🎮 游戏 | DIRECT | 分别切换。国内域名库与中国 IP 使用「国内日常」 |
| 🤖 ChatGPT、🧠 Claude、✨ Gemini | PROXY | 三个分组可分别选择，Gemini 优先于 Google 通用规则 |
| 🎵 TikTok、🎬 Netflix | PROXY | 分开选择，抖音直播直连不受影响 |
| 🎞️ 海外影音 | 🛟 故障切换 | 覆盖 Disney+、Max、Prime Video、Spotify 的主要域名 |
| 🌍 海外服务 | ⚡ 自动测速 | Telegram、X、Google、YouTube 及其余未匹配流量 |
| 🍎 App Store、☁️ iCloud | DIRECT | 商店下载和云同步可以分别切换，Apple 账户认证归 iCloud |
| 🔔 苹果推送 | PROXY | 只调整系统推送的出口 |
| 🛡️ 广告拦截 | REJECT | 使用本地广告规则和 anti-AD 域名集 |

**PROXY 使用首页选中的节点。** 需要稳定出口的服务可保持 PROXY。独立分组分别选择策略，云服务的共享登录页或第三方资源仍可能命中其他组。配置更新使用的 `raw.githubusercontent.com` 固定走首页节点。

## 自动测速与故障切换

- **⚡ 自动测速** 使用 `url-test`，测试间隔设为 600 秒，超时 5 秒，切换公差 100 毫秒。它比较访问测试地址的延迟，不能判断视频带宽或账号可用性。
- **🛟 故障切换** 使用 `fallback`，测试间隔设为 300 秒，超时 5 秒。按最近的可用性结果选择候选节点。想让某个服务优先保留可用线路，把该服务分组切到「🛟 故障切换」。
- 两组会从本机已有节点中按名称筛选，排除常见流量、到期和公告条目。若有多个订阅，可能跨订阅或地区切换。请只保留可信候选，至少两个可用节点才能相互接替。分组为空时，可先切回 PROXY，再在分组里核对节点与筛选条件。
- 自动测试由分组使用情况和客户端调度触发。连接失败到下一次测试之间可能有延迟。若希望连接连续失败也触发切换，可在「首页 → 全局路由」中开启「启用回退」。此开关由客户端控制，可能改变当前节点。

## 银行、支付与中国华能

金融规则包括农行、工行、中行、建行、交行、邮储、招行、浦发、中信、民生等银行的常用域名，以及银联、云闪付、支付宝和微信支付的主要接口。中国华能的 `chng.com.cn` 及其子域名固定直连。分流按请求目标匹配，不能覆盖每个 App 的所有第三方接口，也不能赋予内网访问权限。

## 广告与 DNS

- **广告** 使用 [anti-AD 域名集](https://github.com/privacy-protection-tools/anti-AD) 拦截广告和部分跟踪请求，无需 HTTPS 解密。与正文、视频共用主机的广告可能仍然显示。如果某个页面异常，先在「数据 → 代理」检查是否命中「🛡️ 广告拦截」。可暂时选 DIRECT 或 PROXY 排查，测试后恢复 REJECT。
- **DNS** 直连域名和代理节点地址优先用阿里公共 DNS 的 HTTPS 接口。代理域名通常交由节点解析。需要额外判断 IP 归属时，配置使用经首页节点转发的 Cloudflare 加密 DNS，备用为经代理转发的 Google 加密 DNS。显式接管 8 个常见公共 DNS 地址的 53 端口请求，未配置系统明文 DNS 回退。
- **验证** 在「数据 → 代理」查看请求策略，在 DNS 日志核对解析。直连查询可能显示国内解析器。应用自带加密 DNS、系统例外和其他隧道可能另行处理请求，无法保证零泄漏。若首页节点失效，请先换一个可用节点，避免影响配置更新或经该节点转发的 DNS 查询。

## 手机分流，连热点的设备直连

1. iPhone 开启系统「个人热点」。在 Shadowrocket 的「设置 → 代理 → 代理共享」关闭「启用共享」。手机全局路由保持「配置」。
2. 连入设备在这个热点的 Wi-Fi 设置里关闭代理。要完全直连，还需确认该设备自身没有启用 VPN、代理软件或浏览器代理。
3. 在连入设备上用同一个 [出口查询页](https://www.cloudflare.com/cdn-cgi/trace) 对照手机连接和断开节点时的网络运营商或出口地区。正常情况下连入设备仍使用蜂窝运营商，具体 IP 可能变化。可以用 [IPinfo](https://ipinfo.io/) 核对运营商。

「代理共享」是应用开关，下载配置不会替你关闭它。`IP-CIDR` 只匹配目标地址，局域网规则不能指定其他设备访问互联网的出口。[Apple 个人热点说明](https://support.apple.com/zh-cn/111785) · [Shadowrocket 代理共享说明](https://github.com/LOWERTOP/Shadowrocket#代理共享)

## Telegram 和 X 的锁屏通知

1. 在 iOS「设置 → 通知」分别允许 Telegram 和 X 通知，开启锁定屏幕提醒。如使用定时推送摘要，选「立即推送」。检查专注模式、Telegram「通知和声音」、聊天静音和 X「通知 → 偏好设置 → 推送通知」。
2. 「🔔 苹果推送」默认走首页节点，确认所选节点可用，且两个 App 可以正常刷新。「🌍 海外服务」可保持自动测速，排查时可暂时改用同一首页节点。若蜂窝网络下收不到通知，可在 Shadowrocket「设置 → 隧道」尝试开启「包括所有网络」和「包括 APNs」，保持「包括本地网络」关闭。记录原来的开关状态，重新连接后再测。全局路由仍选「配置」。
3. 打开两个 App 后回到桌面并锁屏，分别用 Wi-Fi 和蜂窝网络测试一条未静音的新消息。若其他 App 的通知也变慢，先将「🔔 苹果推送」切为 DIRECT 并重连，必要时还原隧道开关。此操作保留 Telegram 和 X 的应用代理。

APNs 是系统推送服务，规则不能按 App 区分通知。只处理进入 Shadowrocket 的连接，节点中断也可能影响其他 App。规则匹配推送域名和 Apple 公布的 5 段 IPv4、4 段 IPv6，使用 `no-resolve` 避免额外查询。同一网段的其他纯 IP 连接也可能匹配。不要对推送连接启用 HTTPS 解密。

[Apple 推送网络要求](https://support.apple.com/zh-cn/102266) · [iPhone 通知设置](https://support.apple.com/zh-cn/guide/iphone/iph7c3d96bab/ios) · [Shadowrocket 隧道设置](https://github.com/LOWERTOP/Shadowrocket#隧道)

### 仅使用其他主配置时

在「配置 → 模块 → ＋」中下载并启用 [独立 APNs 模块](https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/main/APNs.module)。它使用首页节点。模块优先于主配置，若同时启用会覆盖上面苹果推送分组的选择。切换回来时请停用此模块。

```text
https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/main/APNs.module
```

## 直播仍卡顿时

在「数据 → 代理」短时启用日志，重新打开直播间，查找播放请求的实际策略。例如抖音的 `pull-hls-f11.douyinliving.com` 应命中 DIRECT。检查后可关闭日志。如果已经直连，先对比 Wi-Fi 和蜂窝网络，暂停热点设备上的大流量下载，确认是否存在带宽竞争。分流无法消除信号波动或直播源拥塞。

## 规则来源

- [Shadowrocket 社区手册](https://github.com/LOWERTOP/Shadowrocket#代理分组类型) 和 [策略组配置示例](https://github.com/LOWERTOP/Shadowrocket/blob/main/lazy_group.conf)
- [Apple 服务域名](https://support.apple.com/zh-cn/101555) 和 [OpenAI 联网说明](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)
- [blackmatrix7 的 Shadowrocket 规则集](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket) 提供国内域名、X、Telegram、Google、YouTube 和游戏规则。部分服务域名参考 [domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data) 和 [SynlenceRule](https://github.com/SynlenceLab/SynlenceRule/tree/main/Rules/Shadowrocket)。
