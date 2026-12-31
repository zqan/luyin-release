# 路引 · 公开成品仓库

网络与系统工具箱「路引」（luyin）的成品发布仓库，只存放 Release 成品压缩包与 `.sha256` 校验值；源码在私有仓库 [zqan/luyin](https://github.com/zqan/luyin) 维护，不在本仓库公开。工具说明与小工具索引见 [zqan/xiaogongju](https://github.com/zqan/xiaogongju)（站点 <https://zqan.github.io/xiaogongju/>、<https://zqan.pages.dev/>）。

## 最新版本 1.0.3

| 包 | 适用系统 | 内含文件 | 下载（代理直链） | GitHub 原始直链 |
| --- | --- | --- | --- | --- |
| 标准版 | Windows 10 / 11 x64 | `luyin.exe`、`dns_ipv4.txt`（464 条）、`dns_ipv6.txt`（215 条） | [luyin-1.0.3-windows-x64.zip](https://ghproxy.io/https://github.com/zqan/luyin-release/releases/download/luyin-1.0.3/luyin-1.0.3-windows-x64.zip) | <https://github.com/zqan/luyin-release/releases/download/luyin-1.0.3/luyin-1.0.3-windows-x64.zip> |
| Win7 特别版 | Windows 7 SP1 x64 | `luyin-win7.exe`、`dns_ipv4.txt`（464 条）、`dns_ipv6.txt`（215 条） | [luyin-1.0.3-win7-x64.zip](https://ghproxy.io/https://github.com/zqan/luyin-release/releases/download/luyin-1.0.3/luyin-1.0.3-win7-x64.zip) | <https://github.com/zqan/luyin-release/releases/download/luyin-1.0.3/luyin-1.0.3-win7-x64.zip> |

两个压缩包均解压即用，无需安装；校验值见对应 Release 的 `.sha256` 附件（`sha256sum -c` 可直接校验）。

## 包含内容

- **路引**：五个模式页——DNS 筛选、网络诊断（含带宽与延迟膨胀测速）、局域网共享（含共享打印机与错误码大白话速查）、快捷操作、HTTP 打印（网页打印 / AirPrint / IPP）。
- **DNS 清单**（2026-12-26 版）：`dns_ipv4.txt` 共 464 条 IPv4，`dns_ipv6.txt` 共 215 条 IPv6，覆盖各省电信 / 联通 / 移动、广电 / 宽带运营商、港澳台与全球公共 DNS。在 DNS 筛选页把来源切到「文件」选其中一份即可检测。
- **Win7 特别版**：静态链接 CRT，无需安装 VC++ 运行库；局域网共享、快捷操作等改用 cmd 后端，其余功能与标准版一致。

程序的 MOTW（网络下载标记）会自清理：从网上刚下载的副本第一次运行会弹一次 Windows 安全警告，点「运行」后不再弹。

## 自动更新

从 1.0.3 起内置应用内自动更新：启动时静默检查一次，模式栏右端「检查更新」按钮可手动检查，发现新版本会显示「● 发现新版本」徽标；更新弹窗展示版本、更新说明和下载主线路，点「下载并更新」自动经 ghproxy.io 下载（失败自动改走 GitHub 直连）、校验并解压，退出后由更新助手替换主程序并重启，支持标准版与 Win7 特别版。

- 检查源：GitHub Release API <https://api.github.com/repos/zqan/luyin-release/releases/latest>，失败回退静态清单 <https://zqan.github.io/xiaogongju/update-luyin.json>
- 启动参数：`--no-update-check` 关闭启动静默检查，`--update-check` 查一次更新

## 修订记录

- **1.0.3**：
  - **新增应用内自动更新**：启动静默检查、模式栏「检查更新」按钮与「发现新版本」徽标、更新弹窗（版本 / 更新说明 / 代理直链主线路）、一键下载并自动替换重启；自动选择标准版或 Win7 版资产，ghproxy.io 下载失败自动直连，zip 自动解压校验。
  - **HTTP 打印 / IPP 深挖**：IPP 自认证合规与多文档作业、作业优先级；真共享 RAW 仅限私网与共享打印机；网页打印 PIN 改走 `X-Luyin-Pin` 请求头且错 5 次锁 60 秒；网页打印队列状态与关键字筛选、页级成功 / 失败结果与上传结果轮询。
  - **DNS 筛选**：真实域名一致性校验、DNSSEC 验签、EDNS TC 回退、P50 / P95 等 12 列 CSV 输出；DNS 清理一条龙。
  - **网络诊断**：IPv6、Wi-Fi、DNS 对比、逐跳探测。
  - **局域网共享与快捷操作**：SMB 客户端加密体检与一键关闭、NTFS 权限不一致一键补读权限；系统开关快照与一键恢复；Win7 版补齐「网络与文件」组。
  - 清理全部 Gitee 痕迹，统一 GitHub 发布与更新。
- **1.0.2**：HTTP 打印升级：真共享打印机改为服务端直连打印机 RAW 9100（无需客户端中继、不依赖服务端队列驱动、只给实体打印机分配端口）；网页上传打印改 GDI 静默打印（文本/图片/PDF 不再弹记事本、画图）；HTTP 打印记住服务端/客户端角色，下次开机自动恢复原角色与打印机选择，客户端自动重连上次服务器；驱动下载链接更新为驱动天空 drvsky.com，并新增打印机驱动网 dyjqd.com。
- **1.0.1**：快捷操作页（系统开关、资源管理器、常用系统工具）、双列排布；局域网共享页错误码大白话速查；HTTP 打印页（网页打印、AirPrint / IPP、Windows 客户端装到本机供 Office 直接打印）；重打成品包并附 2026-12-26 更新的 IPv4 / IPv6 两份 DNS 清单；Win7 特别版单独打包。
