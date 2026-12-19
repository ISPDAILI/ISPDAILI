# ISPDAILI SDK Examples

<p align="center">
  <a href="https://ispdaili.com">🌐 官网 Website</a> ·
  <a href="https://ispdaili.com/help/developer">📖 开发者文档 Docs</a> ·
  <a href="https://ispdaili.com/help/guide">📝 使用指南 Guide</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ISPDAILI-Residential%20Proxy-6a4cf4?style=for-the-badge" alt="ISPDAILI">
  <img src="https://img.shields.io/badge/protocols-HTTP%20%7C%20HTTPS%20%7C%20SOCKS5-orange?style=for-the-badge" alt="Protocols">
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License">
</p>

> **ISPDAILI** 官方代理接入示例集合，帮助开发者快速集成海外住宅代理 IP 服务。
> Official proxy integration examples for ISPDAILI — get started with residential proxy IP in minutes.

---

## 📖 目录 Table of Contents

- [产品介绍 About](#产品介绍-about)
- [核心特性 Features](#核心特性-features)
- [产品与定价 Products & Pricing](#产品与定价-products--pricing)
- [快速开始 Quick Start](#快速开始-quick-start)
- [代码示例 Code Examples](#代码示例-code-examples)
- [认证方式 Authentication](#认证方式-authentication)
- [应用场景 Use Cases](#应用场景-use-cases)
- [注意事项 Notes](#注意事项-notes)
- [License](#license)

---

## 产品介绍 About

**ISPDAILI** 是全球优质海外代理 IP 资源提供商，拥有 **9000 万+ 真实住宅 IP**，覆盖全球 **200+ 国家/地区**，连通率 **99.8%**，配套完善的 API 文档与 24/7 技术支持。

ISPDAILI is a global residential proxy provider with **90M+ real residential IPs** across **200+ countries and regions**, 99.8% connectivity, comprehensive API docs and 24/7 support.

> ⚠️ **重要说明 Important**: 所有产品仅支持在**海外网络环境**下使用，环境需由用户自行配置。
> All products require an **overseas network environment**, which must be configured by the user.

---

## 核心特性 Features

- 🌍 **全球覆盖 Global Coverage** — 200+ 国家/地区精准定位（支持国家/城市级）
- 🔒 **真实住宅 IP Real Residential IPs** — 9000 万+ 纯净住宅资源
- 🔄 **灵活会话 Flexible Sessions** — 粘性 IP（1–30 分钟自定义）/ 轮换 IP
- ⚡ **高速稳定 Fast & Stable** — 连通率 99.8%，低延迟响应
- 🛠️ **开发者友好 Developer Friendly** — 支持 HTTP / HTTPS / SOCKS5，配套多语言示例
- 🔐 **双重认证 Dual Auth** — 账密认证 / API 白名单

---

## 产品与定价 Products & Pricing

| 产品 Product | 计费方式 Billing | 起售价 Starting Price | 适用场景 Use Case |
|---|---|---|---|
| 动态住宅 Dynamic Residential | 按流量 Pay-as-you-go | ¥3.5 /GB 起 | 高并发数据采集 |
| 静态 ISP 代理 Static ISP | 按 IP / 30 天 | ¥19.8 /IP 起 | 真实住宅 IP，长期稳定在线 |
| 静态共享 Static Shared | 按 IP / 30 天 | ¥4.8 /IP 起 | 低成本运营场景 |
| 不限量住宅 Unlimited Residential | 按带宽 / 时间 | ¥260 /天 起 | LLM 训练、音视频采集 |
| 静态数据中心 Static Datacenter | 按 IP / 30 天 | ¥15 /IP 起 | 低延迟、高速传输 |

> 💡 新用户注册实名可领取 **500M 流量** 及 10 元立减券。
> New users get **500MB free traffic** and a ¥10 coupon after registration & verification.

---

## 快速开始 Quick Start

### 1. 注册与认证 Sign up & Verify

1. 注册账号并领取 500M 流量 — [ispdaili.com](https://ispdaili.com)
2. 完成实名认证（未认证无法使用）

### 2. 提取 IP 节点 Get Proxy Endpoint

进入 **用户管理 → 动态住宅代理**，筛选国家、会话类型等参数，获取格式为：

```
username:password:hostname:port   # 账密认证模式
http://hostname:port              # API 白名单模式
```

### 3. 配置代理 Configure & Run

选择下方对应语言的示例，替换代理地址与认证信息即可运行。

---

## 代码示例 Code Examples

### Go — 账密认证（via API）

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "net/url"
)

var proxyServer = "http://代理url:端口"
var username = "用户名"
var password = "密码"

func main() {
    proxyURL, err := url.Parse(proxyServer)
    if err != nil {
        fmt.Printf("解析代理URL失败: %v\n", err)
        return
    }
    proxyURL.User = url.UserPassword(username, password)

    transport := &http.Transport{Proxy: http.ProxyURL(proxyURL)}
    client := &http.Client{Transport: transport}

    resp, err := client.Get("http://ipinfo.io")
    if err != nil {
        fmt.Printf("请求失败: %v\n", err)
        return
    }
    defer resp.Body.Close()

    body, _ := io.ReadAll(resp.Body)
    fmt.Printf("状态码: %d\n响应内容:\n%s\n", resp.StatusCode, string(body))
}
```

### Python — 账密认证（requests）

```python
import requests

proxy_host = "代理url:端口"
username = "用户名"
password = "密码"

proxies = {
    "http":  f"http://{username}:{password}@{proxy_host}",
    "https": f"http://{username}:{password}@{proxy_host}",
}

resp = requests.get("http://ipinfo.io", proxies=proxies, timeout=30)
print(resp.status_code)
print(resp.text)
```

> 更多语言示例（Java / C++）请参考 [官方开发者文档](https://ispdaili.com/help/developer)。
> More examples (Java / C++) are available in the [official developer docs](https://ispdaili.com/help/developer).

---

## 认证方式 Authentication

| 方式 Method | 说明 Description |
|---|---|
| **用户名密码 Username / Password** | 使用 `username:password:hostname:port` 格式，通用性最强 |
| **API 白名单 IP Whitelist** | 先将信任设备 IP 加入白名单，无需账密（**仅支持海外 IP 用户**） |

**会话设定 Session Settings**

- **粘性 IP Sticky**: 支持 1–30 分钟自定义在线时长，到期自动轮换
- **轮换 IP Rotating**: 每次请求更换一次 IP

---

## 应用场景 Use Cases

- 🛒 **数据采集 Web Scraping** — 电商、社交平台公开数据采集
- 📊 **市场调研 Market Research** — 依托真实住宅 IP 获取可信数据
- 📢 **广告验证 Ad Verification** — 按地理位置测试广告效果
- 🛡️ **品牌保护 Brand Protection** — 全网舆情与侵权监测
- 🔍 **SEO 优化 SEO Optimization** — 分地区模拟搜索、跟踪排名
- 📱 **社交媒体 Social Media** — 多账号环境模拟、本地化测试

---

## 注意事项 Notes

1. 所有代理产品仅支持在**海外网络环境**下使用，需自行配置。
2. API 白名单功能仅支持海外 IP 用户。
3. 请遵守目标网站的服务条款及当地法律法规，仅用于合法合规用途。
4. 示例中的代理地址、用户名、密码均为占位符，请替换为实际值。

---

## License

MIT License — 示例代码可自由使用与修改。

---

<p align="center">
  Made with ❤️ by <a href="https://ispdaili.com">ISPDAILI</a>
</p>
