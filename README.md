# 🚀 2026年移动端机场配置完全指南

> 本仓库专注于移动端（iOS/Android）机场订阅配置与优化，涵盖从入门到精通的完整学习路径。无论你是使用 Clash for Android、Stash、Surge 还是 Shadowrocket，都能在这里找到最适合你的配置方案。

## 📋 目录导航

- [为什么移动端需要专用配置](#为什么移动端需要专用配置)
- [iOS 平台配置详解](#ios-平台配置详解)
- [Android 平台配置详解](#android-平台配置详解)
- [移动端性能优化指南](#移动端性能优化指南)
- [省电与流量节省技巧](#省电与流量节省技巧)
- [常见问题与解决方案](#常见问题与解决方案)
- [进阶配置与自动化](#进阶配置与自动化)

---

## 🔥 为什么移动端需要专用配置

### 移动端使用场景的特殊性

移动设备与桌面电脑有着本质的使用差异，这也导致了移动端代理配置需要特殊对待：

**网络环境多变**
- Wi-Fi 与移动数据频繁切换
- 公共热点安全风险更高
- 地铁、电梯等弱网环境
- 跨境漫游场景增多

**设备资源受限**
- 电池续航是核心考量
- 后台进程被系统严格限制
- 存储空间相对有限
- 屏幕尺寸限制操作界面

**使用习惯差异**
- 随时随地连接需求
- 后台长时间运行需求
- 特定应用分流需求
- 自动切换节点需求

### 移动端 vs 桌面端核心差异

| 对比维度 | 移动端 | 桌面端 |
|---------|--------|--------|
| 后台运行 | 需特殊配置保活 | 原生支持常驻 |
| 电池影响 | 显著（需优化） | 几乎无影响 |
| 分应用代理 | 必须配置 | 可选配置 |
| 通知栏控制 | 必须支持 | 非必需 |
| 开机自启 | 需手动配置 | 自动支持 |
| TUN 模式 | 性能开销大 | 稳定支持 |

---

## 🍎 iOS 平台配置详解

### 支持的客户端对比

| 客户端 | 价格 | 功能丰富度 | 上手难度 | 推荐指数 |
|--------|------|-----------|---------|---------|
| **Stash** | $5.99/永久 | ⭐⭐⭐⭐⭐ | 中等 | ⭐⭐⭐⭐⭐ |
| **Surge** | $49.99/永久 | ⭐⭐⭐⭐⭐ | 较高 | ⭐⭐⭐⭐ |
| **Shadowrocket** | $2.99/永久 | ⭐⭐⭐⭐ | 简单 | ⭐⭐⭐⭐⭐ |
| **Quantumult X** | $7.99/永久 | ⭐⭐⭐⭐ | 中等 | ⭐⭐⭐⭐ |
| **Loon** | $5.99/永久 | ⭐⭐⭐⭐ | 中等 | ⭐⭐⭐ |

### Stash 配置指南（强烈推荐）

#### 为什么选择 Stash

Stash 是目前 iOS 平台上最推荐的 Clash 客户端，具有以下优势：

1. **完全兼容 Clash 规则**
   - 原生支持 Clash 订阅格式
   - 支持 Surge 等多格式导入
   - 规则语法高度兼容

2. **强大的分流能力**
   - 基于域名、IP、GeoIP 的精确分流
   - 支持 MITM（中间人攻击）
   - 自定义 DNS 配置

3. **优秀的性能表现**
   - 低内存占用（通常 <50MB）
   - 后台运行稳定
   - 电池消耗相对较低

4. **活跃的社区支持**
   - 持续的功能更新
   - 丰富的第三方规则库
   - 详尽的配置教程

#### Stash 安装与配置步骤

**第一步：获取订阅链接**

1. 访问 [ClashVIP 官网](https://clashvip.net) 注册账号
2. 登录后在「订阅管理」页面复制 Clash 订阅链接
3. 推荐选择包含移动端优化的节点套餐

**第二步：安装 Stash**

1. 打开 App Store 搜索 "Stash"
2. 下载并安装应用
3. 首次打开时授予 VPN 权限

**第三步：导入订阅**

1. 点击主界面底部的「配置文件」
2. 选择「从 URL 导入」
3. 粘贴订阅链接
4. 点击确认下载配置

**第四步：基础配置**

```yaml
# 推荐的基础配置模板
port: 7890
socks-port: 7891
redir-port: 7892
allow-lan: false
mode: rule
log-level: info
external-controller: 127.0.0.1:9090

# DNS 配置优化移动端体验
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  fallback:
    - 8.8.8.8
    - 1.1.1.1

# 代理节点示例（实际使用请替换）
proxies:
  - name: "香港-移动优化"
    type: ss
    server: hk.example.com
    port: 443
    cipher: aes-256-gcm
    password: your-password
    plugin: obfs
    plugin-opts:
      mode: tls
      host: hk.example.com

# 分流规则
rules:
  - DOMAIN-SUFFIX,clashvip.net,DIRECT
  - DOMAIN-SUFFIX,nav.clashvip.net,DIRECT
  - DOMAIN-SUFFIX,clashhub.net,DIRECT
  - DOMAIN-SUFFIX,bbs.clashhub.net,DIRECT
  - DOMAIN-SUFFIX,vpsvip.net,DIRECT
  - DOMAIN-SUFFIX,clash-for-windows.net,DIRECT
  - DOMAIN-KEYWORD,google,Proxy
  - DOMAIN-KEYWORD,netflix,Proxy
  - DOMAIN-KEYWORD,youtube,Proxy
  - DOMAIN-SUFFIX,apple.com,DIRECT
  - DOMAIN-SUFFIX,baidu.com,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

#### Stash 进阶配置

**分流规则优化**

针对移动端使用场景，推荐以下分流策略：

```yaml
# 针对不同应用的分流规则
rules:
  # 社交媒体走代理（避免地域限制）
  - DOMAIN-SUFFIX,facebook.com,Proxy
  - DOMAIN-SUFFIX,instagram.com,Proxy
  - DOMAIN-SUFFIX,twitter.com,Proxy
  - DOMAIN-SUFFIX,t.me,Proxy
  
  # 视频网站走代理
  - DOMAIN-SUFFIX,youtube.com,Proxy
  - DOMAIN-SUFFIX,netflix.com,Proxy
  - DOMAIN-SUFFIX,disneyplus.com,Proxy
  
  # 国内服务直连
  - DOMAIN-SUFFIX,baidu.com,DIRECT
  - DOMAIN-SUFFIX,taobao.com,DIRECT
  - DOMAIN-SUFFIX,alipay.com,DIRECT
  - DOMAIN-SUFFIX,weixin.qq.com,DIRECT
  - DOMAIN-SUFFIX,qq.com,DIRECT
  - DOMAIN-SUFFIX,tencent.com,DIRECT
  
  # GeoIP 优化（移动端推荐）
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

**自动节点切换**

```yaml
# 配置自动测速与切换
proxy-groups:
  - name: Proxy
    type: url-test
    proxies:
      - 香港-01
      - 香港-02
      - 日本-01
      - 台湾-01
    url: "http://www.gstatic.com/generate_204"
    interval: 300
    tolerance: 50
```

### Surge 配置指南

Surge 是 iOS 上功能最强大的网络工具，适合高级用户：

#### Surge 的独特优势

1. **增强版脚本支持**
   - 支持 JavaScript 脚本
   - 可自定义复杂的分流逻辑
   - MITM 功能完整

2. **HTTPS 解密**
   - 完整的证书配置
   - 支持应用签名验证绕过
   - 高级域名过滤

3. **Wi-Fi 代理**
   - 可将设备配置为代理服务器
   - 支持其他设备连接
   - 适合团队共享

#### Surge 配置文件示例

```ini
[General]
loglevel = notify
allow-wifi-access = false
http-listen = 127.0.0.1:6152
socks5-listen = 127.0.0.1:6153

[DNS]
simple-nameserver = true

[Proxy]
ProxyGroup = ss, https, trojan

# 订阅来源
[Subscription]
https://clashvip.net/api/subscribe?token=YOUR_TOKEN

[Rule]
# 国内域名直连
DOMAIN-SUFFIX,baidu.com,DIRECT
DOMAIN-SUFFIX,taobao.com,DIRECT
DOMAIN-SUFFIX,alipay.com,DIRECT
DOMAIN-SUFFIX,qq.com,DIRECT
DOMAIN-SUFFIX,tencent.com,DIRECT

# 广告拦截
DOMAIN-KEYWORD,ads,REJECT
DOMAIN-KEYWORD,analytics,REJECT

# 默认规则
GEOIP,CN,DIRECT
FINAL,Proxy
```

### Shadowrocket 配置指南

Shadowrocket 以简单易用著称，是入门首选：

#### 快速配置步骤

1. **添加订阅**
   - 点击首页右上角 "+"
   - 选择「类型」为 Subscribe
   - 粘贴订阅链接
   - 点击完成自动下载配置

2. **节点选择**
   - 在主界面点击「延迟」测试所有节点
   - 选择延迟最低的节点
   - 可开启「自动模式」自动选择最优节点

3. **分流配置**
   - 点击「规则」进入规则管理
   - 建议使用预置规则：
     - `ACL4SSR` - 通用规则
     - `神机规则` - 国内优化
     - `lhie1规则` - 详细分流

#### Shadowrocket 推荐配置

```ini
[General]
bypass-system = true
dns-server = 223.5.5.5,119.29.29.29
ipv6 = false

[Rule]
# 广告拦截
DOMAIN-KEYWORD,ads,REJECT
DOMAIN-SUFFIX,doubleclick.net,REJECT

# 国内直连
DOMAIN-SUFFIX,cn,DIRECT
DOMAIN-SUFFIX,baidu.com,DIRECT
DOMAIN-SUFFIX,qq.com,DIRECT

# GeoIP 规则
GEOIP,CN,DIRECT

# 默认代理
FINAL,Proxy

[URL Rewrite]
^http://.+\.gif$ reject-img

[MITM]
enabled = true
```

---

## 🤖 Android 平台配置详解

### 支持的客户端对比

| 客户端 | 免费/开源 | 功能丰富度 | 上手难度 | 推荐指数 |
|--------|----------|-----------|---------|---------|
| **Clash for Android** | 免费开源 | ⭐⭐⭐⭐ | 简单 | ⭐⭐⭐⭐⭐ |
| **V2rayNG** | 免费开源 | ⭐⭐⭐⭐ | 中等 | ⭐⭐⭐⭐ |
| **Shadowsocks** | 免费开源 | ⭐⭐⭐ | 简单 | ⭐⭐⭐ |
| **SagerNet** | 免费开源 | ⭐⭐⭐⭐ | 中等 | ⭐⭐⭐⭐ |
| **Karing** | 免费 | ⭐⭐⭐⭐⭐ | 简单 | ⭐⭐⭐⭐⭐ |

### Clash for Android 完整配置

#### 为什么 Clash for Android 是首选

1. **开源免费，无广告**
   - 完全免费使用
   - 无任何广告干扰
   - 社区驱动持续更新

2. **功能完整**
   - 完整的 Clash 核心支持
   - TUN 模式支持
   - 规则配置灵活

3. **资源占用低**
   - 内存占用 <30MB
   - 后台耗电可控
   - 适配低端设备

#### 安装与配置

**获取订阅**

1. 访问 [ClashVIP 官网](https://clashvip.net)
2. 注册并登录账号
3. 在「订阅管理」获取订阅链接
4. 推荐选择移动端优化的套餐

**安装应用**

1. 前往 [Clash for Windows 官网](https://clash-for-windows.net) 下载 APK
2. 或在 GitHub releases 页面下载最新版本
3. 安装前允许「安装未知来源应用」
4. 完成安装后打开应用

**导入配置**

1. 点击主界面「配置」
2. 选择「从 URL 导入」
3. 粘贴订阅链接
4. 点击确认下载并应用配置

#### Clash for Android 核心设置

**基础设置推荐**

```
功能开关：
✅ 启动时自动连接
✅ 后台运行
✅ 开机自启
✅ 显示通知栏状态

❌ IPv6（国内网络不需要）
❌ 实验室功能（稳定版）

TUN 模式设置：
- 模式：系统代理 + TUN（推荐）
- DNS：fake-ip
- 绕过大陆：启用
```

**推荐配置文件**

```yaml
# Clash for Android 优化配置
port: 7890
socks-port: 7891
redir-port: 7892
allow-lan: false
mode: rule
log-level: info
external-controller: 0.0.0.0:9090
secret: ""

dns:
  enable: true
  listen: 0.0.0.0:53
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
  nameserver:
    - 223.5.5.5
    - 119.29.29.29
  fallback:
    - 8.8.8.8
    - 1.1.1.1
  fallback-filter:
    geoip: true
    geoip-code: CN

proxies:
  - name: 香港节点
    type: ss
    server: hk.clashvip.net
    port: 443
    cipher: aes-256-gcm
    password: your-password
    plugin: v2ray-plugin
    plugin-opts:
      mode: websocket
      tls: true
      host: hk.clashvip.net
      path: /

proxy-groups:
  - name: Proxy
    type: url-test
    proxies:
      - 香港节点
      - 日本节点
      - 台湾节点
      - 新加坡节点
    url: "http://www.gstatic.com/generate_204"
    interval: 300

rules:
  - DOMAIN-SUFFIX,clashvip.net,DIRECT
  - DOMAIN-SUFFIX,nav.clashvip.net,DIRECT
  - DOMAIN-SUFFIX,clashhub.net,DIRECT
  - DOMAIN-SUFFIX,bbs.clashhub.net,DIRECT
  - DOMAIN-SUFFIX,vpsvip.net,DIRECT
  - DOMAIN-SUFFIX,clash-for-windows.net,DIRECT
  - DOMAIN-KEYWORD,google,Proxy
  - DOMAIN-SUFFIX,apple.com,DIRECT
  - DOMAIN-SUFFIX,baidu.com,DIRECT
  - DOMAIN-SUFFIX,taobao.com,DIRECT
  - DOMAIN-SUFFIX,alipay.com,DIRECT
  - DOMAIN-SUFFIX,tencent.com,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

### V2rayNG 配置指南

V2rayNG 是另一个优秀的 Android 客户端，专注于 V2Ray 协议：

#### V2rayNG 特点

1. **协议支持广泛**
   - VMess
   - VLESS
   - Trojan
   - Shadowsocks
   - WireGuard

2. **路由功能强大**
   - 自定义路由规则
   - 国内域名直连
   - 广告拦截

3. **性能优化**
   - Mikanani 优化
   - 动态端口支持
   - KCP 加速

#### V2rayNG 配置步骤

**订阅设置**

1. 打开 V2rayNG
2. 点击右上角菜单
3. 选择「订阅设置」
4. 点击「添加」按钮
5. 输入订阅地址（从 ClashVIP 获取）
6. 点击保存

**更新订阅**

1. 返回主界面
2. 点击右上角「更新」按钮
3. 等待订阅更新完成
4. 选择节点并连接

**路由配置推荐**

```
路由模式：自定义（推荐）

预设规则：
- 绕过局域网
- 绕过大陆
- 广告拦截

自定义规则：
domain:baidu.com -> direct
domain:qq.com -> direct
domain:taobao.com -> direct
domain:alipay.com -> direct
geoip:cn -> direct
```

---

## ⚡ 移动端性能优化指南

### 连接稳定性优化

#### 节点选择策略

**延迟 vs 带宽平衡**

| 使用场景 | 推荐节点 | 原因 |
|---------|---------|------|
| 浏览网页 | 任意低延迟节点 | 对带宽需求低 |
| 视频播放 | 高带宽节点 | 需要稳定速度 |
| 游戏加速 | 低延迟专线 | 延迟是关键 |
| 大文件下载 | 高带宽节点 | 速度优先 |

**多节点备用策略**

```
推荐配置：
1. 主节点：香港节点（延迟最低）
2. 备用节点：日本/台湾节点
3. 应急节点：美国/新加坡节点

自动切换配置：
- 延迟阈值：>200ms 自动切换
- 丢包阈值：>5% 自动切换
- 手动切换：主节点故障时启用
```

#### 网络环境适配

**不同网络环境优化**

| 网络类型 | 推荐配置 | 说明 |
|---------|---------|------|
| Wi-Fi 家庭 | 全速模式 + TUN | 性能优先 |
| Wi-Fi 公共 | 节流模式 + 分应用代理 | 安全优先 |
| 移动数据 | 智能模式 | 平衡性能与流量 |
| 漫游模式 | 低带宽节点 | 节省流量 |

### 电池优化技巧

#### 后台耗电分析

移动端代理应用的主要耗电来源：

1. **TUN 模式**
   - 系统级流量处理
   - 持续运行的开销
   - 建议：仅在使用需要全局代理的应用时开启

2. **持续连接**
   - 保持与代理服务器的连接
   - 定期心跳检测
   - 建议：使用智能连接模式

3. **DNS 解析**
   - 频繁的 DNS 查询
   - fake-ip 模式可减少查询
   - 建议：启用 fake-ip 模式

#### 电池优化配置

**Stash 电池优化**

```yaml
# 在配置中添加
profile:
  store-selected: true
  store-fake-ip: true

# 禁用不必要的功能
# 关闭 MITM（除非必要）
# 关闭脚本（除非必要）
```

**Clash for Android 电池优化**

```
设置路径：设置 > 实验室

推荐配置：
✅ 启用系统代理（替代 TUN）
❌ 禁用增强模式（高耗电）
❌ 禁用 IPv6（不需要且耗电）

TUN 模式设置：
- MTU：1500（标准值）
- 特效 DNS：禁用
- 绕过大陆：启用
```

### 流量节省技巧

#### 流量消耗分析

| 应用类型 | 平均流量消耗 | 代理影响 |
|---------|-------------|---------|
| 社交媒体 | 50-200MB/天 | 无明显增加 |
| 视频流媒体 | 1-5GB/小时 | 无明显增加 |
| 游戏 | 100-500MB/小时 | 可能增加（更新） |
| 下载 | 取决于文件大小 | 无明显增加 |

#### 流量节省策略

**1. 分应用代理**

仅对需要代理的应用启用代理，其他应用直连：

```yaml
# 分应用代理配置示例
rules:
  # 仅代理特定应用相关的域名
  - DOMAIN-KEYWORD,google,Proxy
  - DOMAIN-KEYWORD,facebook,Proxy
  - DOMAIN-KEYWORD,instagram,Proxy
  - DOMAIN-KEYWORD,twitter,Proxy
  
  # 其他全部直连
  - GEOIP,CN,DIRECT
  - MATCH,DIRECT
```

**2. 压缩流量**

使用支持压缩的协议：

| 协议 | 流量压缩 | 推荐场景 |
|------|---------|---------|
| VLESS + XTLS | 中等压缩 | 通用推荐 |
| Trojan | 无压缩 | 稳定性优先 |
| Shadowsocks | 中等压缩 | 兼容性优先 |
| WireGuard | 高度压缩 | 大流量场景 |

**3. 智能切换**

配置自动切换到低带宽节点：

```yaml
# 移动数据时使用低带宽节点
proxy-groups:
  - name: Proxy
    type: url-test
    proxies:
      - 低带宽-香港
      - 低带宽-日本
    url: "http://www.gstatic.com/generate_204"
    interval: 600  # 增加检测间隔减少流量
```

---

## 🔋 省电与流量节省技巧

### iOS 省电配置

#### 推荐设置

1. **Stash 省电设置**
   ```
   设置 > 连接
   - 后台刷新：关闭（手动刷新）
   - 通知：仅关键通知
   - 自动连接：仅 Wi-Fi 时启用
   
   设置 > 电池
   - 使用省电节点
   - 禁用不必要的规则
   ```

2. **Surge 省电设置**
   ```
   [General]
   ipv6 = false
   dns-server = 223.5.5.5
   ```

#### 后台运行优化

iOS 对后台应用有严格限制，建议：

1. **使用智能模式**
   - 配置「按需连接」
   - 仅在访问被墙网站时连接
   - 自动断开节省电量

2. **定时任务**
   - 设置定时连接（如工作时间）
   - 非活跃时段自动断开
   - 减少不必要的连接

### Android 省电配置

#### 系统级省电

1. **电池优化设置**
   - 将 Clash for Android 设为「不优化」
   - 允许后台活动
   - 禁用电池优化

2. **自启动管理**
   - 允许应用自启动
   - 允许后台活动
   - 禁用后台限制

#### 应用级省电

```yaml
# Clash for Android 配置优化
port: 7890
socks-port: 7891
redir-port: 7892
allow-lan: false
mode: rule
log-level: silent  # 减少日志输出

dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  nameserver:
    - 223.5.5.5
  fallback: []
```

---

## ❓ 常见问题与解决方案

### iOS 常见问题

**Q1: Stash 订阅更新失败？**

解决方案：
1. 检查网络连接是否正常
2. 确认订阅链接未过期
3. 尝试手动更新：设置 > 配置 > 刷新
4. 删除后重新添加订阅
5. 联系机场客服获取正确链接

**Q2: Surge 连接后无法上网？**

解决方案：
1. 检查 Surge 是否正确启动
2. 确认路由规则配置正确
3. 检查代理节点是否可用
4. 尝试更换节点
5. 重启 Surge 应用

**Q3: Shadowrocket 后台被杀死？**

解决方案：
1. 在设置中开启「后台运行」
2. 将 Shadowrocket 加入白名单
3. 关闭系统的「低数据模式」
4. 检查是否有节电应用限制

### Android 常见问题

**Q1: Clash for Android TUN 模式不稳定？**

解决方案：
1. 更新到最新版本
2. 检查系统权限是否完整
3. 尝试使用「系统代理」模式代替 TUN
4. 降低 MTU 值（尝试 1400）
5. 禁用不必要的规则

**Q2: V2rayNG 连接成功但无法上网？**

解决方案：
1. 检查路由规则配置
2. 确认 DNS 设置正确
3. 尝试清除应用缓存
4. 重新导入订阅
5. 检查节点是否被封锁

**Q3: 应用耗电严重？**

解决方案：
1. 关闭 TUN 模式（使用系统代理）
2. 减少自动切换频率
3. 禁用详细日志
4. 使用省电节点
5. 设置熄屏后断开连接

---

## 🚀 进阶配置与自动化

### 智能分流配置

#### 根据时间自动切换

使用脚本实现定时分流：

```javascript
// Stash 脚本示例
function handleLifecycle(name, settings) {
    if (name === "Task") {
        // 工作时间使用香港节点
        const hour = new Date().getHours();
        if (hour >= 9 && hour <= 18) {
            return {
                name: "Proxy",
                selected: "香港-商务"
            };
        } else {
            // 其他时间使用低延迟节点
            return {
                name: "Proxy",
                selected: "日本-游戏"
            };
        }
    }
}
```

#### 根据网络类型自动切换

```javascript
// 根据 Wi-Fi 名称自动切换
function onNetworkChanged(networkInfo) {
    if (networkInfo.type === "Wi-Fi") {
        if (networkInfo.ssid.includes("Home")) {
            // 家庭网络使用高速节点
            return { selected: "香港-高速" };
        } else if (networkInfo.ssid.includes("Office")) {
            // 办公网络使用稳定节点
            return { selected: "日本-稳定" };
        }
    } else if (networkInfo.type === "Cellular") {
        // 移动网络使用低带宽节点
        return { selected: "新加坡-省流量" };
    }
}
```

### 自动化运维脚本

#### iOS 快捷指令自动化

使用 iOS 快捷指令实现：

1. **定时启动代理**
   ```
   快捷指令 > 自动化 > 创建个人自动化
   > 时间触发（设置时间）
   > 添加操作：打开 Stash
   > 启动代理连接
   ```

2. **到家自动断开**
   ```
   快捷指令 > 自动化 > 创建个人自动化
   > 位置触发（到家）
   > 添加操作：停止代理
   > 关闭 Clash 应用
   ```

#### Android Tasker 自动化

使用 Tasker 实现：

1. **连接特定 Wi-Fi 时自动代理**
   ```
   配置 > 任务
   - 添加任务：启动 Clash
   - 添加任务：连接到特定节点
   
   配置文件 > 状态
   - Wi-Fi 已连接
   - SSID：HomeNetwork
   ```

2. **到家自动切换节点**
   ```
   配置文件 > 位置
   - 位置：家
   - 进入时触发：切换到家庭节点
   - 离开时触发：切换到移动节点
   ```

---

## 📱 客户端下载链接

| 平台 | 客户端 | 下载地址 |
|------|--------|---------|
| iOS | Stash | App Store |
| iOS | Surge | App Store |
| iOS | Shadowrocket | App Store |
| iOS | Quantumult X | App Store |
| Android | Clash for Android | [官网下载](https://clash-for-windows.net) |
| Android | V2rayNG | [GitHub](https://github.com/2dust/v2rayNG) |
| Android | Karing | [GitHub](https://github.com/KaringX/karing) |

---

## 🔗 相关资源

- [ClashVIP 官网](https://clashvip.net) - 优质机场推荐
- [机场导航](https://nav.clashvip.net) - 更多选择
- [Clash 教程](https://clashhub.net) - 配置教程
- [用户社区](https://bbs.clashhub.net) - 交流讨论
- [客户端下载](https://clash-for-windows.net) - 下载中心

---

## ⚠️ 免责声明

1. 本仓库仅提供技术教程，不参与任何商业活动
2. 请遵守当地法律法规使用网络服务
3. 机场服务可能受地区政策影响
4. 购买前请仔细阅读服务商服务条款
5. 请勿用于任何违法用途

---

**最后更新：2026-08-15**

**更新内容：**
- 新增 iOS/Android 完整配置指南
- 添加省电与流量优化技巧
- 增加进阶自动化配置方案
- 完善常见问题解决方案
