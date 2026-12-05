<a name="shadowrocket-ios-tutorial"></a>

# Shadowrocket（小火箭）iOS 使用教程：下载、节点订阅与规则配置

[查看 Eoht 原文](https://eoht.net/serve/antiwall/shadowrocket)

Shadowrocket（小火箭）是适用于 iOS 与 iPadOS 的代理客户端，支持机场订阅、节点测速和规则分流。下面说明如何获取节点订阅、下载客户端、启用代理和配置全局路由。

<a name="shadowrocket-get-subscription-url"></a>

## 获取订阅地址

Shadowrocket 的节点订阅地址由机场服务商提供。登录机场用户中心，复制 **Shadowrocket（小火箭）兼容的订阅链接**，然后在客户端[通过订阅 URL 添加节点](#shadowrocket-add-nodes-from-url)。

复制地址前可关闭浏览器自动翻译，避免链接被改写。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="shadowrocket-download"></a>

## Shadowrocket 客户端下载

<img src="https://i.eoht.net/logo/Shadowrocket.webp" alt="" width="28"> [**Shadowrocket**](https://apps.apple.com/us/app/shadowrocket/id932747118)

Shadowrocket（小火箭），iOS 平台经典代理工具，稳定耐用，支持多种主流协议。

**支持协议包括**：SS、SSR、VMess（V2Ray）、VLESS（Xray）、Trojan、Hysteria、TUIC、Snell、Brook、HTTP(S)、SOCKS5 等。

| 核对项 | 说明 |
| --- | --- |
| 平台 | 本文讲 iPhone/iPad；付费与兼容系统以 App Store 页面为准 |
| 版本范围 | 截图为既有界面示例；本次未逐版本安装实测，菜单以当前发行版为准 |
| 导入格式 | 节点订阅和规则配置分开；导入节点不等于导入整份分流配置 |
| 权限 | 首次连接允许添加 VPN 配置；基础代理无需安装解密证书 |

先添加订阅并更新节点、选中节点，再打开连接并验证请求。功能与系统要求以 [开发者 App Store 页面](https://apps.apple.com/us/app/shadowrocket/id932747118)为准。

<a name="shadowrocket-download-notes"></a>

### 下载说明

- 国区 App Store **无法直接下载**
- 推荐使用 **非大陆区 Apple ID（如美区）**
- 也可购买已包含 Shadowrocket 的 Apple ID

相关参考：

- [账号星球：Apple ID（购买前核对地区）](https://eoht.net/serve/sharing/acc#accountboy-apple-id-pricing)
- [账号星球：带 Shadowrocket 的 Apple ID](https://eoht.net/serve/sharing/acc#accountboy-shadowrocket-account)

<a name="shadowrocket-subscription-setup"></a>

## Shadowrocket 节点订阅地址导入

<a name="shadowrocket-add-nodes-from-url"></a>

### 通过订阅 URL 添加节点

1. 打开 Shadowrocket
2. 点击左上角 **➕**
3. 类型选择 **Subscribe**
4. 在 **URL** 中粘贴订阅地址
5. 备注填写便于识别的名称
6. 保存即可

<img alt="Shadowrocket 订阅地址添加节点" src="https://i.eoht.net/docs/20260104120350916.webp" width="300">

<a name="shadowrocket-auto-update-subscription"></a>

### 自动更新订阅（建议开启）

路径：\
**右下角设置 → 订阅设置**

- 开启「启动时更新」
- 可按需开启「后台自动更新」

<img alt="Shadowrocket 订阅设置" src="https://i.eoht.net/docs/20260104120359055.webp" width="300">

<img alt="Shadowrocket 订阅设置界面" src="https://i.eoht.net/docs/20260104120406172.webp" width="300">

<a name="shadowrocket-add-node-manually"></a>

## 手动添加节点（不推荐新手）

适用于自建服务器或单节点配置。

路径：\
**左上角 ➕ → 选择协议 → 填写参数 → 保存**

支持协议包括：

SS / SSR / VMess / VLESS / Trojan / Trojan-Go /\
Hysteria / TUIC / Snell / Brook / SOCKS5 / HTTP(S) / Relay / Lua

<a name="shadowrocket-node-test-and-proxy"></a>

## Shadowrocket 节点测速与代理启用

<a name="shadowrocket-connectivity-test"></a>

### 连通性测试

添加节点后，建议先进行 **连通性测试**：

- 数值越小，延迟越低
- 优先选择延迟较低的节点

<img alt="Shadowrocket 连通性测试" src="https://i.eoht.net/docs/20260104120417933.webp" width="300">

<a name="shadowrocket-enable-proxy"></a>

### 启用代理

1. 选择一个节点
2. 打开右上角开关
3. 首次使用允许系统 VPN 配置；显示已连接后，还需打开目标网站并检查请求记录

<img alt="Shadowrocket 开启代理" src="https://i.eoht.net/docs/20260104120425805.webp" width="300">

<a name="shadowrocket-routing-configuration"></a>

## Shadowrocket 全局路由与规则配置

路径：\
**设置 → 全局路由**

推荐选择：**配置**

<a name="shadowrocket-routing-modes"></a>

### 各模式说明

- **配置（推荐）**\
  按当前配置文件中的规则分流，实际走向取决于规则、策略与默认出口
- **代理**\
  已被客户端接管的流量使用代理
- **直连**\
  已被客户端接管的流量直连；VPN 接口仍可能运行
- **场景**\
  按场景切换规则（较少使用）

<img alt="Shadowrocket 全局路由" src="https://i.eoht.net/docs/20260104120434708.webp" width="300">

<a name="shadowrocket-usage-tips"></a>

## 使用建议

- 新手 **只用订阅，不要手动配节点**
- 日常使用选择 **全局路由 → 配置**
- 网络异常优先切换节点或测速

<a name="shadowrocket-troubleshooting"></a>

## 配置与连接检查

- **订阅有节点但分流不符**：在配置页确认当前启用的规则配置；节点订阅主要更新节点，不保证包含所需规则。
- **连通性测试通过但网站打不开**：测试只对应所选测试目标。查看请求记录中的 DNS、命中规则和节点，再用另一个节点对照目标服务。
- **订阅更新失败**：检查 URL 是否完整、订阅是否到期及下载错误；不要将带令牌的完整地址贴到公开日志或转换站。
- **只有某个应用直连**：检查全局路由、场景和应用自身的网络设置，确认请求是否进入客户端。
- **需要完全停用**：关闭主页连接开关；仅切到“直连”不等于结束 VPN 会话。
