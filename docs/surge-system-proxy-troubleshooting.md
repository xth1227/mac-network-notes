# Surge 系统代理失败排查记录

## 1. 当前网络服务列表

执行：

```bash
networksetup -listallnetworkservices
```

输出：

```text
USB 10/100/1000 LAN
SZXF Mobile Boardband
Thunderbolt Bridge
Wi-Fi
iPhone USB
Surge 2
Shadowrocket
Tailscale
```

说明当前 Mac 上存在多个网络服务，其中包括：

- Wi-Fi
- Surge 2
- Shadowrocket
- Tailscale

---

## 2. 确认当前默认出口网卡

执行：

```bash
route get default | grep interface
```

输出：

```text
interface: en0
```

继续查看硬件端口：

```bash
networksetup -listallhardwareports
```

关键结果：

```text
Hardware Port: Wi-Fi
Device: en0
Ethernet Address: a8:8f:d9:30:1c:48
```

结论：

```text
当前实际联网的网络服务是 Wi-Fi，对应设备 en0。
```

后续所有代理设置都应该针对 `"Wi-Fi"` 进行。

---

## 3. 清空 Wi-Fi 系统代理

执行：

```bash
networksetup -setwebproxystate "Wi-Fi" off
networksetup -setsecurewebproxystate "Wi-Fi" off
networksetup -setsocksfirewallproxystate "Wi-Fi" off
```

检查 HTTP / HTTPS / SOCKS 代理状态：

```bash
networksetup -getwebproxy "Wi-Fi"
networksetup -getsecurewebproxy "Wi-Fi"
networksetup -getsocksfirewallproxy "Wi-Fi"
```

输出：

```text
Enabled: No
Server: 
Port: 0
Authenticated Proxy Enabled: 0

Enabled: No
Server: 
Port: 0
Authenticated Proxy Enabled: 0

Enabled: No
Server: 
Port: 0
Authenticated Proxy Enabled: 0
```

再检查 macOS 当前系统代理：

```bash
scutil --proxy
```

输出：

```text
<dictionary> {
  HTTPEnable : 0
  HTTPSEnable : 0
  SOCKSEnable : 0
}
```

结论：

```text
macOS 系统代理已经清空，没有残留代理配置。
```

---

## 4. 检查 Surge 本地 HTTP 代理端口

执行：

```bash
lsof -iTCP:6152 -sTCP:LISTEN
```

输出：

```text
COMMAND  PID      USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
Surge   1600 tianhaoxu   23u  IPv4 0x26e105b798601d93      0t0  TCP *:6152 (LISTEN)
```

结论：

```text
Surge 已经在监听 6152 端口，说明 Surge 本地 HTTP 代理服务正常启动。
```

---

## 5. 测试通过 Surge 代理访问外网

执行：

```bash
curl -x http://127.0.0.1:6152 https://www.gstatic.com/generate_204 -I
```

输出：

```text
HTTP/1.0 200 Connection established

HTTP/2 204 
cross-origin-resource-policy: cross-origin
date: Wed, 13 May 2026 02:32:31 GMT
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```

结论：

```text
通过 Surge 代理访问外网成功。
Surge 节点、代理端口、本地服务均正常。
```

问题不在节点，也不在 Surge 本地代理功能，而在于 Surge 没能自动写入 macOS 系统代理。

---

## 6. 手动写入系统代理

执行：

```bash
networksetup -setwebproxy "Wi-Fi" 127.0.0.1 6152
networksetup -setsecurewebproxy "Wi-Fi" 127.0.0.1 6152
```

再次检查系统代理：

```bash
scutil --proxy
```

输出：

```text
<dictionary> {
  HTTPEnable : 1
  HTTPPort : 6152
  HTTPProxy : 127.0.0.1
  HTTPSEnable : 1
  HTTPSPort : 6152
  HTTPSProxy : 127.0.0.1
  SOCKSEnable : 0
}
```

结论：

```text
macOS 系统代理已经成功手动指向 Surge 的 6152 端口。
```

---

## 7. 测试系统代理是否生效

执行：

```bash
curl https://www.gstatic.com/generate_204 -I
```

输出：

```text
HTTP/1.0 200 Connection established

HTTP/2 204 
cross-origin-resource-policy: cross-origin
date: Wed, 13 May 2026 02:33:40 GMT
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```

结论：

```text
不使用 -x 参数时，curl 也能通过系统代理访问外网。
说明 macOS 系统代理已经生效。
```

---

# 最终结论

本次问题的核心不是节点故障，也不是 Surge 代理端口故障。

实际情况是：

```text
Surge 本地代理正常；
6152 端口正常监听；
通过 127.0.0.1:6152 访问外网正常；
macOS 系统代理原本为空；
手动写入 Wi-Fi 系统代理后，系统代理生效。
```

因此可以判断：

```text
Surge 的代理功能本身正常。
问题出在 Surge 自动应用系统代理失败，可能与 Surge Helper、权限或 macOS 网络配置写入有关。
```

---

# 当前可用状态

当前系统代理配置为：

```text
HTTP  Proxy: 127.0.0.1:6152
HTTPS Proxy: 127.0.0.1:6152
SOCKS Proxy: 未启用
```

当前状态：

```text
可用。
```

---

# 关闭系统代理的方法

因为当前是手动写入系统代理，所以如果退出 Surge，最好先关闭系统代理，否则浏览器等软件可能无法联网。

关闭命令：

```bash
networksetup -setwebproxystate "Wi-Fi" off
networksetup -setsecurewebproxystate "Wi-Fi" off
```

检查是否关闭：

```bash
scutil --proxy
```

正常应显示：

```text
<dictionary> {
  HTTPEnable : 0
  HTTPSEnable : 0
  SOCKSEnable : 0
}
```

---

# 后续建议

如果想修复 Surge 里“系统代理”按钮失败的问题，可以尝试：

1. 在 Surge 菜单中执行：

```text
Surge → Help → Repair Helper
```

或：

```text
Surge → Install Helper
```

2. 给 Surge 授权：

```text
系统设置 → 隐私与安全性 → 完全磁盘访问权限 → 开启 Surge
```

3. 重启 Surge 或重启 Mac。

但目前已经可以通过手动写入系统代理正常使用，不需要继续死磕这个按钮。
