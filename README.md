# loon-config

个人维护的 **Loon（macOS + iOS 双端共用）** 白名单分流配置与规则仓库。

## 设计思路（白名单分流，免穷举维护）

- **国内秒直连**：通过轻量 `China.list`（约 3,750 条，iPhone 低内存安全）在域名阶段直接放行国内站点，再用 `GEOIP, CN` 兜底长尾国内 IP，避免额外 DNS 解析开销。
- **海外与开发工具零穷举自动代理**：所有未命中直连/国内规则的海外站点（Docker / npm / PyPI / Homebrew / Vercel / Google 等）自动落入 `FINAL -> Proxy`，`rules/proxy.list` 只放极少数强制例外。
- **专项分流**：
  - `AI` 独立策略组 + `rules/ai.list`：OpenAI / Claude / Gemini / Cursor / Copilot / Perplexity 等单独选干净节点，不与日常香港/低延迟节点冲突。
  - `Apple` 独立策略组 + `rules/apple.list`：Apple CDN / 系统更新 / `networkQuality` 默认直连，避免走代理限速。
  - `Media` 策略组 + `GlobalMedia.list`：海外流媒体可单独绑定解锁节点。
  - `Auto`（`url-test` 自动测速）+ `Fallback`（故障自动转移）：日常无需手动切换节点。
- **轻量去广告**：引入 `AdvertisingLite.list`（约 3.8 万条，无误杀、不撑爆 iOS 内存）+ 个人 `rules/reject.list` 补充。
- **隐私安全**：仓库**不包含任何机场订阅链接或节点密码**；订阅仅保留在 Loon 本地并通过 **iCloud 同步** 到 Mac 和 iPhone。

## 目录结构

```text
loon-config/
├── loon.conf          # 双端通用完整配置模板
└── rules/
    ├── direct.list    # 个人直连覆盖（局域网 / UURemote 等远程桌面 / 测速）
    ├── proxy.list     # 个人强制代理例外（默认白名单已覆盖所有海外站点，仅留极少数例外）
    ├── ai.list        # AI 专项分流（ChatGPT / Claude / Gemini / Cursor / Copilot 等）
    ├── apple.list     # Apple CDN / 系统更新 / 测速（默认直连）
    └── reject.list    # 个人补充屏蔽规则
```

## 接入方式（Mac + iPhone）

### 方式 A：在现有 Loon 配置中增量接入（推荐，不丢现有订阅）
在任意一端改好并开启 **iCloud 同步** 即可：
1. **配置 → DNS 服务器**：保持 `包含系统 DNS 地址 = 开`、`DoH/DoQ/DoH3 = 空`、`DNS over UDP = 223.5.5.5, 119.29.29.29`。
2. **策略组**：按需新建 `Auto`（测速）、`Fallback`（故障转移）、`AI`（选美/日/新干净节点）、`Media`（可选）。
3. **分流规则 → 远程规则**（按以下从上到下顺序排列）：
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/direct.list` → `DIRECT`
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/proxy.list` → `Proxy`
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/reject.list` → `REJECT`
   - `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/AdvertisingLite/AdvertisingLite.list` → `REJECT`
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/ai.list` → `AI`
   - `https://raw.githubusercontent.com/jo-hnny/loon-config/main/rules/apple.list` → `DIRECT`
   - `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/GlobalMedia/GlobalMedia.list` → `Media`
   - `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/Lan/Lan.list` → `DIRECT`
   - `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Loon/China/China.list` → `DIRECT`

### 方式 B：用 `loon.conf` 一键新建干净配置
1. 在 Loon 中 **从 URL 导入配置**：`https://raw.githubusercontent.com/jo-hnny/loon-config/main/loon.conf`
2. 本地添加机场订阅，并勾选到 `Auto` / `Fallback` / `AI` / `Media` 策略组；
3. 两端开启 **iCloud 同步**。
