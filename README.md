# CF优选扫描

个人自用安卓 App：在自己手机网络里全量筛选 Cloudflare IP，找出对本线路最快的优选 IP 名单，用于更新 CF Pages VLESS 节点的优选 IP。

## 原理

- 内置 Cloudflare 官方 IPv4 段 15 个（来源 https://www.cloudflare.com/ips-v4，2026-12-24 核对）
- 每个 /24 网段随机抽 1 个 IP，共约 5956 个候选
- 第一轮：100 并发 TCP 连接 443 测延迟（超时 2 秒）
- 第二轮：延迟最低的一批做 HTTPS 下载测速（直连 IP，SNI/Host=speed.cloudflare.com 的 `__down` 端点，失败 fallback 到 www.cloudflare.com 首页），2 并发保准确
- 综合排序：过滤延迟 >300ms 后以下载速度降序为主、延迟为辅；速度测不出的按延迟排后

## 两档可选（默认深度档）

| 档位 | 样本 | 每IP上限 | 预计流量 |
|---|---|---|---|
| 标准档 | 延迟最低前40个 | 5MB | 约150-200MB |
| 深度档（默认） | 延迟最低前80个 | 10MB 或测满5秒 | 约400-600MB |

## 使用

1. **先关闭 FlClash 等代理**再扫，否则测的是代理线路、结果失真（App 检测到 VPN 会弹提示）
2. 选档位（默认深度档），点「开始扫描」，可随时取消
3. 扫完点「复制前50 IP」或「复制前50 IP:443」，粘贴发给 Muse 更新节点名单；也可「导出txt」到 Download 目录
4. 历史记录保存上次前50和扫描时间，打开显示上次前10；超过 7 天提醒重扫
5. 名单会随运营商路由变化过期，建议每周或变慢时重扫

## 其他

- 包名 `com.lijun.cfipscanner`，minSdk 26 / target 34，权限仅 INTERNET + ACCESS_NETWORK_STATE
- 自动更新：检查 GitHub 仓库 `lijun318567741/cf-ip-scanner-app` 的 update.json（gh-proxy/jsDelivr 多镜像 + raw），sha256 校验后调起系统安装；仓库未建时静默失败
- 崩溃日志写应用外部文件目录 `crash.log`，「自检/关于」可查看版本/网络/VPN/候选总数
- 构建：`android-app/build-apk.sh`（aapt2+kotlinc+d8+apksigner 手动工具链），产物 `android-app/dist/cf-ip-scanner-v1.0-debug.apk` 与 `dist/update.json`，签名复用文件管家 debug.keystore
