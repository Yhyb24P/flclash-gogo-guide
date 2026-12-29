# Windows 11 + WSL2：FlClash 非 TUN 统一入口与双上游并行防泄露方案

以 **FlClash（`v0.9.6+`）** 作为 Windows 与 WSL2 的唯一本地分流入口（`127.0.0.1:7890`，`allow-lan: false`，`tun: false`），统筹 **狗急加速**（后台通道 `18080`/`18081`）与可选第二上游（原生 Clash/Mihomo 节点或独立下载端口池），避免虚拟网卡（TUN）与 Tailscale、ZeroTier、Hyper-V、Docker、Cloudflare Tunnel、frp 等常驻隧道产生路由冲突，同时封堵非 TUN 架构下常见的 DNS 泄露、局域网暴露与跨运行时直连泄露。

## 1. 架构拓扑

```text
Windows（浏览器 / 应用 / Git / Node / AI 客户端）──┐
                                                   ├──► FlClash v0.9.6（仅监听 127.0.0.1:7890，rule，tun: false）
WSL2（mirrored，仅用户态代理，root 隧道直连）───────┘      ├── Google / AI 专线 ──► 狗急美区主 + 第二上游非港家宽热备（禁止香港与定时跳国）
                                                           ├── 日常海外 / 下载池 ──► 第二上游节点或独立 127.0.0.1 监听端口
                                                           └── 国内 / 局域网 / Tailscale / 远控 / 隧道 ──► DIRECT
```

- **单控制面原则**：所有流量统一进入 `127.0.0.1:7890`，由 FlClash 内部按业务规则分流到不同上游；禁止让狗急加速抢占 `WinINET` 系统代理，否则浏览器与命令行会分裂到不同出口。
- **双代理并行与真容灾**：单一客户端的 `18080`（SOCKS5）与 `18081`（HTTP）仅属于同进程协议兜底；在 [flclash-gogo.yaml](./flclash-gogo.yaml) 中接入第二家原生订阅的非香港纯净住宅节点后，可在 `AI-美区专线` 与 `节点选择` 中实现跨厂商热备，并可通过 `listeners` 拆分独立下载端口池（绑定 `127.0.0.1`）。
- **边界说明**：非 TUN 模式不捕获内核三层原始包，极少数完全忽略系统代理与环境变量的原生二进制或原始 UDP 软件仍会直连物理网卡；对存在 Tailscale / ZeroTier / 内网穿透的宿主机，该权衡优于直接开启 TUN。

## 2. 防止 DNS 泄露与污染的关键配置

[flclash-gogo.yaml](./flclash-gogo.yaml) 已内置三项硬约束：

1. **禁止 `GEOIP,CN` 触发海外域名本地解析**：规则末尾必须写 `GEOIP,CN,DIRECT,no-resolve`。省略 `no-resolve` 会迫使内核用本地 DNS 解析每个未命中前置规则的海外域名，造成运营商明文 DNS 泄露与 GFW 污染假 IP 进入缓存。
2. **分流加密 IP-DoH**：开启 `respect-rules: true`；`proxy-server-nameserver`、`direct-nameserver` 与 `nameserver-policy["geosite:cn,private"]` 使用国内 IP-DoH（`https://223.5.5.5/dns-query`、`https://1.12.12.12/dns-query`），海外默认 `nameserver` 使用 `https://8.8.8.8/dns-query` 与 `https://1.1.1.1/dns-query`。
3. **仅监听本机回环**：`allow-lan: false`，避免 `[::]:7890` 在无认证状态下向同局域网设备开放。

> 默认配置不写死 `interface-name`，避免笔记本在有线与 Wi-Fi 间切换时断网；若多网卡主机需显式绑定物理网卡，取消顶层 `interface-name` 注释并同步取消 `127.0.0.1` 节点上的 `interface-name: "Loopback Pseudo-Interface 1"` 注释。

## 3. 客户端界面设置

### 狗急加速

- 正常连接节点，确保本地 `127.0.0.1:18080` / `18081` 可用。
- 关闭「全局代理 / 系统代理 / 自动设置系统代理」。

### FlClash

- **配置**：导入 [flclash-gogo.yaml](./flclash-gogo.yaml) 并启用；离线校验命令：`& "C:\Program Files\FlClash\FlClashCore.exe" -t -c .\flclash-gogo.yaml`（预期输出 `{"warnings":[]}`）。
- **仪表盘**：出站模式设为 `规则`，开启 `系统代理`，关闭 `虚拟网卡（TUN）`，关闭 `局域网代理`（`allow-lan: false`）。
- **常规 / 应用设置**：开启 `开机自启`、`静默启动`、`自动运行`；关闭 `日志捕获` 降低内存占用。
- **系统代理绕过域名（WinINET 专用通配符语法 `*.domain`）**：

  ```text
  localhost;*.local;<local>;127.*;10.*;192.168.*;100.64.*;172.16.*;172.17.*;172.18.*;172.19.*;172.20.*;172.21.*;172.22.*;172.23.*;172.24.*;172.25.*;172.26.*;172.27.*;172.28.*;172.29.*;172.30.*;172.31.*;*.qoder.com.cn;*.feishu.cn;*.163.com;*.126.net;*.127.net;*.netease.com;mirrors.aliyun.com;pypi.tuna.tsinghua.edu.cn;mirrors.tuna.tsinghua.edu.cn;registry.npmmirror.com;hf-mirror.com;*.hf-mirror.com;ghfast.top
  ```

## 4. Windows、Node.js 与浏览器防泄露配置

### Windows 环境变量与 Git（PowerShell）

`NO_PROXY` 使用跨运行时通用的**前导点后缀**（`.163.com` 而非 `*.163.com`），确保 Python（`urllib`/`requests`/`pip`）、Go、curl 与 Node.js 均可正确识别；同时开启 `NODE_USE_ENV_PROXY=1`（Node `v22.21+` / `v24.5+` 原生支持），封堵 Node.js 内置 `fetch()`（`undici`）忽略 `HTTP_PROXY` 直连海外 CDN 暴露真实 IP 的缺口。

```powershell
[Environment]::SetEnvironmentVariable('HTTP_PROXY',  'http://127.0.0.1:7890', 'User')
[Environment]::SetEnvironmentVariable('HTTPS_PROXY', 'http://127.0.0.1:7890', 'User')
[Environment]::SetEnvironmentVariable('NODE_USE_ENV_PROXY', '1', 'User')
[Environment]::SetEnvironmentVariable('NO_PROXY', 'localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,.local,.qoder.com.cn,.feishu.cn,.163.com,.126.net,.127.net,.netease.com,mirrors.aliyun.com,pypi.tuna.tsinghua.edu.cn,mirrors.tuna.tsinghua.edu.cn,registry.npmmirror.com,hf-mirror.com,.hf-mirror.com,ghfast.top', 'User')

git config --global http.proxy  http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

> Python 标准库 `urllib` 不支持 `NO_PROXY` 中的 CIDR（如 `192.168.0.0/16`）；局域网 IP 即使落入 `7890`，也会被 FlClash 规则中的 `IP-CIDR,...,DIRECT,no-resolve` 兜底直连。

### 浏览器 WebRTC 防 UDP 泄露

HTTP 系统代理不承载原始 UDP，网页可通过 WebRTC STUN 探测本地公网与内网 IP。推荐二选一：

- **扩展方式**（支持 Chrome / Edge / Comet 等 Chromium 浏览器）：安装 WebRTC 策略扩展并将策略设为 `Disable non-proxied UDP`。
- **原生策略方式**（管理员 PowerShell，重启浏览器生效）：

```powershell
foreach ($p in @('HKLM:\SOFTWARE\Policies\Google\Chrome','HKLM:\SOFTWARE\Policies\Microsoft\Edge')) {
    New-Item -Path $p -Force | Out-Null
    Set-ItemProperty -Path $p -Name WebRtcIPHandlingPolicy -Type String -Value 'disable_non_proxied_udp'
}
```

## 5. WSL2 配置（用户态覆盖 + Root 隧道隔离）

在 `%USERPROFILE%\.wslconfig` 中启用镜像网络模式（修改后执行 `wsl --shutdown` 重启 WSL2）：

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=false
```

### 交互式 Shell（`~/.bashrc`）与非交互式用户服务（`~/.config/environment.d/90-proxy.conf`）

仅写 `~/.bashrc` 会导致非交互进程与 `systemd --user` 后台服务漏掉代理；将代理写入**用户态** `environment.d` 既能覆盖用户后台服务，又不会污染 `root` 权限的系统隧道服务（如 `cloudflared`、`frpc`、`tailscaled`）：

```bash
CLEAN_NO_PROXY="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,.local,.qoder.com.cn,.feishu.cn,.163.com,.126.net,.127.net,.netease.com,mirrors.aliyun.com,pypi.tuna.tsinghua.edu.cn,mirrors.tuna.tsinghua.edu.cn,registry.npmmirror.com,hf-mirror.com,.hf-mirror.com,ghfast.top"

mkdir -p ~/.config/environment.d
cat > ~/.config/environment.d/90-proxy.conf <<EOF
http_proxy=http://127.0.0.1:7890
https_proxy=http://127.0.0.1:7890
all_proxy=http://127.0.0.1:7890
HTTP_PROXY=http://127.0.0.1:7890
HTTPS_PROXY=http://127.0.0.1:7890
ALL_PROXY=http://127.0.0.1:7890
no_proxy=${CLEAN_NO_PROXY}
NO_PROXY=${CLEAN_NO_PROXY}
NODE_USE_ENV_PROXY=1
EOF
```

在 `~/.bashrc` 中同步加入：

```bash
export http_proxy="http://127.0.0.1:7890" https_proxy="http://127.0.0.1:7890" all_proxy="http://127.0.0.1:7890"
export HTTP_PROXY="$http_proxy" HTTPS_PROXY="$https_proxy" ALL_PROXY="$all_proxy"
export no_proxy="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,.local,.qoder.com.cn,.feishu.cn,.163.com,.126.net,.127.net,.netease.com,mirrors.aliyun.com,pypi.tuna.tsinghua.edu.cn,mirrors.tuna.tsinghua.edu.cn,registry.npmmirror.com,hf-mirror.com,.hf-mirror.com,ghfast.top"
export NO_PROXY="$no_proxy"
export NODE_USE_ENV_PROXY=1
```

### WSL2 Git、SSH 与 `/etc/resolv.conf`

```bash
git config --global http.proxy  http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

若使用 SSH 访问 GitHub，在 `~/.ssh/config` 中添加：

```sshconfig
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    AddressFamily inet
    ProxyCommand nc -X connect -x 127.0.0.1:7890 %h %p
```

若在 `/etc/wsl.conf` 中关闭了 `generateResolvConf`，请确保 `/etc/resolv.conf` 仅填写干净的国内解析器，避免裸连会被污染的 `8.8.8.8`：

```bash
printf 'nameserver 223.5.5.5\nnameserver 119.29.29.29\n' | sudo tee /etc/resolv.conf
```

## 6. 零泄露验证清单

```powershell
# 1. 系统代理与监听地址（应仅监听 127.0.0.1:7890，非 :: 或 0.0.0.0）
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyEnable, ProxyServer
Get-NetTCPConnection -State Listen -LocalPort 7890 | Select-Object LocalAddress, LocalPort

# 2. 权威 DNS 泄露检查（应返回海外递归 DNS，不应出现国内运营商或本地 EDNS 子网）
curl.exe -sS -L -m 8 -x http://127.0.0.1:7890 http://edns.ip-api.com/json

# 3. 国内直连、海外代理与 AI 出口一致性
curl.exe -sS -m 6 -x http://127.0.0.1:7890 -o NUL -w "baidu=%{http_code}/%{time_total}s`n" https://www.baidu.com
curl.exe -sS -m 8 -x http://127.0.0.1:7890 https://chatgpt.com/cdn-cgi/trace | Select-String '^(ip|loc|colo)='
curl.exe -sS -m 8 -x http://127.0.0.1:7890 https://claude.ai/cdn-cgi/trace | Select-String '^(ip|loc|colo)='

# 4. Node.js fetch() 走代理验证（新开终端执行，loc 不应为 CN）
node -e "fetch('https://www.cloudflare.com/cdn-cgi/trace').then(r=>r.text()).then(t=>console.log(t.split('\n').filter(x=>/^(ip|loc|colo)=/.test(x)).join(' ')))"
```

```bash
# 5. WSL2 Python NO_PROXY 兼容性与 Git 连通性
python3 -c 'import urllib.request; print(urllib.request.proxy_bypass_environment("uuyc.163.com"))'
git ls-remote https://github.com/torvalds/linux.git HEAD
```

## 7. 运维注意事项

- **严禁在 AI 代理会话进行中强杀或重启代理客户端**：会直接中断当前长连接；需要重载 FlClash 配置时在任务间隙通过界面操作。
- **修改绕过域名须在 FlClash 界面操作**：FlClash 运行期间退出时会用内存态写回 `shared_preferences.json`，直接编辑磁盘文件会被覆盖。
- **更新环境变量后的旧进程**：修改 `NO_PROXY`、`NODE_USE_ENV_PROXY` 或 `.bashrc` 后，已启动的终端和桌面应用不会自动刷新，需重新启动对应进程。
- **避免在 AI 节点组开启 `skip-cert-verify: true` 或 `url-test`**：前者存在中间人风险，后者定时跨国切换易触发账号风控。
