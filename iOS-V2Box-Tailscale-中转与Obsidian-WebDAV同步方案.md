---
title: iOS V2Box + Tailscale 中转 + Obsidian WebDAV 同步方案
date: 2026-05-10
tags:
  - 网络
  - Tailscale
  - V2Box
  - WebDAV
  - Obsidian
  - Docker
  - 自建服务
aliases:
  - 手机科学上网与Tailscale共存方案
  - Obsidian三端同步
---

# iOS V2Box + Tailscale 中转 + Obsidian WebDAV 同步方案

## 背景需求

三台设备组成私有网络，需要同时满足：

- **iPhone**：需要 V2Box 科学上网，同时访问家里 NAS/WebDAV
- **家庭服务器 (Ubuntu)**：提供 WebDAV、NAS 等服务
- **海外 VPS (Vultr, 纯 IPv6 + WARP)**：作为 Tailscale 节点和代理中转

核心矛盾：**iOS 的 V2Box 和 Tailscale 都要占用系统 VPN 接口，不能同时运行。**

## 整体架构

```
         ┌──────────────────────────────┐
         │   homeserver (Ubuntu)         │
         │   Tailscale: 100.89.255.125   │
         │   WebDAV: :8080               │
         └──────────┬───────────────────┘
                    │ Tailscale 隧道
         ┌──────────┴───────────┐
         │                      │
    ┌────▼─────────┐      ┌─────▼──────────┐
    │ iPhone        │      │ ThinkPad X13   │
    │ V2Box 规则模式│      │ Tailscale 直连 │
    │ 100.64.0.0/10│      │ (100.97.100.68)│
    │ → VPS Proxy   │      │                │
    └────┬──────────┘      └────────────────┘
         │
    ┌────▼──────────────────┐
    │ VPS (Vultr IPv6+WARP) │
    │ Tailscale+sing-box    │
    │ 100.72.198.67         │
    └───────────────────────┘
```

---

## 关键知识点

### 1. Tailscale 地址段

- Tailscale 使用 `100.64.0.0/10` 网段（CGNAT 地址段）
- **不是 `10.64.0.0/8`**，容易写错
- 所有 Tailscale 设备 IP 都在 `100.64.x.x` ~ `100.127.x.x` 范围

### 2. V2Box 路由规则坑点 ⚠️

**V2Box 默认规则集里有一条 `Private IP → Direct`**，这条规则**包含了 `100.64.0.0/10`**！

即使你手动添加了 `100.64.0.0/10 → Proxy` 的规则，也会被优先级更高的 Private IP 直连规则覆盖，导致流量走直连而不是代理。

**解决方法**：
1. 进入 V2Box 的 Routing 配置
2. 找到默认的 Direct 策略
3. **删除其中的 `100.64.0.0/10`**（或整条 Private IP 规则）
4. 重新连接 V2Box 使配置生效

### 3. V2Box 运行模式

- **Global**：所有流量走代理，规则被忽略
- **Rule**：按规则分流（推荐）
- **Direct**：所有流量直连

使用中转方案必须选 **Rule 模式**。

---

## 配置步骤

### 一、VPS 端（sing-box）

**无需特殊配置**。yonggekkk 脚本默认的 `direct` outbound 会通过系统路由表自动把 `100.64.0.0/10` 送到 `tailscale0` 接口。

验证系统路由：
```bash
ip route get 100.89.255.125
# 期望输出：100.89.255.125 dev tailscale0 ...
```

如果不走 tailscale0，检查 Tailscale 是否正常运行：
```bash
tailscale status
```

### 二、V2Box 客户端（iOS）

1. **切换到 Rule 模式**
2. **添加路由规则**：
   - Type: `IP-CIDR`
   - Value: `100.64.0.0/10`
   - Outbound: `Proxy`（VPS 节点）
3. **删除 Direct 策略中的 Private IP**（关键！）
4. **保存并重新连接**

### 三、验证

- V2Box 日志中访问 `100.89.255.125:8080` 应显示 **Proxy** 而非 Direct
- 浏览器能正常访问 `http://100.89.255.125:8080`

---

## Obsidian WebDAV 同步方案

### 镜像选择

| 镜像 | 评价 |
|------|------|
| `bytemark/webdav` | 不推荐，多年未更新，中文乱码 |
| `lscr.io/linuxserver/webdav` | 推荐，基于 Nginx，UTF-8 原生支持 |
| `dgraziotin/nginx-webdav-nononsense` | 同样优秀，社区口碑好 |
| `hacdias/webdav` | Go 实现，但 LOCK 支持略差 |

### Docker 部署（推荐用 docker-compose）

`docker-compose.yml`：
```yaml
services:
  obsidian-webdav:
    image: lscr.io/linuxserver/webdav:latest
    container_name: obsidian-webdav
    restart: unless-stopped
    environment:
      - TZ=Asia/Shanghai
      - PUID=1000
      - PGID=1000
      - USERNAME=shotstars
      - PASSWORD=你的密码
    ports:
      - "8080:80"
    volumes:
      - /home/shotstars/obsidian_sync/data:/data
```

### 从旧镜像迁移要点

1. **确认数据目录结构**：bytemark/webdav 把文件存在子目录 `data/` 下
2. **修正文件权限**：旧镜像用 UID 82，新镜像用 1000，需要 `chown`
   ```bash
   sudo chown -R 1000:1000 /home/shotstars/obsidian_sync/data/
   ```
3. **挂载点变化**：`/var/lib/dav` → `/data`

---

## 三端 Obsidian 同步配置

使用 **Remotely Save** 插件（Obsidian Community Plugin）。

### 通用配置

| 字段 | 值 |
|------|---|
| Service | WebDAV |
| Server Address | `http://100.89.255.125:8080` |
| Username | `shotstars` |
| Password | （你设置的密码） |
| Authentication | basic |
| Remote Base Directory | `PKM` |

### 建议 Ignore Patterns

避免工作区布局互相覆盖：
```
.obsidian/workspace*
.obsidian/workspace-mobile.json
.trash/
.DS_Store
```

### 同步策略

- 开启 **Run sync on startup**
- 开启 **Auto run every 5 minutes**
- 编辑前手动触发一次同步拉最新
- 遇到冲突会生成 `xxx.conflict-<时间戳>.md` 文件，手动合并

---

## 排查工具箱

### VPS 侧

```bash
# Tailscale 状态
tailscale status
ip -br addr show | grep tail

# 验证路由
ip route get 100.89.255.125

# 抓包（两个终端同时运行）
tcpdump -i any -nn port 51541                    # VLESS 入口
tcpdump -i tailscale0 -nn host 100.89.255.125    # Tailscale 出口
```

### 预期结果矩阵

| VLESS 入口 | Tailscale 出口 | 诊断 |
|-----------|---------------|------|
| 无流量 | 无流量 | 客户端路由规则没生效 |
| 有流量 | 无流量 | sing-box 没走 Tailscale |
| 有流量 | 有请求无响应 | Tailscale 返回路径问题 |
| 有双向流量 | 正常 | VPS 完全正常 |

---

## 经验总结

1. **Tailscale 的 CGNAT 网段是 `100.64.0.0/10`**，注意前缀是 `100.` 不是 `10.`
2. **代理客户端的默认 Private IP 规则会吃掉 Tailscale 流量**，必须排除 `100.64.0.0/10`
3. **Tailscale 的 policy routing 已经在系统表 52 中**，sing-box direct outbound 可以直接利用，无需额外配置
4. **WebDAV 镜像选基于 Nginx 的**，Apache 老镜像对中文和 LOCK 支持都有问题
5. **跨设备迁移 Docker 容器要注意 UID/GID 差异**，否则新容器读不到旧数据
6. **Tailscale 隧道本身加密**，内网走 HTTP 不需要再套 HTTPS

---

## 相关链接

- [[Tailscale 基础]]
- [[sing-box 配置]]
- [[Docker 自建服务汇总]]
- [[Obsidian 插件清单]]

## 未来优化方向

- [ ] 配置 VPS 定时从 homeserver 拉 Obsidian 备份
- [ ] 给 WebDAV 套上 HTTPS（Caddy/Nginx Proxy Manager）
- [ ] 把 Obsidian vault 接入 Git，实现版本历史
- [ ] 考虑笔记本改用 Syncthing 提升大 vault 同步速度
