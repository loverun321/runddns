---
name: RunDDNS
description: 简单、快速、免费的动态域名解析服务
---

# 🌐 RunDDNS - 免费动态域名解析

[🌐 网站](https://ddns.yinze.run) | [📖 接口文档](https://ddns.yinze.run/nic/update) | [💬 问题反馈](https://github.com/loverun321/runddns/issues)

---

你是否遇到过这些烦恼？

- 🏠 家宽没有公网 IP，想从外网访问家庭 NAS？
- 🔄 路由器重启后 IP 变了，远程连接直接断掉？
- 💰 买过贵的要死的 DDNS 服务，结果还不稳定？

**RunDDNS** 就是来解决这些问题的。

---

## ✨ 功能特点

| 特性 | 说明 |
|------|------|
| 🆓 **完全免费** | 无隐藏收费，无流量限制 |
| ⚡ **简单快速** | 注册即用，一条命令完成更新 |
| 🔒 **HTTPS 加密** | 所有通信全程加密传输 |
| 🖥️ **多平台支持** | Windows / Linux / macOS / 路由器 |
| 🤖 **自动监控** | Windows 客户端自动后台运行，IP 变化自动同步 |
| 📡 **实时生效** | DNS 记录更新几乎是即时的 |

---

## 🚀 快速上手

### 第一步：注册账号

访问 👉 **[https://ddns.yinze.run/register](https://ddns.yinze.run/register)**

注册后会获得一个形如 `xxx.1798.cloud` 的免费子域名。

### 第二步：更新 IP（一条 curl 搞定）

```bash
curl -u "用户名:密码" "https://ddns.yinze.run/nic/update?hostname=你的域名.1798.cloud&myip=1.2.3.4"
```

> `myip` 参数可选，不填则自动获取当前公网 IP。

### 第三步（推荐）：Windows 客户端

下载安装后全程自动托管，再也不用操心 IP 变了怎么办：

- 📦 下载：http://nas.yinze.run:2018/public.php/dav/files/6ZCsRE58LmfF7oP
- 💾 大小：48MB
- ✅ 支持：Windows 10 / 11
- 🔄 安装后自动后台运行，监控域名 IP 变化

---

## 💡 适用场景

| 场景 | 说明 |
|------|------|
| 🏠 家庭 NAS 外网访问 | 远程访问家里的小机房，抛弃昂贵的内网穿透服务 |
| 📹 监控摄像头 | 出门在外也能随时查看家中监控 |
| 🖥️ 远程桌面 | 公司里直接连回家里电脑 |
| 🏭 智能家居 | 稳定绑定家庭网络，再也不怕 IP 漂移 |
| 🛠️ 开发测试 | 快速建立带域名的测试环境 |

---

## 🔧 任意平台都能用

```bash
# Linux / macOS
curl -u "user:pass" "https://ddns.yinze.run/nic/update?hostname=xxx.1798.cloud"

# 路由器（OpenWrt）
wget -qO- "https://user:pass@ddns.yinze.run/nic/update?hostname=xxx.1798.cloud"

# Python
import requests
requests.get("https://ddns.yinze.run/nic/update",
             auth=("user", "pass"),
             params={"hostname": "xxx.1798.cloud"})
```

**任何能发 HTTP 请求的平台都可以。**

---

## 📊 和付费 DDNS 服务对比

| | RunDDNS | 付费 DDNS |
|---|---|---|
| 价格 | 🆓 免费 | 💰 10~30元/月 |
| HTTPS | ✅ 全程加密 | ✅ 通常支持 |
| 更新频率 | ⚡ 实时 | ⚡ 实时 |
| 自定义域名 | ❌ 仅限提供域名 | ✅ 通常支持 |
| 多平台客户端 | 🖥️ Windows | ✅ 通常支持 |

如果你不需要绑定自己的域名，RunDDNS 完全可以替代收费方案。

---

## 📂 相关项目

- [RunDDNS SkillHub](https://skillhub.cn/skills/free-ddns) - 在 SkillHub 安装本服务
- [RunDDNS ClawHub](https://clawhub.ai/skills/free-ddns) - 在 ClawHub 安装本服务

---

## 📄 开源协议

本项目采用 MIT 协议开源，欢迎 Fork 和 Star！

---

**稳定、快速、免费 — RunDDNS 让动态 IP 不再是障碍。**
