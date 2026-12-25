# 小明的 Shadowrocket 分流配置

[主配置直链](https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/main/shadowrocket.conf) · [查看规则](./shadowrocket.conf) · [上一个版本](https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/637a313294af940daf1199854a94bf8e39c30838/shadowrocket.conf)

## 在 iPhone 上使用

- 已经通过上面的主配置直链订阅过，在「配置」点 `shadowrocket.conf` →「更新配置」→「使用配置」。更新会覆盖本地改动，改过的配置可先备份。
- 首次使用，在「配置」点右上角 ＋，粘贴下面的链接，下载后选「使用配置」。回到首页，把「全局路由」设为「配置」，选好节点并重新连接。

```text
https://raw.githubusercontent.com/Lxlxiaoming/xiaoming-shadowrocket-rules/main/shadowrocket.conf
```

主配置已包含苹果推送规则，无需另装模块。没有附带节点、脚本或解密证书。

| 流量 | 默认出口 | 调整方式 |
| --- | --- | --- |
| 抖音、快手、哔哩哔哩、斗鱼、虎牙的已列直播域名 | 直连 | 优先于影音分组和远程规则集，共用这些域名的点播也走直连 |
| 其他已列影音、国内日常、游戏 | 直连 | 分别在「📺 国内影音」「🏠 国内日常」「🎮 游戏」调整 |
| Telegram、X、YouTube、Google 和未匹配流量 | 代理 | 「🌍 海外服务」 |
| 苹果系统推送 APNs | 代理 | 「🔔 苹果推送」可独立切回 DIRECT |
| 两个指定广告主机 | 拒绝 | 「🛡️ 轻量拦截」 |

## 手机分流，连热点的设备直连

1. iPhone 开启系统「个人热点」。在 Shadowrocket 的「设置 → 代理 → 代理共享」关闭「启用共享」。手机全局路由保持「配置」。
2. 连入设备在这个热点的 Wi-Fi 设置里关闭代理。要完全直连，还需确认该设备自身没有启用 VPN、代理软件或浏览器代理。
3. 在连入设备上用同一个 [出口查询页](https://www.cloudflare.com/cdn-cgi/trace) 对照手机连接和断开节点时的网络运营商或出口地区。正常情况下连入设备仍使用蜂窝运营商，具体 IP 可能变化。可以用 [IPinfo](https://ipinfo.io/) 核对运营商。

「代理共享」是应用开关，下载配置不会替你关闭它。`IP-CIDR` 只匹配目标地址，局域网规则不能指定其他设备访问互联网的出口。[Apple 个人热点说明](https://support.apple.com/zh-cn/111785) · [Shadowrocket 代理共享说明](https://github.com/LOWERTOP/Shadowrocket#代理共享)

## Telegram 和 X 的锁屏通知

1. 在 iOS「设置 → 通知」分别允许 Telegram 和 X 通知，开启锁定屏幕提醒。如使用定时推送摘要，选「立即推送」。检查专注模式、Telegram「通知和声音」、聊天静音和 X「通知 → 偏好设置 → 推送通知」。
2. 保持「🌍 海外服务」和「🔔 苹果推送」为 PROXY。选择稳定节点，确认两个 App 可以正常刷新。若蜂窝网络下收不到通知，可在 Shadowrocket「设置 → 隧道」尝试开启「包括所有网络」和「包括 APNs」，保持「包括本地网络」关闭。记录原来的开关状态，重新连接后再测。全局路由仍选「配置」。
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

域名参考 [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community/tree/master/data)，沿用 [blackmatrix7 的 Shadowrocket 规则集](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Shadowrocket)。
