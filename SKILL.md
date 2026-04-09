---
name: ju_mao_IoTGuard
description: "橘猫看家 IoTGuard - 家庭物联网安全检测专家技能 v0.01：对家庭内网IoT设备进行自动化安全检测、漏洞验证，输出专业级检测报告和验证报告"
metadata: {"openclaw": {"emoji": "🐱", "requires": {"bins": ["nmap"], "anyBins": ["curl", "wget"]}, "os": ["darwin", "linux"]}}
---

# 🐱 橘猫看家 - 家庭物联网安全检测专家

> **版本**: 0.01 (初版) | **代号**: ju_mao_IoTGuard | **昵称**: 橘猫看家 IoTGuard | **定位**: 家庭IoT安全检测

## 一、技能概述

橘猫看家是一个面向**家庭物联网环境**的系统性安全检测技能。它将渗透测试专家的知识体系固化为可复用的工作流，覆盖从资产发现到报告输出的完整链路。

**核心能力**：
1. 🔍 **资产发现** - 自动扫描内网所有IoT设备
2. 🧪 **漏洞检测** - 针对IoT设备常见漏洞进行深度检测
3. ✅ **漏洞验证** - 详细验证漏洞存在性，提供证据
4. 📊 **报告输出** - 生成专业级检测报告 + 验证报告（HTML/PDF双格式）

---

## 二、检测工作流（6阶段）

### 阶段1：范围确认（Scope）

**目标**：明确测试授权和范围边界。

**动作**：
- 向用户确认目标网络范围（如 `192.168.1.0/24`）
- 确认授权测试（必须获得明确授权）
- 记录测试边界和限制条件
- 生成测试授权记录

**红线**：
- ❌ 禁止在未授权情况下启动任何扫描
- ❌ 禁止扫描超出授权范围的IP

---

### 阶段2：资产发现（Discovery）

**目标**：发现内网中所有存活设备和开放服务。

**工具链**：

| 工具 | 用途 | 命令模板 |
|------|------|---------|
| `nmap` | 快速主机发现 | `nmap -sn {target}` |
| `nmap` | 全端口扫描 | `nmap -sS -p- -T4 {target}` |
| `nmap` | 服务版本识别 | `nmap -sV -sC -p {ports} {target}` |
| `nmap` | 操作系统检测 | `nmap -O --osscan-guess {target}` |
| `arp-scan` | ARP层设备发现 | `sudo arp-scan -l`（如可用） |

**输出**：资产清单（IP、MAC、设备类型、开放端口、服务版本）

**设备分类逻辑**：
```
端口445开放 + OS:Windows → Windows主机
端口80/443开放 + HTTP title含"router/gateway" → 路由器/网关
端口80/443/554开放 + HTTP title含"Camera/Hikvision/Dahua" → IPC摄像头
端口5000/5001开放 + HTTP title含"Synology/DSM" → NAS设备
端口80/443开放 + HTTP title含"printer" → 打印机
端口80/443/8888开放 + HTTP title含"HomeAssistant/Homey" → 智能家居Hub
端口1883/8883开放 → MQTT Broker（IoT消息中间件）
端口5353开放 → mDNS/Bonjour（Apple/Chromecast等）
```

---

### 阶段3：漏洞检测（Detection）

**目标**：针对每类IoT设备执行专项安全检测。

#### 3.1 通用检测（所有设备）

| 检测项 | 工具/方法 | 命令模板 |
|--------|----------|---------|
| 端口服务漏洞 | `nmap --script vuln` | `nmap --script vuln -p {ports} {target}` |
| HTTP安全头 | `curl` | `curl -sI http://{target}:{port}` |
| SSL/TLS配置 | `openssl/nmap` | `openssl s_client -connect {target}:{port}` |
| 默认凭证 | `hydra/ncrack` | `hydra -l admin -P {wordlist} {target} http-get` |
| SNMP信息泄露 | `nmap/snmpwalk` | `nmap -sU -p 161 --script snmp-info {target}` |
| UPnP暴露 | `nmap` | `nmap -sU -p 1900 --script upnp-info {target}` |

#### 3.2 路由器/网关专项

| 检测项 | 工具/方法 | 风险等级 |
|--------|----------|---------|
| 默认管理员凭证 | 字典爆破 | 🔴 Critical |
| HTTP明文管理 | `curl/nmap` | 🔴 Critical |
| CSRF/ XSS | 手动+自动 | 🔴 High |
| 固件版本已知CVE | `nmap --script` | 🔴 High |
| DNS配置安全 | `nslookup/dig` | 🟠 Medium |
| UPnP/DMZ暴露 | `nmap` | 🟠 Medium |
| WPS漏洞 | `reaver/bully` | 🟠 Medium |

**验证方法**：
```bash
# 检测默认账号暴露（源码泄露）
curl -s http://{target}/ | grep -i "username\|password\|admin"

# 检测HTTPS支持
curl -sk https://{target}/ --max-time 5 || echo "HTTPS不支持"

# 检测管理路径
curl -s http://{target}/cgi-bin/luci
curl -s http://{target}/admin.html
```

#### 3.3 IPC摄像头专项

| 检测项 | 工具/方法 | 风险等级 |
|--------|----------|---------|
| 默认密码（admin/12345/888888等） | `hydra` | 🔴 Critical |
| CVE-2021-36260（Hikvision RCE） | `nmap/exploit-db` | 🔴 Critical |
| RTSP未授权访问 | `curl/ffmpeg` | 🔴 High |
| ONVIF未授权访问 | `curl` | 🔴 High |
| 固件版本已知CVE | `nmap` | 🟠 Medium |

**验证方法**：
```bash
# RTSP流访问测试
curl -s --max-time 5 rtsp://{target}:554/Streaming/Channels/101

# ONVIF服务探测
curl -s --max-time 5 http://{target}/onvif/device_service

# Hikvision CVE检测
nmap --script http-vuln-cve2021-36260 -p 80 {target}
```

#### 3.4 NAS存储专项

| 检测项 | 工具/方法 | 风险等级 |
|--------|----------|---------|
| HTTP/HTTPS双开放 | `curl` | 🟠 Medium |
| 自签名证书 | `openssl` | 🟠 Medium |
| SMB匿名访问 | `smbclient` | 🔴 High |
| 默认凭证 | `hydra` | 🔴 Critical |
| 已知CVE | `nmap` | 🔴 High |

**验证方法**：
```bash
# SMB匿名访问
smbclient -L //{target} -N

# SSL证书分析
echo | openssl s_client -connect {target}:5001 2>/dev/null | openssl x509 -noout -text

# HTTP降级检测
curl -sI http://{target}:5000 --max-time 5
curl -sI https://{target}:5001 --max-time 5
```

#### 3.5 Windows主机专项

| 检测项 | 工具/方法 | 风险等级 |
|--------|----------|---------|
| SMB签名状态 | `nmap` | 🔴 Critical |
| SMBv1协议 | `nmap` | 🔴 High |
| 空会话访问 | `smbclient/rpcclient` | 🔴 High |
| RDP安全配置 | `nmap/xfreerdp` | 🟠 Medium |
| 已知CVE | `nmap` | 🔴 High |

**验证方法**：
```bash
# SMB签名检测
nmap --script smb2-security-mode -p 445 {target}

# SMBv1检测
nmap --script smb-protocols -p 445 {target}

# 共享枚举
smbclient -L //{target} -N
```

#### 3.6 智能家居Hub专项

| 检测项 | 工具/方法 | 风险等级 |
|--------|----------|---------|
| MQTT未授权访问 | `mosquitto_sub` | 🔴 Critical |
| API未鉴权 | `curl` | 🔴 High |
| 固件已知CVE | `nmap/searchsploit` | 🟠 Medium |
| Zigbee/Z-Wave安全 | 专用工具 | 🟠 Medium |

---

### 阶段4：漏洞验证（Verification）

**目标**：对发现的高危漏洞进行详细验证，提供确凿证据。

**验证原则**：
- ✅ 每个高危漏洞必须提供可复现的验证步骤
- ✅ 保存命令行输出作为证据（截图或文本记录）
- ✅ 列出完整的攻击路径和可访问的管理路径
- ✅ 评估利用难度和成功率
- ❌ 禁止执行实际破坏性利用

**验证流程**：
```
对每个高危漏洞：
1. 记录漏洞基本信息（类型、位置、影响）
2. 构造验证命令（非破坏性）
3. 执行验证并保存输出
4. 分析验证结果
5. 绘制攻击路径图
6. 评估风险评分
7. 提出修复建议
```

**证据保存规范**：
- 所有验证输出保存到 `screenshots/` 目录
- 文件命名：`test_{序号}_{设备类型}.txt`
- 包含完整命令和输出
- 关键信息标注（如泄露的账号名、端口状态等）

### 阶段4.5：口令审计（Hydra Credential Auditing）

> 🐱 橘猫看家的"利爪"——使用 Hydra 对发现的IoT设备进行系统性弱口令审计。

#### 为什么需要单独的口令审计模块？

默认凭证库（第七章）提供了**静态知识**，Hydra模块提供**动态执行能力**：
- 默认凭证库 = 知道哪些密码可能存在
- Hydra模块 = **自动验证**这些密码是否真的有效

#### 安装与检查

```bash
# 安装hydra
brew install hydra          # macOS
apt install hydra           # Linux

# 验证安装
hydra -h 2>&1 | head -5
```

#### 4.5.1 审计流程

```
发现设备 → 识别服务类型 → 匹配Hydra模块 → 构建字典 → 执行审计 → 记录结果
    ↓
    ├─ HTTP服务 → hydra http-get / http-post-form
    ├─ Telnet服务 → hydra telnet
    ├─ SSH服务 → hydra ssh
    ├─ FTP服务 → hydra ftp
    ├─ SMB服务 → hydra smb
    ├─ RDP服务 → hydra rdp
    ├─ SNMP服务 → hydra snmp
    └─ MySQL/Redis等 → hydra 对应模块
```

#### 4.5.2 字典生成策略

**策略1：品牌定向字典（精准优先）**

根据设备品牌自动匹配默认凭证，生成最小化精准字典：

```bash
# 品牌定向字典生成函数
# 输入：设备品牌、设备类型
# 输出：品牌专属用户名+密码列表

generate_brand_wordlist() {
  local brand=$1  # 如 Hikvision, TP-Link, Synology
  local type=$2   # 如 camera, router, nas
  
  # 从第七章默认凭证库提取该品牌的用户名和密码
  # 生成 iot_usernames_{brand}.txt 和 iot_passwords_{brand}.txt
}
```

**策略2：设备类型通用字典（广度补充）**

当品牌无法识别时，按设备类型使用通用字典：

```bash
# 每种设备类型预置用户名文件
iot_users_camera.txt:    admin, root, guest, supervisor
iot_users_router.txt:    admin, root, telecomadmin, useradmin, superadmin
iot_users_nas.txt:       admin, root, administrator
iot_users_printer.txt:   admin, root, administrator, service
iot_users_hub.txt:       admin, root, haproxy
iot_users_general.txt:   admin, root, administrator, user, guest, test

# 每种设备类型预置密码文件
iot_passwords_camera.txt:  12345, admin, 123456, 888888, 666666, 空密码
iot_passwords_router.txt:  admin, password, 空密码, 1234, 12345, 123456, admin123
iot_passwords_nas.txt:     admin, 空密码, password, 123456, admin123
iot_passwords_printer.txt: 空密码, admin, initpass, access, 1234
iot_passwords_general.txt: 空密码, admin, password, 123456, 1234, 12345, root, ...
```

**策略3：渐进式字典（效率最优）**

先精准、再通用、最后全量：

```
第1轮：品牌定向字典（<10组）     → 耗时 <30秒
  ↓ 未命中
第2轮：设备类型通用字典（<30组）  → 耗时 <2分钟  
  ↓ 未命中
第3轮：通用弱口令Top100（100组）  → 耗时 <10分钟
  ↓ 未命中
报告：未发现弱口令，建议加强密码策略
```

#### 4.5.3 各服务类型 Hydra 命令模板

##### HTTP Basic Auth（摄像头、路由器管理界面）

```bash
# 基础用法
hydra -L {userlist} -P {passlist} -t 4 -W 3 {target} http-get /

# 指定端口
hydra -L {userlist} -P {passlist} -s 8080 -t 4 -W 3 {target} http-get /

# 使用HTTPS
hydra -L {userlist} -P {passlist} -s 443 -t 4 -W 3 {target} https-get /

# 常见路径
hydra -L {userlist} -P {passlist} -t 4 {target} http-get /api/auth
```

**参数说明**：
- `-t 4`：并发4线程（IoT设备性能有限，避免过高导致拒绝服务）
- `-W 3`：每次尝试间隔3秒（防止触发账号锁定）
- `-f`：发现一组有效凭证后立即停止
- `-vV`：显示详细过程

##### HTTP POST 表单登录（路由器、NAS Web界面）

```bash
# 通用格式
hydra -L {userlist} -P {passlist} -t 2 -W 3 {target} http-post-form \
  "{login_path}:{username_field}=^USER^&{password_field}=^PASS^:{fail_string}"

# 实例：TP-Link路由器
hydra -l admin -P {passlist} -t 2 -W 3 {target} http-post-form \
  "/cgi-bin/luci:username=^USER^&psd=^PASS^:F=failed"

# 实例：Synology NAS DSM
hydra -l admin -P {passlist} -t 2 -W 3 {target} http-post-form \
  "/webapi/auth.cgi:account=^USER^&passwd=^PASS^:{\"success\":false}"

# 实例：Hikvision摄像头
hydra -l admin -P {passlist} -t 2 -W 3 {target} http-post-form \
  "/ISAPI/Security/sessionLogin:userName=^USER^&password=^PASS^:<statusCode>4</statusCode>"

# 实例：Dahua摄像头
hydra -l admin -P {passlist} -t 2 -W 3 {target} http-post-form \
  "/cgi-bin/login.cgi:username=^USER^&password=^PASS^:login_error"
```

**如何确定POST参数**：
```bash
# 抓取登录表单
# 方法1：查看源码
curl -s http://{target}/ | grep -i "<form\|<input\|action="

# 方法2：查看特定登录页
curl -s http://{target}/login.html | grep -i "<input"

# 根据表单构造hydra命令
# username_field = <input name="xxx"> 中的xxx
# password_field = <input name="yyy"> 中的yyy  
# fail_string = 登录失败时页面中出现的字符串
```

##### Telnet（路由器、IoT设备常见）

```bash
hydra -L {userlist} -P {passlist} -t 2 -W 3 {target} telnet

# 指定端口（非默认23）
hydra -L {userlist} -P {passlist} -s 2323 -t 2 -W 3 {target} telnet
```

##### SSH（NAS、Linux主机、高级路由器）

```bash
hydra -L {userlist} -P {passlist} -t 2 -W 3 {target} ssh

# 仅测试root
hydra -l root -P {passlist} -t 2 -W 3 {target} ssh

# 非默认端口
hydra -L {userlist} -P {passlist} -s 2222 -t 2 {target} ssh
```

##### FTP（NAS、摄像头固件更新服务）

```bash
hydra -L {userlist} -P {passlist} -t 4 -W 2 {target} ftp
```

##### SMB（Windows共享、NAS）

```bash
hydra -L {userlist} -P {passlist} -t 1 -W 3 {target} smb

# 注意：SMB审计线程数建议设为1，避免触发账号锁定
```

##### RDP（Windows远程桌面）

```bash
hydra -L {userlist} -P {passlist} -t 1 -W 5 {target} rdp

# 注意：RDP审计务必低线程+长间隔，Windows默认策略会锁定账号
# 建议：-t 1 -W 5
```

##### SNMP（路由器、交换机、网络设备）

```bash
# SNMP使用community string而非用户名/密码
hydra -P {passlist} -t 4 {target} snmp

# 常见SNMP community strings
# public, private, 0, 0392a0, 1234, 2read, 4changes, access, admin, agent, all, cisco, cluster, community, default, enable, guest, hello, ibm, manager, monitor, netman, network, none, openview, pass, password, proxy, read, read-only, readwrite, root, router, secret, security, snmp, snmpd, solaris, sun, superuser, switch, system, test, world, write
```

##### Redis（智能家居后端、IoT数据存储）

```bash
# Redis通常无用户名，仅密码
hydra -l default -P {passlist} -t 4 {target} redis

# 常见弱密码：空密码、foobared、redis、password、123456
```

##### MQTT（智能家居消息中间件）

```bash
# MQTT无原生hydra模块，使用自定义脚本检测
# 方法：使用mosquitto客户端尝试连接

# 检测无认证
curl -s --max-time 3 telnet://{target}:1883 || echo "端口不可达"

# 检测常见弱口令（需安装mosquitto-clients）
for pass in "" "password" "123456" "admin" "mqtt" "public"; do
  mosquitto_pub -h {target} -t "test" -m "test" -u admin -P "$pass" --max-time 3 2>/dev/null && \
    echo "[HIT] admin:$pass" && break
done
```

#### 4.5.4 IoT设备审计安全参数建议

> ⚠️ IoT设备性能有限，参数不当可能导致设备崩溃或服务中断。

| 参数 | 建议值 | 说明 |
|------|--------|------|
| `-t` 线程数 | 1-4 | IoT设备建议≤4，路由器/摄像头建议2 |
| `-W` 等待间隔 | 2-5秒 | 防止触发暴力破解防护和账号锁定 |
| `-f` 首次命中停止 | ✅ 建议开启 | 发现一组即停，减少对设备冲击 |
| `-e nsr` 额外检查 | ✅ 建议开启 | n=空密码，s=用户名=密码，r=反向登录 |
| `-o` 结果输出 | ✅ 必须指定 | 结果保存到文件 |
| `-M` 批量目标 | 可选 | 对多台同类型设备批量审计 |
| 超时控制 | 每台设备≤15分钟 | 避免长时间占用 |

#### 4.5.5 审计结果记录格式

每台设备的审计结果保存为 `hydra_audit_{ip}_{service}.txt`：

```
==============================
Hydra 口令审计结果
==============================
目标: 192.168.1.1
服务: http-post-form
端口: 80
设备类型: 路由器/网关
品牌: 中兴
审计时间: 2026-04-09 20:30:00
字典策略: 品牌定向 + 设备类型通用
尝试次数: 15/50
耗时: 45秒
------------------------------
[结果] 发现弱口令 ⚠️
用户名: useradmin
密码: {密码已脱敏}
风险等级: 🔴 Critical
------------------------------
修复建议:
1. 立即修改默认密码
2. 使用强密码（8位以上，含大小写字母+数字+特殊字符）
3. 如支持，启用双因素认证
==============================
```

#### 4.5.6 批量审计脚本模板

对内网所有IoT设备自动执行口令审计：

```bash
#!/bin/bash
# 橘猫看家 - IoT批量口令审计脚本
# 用法: ./iot_credential_audit.sh <network> <output_dir>

NETWORK=$1
OUTDIR=$2
THREADS=2
WAIT=3
TIMEOUT=900  # 15分钟/设备

mkdir -p "$OUTDIR/hydra_results"

# 从资产发现结果中读取设备列表
# 格式: IP 端口 服务类型 设备类型 品牌
while read -r ip port service devtype brand; do
  echo "[🐱] 审计目标: $ip:$port ($service / $devtype / $brand)"
  
  # 根据设备类型选择字典
  userlist="${OUTDIR}/dicts/iot_users_${devtype}.txt"
  passlist="${OUTDIR}/dicts/iot_passwords_${devtype}.txt"
  
  # 如果品牌已知，优先使用品牌定向字典
  if [ -n "$brand" ] && [ -f "${OUTDIR}/dicts/iot_passwords_${brand}.txt" ]; then
    passlist="${OUTDIR}/dicts/iot_passwords_${brand}.txt"
  fi
  
  # 根据服务类型选择hydra模块
  case $service in
    http|https)
      hydra -L "$userlist" -P "$passlist" -t $THREADS -W $WAIT -f \
        -o "$OUTDIR/hydra_results/${ip}_http.txt" \
        -e nsr "$ip" http-get / 2>/dev/null
      ;;
    http-form)
      hydra -L "$userlist" -P "$passlist" -t $THREADS -W $WAIT -f \
        -o "$OUTDIR/hydra_results/${ip}_http_form.txt" \
        -e nsr "$ip" http-post-form "{login_path}:user=^USER^&pass=^PASS^:failed"
      ;;
    telnet)
      hydra -L "$userlist" -P "$passlist" -t $THREADS -W $WAIT -f \
        -o "$OUTDIR/hydra_results/${ip}_telnet.txt" \
        -e nsr "$ip" telnet
      ;;
    ssh)
      hydra -L "$userlist" -P "$passlist" -t $THREADS -W $WAIT -f \
        -o "$OUTDIR/hydra_results/${ip}_ssh.txt" \
        -e nsr "$ip" ssh
      ;;
    smb)
      hydra -L "$userlist" -P "$passlist" -t 1 -W $WAIT -f \
        -o "$OUTDIR/hydra_results/${ip}_smb.txt" \
        -e nsr "$ip" smb
      ;;
    ftp)
      hydra -L "$userlist" -P "$passlist" -t $THREADS -W $WAIT -f \
        -o "$OUTDIR/hydra_results/${ip}_ftp.txt" \
        -e nsr "$ip" ftp
      ;;
    *)
      echo "[⚠️] 跳过未知服务类型: $service"
      ;;
  esac
  
  echo "[✅] 完成: $ip"
done < "$OUTDIR/assets/asset_list.txt"

echo "[🐱] 全部审计完成，结果保存在: $OUTDIR/hydra_results/"
```

#### 4.5.7 报告集成

Hydra审计结果将自动集成到两类报告中：

**检测报告（HTML）中新增**：
- 每台设备的口令审计结果
- 弱口令统计表格（IP/服务/用户名/风险等级/修复建议）
- 口令强度评估

**验证报告（PDF）中新增**：
- 审计过程详情（使用的字典、尝试次数、耗时）
- 命中凭证的完整验证过程
- 密码强度分析和改进建议

---

### 阶段5：报告生成（Reporting）

**目标**：输出两类专业报告。

#### 5.1 检测报告（HTML格式）

**文件名**：`IoT安全检测报告_{日期}.html`

**结构**：
```html
报告包含以下章节：
1. 封面（标题、日期、测试范围、测试人员）
2. 执行摘要（关键发现统计、风险评级、高危设备列表）
3. 测试范围与方法（工具清单、测试方法说明）
4. 资产清单（设备列表表格，含IP/类型/端口/风险等级）
5. 漏洞详情（逐个漏洞详细描述）
   - 漏洞名称和CVE编号（如有）
   - 风险等级（🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low）
   - 影响描述
   - 检测方法和工具
   - 检测输出证据
   - 修复建议
6. 风险评分矩阵（CVSS评分、风险热力图）
7. 修复优先级排序
8. 修复方案详解（含具体命令/步骤）
9. 附录（原始扫描数据、工具版本）
```

**HTML样式要求**：
- 使用内联CSS，支持直接在浏览器打开
- 专业配色（深色标题、表格斑马纹、风险等级颜色编码）
- 响应式布局
- 打印友好

#### 5.2 验证报告（PDF格式）

**文件名**：`IoT安全验证报告_{日期}.pdf`

**结构**：
```
1. 封面（标题、日期、验证范围）
2. 验证摘要（已验证漏洞数量、风险分布）
3. 逐个漏洞验证详情：
   a. 漏洞描述
   b. 验证步骤（逐步骤描述）
   c. 验证命令（完整可复现）
   d. 验证输出（命令行截图/文本）
   e. 攻击路径图（文字描述的完整攻击链）
   f. 可访问和管理的路径列表
   g. 利用难度评估
   h. 成功率评估
4. 综合风险评估
5. 修复验证建议（如何在修复后验证修复效果）
6. 法律声明和免责条款
```

**PDF生成方式**：
使用 HTML → PDF 转换（如 `wkhtmltopdf`、浏览器打印、或 Python `weasyprint`），先生成HTML再转PDF。

---

### 阶段6：修复验证（Remediation）

**目标**：用户完成修复后，验证修复效果。

**动作**：
- 重新执行漏洞检测步骤
- 对比修复前后结果
- 输出修复验证报告
- 标记已修复/未修复/部分修复

---

## 三、报告输出模板

### 检测报告 HTML 模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>家庭IoT安全检测报告 - {date}</title>
<style>
  /* 使用专业安全报告风格 */
  body {{ font-family: -apple-system, 'Segoe UI', sans-serif; margin: 40px; color: #1a1a1a; }}
  h1 {{ color: #d32f2f; border-bottom: 3px solid #d32f2f; padding-bottom: 10px; }}
  h2 {{ color: #1976d2; border-left: 4px solid #1976d2; padding-left: 12px; }}
  table {{ border-collapse: collapse; width: 100%; margin: 16px 0; }}
  th {{ background: #263238; color: white; padding: 10px; text-align: left; }}
  td {{ padding: 8px 10px; border-bottom: 1px solid #e0e0e0; }}
  tr:nth-child(even) {{ background: #f5f5f5; }}
  .critical {{ color: #d32f2f; font-weight: bold; }}
  .high {{ color: #f57c00; font-weight: bold; }}
  .medium {{ color: #fbc02d; font-weight: bold; }}
  .low {{ color: #388e3c; font-weight: bold; }}
  .evidence {{ background: #263238; color: #80cbc4; padding: 16px; border-radius: 6px; font-family: monospace; overflow-x: auto; white-space: pre-wrap; }}
  .score {{ font-size: 48px; font-weight: bold; }}
  .score-critical {{ color: #d32f2f; }}
  .score-high {{ color: #f57c00; }}
  .score-medium {{ color: #fbc02d; }}
  .score-low {{ color: #388e3c; }}
</style>
</head>
<body>
  <!-- 报告内容由技能动态生成 -->
</body>
</html>
```

---

## 四、工具依赖矩阵

### 核心工具（必需）

| 工具 | 安装方式 | 用途 |
|------|---------|------|
| `nmap` | `brew install nmap` | 端口扫描、服务识别、漏洞脚本 |
| `curl` | 系统自带 | HTTP请求、API测试 |
| `openssl` | 系统自带 | SSL/TLS证书分析 |

### 增强工具（推荐）

| 工具 | 安装方式 | 用途 |
|------|---------|------|
| `smbclient` | `brew install samba` | SMB共享测试 |
| `hydra` | `brew install hydra` | 密码审计 |
| `nikto` | `brew install nikto` | Web漏洞扫描 |
| `nuclei` | `brew install nuclei` | 轻量级漏洞扫描与模板化验证 |
| `wkhtmltopdf` | `brew install wkhtmltopdf` | HTML转PDF |
| `aircrack-ng` | `brew install aircrack-ng` | 无线网络安全审计（授权场景） |

### 高级工具（可选）

| 工具 | 安装方式 | 用途 |
|------|---------|------|
| `bettercap` | `go install` | 中间人攻击验证 |
| `responder` | pip/gem install | NTLM捕获验证 |
| `masscan` | `brew install masscan` | 大规模端口扫描 |
| `arpspoof` | `brew install dsniff` | ARP欺骗验证（仅授权内网） |
| `metasploit-framework` | `brew install metasploit` | 轻量级、受控的漏洞验证与已知模块验证 |

---

## 五、风险评分体系

### 评分维度

| 维度 | 权重 | 说明 |
|------|------|------|
| 严重度（Severity） | 30% | 漏洞本身危害程度 |
| 利用难度（Exploitability） | 20% | 攻击者利用该漏洞的难度（越低分越高） |
| 影响范围（Impact） | 30% | 被攻击后的影响程度 |
| 检测难度（Detection） | 20% | 防御方发现攻击的难度 |

### 风险等级划分

| 总分 | 等级 | 颜色 | 响应时间 |
|------|------|------|---------|
| 80-100 | 🔴 极高风险 | 红色 | 立即修复（24h内） |
| 60-79 | 🟠 高风险 | 橙色 | 尽快修复（72h内） |
| 40-59 | 🟡 中等风险 | 黄色 | 计划修复（1周内） |
| 20-39 | 🟢 低风险 | 绿色 | 适时修复（1月内） |
| 0-19 | ⚪ 信息级 | 灰色 | 关注即可 |

---

## 六、设备指纹库（持续扩展）

> 这是看门狗的"大脑"——识别设备并匹配检测策略的知识库。

### 当前已覆盖设备类型（v0.01）

| 设备类型 | 典型端口 | 检测策略 | 验证策略 |
|---------|---------|---------|---------|
| 路由器/网关 | 80, 443, 23 | 默认密码、HTTP明文、固件CVE | 密码捕获、管理路径枚举 |
| IPC摄像头 | 80, 554, 8080 | 默认密码、RTSP访问、CVE | 流访问、配置读取 |
| NAS存储 | 5000, 5001, 445 | SMB、SSL、默认密码 | 降级攻击、共享访问 |
| Windows主机 | 445, 3389 | SMB签名、SMBv1、RDP | SMB中继、空会话 |
| 打印机 | 80, 443, 631, 9100 | 默认密码、IPP | 信息泄露 |
| 智能家居Hub | 80, 443, 1883 | MQTT、API鉴权 | 未授权访问 |

### 扩展计划

| 版本 | 新增设备类型 |
|------|------------|
| v0.02 | 智能音箱、扫地机器人、智能门锁 |
| v0.03 | 智能电视、游戏主机、智能穿戴 |
| v0.04 | 工业IoT、车载设备、无人机 |
| v0.05 | 蓝牙设备、Zigbee设备、Z-Wave设备 |

---

## 七、IoT设备默认凭证库

> 这是橘猫看家的"弹药库"——发现设备后用于弱口令尝试的默认账号密码字典。
>
> **使用原则**：仅用于已授权的安全测试，发现默认凭证后立即报告并建议修改。

### 7.1 路由器/网关默认凭证

| 品牌 | 默认用户名 | 默认密码 | 备注 |
|------|-----------|---------|------|
| **TP-Link** | admin | admin | 国内外市占率最高 |
| **TP-Link** | admin | password | 部分旧型号 |
| **TP-Link** | admin | 空密码 | 部分型号无默认密码 |
| **华为 (Huawei)** | admin | admin | 家用路由器 |
| **华为 (Huawei)** | telecomadmin | admintelecom | 运营商定制版 |
| **华为 (Huawei)** | user | 机身标签 | 光猫版 |
| **中兴 (ZTE)** | admin | admin | 家用路由器 |
| **中兴 (ZTE)** | useradmin | 机身标签 | 光猫版，上次实测发现 |
| **中兴 (ZTE)** | telecomadmin | 机身标签/nE7jA%5m | 运营商超级管理员 |
| **小米 (Mi/Redmi)** | 空 | 序列号(SN) | 贴在路由器底部 |
| **华硕 (ASUS)** | admin | admin | RT系列 |
| **网件 (Netgear)** | admin | password | 全球通用 |
| **网件 (Netgear)** | admin | 1234 | 部分旧型号 |
| **Linksys** | admin | admin | EA系列 |
| **D-Link** | admin | admin | DIR系列 |
| **D-Link** | admin | 空密码 | 部分型号 |
| **腾达 (Tenda)** | admin | admin | AC系列 |
| **腾达 (Tenda)** | admin | 空密码 | 部分型号 |
| **锐捷 (Ruijie)** | admin | admin | 企业级 |
| **H3C** | admin | admin | 企业级 |
| **Cisco** | admin | admin | 企业级路由器 |
| **Cisco** | cisco | cisco | 部分旧型号 |
| **MikroTik** | admin | 空密码 | RouterOS |
| **Ubiquiti** | ubnt | ubnt | UniFi/EdgeRouter |
| **OpenWrt** | root | 空密码 | 开源固件 |

### 7.2 网络摄像头(IPC)默认凭证

| 品牌 | 默认用户名 | 默认密码 | 备注 |
|------|-----------|---------|------|
| **海康威视 (Hikvision)** | admin | 12345 | 国内市占率第一，极常见 |
| **海康威视 (Hikvision)** | admin | admin | 2017年前固件 |
| **海康威视 (Hikvision)** | admin | 123456 | 部分出口型号 |
| **大华 (Dahua)** | admin | admin | 国内市占率第二 |
| **大华 (Dahua)** | admin | 888888 | 部分型号 |
| **大华 (Dahua)** | admin | 666666 | 部分型号 |
| **大华 (Dahua)** | admin | admin123 | 新型号 |
| **宇视 (Uniview)** | admin | 123456 | 国内第三 |
| **宇视 (Uniview)** | admin | admin123 | 部分型号 |
| **天地伟业 (Tiandy)** | admin | admin | 国产品牌 |
| **天地伟业 (Tiandy)** | Admin | Admin | 注意大小写 |
| **萤石 (Ezviz)** | admin | 机身验证码 | 海康子品牌 |
| **华为摄像机** | admin | Admin@123 | 华为IPC |
| **Axis** | root | root | 瑞典品牌，全球高端市场 |
| **Bosch** | service | service | 博世安防 |
| **Bosch** | live | live | 直播账户 |
| **Samsung** | admin | 1111111（7个1） | 三星摄像头 |
| **Samsung** | admin | 4321 | 部分型号 |
| **Vivotek** | root | 空密码 | 台湾品牌 |
| **Hanwha** | admin | 543210 | 原Samsung Techwin |
| **FLIR** | admin | admin | 热成像摄像头 |
| **Amcrest** | admin | admin | 北美市场常见 |
| **Reolink** | admin | 123456 | 消费级摄像头 |

### 7.3 NAS存储默认凭证

| 品牌 | 默认用户名 | 默认密码 | 备注 |
|------|-----------|---------|------|
| **群晖 (Synology)** | admin | 空密码 | 初次启动设置，上次实测发现 |
| **群晖 (Synology)** | admin | admin | 部分旧版DSM |
| **威联通 (QNAP)** | admin | admin | TS系列 |
| **铁威马 (TerraMaster)** | admin | admin | F系列 |
| **海康存储** | admin | 123456 | 海康NAS |
| **西部数据 (WD)** | admin | admin | My Cloud系列 |
| **西部数据 (WD)** | admin | 空密码 | My Book Live |
| **Seagate** | admin | 空密码 | BlackArmor NAS |
| **Asustor** | admin | admin | 华芸NAS |
| **Buffalo** | admin | password | LinkStation |
| **Drobo** | admin | 空密码 | Drobo 5N |
| **Zyxel** | admin | 1234 | NSA系列 |
| **Thecus** | admin | admin | N系列 |

### 7.4 智能家居Hub/网关默认凭证

| 品牌 | 默认用户名 | 默认密码 | 备注 |
|------|-----------|---------|------|
| **HomeAssistant** | 空 | 空 | 本地安装默认无认证 |
| **OpenHAB** | admin | admin | 默认凭证 |
| **Homey** | 空 | 空 | 蓝牙配对，无默认密码 |
| **涂鸦 (Tuya)网关** | admin | admin | 智能家居网关 |
| **Aqara Hub** | 空 | 序列号 | 绿米网关 |
| **米家网关** | 空 | 空密码 | 小米智能网关 |
| **SmartThings** | 空 | 空 | Samsung Hub |
| **Hubitat** | admin | admin | Elevation Hub |
| **Fibaro** | admin | admin | HC3/HC2 |
| **Vera** | admin | admin | VeraPlus/VeraEdge |

### 7.5 打印机/一体机默认凭证

| 品牌 | 默认用户名 | 默认密码 | 备注 |
|------|-----------|---------|------|
| **HP** | admin | 空密码 | LaserJet/OfficeJet |
| **Canon** | admin | 空密码 / canon | imageRUNNER |
| **Canon** | administrator | 空密码 / 12345678 | 部分新型号 |
| **Epson** | admin | 空密码 / EPSON | EcoTank系列 |
| **Brother** | admin | initpass | 激光/喷墨一体机 |
| **Brother** | admin | access | 部分旧型号 |
| **Xerox** | admin | admin / 1111 | AltaLink/VersaLink |
| **Ricoh** | admin | 空密码 | IM系列 |
| **Samsung打印机** | admin | admin | sec-th00000 | 部分型号 |
| **Lexmark** | admin | 空密码 / admin | MS/MX系列 |

### 7.6 智能音箱/语音助手默认凭证

| 品牌 | 默认用户名 | 默认密码 | 备注 |
|------|-----------|---------|------|
| **小爱同学** | 空 | 空密码 | 通过米家APP配对 |
| **天猫精灵** | 空 | 空密码 | 通过淘宝APP配对 |
| **小度音箱** | 空 | 空密码 | 通过百度APP配对 |
| **Sonos** | 空 | 空密码 | 本地API无认证 |
| **HomePod** | 空 | 空密码 | AirPlay配对 |

### 7.7 其他常见IoT设备默认凭证

| 品牌/类型 | 默认用户名 | 默认密码 | 备注 |
|----------|-----------|---------|------|
| **树莓派 (Raspberry Pi)** | pi | raspberry | Raspbian默认 |
| **Arduino Yun** | root | doguino | Yun系列 |
| **IP-KVM** | admin | admin | ATEN/REBUG等 |
| **UPS网络卡** | apc | apc | APC Smart-UPS |
| **智能门锁(WiFi)** | admin | 123456 | 通用弱口令 |
| **扫地机器人** | 空 | 空 | 通常APP控制，无本地密码 |
| **智能电视 (Android TV)** | 空 | 空密码 | ADB默认可连接 |
| **Chromecast** | 空 | 空密码 | 无认证机制 |

### 7.8 通用弱口令组合（适用于所有设备）

> 当品牌默认密码不命中时，使用以下通用弱口令列表进行补充尝试。

**用户名列表**：
```
admin, administrator, root, user, guest, supervisor, operator, 
telecomadmin, superadmin, service, support, test, manager,
监控, 管理员
```

**密码列表**：
```
空密码, admin, password, 123456, 1234, 12345, 123, 
admin123, password123, root, toor, test, guest, default,
888888, 666666, 000000, 111111, 654321, abc123, 
admin@123, Admin@123, P@ssw0rd, passw0rd,
qwerty, 1234567890, 12345678, 123456789,
设备序列号(SN), 设备MAC地址后6位
```

### 7.9 弱口令检测方法

**使用hydra进行自动化检测**：
```bash
# HTTP Basic Auth
hydra -l admin -P {baseDir}/wordlists/iot_passwords.txt {target} http-get /

# HTTP POST 登录表单（路由器常见）
hydra -l admin -P {baseDir}/wordlists/iot_passwords.txt {target} http-post-form "/cgi-bin/luci:username=^USER^&psd=^PASS^:F=failed"

# Telnet 登录
hydra -l admin -P {baseDir}/wordlists/iot_passwords.txt {target} telnet

# SSH 登录
hydra -l root -P {baseDir}/wordlists/iot_passwords.txt {target} ssh

# SMB 登录
hydra -l admin -P {baseDir}/wordlists/iot_passwords.txt {target} smb
```

**使用curl进行快速常见默认密码检测**：
```bash
# 快速检测最常见的5组默认凭证
curl -s -o /dev/null -w "%{http_code}" http://{target}/ -u admin:admin
curl -s -o /dev/null -w "%{http_code}" http://{target}/ -u admin:12345
curl -s -o /dev/null -w "%{http_code}" http://{target}/ -u admin:password
curl -s -o /dev/null -w "%{http_code}" http://{target}/ -u admin:空密码
curl -s -o /dev/null -w "%{http_code}" http://{target}/ -u root:root
```

**使用nmap进行默认凭证检测**：
```bash
# HTTP默认凭证
nmap --script http-default-accounts -p 80,8080 {target}

# SMB默认凭证
nmap --script smb-brute -p 445 {target}

# FTP默认凭证
nmap --script ftp-brute -p 21 {target}
```

---

## 八、输出目录结构

```
ju_mao_IoTGuard_report_{date}/
├── 检测报告_{date}.html          # HTML格式检测报告
├── 验证报告_{date}.pdf           # PDF格式验证报告
├── assets/                       # 资产清单
│   ├── asset_inventory.csv       # CSV格式资产表
│   └── network_map.txt           # 网络拓扑描述
├── scans/                        # 原始扫描数据
│   ├── nmap_discovery.xml        # 主机发现结果
│   ├── nmap_vuln_scan.xml        # 漏洞扫描结果
│   └── ssl_analysis.txt          # SSL分析结果
├── evidence/                     # 验证证据
│   ├── test_1_{device}.txt       # 设备1验证证据
│   ├── test_2_{device}.txt       # 设备2验证证据
│   └── ...
├── analysis/                     # 详细分析
│   ├── analysis_1_{device}.md    # 设备1详细分析
│   └── ...
└── README.md                     # 报告说明
```

---

## 九、使用方式

### 触发指令

用户可通过以下方式触发看门狗：

- `对 {网络范围} 进行IoT安全检测` — 完整6阶段流程
- `扫描 {IP/网段} 的IoT设备` — 仅资产发现
- `验证 {IP} 的 {漏洞类型}` — 仅漏洞验证
- `生成检测报告` — 基于已有数据生成报告
- `修复验证 {IP}` — 验证修复效果

### 流程控制

```
完整检测流程：
1. 确认授权 → 2. 资产发现 → 3. 漏洞检测 → 4. 漏洞验证 → 5. 报告生成 → 6. 修复验证

可单独执行任一阶段，也可执行完整流程。
每个阶段完成后向用户汇报进展。
```

---

## 十、安全红线

1. ❌ **禁止未授权测试** — 必须获得明确书面/口头授权
2. ❌ **禁止破坏性操作** — 不删除数据、不修改配置、不停用服务
3. ❌ **禁止数据外泄** — 测试数据不离开本地环境
4. ❌ **禁止持续驻留** — 不植入后门、不建立持久连接
5. ✅ **必须记录所有操作** — 完整审计日志
6. ✅ **必须报告所有发现** — 不隐瞒任何安全问题
7. ✅ **必须提供修复方案** — 每个漏洞配修复建议

---

## 十一、版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| v0.01 | 2026-04-09 | 初版：昵称「橘猫看家 IoTGuard」，6阶段工作流、6类设备检测策略、50+品牌默认凭证库、Hydra口令审计模块、HTML/PDF双报告输出 |
| v0.02-planning | 2026-04-09 | 规划加入无线安全扩展：Aircrack-ng、Wi‑Fi弱口令字典兼容、arpspoof、轻量 Metasploit、Nuclei 深度模板支持 |

---

## 十二、扩展设计

看门狗采用**模块化架构**，便于持续扩展：

### 扩展方向

1. **设备指纹库扩展** — 新增设备类型的识别和检测策略
2. **漏洞规则库扩展** — 新增CVE检测规则和自定义规则
3. **报告模板扩展** — 新增合规报告、对比报告等模板
4. **工具链扩展** — 集成更多专业工具
5. **自动化程度提升** — 减少人工干预，提升自动化率
6. **攻击路径可视化** — 生成攻击路径图（Graphviz/Mermaid）
7. **持续监控模式** — 定期自动检测，发现变化立即告警
8. **无线安全扩展** — 加入 Aircrack-ng / Wi‑Fi 弱口令字典兼容 / ARP 风险验证
9. **模板化验证扩展** — 加入 Nuclei IoT 模板分发能力
10. **轻量利用验证扩展** — 加入 Metasploit 的受控 `check` 能力

### v0.02 无线与轻量验证扩展计划

**目标**：让橘猫看家从“家庭IoT内网检测”扩展到“家庭无线 + IoT一体化检测”。

#### 计划支持 1：Aircrack-ng（授权无线安全审计）
- 用于已授权家庭 Wi‑Fi 的无线安全检测
- 支持网络发现、加密识别、握手包采集能力评估、WPS检测、离线弱口令审计
- 典型工具链：`airmon-ng`、`airodump-ng`、`aireplay-ng`、`aircrack-ng`
- 输出：SSID/BSSID/信道/加密方式/风险清单/加固建议

#### 计划支持 2：Wi‑Fi弱口令知识库/字典兼容
> 为避免误导到第三方共享密码或未授权接入场景，这里采用“Wi‑Fi弱口令知识库/字典兼容”表述，定位为**授权无线口令审计**。
- 支持按品牌/运营商/SSID 特征生成候选字典
- 支持手机号后缀、宽带账号后缀、设备贴纸信息等家庭常见模式
- 与 `aircrack-ng` 的离线审计联动

#### 计划支持 3：arpspoof（授权MITM风险验证）
- 用于验证内网设备是否易受 ARP 欺骗和明文流量截获影响
- 重点场景：HTTP 路由器后台、NAS 降级访问、摄像头明文 API
- 可与 Wireshark / tcpdump 联动输出证据

#### 计划支持 4：轻量级 Metasploit 支持
- 只做**适度、非破坏性、已知模块级**验证
- 使用边界：
  - ✅ 仅使用 `check` / `verify` / 安全型辅助模块
  - ✅ 仅验证已识别版本对应的已知 CVE
  - ❌ 不做后渗透
  - ❌ 不建立持久化
  - ❌ 不投递破坏性 payload
- 结果仅用于验证报告佐证

#### 计划支持 5：Nuclei 深度模板支持
- 对家庭 IoT 设备、Web 管理端、NAS、摄像头进行轻量快速模板化扫描
- 支持 HTTP 指纹识别、默认页面/敏感路径/弱 TLS/暴露接口检测
- 与资产发现联动，按设备类型自动分发模板
- 适合作为“先广后深”的快速验证层

### 扩展方式

新增设备类型时，只需在「设备指纹库」章节添加：
```markdown
| {设备类型} | {典型端口} | {检测策略} | {验证策略} |
```

新增漏洞规则时，在对应设备类型的检测表中添加检测项即可。

---

*🐱 橘猫看家 v0.01 - 家庭物联网安全守护者*
*由赤焰 🔥 基于实战内网渗透测试经验打造*
