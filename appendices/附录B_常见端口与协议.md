# 附录B 常见端口与协议速查表

## 一、常用服务端口

| 端口号 | 服务 | 协议 | 说明 | 安全风险 |
|--------|------|------|------|----------|
| 20/21 | FTP | TCP | 文件传输协议 | ⚠️ 明文传输，匿名登录风险，暴力破解 |
| 22 | SSH | TCP | 安全远程登录 | 暴力破解，弱密钥，旧版本漏洞 |
| 23 | Telnet | TCP | 远程终端 | 🔴 明文传输，已淘汰，严重安全风险 |
| 25 | SMTP | TCP | 邮件发送 | 邮件欺骗、中继滥用、信息泄露 |
| 53 | DNS | TCP/UDP | 域名解析 | DNS劫持、DNS隧道、区域传送泄露 |
| 67/68 | DHCP | UDP | 动态主机配置 | DHCP欺骗、中间人攻击 |
| 69 | TFTP | UDP | 简单文件传输 | 🔴 无认证，配置文件泄露 |
| 80 | HTTP | TCP | Web服务 | 🔴 明文传输，Web漏洞（XSS/SQLi/RCE等） |
| 88 | Kerberos | TCP/UDP | 网络认证 | 🔴 Kerberoast、AS-REP Roasting、票据攻击 |
| 110 | POP3 | TCP | 邮件接收 | 明文传输，暴力破解 |
| 111 | RPCbind | TCP/UDP | RPC服务映射 | 信息泄露，远程代码执行 |
| 119 | NNTP | TCP | 网络新闻传输 | 明文传输 |
| 123 | NTP | UDP | 网络时间协议 | NTP放大攻击、时间篡改 |
| 135 | MSRPC | TCP/UDP | Microsoft RPC | 🔴 远程代码执行（永恒之蓝等） |
| 137/138/139 | NetBIOS | TCP/UDP | NetBIOS服务 | 🔴 信息泄露、空会话、SMB中继 |
| 143 | IMAP | TCP | 邮件访问 | 明文传输，暴力破解 |
| 161/162 | SNMP | UDP | 简单网络管理 | 🔴 默认community string，信息泄露 |
| 389 | LDAP | TCP/UDP | 目录服务 | 🔴 匿名绑定、注入、凭据泄露 |
| 443 | HTTPS | TCP | 加密Web服务 | 证书问题、SSL漏洞（Heartbleed等） |
| 445 | SMB | TCP | 文件共享 | 🔴 高危！永恒之蓝(MS17-010)、横向移动 |
| 465/587 | SMTPS | TCP | 加密邮件 | 证书问题 |
| 512/513/514 | R-Commands | TCP | 远程命令 | 🔴 rsh/rlogin/rexec，信任关系利用 |
| 554 | RTSP | TCP | 实时流媒体 | 认证绕过、缓冲区溢出 |
| 636 | LDAPS | TCP | 加密LDAP | 证书验证问题 |
| 873 | rsync | TCP | 文件同步 | 🔴 匿名访问、数据泄露 |
| 993/995 | IMAPS/POP3S | TCP | 加密邮件 | 证书问题 |
| 1080 | SOCKS | TCP | 代理服务 | 开放代理滥用、匿名访问 |
| 1099 | RMI | TCP | Java远程方法调用 | 🔴 远程代码执行 |
| 1433 | MSSQL | TCP | SQL Server数据库 | 🔴 弱密码、SQL注入、远程代码执行 |
| 1434 | MSSQL Monitor | UDP | SQL Server Browser | 信息泄露 |
| 1521 | Oracle | TCP | Oracle数据库 | 🔴 弱密码、TNS Listener漏洞 |
| 1723 | PPTP | TCP | VPN隧道 | 弱加密、MS-CHAP破解 |
| 2049 | NFS | TCP/UDP | 网络文件系统 | 🔴 未授权挂载、权限提升 |
| 2181 | ZooKeeper | TCP | 分布式协调服务 | 🔴 未授权访问、信息泄露 |
| 2375/2376 | Docker API | TCP | Docker守护进程 | 🔴 容器逃逸、宿主机接管 |
| 3306 | MySQL | TCP | MySQL数据库 | 🔴 弱密码、UDF提权、SQL注入 |
| 3389 | RDP | TCP | 远程桌面 | 🔴 暴力破解、BlueKeep(CVE-2019-0708) |
| 4443 | HTTPS Alt | TCP | 备用HTTPS | Web漏洞 |
| 5432 | PostgreSQL | TCP | PostgreSQL数据库 | 🔴 弱密码、远程代码执行 |
| 5900 | VNC | TCP | 虚拟网络计算 | 🔴 弱认证、明文传输、未授权访问 |
| 5985/5986 | WinRM | TCP | Windows远程管理 | 🔴 远程命令执行、横向移动 |
| 6379 | Redis | TCP | 内存数据库 | 🔴 未授权访问、写SSH公钥、RCE |
| 6660-6669 | IRC | TCP | 互联网中继聊天 | C2通信渠道 |
| 8000 | HTTP Alt | TCP | 备用HTTP | Web漏洞 |
| 8080 | HTTP Proxy | TCP | HTTP代理/Web服务 | Web漏洞、开放代理 |
| 8443 | HTTPS Alt | TCP | 备用HTTPS | Web漏洞 |
| 8888 | HTTP Alt | TCP | Jupyter/备用Web | 🔴 Jupyter未授权RCE |
| 9090 | Prometheus | TCP | 监控服务 | 信息泄露 |
| 9200 | Elasticsearch | TCP | 搜索引擎 | 🔴 未授权访问、数据泄露 |
| 9300 | ES Transport | TCP | ES节点通信 | 未授权访问 |
| 11211 | Memcached | TCP/UDP | 缓存服务 | 🔴 未授权访问、放大攻击 |
| 27017 | MongoDB | TCP | 文档数据库 | 🔴 未授权访问、数据泄露 |
| 50000 | SAP | TCP | SAP系统 | SAP漏洞利用 |
| 50070 | HDFS | TCP | Hadoop分布式文件系统 | 🔴 未授权访问、远程代码执行 |

## 二、高危端口汇总

以下端口在实战中最常被利用，应重点关注：

| 风险等级 | 端口 | 原因 |
|----------|------|------|
| 🔴 极高危 | 445 (SMB) | 永恒之蓝、横向移动首选 |
| 🔴 极高危 | 3389 (RDP) | BlueKeep、暴力破解 |
| 🔴 极高危 | 6379 (Redis) | 默认无认证，可写文件RCE |
| 🔴 极高危 | 27017 (MongoDB) | 默认无认证 |
| 🔴 极高危 | 2375 (Docker) | 容器逃逸，宿主机接管 |
| 🔴 极高危 | 5900 (VNC) | 弱认证机制 |
| 🔴 极高危 | 135 (MSRPC) | 远程代码执行 |
| ⚠️ 高危 | 22 (SSH) | 暴力破解 |
| ⚠️ 高危 | 3306 (MySQL) | 弱密码 |
| ⚠️ 高危 | 1433 (MSSQL) | 弱密码、xp_cmdshell |
| ⚠️ 高危 | 88 (Kerberos) | AD攻击基础 |
| ⚠️ 高危 | 161 (SNMP) | 默认community string |
| ⚠️ 高危 | 9200 (Elasticsearch) | 数据泄露 |

## 三、常用协议对照

| 协议 | 全称 | 默认端口 | 安全版本/替代 |
|------|------|----------|---------------|
| FTP | File Transfer Protocol | 21 | SFTP (22) / FTPS (990) |
| HTTP | HyperText Transfer Protocol | 80 | HTTPS (443) |
| Telnet | Telecommunication Network | 23 | SSH (22) |
| SMTP | Simple Mail Transfer Protocol | 25 | SMTPS (465/587) |
| POP3 | Post Office Protocol v3 | 110 | POP3S (995) |
| IMAP | Internet Message Access Protocol | 143 | IMAPS (993) |
| LDAP | Lightweight Directory Access Protocol | 389 | LDAPS (636) |
| SNMP | Simple Network Management Protocol | 161 | SNMPv3 |
| RDP | Remote Desktop Protocol | 3389 | NLA + TLS |
| VNC | Virtual Network Computing | 5900 | VNC over SSH隧道 |

> **提示**: 安全审计时优先扫描高危端口，使用 `nmap -sV --top-ports 1000 <目标>` 快速识别开放服务。
