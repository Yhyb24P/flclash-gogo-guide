# Windows 11 + WSL2：FlClash + 狗急加速 非 TUN 统一代理方案

将 **FlClash（`v0.9.6+`）** 作为 Windows 与 WSL2 的唯一分流入口（`127.0.0.1:7890`），将 **狗急加速（`1.27.0`）** 仅作为后台上游节点通道（`18080` SOCKS5 / `18081` HTTP），关闭虚拟网卡（TUN），规避双客户端抢占系统代理和 Windows 网卡转发引发的 TUN 自回环问题。

## 1. 整体架构

```text
Windows（浏览器 / 应用 / Git / 开发工具）──┐
                                           ├──► FlClash v0.9.6（127.0.0.1:7890，规则模式，tun: false）
WSL2（mirrored 镜像网络模式）──────────────┘       ├── 国内 / 局域网 / Tailscale / 远控 / 镜像源 ──► DIRECT（物理网卡）
                                                   └── 海外流量 ──► 狗急自动容灾（18080 SOCKS5 主 / 18081 HTTP 备）
```

- **狗急加速**：提供本地 `127.0.0.1:18080`（SOCKS5）与 `127.0.0.1:18081`（HTTP）上游端口；关闭自带的全局代理 / 自动设置系统代理。
- **FlClash**：接管 `WinINET` 系统代理、按规则分流、国内直连、每 30 秒自动探活并在 SOCKS5 与 HTTP 间容灾切换。
- **后续迁移**：更换原生 Clash / Mihomo 订阅时，直接导入 FlClash 启用并退出狗急即可，Windows 与 WSL2 配置无需改动。

## 2. 导入 FlClash 配置

1. 在 PowerShell 查看当前正在联网的物理网卡名称（取 `Status` 为 `Up` 的 `Name`，例如 `以太网 4` 或 `WLAN`）：

   ```powershell
   Get-NetAdapter | Where-Object { $_.Status -eq 'Up' } | Select-Object Name, InterfaceDescription, LinkSpeed
   ```

2. 编辑 [flclash-gogo.yaml](./flclash-gogo.yaml)，将第 7 行 `interface-name: "你的物理网卡名"` 替换为实际网卡名称。
3. 在 FlClash「配置」页导入该 YAML 并启用。

> 上游节点中的 `interface-name: "Loopback Pseudo-Interface 1"` 必须保留；顶层绑定物理网卡后，连接 `127.0.0.1:18080/18081` 需显式走回环接口。

## 3. 客户端界面设置

### 狗急加速

- 正常连接节点，确认本地 `127.0.0.1:18080` 与 `127.0.0.1:18081` 端口可用。
- 关闭「全局代理 / 系统代理 / 自动设置系统代理」。

### FlClash

- **仪表盘**：出站模式设为 `规则`，开启 `系统代理`，关闭 `虚拟网卡（TUN）`。
- **常规 / 应用设置**：开启 `开机自启`、`静默启动`、`自动运行`；关闭 `日志捕获` 以降低界面内存占用。
- **内核覆盖项**：`mixed-port: 7890`、`ipv6: false`、`log-level: warning`、`find-process-mode: always`；出站网卡模式设为自定义并填写物理网卡名。
- **系统代理绕过域名**（在界面内填写，避免编辑运行中的 `shared_preferences.json`）：

  ```text
  localhost; *.local; <local>; 127.*; 10.*; 192.168.*; 100.64.*; 172.16.*; 172.17.*; 172.18.*; 172.19.*; 172.20.*; 172.21.*; 172.22.*; 172.23.*; 172.24.*; 172.25.*; 172.26.*; 172.27.*; 172.28.*; 172.29.*; 172.30.*; 172.31.*; *.qoder.com.cn; *.163.com; *.126.net; *.127.net; *.netease.com; mirrors.aliyun.com; pypi.tuna.tsinghua.edu.cn; mirrors.tuna.tsinghua.edu.cn; registry.npmmirror.com; hf-mirror.com; ghfast.top
  ```

## 4. Windows 与 WSL2 统一指向 `127.0.0.1:7890`

### Windows（PowerShell）

```powershell
[Environment]::SetEnvironmentVariable('HTTP_PROXY',  'http://127.0.0.1:7890', 'User')
[Environment]::SetEnvironmentVariable('HTTPS_PROXY', 'http://127.0.0.1:7890', 'User')
[Environment]::SetEnvironmentVariable('NO_PROXY', 'localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,*.local,*.qoder.com.cn,*.163.com,*.126.net,*.127.net,*.netease.com,mirrors.aliyun.com,pypi.tuna.tsinghua.edu.cn,mirrors.tuna.tsinghua.edu.cn,registry.npmmirror.com,hf-mirror.com,ghfast.top', 'User')

git config --global http.proxy  http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

### WSL2

在 `%USERPROFILE%\.wslconfig` 中启用镜像网络模式（修改后执行 `wsl --shutdown` 重启 WSL2）：

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=false
```

在 `~/.bashrc` 中加入（新开终端或执行 `source ~/.bashrc` 生效）：

```bash
export http_proxy="http://127.0.0.1:7890" https_proxy="http://127.0.0.1:7890" all_proxy="http://127.0.0.1:7890"
export HTTP_PROXY="$http_proxy" HTTPS_PROXY="$https_proxy" ALL_PROXY="$all_proxy"
export no_proxy="localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,*.local,*.qoder.com.cn,*.163.com,*.126.net,*.127.net,*.netease.com,mirrors.aliyun.com,pypi.tuna.tsinghua.edu.cn,mirrors.tuna.tsinghua.edu.cn,registry.npmmirror.com,hf-mirror.com,ghfast.top"
export NO_PROXY="$no_proxy"
```

在 `~/.gitconfig` 中对齐 Git 代理：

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

## 5. 验证命令

```powershell
# Windows 端口与分流检查
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyEnable, ProxyServer
curl.exe -sS -m 6 -x http://127.0.0.1:7890 -o NUL -w "baidu=%{http_code}/%{time_total}s`n" https://www.baidu.com
curl.exe -sS -m 8 -x http://127.0.0.1:7890 -o NUL -w "g204=%{http_code}/%{time_total}s`n" https://www.gstatic.com/generate_204
```

```bash
# WSL2 连通性检查
curl -sS -m 6 -o /dev/null -w "baidu=%{http_code}/%{time_total}s\n" https://www.baidu.com
curl -sS -m 8 -o /dev/null -w "g204=%{http_code}/%{time_total}s\n" https://www.gstatic.com/generate_204
```

## 6. 常见问题与限制

- **TUN 模式自回环**：Windows 11 若同时安装 Tailscale 或网卡开启了 `Forwarding`，开启 Clash/FlClash TUN 可能触发流量自回环、内核内存暴涨与动态端口耗尽。本方案默认关闭 TUN。
- **系统代理被抢占**：狗急更新或重连后若覆写 `WinINET` 为 `127.0.0.1:18083`，在 FlClash 仪表盘关闭再重开「系统代理」即可恢复 `127.0.0.1:7890`。
- **配置持久化**：FlClash `v0.9.6` 运行期间会用内存状态写回 `shared_preferences.json`，且外部控制器 API 不允许直接热重载托管配置；绕过域名调整与配置重载需在 FlClash 界面操作。
- **进程环境变量继承**：修改环境变量或 `.bashrc` 后，已打开的终端与运行中的程序不会自动刷新，需重新启动对应进程。
- **UU远程内嵌网页**：`GameViewer.exe` 启动的 `msedgewebview2.exe` 不带 `--no-proxy-server`，默认继承 `WinINET`；本配置已同时在 `NO_PROXY`、系统代理绕过域名及 FlClash 规则中显式放行 `GameViewer` 与网易域名（`163.com`、`126.net`、`127.net`、`netease.com`）。
- **配置文件校验**：可使用 FlClash 自带内核做离线语法检查：`& "C:\Program Files\FlClash\FlClashCore.exe" -t -c .\flclash-gogo.yaml`。
