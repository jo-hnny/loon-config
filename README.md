# loon-config

个人维护的 **Loon（macOS + iOS 双端共用）** 规则与配置模板仓库。

## 架构说明（方案一：GitHub 管规则 + Loon iCloud 管节点同步）

- **GitHub 仓库（公开安全）**：只存通用配置模板 `loon.conf` 与个人分流规则 `rules/*.list`，**不包含任何机场订阅或节点密码**。
- **Loon 本地 + iCloud**：机场订阅链接只保存在 Mac / iPhone 的 Loon 本地，并通过 Loon 自带的 **iCloud 同步** 在两台设备间自动同步。
- **日常维护**：需要新增直连/代理域名时，只需修改 `rules/*.list` 并 `git push`，Mac 和 iPhone 在 Loon 里点「更新远程资源」（或开启自动更新）即可立刻生效。

## 目录结构

```text
loon-config/
├── loon.conf          # 双端通用基础配置模板
└── rules/
    ├── direct.list    # 个人直连规则
    ├── apple.list     # Apple CDN / 系统更新 / 测速（默认直连）
    ├── proxy.list     # 个人代理规则（含 GitHub，保证规则更新顺畅）
    └── reject.list    # 个人屏蔽规则
```

## 在 Mac / iPhone 上接入的两种方式

### 方式 A：保留现有 Loon 配置，只接入你的 GitHub 规则（最快，推荐）
如果你现在的 Loon 里已经配好了机场订阅和其他规则，不用推倒重来：
1. 在 Loon 中打开 **配置 → 通用设置**，确认：
   - `dns-server` = `system, 223.5.5.5, 119.29.29.29`
   - `skip-proxy` 与 `bypass-tun` 包含 `192.168.0.0/16`、`10.0.0.0/8`、`172.16.0.0/12`、`*.local`、`*.lan`
2. 在 Loon 中打开 **分流规则 → 远程规则 → 添加**，按顺序加入以下链接（放在原有规则集最上方）：
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/direct.list` → 策略选 `DIRECT`
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/apple.list` → 策略选 `DIRECT`（或你的 `Apple` 策略组）
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/proxy.list` → 策略选你的主代理策略组
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/reject.list` → 策略选 `REJECT`
3. 在 Mac 和 iPhone 的 Loon 设置里同时开启 **iCloud 同步**。

### 方式 B：用本仓库 `loon.conf` 从零新建一套干净配置
1. 在 Loon 中选择 **从 URL 导入配置**：
   `https://raw.githubusercontent.com/jo-hnny/loon-config/main/loon.conf`
2. 在 Loon 本地「节点 → 订阅」中添加你的机场订阅，并在 `Proxy` 策略组中勾选该订阅；
3. 开启 **iCloud 同步**，另一台设备会自动拉取同步。
