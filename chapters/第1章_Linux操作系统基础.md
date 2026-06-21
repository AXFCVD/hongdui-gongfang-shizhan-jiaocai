---
title: "Linux 操作系统基础"
author: AXFCVD
difficulty: ⭐⭐
type: 基础验证型
prerequisites: "无"
word_count: ~1.5万字
file_size: 18225 bytes
last_updated: 2026-06-21
---
# 第1章 Linux操作系统基础

> ⭐⭐ | 基础验证型 | 前置依赖：无 | 预计1.5万字

---

## 引子：凌晨三点的电话

2017年5月12日，一个叫WannaCry的勒索病毒在全球爆发。150多个国家、30万台电脑被加密，英国医院系统瘫痪。在中国，大量高校、加油站、政府机构中招。

让人意外的是：在这场灾难中，使用Linux系统的机构几乎毫发无损。

不是因为Linux天生免疫病毒，而是因为——用Linux的人，通常更懂自己的系统。

这就是为什么安全从业者必须掌握Linux：它不是一个选择题，而是一个必答题。全球96%的服务器运行Linux，你做渗透测试的Kali是Linux，你搭建靶场的环境是Linux，甚至你手中的安卓手机，内核也是Linux。

---

## 本章你将学到

- Linux文件系统的导航与操作（在服务器里不迷路）
- 用户与权限管理（理解"谁能干什么"）
- 进程管理（发现可疑程序、终止恶意进程）
- 包管理与服务管理（装工具、控服务）
- Shell脚本入门（把重复劳动交给脚本）

---

## 1.1 从一个黑客故事说起——为什么安全从业者必须掌握Linux

### 一个真实的渗透测试场景

小张是一名安全工程师，接到一个渗透测试项目。目标是一台Web服务器。开放了22端口（SSH）和80端口（HTTP）。

小张通过Web漏洞拿到了一个低权限的shell。登录上去一看——Linux系统。

这时候问题来了：
- 查看系统里还有什么用户 → 需要 `cat /etc/passwd`
- 看看自己能执行哪些sudo命令 → 需要 `sudo -l`
- 找找有没有敏感文件 → 需要 `find / -name "*.conf"`
- 看看有没有定时任务可以利用 → 需要 `cat /etc/crontab`

如果这些命令不会，就只能对着黑乎乎的终端发呆。

**这就是Linux在安全领域的真实地位：不是"想不想学"，而是"不得不学"。**

> **【老司机提示】**
> 不要觉得"我是学Web安全的，Linux跟我关系不大"。Web服务器90%跑的是Linux，你拿到shell后的第一件事就是在Linux终端里操作。不会Linux的Web安全工程师，就像不会开车的出租车司机。

---

## 1.2 Linux的前世今生——发行版选择与安装

1991年，芬兰赫尔辛基大学学生Linus Torvalds在Usenet上发了一条消息："我在做一个（免费的）操作系统（只是一个爱好）……"

这个"小爱好"现在运行着全球96%的超级计算机、80%以上的Web服务器、全部安卓手机。

**Linux不是一个人的操作系统，而是一个"内核"。** 各种发行版在内核基础上打包不同的软件。

说人话：Linux内核就像汽车发动机，Ubuntu、Kali就是不同的汽车品牌——发动机相同，外观和用途不同。

| 发行版 | 用途 | 特点 | 推荐 |
|--------|------|------|------|
| **Kali Linux** | 渗透测试 | 预装600+安全工具 | ⭐⭐⭐⭐⭐ |
| **Ubuntu** | 日常/开发 | 用户友好 | ⭐⭐⭐⭐ |
| **Parrot OS** | 渗透测试 | 轻量 | ⭐⭐⭐⭐ |
| **CentOS/Rocky** | 服务器 | 企业级稳定 | ⭐⭐⭐ |

**建议：日常用Ubuntu，练习用Kali。** 两者都是Debian系，命令通用。

| 方式 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| 虚拟机 | 隔离安全，快照恢复 | 性能有损耗 | 首选 |
| WSL2 | 方便 | 网络特殊 | 日常开发 |
| 云服务器 | 随时随地 | 要花钱 | 远程练习 |

> **【老司机提示】**
> 初学者强烈建议用虚拟机。因为你会把系统搞坏——相信我，每个人都会。虚拟机可以随时恢复快照。

### 实验1：安装Kali虚拟机

1. 下载VirtualBox → https://www.virtualbox.org/
2. 下载Kali → https://www.kali.org/get-kali/ → 64-bit ISO
3. 创建虚拟机 → 2048MB内存 → 40GB硬盘
4. 安装Kali → Graphical Install → 选英文（养成习惯）
5. 安装增强功能：`sudo apt update && sudo apt install -y virtualbox-guest-x11 && sudo reboot`

---

## 1.3 文件系统导航——ls、cd、pwd、find、locate

### "我在哪儿？"——Linux的目录结构

Windows有C盘、D盘，Linux只有一个根目录 `/`：

```
/（根目录）
├── bin/    → 基本命令
├── etc/    → 配置文件
├── home/   → 用户目录
├── var/    → 日志（安全分析重点！）
├── tmp/    → 临时文件（攻击者常利用）
├── root/   → root的家目录
├── usr/    → 用户安装的软件
└── opt/    → 第三方软件
```

**安全关联：**
- `/etc/passwd` — 用户信息（攻击者必看）
- `/var/log/` — 系统日志（取证核心）
- `/tmp/` — 任何人可写（攻击者常利用）
- `/etc/shadow` — 密码哈希

### 实验2：基本导航命令

```bash
pwd                    # 我在哪？
ls -la                 # 看详细信息（最常用！）
cd /etc                # 去某个目录
cd ..                  # 上一级
cd ~                   # 家目录
cd -                   # 上次的目录
```

> **【老司机提示】**
> - Tab 自动补全（按两下显示所有匹配）
> - Ctrl+C 终止当前命令（救命键）
> - Ctrl+R 搜索历史命令
> - `history` 查看所有历史

### find — 在系统里大海捞针

```bash
find /etc -name "*.conf"                    # 查找配置文件
find / -perm -4000 -type f 2>/dev/null      # 查找SUID文件（提权关键！）
find / -mtime -1 -type f 2>/dev/null        # 最近24h修改的文件
find / -perm -o+w -type f 2>/dev/null       # 所有人可写的文件
```

| 参数 | 含义 |
|------|------|
| `-name "*.conf"` | 按文件名匹配 |
| `-perm -4000` | 匹配SUID权限位 |
| `-mtime -1` | 最近1天内修改 |
| `-size +100M` | 大于100MB |
| `-type f` | 只找文件 |
| `2>/dev/null` | 丢弃错误信息 |

> **【老司机提示】**
> `find / -perm -4000 -type f` 是渗透测试必用命令。SUID文件以文件所有者权限执行，攻击者找不安全的SUID文件来提权。

### locate — 快速搜索

```bash
locate passwd       # 快速查找（查数据库，比find快）
sudo updatedb       # 更新数据库
which python3       # 查找可执行文件路径
```

---

## 1.4 文件操作三板斧——cat、grep、sed、awk

### cat — 看文件

```bash
cat /etc/passwd         # 查看文件
cat -n /etc/passwd      # 显示行号
```

**安全关联：** `/etc/passwd` 是渗透测试第一个要看的文件：有哪些用户、谁能登录、有没有UID 0的后门账户。

每行格式：`用户名:密码占位:UID:GID:描述:家目录:登录Shell`

### grep — 安全分析的瑞士军刀

如果说只能学一个Linux命令，那必须是 `grep`。

```bash
# 搜索攻击者的IP
grep "192.168.1.100" /var/log/auth.log

# 搜索登录失败
grep "Failed password" /var/log/auth.log

# SSH暴力破解统计（哪个IP尝试最多）
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn
```

| 参数 | 含义 | 示例 |
|------|------|------|
| `-i` | 忽略大小写 | `grep -i "error" log` |
| `-r` | 递归搜索 | `grep -r "password" /etc/` |
| `-n` | 显示行号 | `grep -n "root" /etc/passwd` |
| `-v` | 反向匹配 | `grep -v "nologin" /etc/passwd` |
| `-c` | 只显示匹配行数 | `grep -c "ERROR" app.log` |

**实战：从Web日志找攻击痕迹**
```bash
# SQL注入尝试
grep -i "union\|select\|drop" /var/log/apache2/access.log

# 目录遍历尝试
grep "\.\.\/" /var/log/apache2/access.log

# 扫描器
grep -i "sqlmap\|nikto" /var/log/apache2/access.log
```

> **【老司机提示】**
> grep 的 `-v` 特别有用。看可登录用户：
> `grep -v "nologin\|false" /etc/passwd`

### sed — 批量替换

```bash
sed -i 's/192.168.1.100/192.168.1.200/g' config.conf  # 替换IP
sed -i '/^$/d' file.txt           # 删除空行
sed -i '/^#/d' config.conf        # 删除注释行
sed -n '5,10p' /var/log/syslog    # 只显示第5-10行
```

### awk — 文本处理

```bash
# 提取用户名和shell
awk -F: '{print $1, $7}' /etc/passwd

# UID为0的用户（root等价）
awk -F: '$3==0 {print $1}' /etc/passwd

# 统计日志中每个IP的访问次数
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head -10
```

> **【老司机提示】**
> grep + awk + sort + uniq 是日志分析"四大金刚"，记住这个万能套路：
> `grep "关键词" 日志 | awk '{print $N}' | sort | uniq -c | sort -rn`
> 含义：筛选 → 提取字段 → 排序 → 去重计数 → 按数量排序。

### 管道与重定向

```bash
cat /etc/passwd | grep bash | wc -l    # 统计能登录的用户数
ls > file.txt      # 覆盖写入
ls >> file.txt     # 追加
ls 2>/dev/null     # 丢弃错误输出
find / -perm -4000 2>/dev/null | tee suid_files.txt  # 同时输出到屏幕和文件
```

---

## 1.5 用户与权限管理——chmod、chown、sudo、/etc/passwd

### "你是谁？你能干什么？"

Linux把所有访问者分成三类：
- **所有者（Owner）**：文件的创建者
- **所属组（Group）**：文件所属的用户组
- **其他人（Others）**：除以上两者之外的所有人

每类人有三种权限：
- **r（读）=4**：查看文件内容
- **w（写）=2**：修改文件
- **x（执行）=1**：运行文件

### 解读权限字符串

```
$ ls -la /etc/passwd
-rw-r--r-- 1 root root 2847 Jan  1 00:00 /etc/passwd
```

拆解 `-rw-r--r--`：第1位文件类型 | 2-4位所有者rw-(6) | 5-7位组r--(4) | 8-10位其他r--(4)

| 数字 | 含义 | 用途 |
|------|------|------|
| 755 | rwxr-xr-x | 可执行文件、目录 |
| 644 | rw-r--r-- | 普通文件 |
| 777 | rwxrwxrwx | **极度危险！** |
| 600 | rw------- | 私密文件（如SSH密钥） |

### chmod 和 chown

```bash
chmod +x script.sh            # 添加执行权限
chmod 755 script.sh           # 数字方式
chmod 600 secret.key          # 私密文件
sudo chown root:root /etc/config.conf
```

### SUID — 特殊权限位

```
$ ls -la /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Jan  1 00:00 /usr/bin/passwd
```

注意那个 `s`——这就是SUID。passwd命令需要修改shadow（只有root能写），所以设置了SUID让普通用户也能改密码。

**安全关联：** SUID是提权的经典手法。攻击者找不安全的SUID文件来获得root权限。

### sudo — 临时获取root权限

```bash
sudo apt update        # 以root权限执行
sudo -l                # 渗透测试拿到shell后必做！
sudo su                # 切换到root
```

### /etc/passwd 与 /etc/shadow

passwd中密码字段是 `x`，真正的密码哈希在 `/etc/shadow` 中。

> **【老司机提示】**
> 能读shadow ≈ 接近root。John the Ripper或Hashcat可离线破解。但未经授权破解密码是违法的。

---

## 1.6 进程管理——ps、top、kill

### ps — 查看进程

```bash
ps aux                           # 所有进程
ps aux --sort=-%cpu | head -10   # 按CPU排序（挖矿检测！）
ls -la /proc/PID/exe             # 查看进程对应的可执行文件
cat /proc/PID/cmdline            # 完整命令行
```

### top — 实时监控

`top` 是实时版的 ps。快捷键：
- `M` — 按内存排序
- `P` — 按CPU排序
- `k` — 杀死进程
- `q` — 退出

**安全场景：** CPU 100%且进程名可疑？可能是挖矿木马。

### kill — 终止进程

```bash
kill PID                    # 温和终止（SIGTERM）
kill -9 PID                 # 强制终止（SIGKILL，最后手段）
killall nginx               # 按进程名终止
pkill -f "suspicious"       # 按命令行关键词终止
```

### 后台运行与Job控制

```bash
nmap -sV 192.168.1.0/24 &      # 后台运行
nohup python3 exploit.py &      # 关闭终端也继续运行
jobs                             # 查看后台任务
bg                               # 继续在后台运行
fg                               # 调回前台
```

> **【老司机提示】**
> 渗透测试中经常需要后台运行扫描任务（Nmap、Nuclei等），同时在前台做其他操作。`nohup` 确保任务不会因SSH断开而中断。

---

## 1.7 包管理与服务管理——apt、systemctl

### apt — 软件包管理

```bash
sudo apt update            # 更新软件源（安全加固第一步！）
sudo apt upgrade           # 升级所有软件包
sudo apt install nmap      # 安装工具
sudo apt remove nmap       # 卸载
apt list --installed       # 列出已安装
```

> **【老司机提示】**
> Kali换源（阿里云）：
> `sudo sed -i 's/http.kali.org/mirrors.aliyun.com/g' /etc/apt/sources.list && sudo apt update`

### systemctl — 服务管理

```bash
sudo systemctl start nginx       # 启动
sudo systemctl stop nginx        # 停止
sudo systemctl restart nginx     # 重启
sudo systemctl status nginx      # 查看状态
sudo systemctl enable nginx      # 开机自启
sudo systemctl disable nginx     # 取消开机自启
```

**安全关联：**
```bash
# 查看运行中的服务（发现可疑服务）
systemctl list-units --type=service --state=running

# 禁用不需要的服务
sudo systemctl disable cups
sudo systemctl disable avahi-daemon
```

> **【老司机提示】**
> `enable`/`disable` 控制开机是否自启，`start`/`stop` 控制当前是否运行。两者独立。
> 红队通常不会用systemctl注册后门（太容易被发现），会用更隐蔽的方式（定时任务、进程注入等）。

---

## 1.8 Shell脚本入门——变量、条件、循环

### 第一个脚本

```bash
cat > hello.sh << 'EOF'
#!/bin/bash
echo "Hello, 黑客世界!"
echo "当前用户: $(whoami)"
echo "当前时间: $(date)"
EOF
chmod +x hello.sh && ./hello.sh
```

- `#!/bin/bash` — 告诉系统用bash执行（必须第一行）
- `$(命令)` — 命令替换
- `chmod +x` — 添加执行权限

### 变量

```bash
#!/bin/bash
name="kali"
target="192.168.1.100"
echo "攻击者: $name | 目标: $target"

ip=$(hostname -I | awk '{print $1}')
echo "本机IP: $ip"

read -p "请输入目标IP: " target_ip
echo "即将扫描: $target_ip"
```

注意：等号两边不能有空格！`name="kali"` 正确，`name = "kali"` 错误。

### 条件判断 if

```bash
#!/bin/bash
target="192.168.1.100"
if ping -c 1 -W 1 $target &>/dev/null; then
    echo "[+] $target 在线"
else
    echo "[-] $target 不可达"
fi
```

### 循环

**for — 批量操作：**
```bash
#!/bin/bash
# 批量ping扫描
for ip in 192.168.1.{1..254}; do
    ping -c 1 -W 1 $ip &>/dev/null && echo "[+] $ip 在线"
done
```

```bash
#!/bin/bash
# 批量端口扫描
target="192.168.1.100"
for port in 21 22 80 443 3306 8080; do
    nc -z -w1 $target $port 2>/dev/null && echo "[+] 端口 $port 开放"
done
```

**while — 持续监控：**
```bash
#!/bin/bash
while true; do
    count=$(grep "Failed password" /var/log/auth.log | wc -l)
    echo "$(date): SSH失败次数: $count"
    sleep 60
done
```

### 实验3：安全检查脚本

```bash
#!/bin/bash
# linux_audit.sh — Linux基础安全检查
echo "========== Linux安全检查 =========="
echo "检查时间: $(date)"
echo ""

echo "[*] 当前用户: $(whoami)"

echo ""
echo "[*] UID 0用户（应只有root）:"
awk -F: '$3==0 {print "  "$1}' /etc/passwd

echo ""
echo "[*] 可登录用户:"
grep -v "nologin\|false" /etc/passwd | awk -F: '{print "  "$1}'

echo ""
echo "[*] SUID文件数量: $(find / -perm -4000 -type f 2>/dev/null | wc -l)"

echo ""
echo "[*] 最近24小时修改的配置文件:"
find /etc -mtime -1 -type f 2>/dev/null | head -10

echo ""
echo "[*] 开放的监听端口:"
ss -tlnp 2>/dev/null | grep LISTEN

echo ""
echo "========== 检查完成 =========="
```

> **【老司机提示】**
> Shell脚本不需要很复杂。很多安全工具的原型就是一个简单脚本。先能跑起来再说，不要试图一开始就写出完美的代码。

---

## 本章小结

| 知识点 | 关键命令 | 安全关联 |
|--------|---------|----------|
| 文件导航 | ls, cd, pwd, find, locate | 找到敏感文件 |
| 文件操作 | cat, grep, sed, awk | 日志分析、攻击痕迹 |
| 用户权限 | chmod, chown, sudo | 提权、权限维持 |
| 进程管理 | ps, top, kill | 发现恶意进程 |
| 包管理 | apt, systemctl | 工具安装、服务管控 |
| Shell脚本 | 变量、if、for | 自动化安全任务 |

**核心心法：**
- `ls -la` 和 `grep` 是你最常用的两个命令
- 权限是一切安全问题的根基
- Shell脚本把重复劳动变成一行命令

---

## 思考与练习

**练习1：文件查找**
写一条命令，找到 `/etc` 下所有 `.conf` 文件中包含"password"的文件。

参考答案：`grep -rl "password" /etc/ 2>/dev/null | grep "\.conf"`

**练习2：日志分析**
写一条命令，统计SSH登录失败次数最多的前5个IP。

参考答案：`grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head -5`

**练习3：权限审计**
找到系统中所有"其他人可写"的目录（排除 `/tmp` 和 `/proc`）。

参考答案：`find / -type d -perm -o+w ! -path "/tmp*" ! -path "/proc*" 2>/dev/null`

**练习4：自动化脚本**
编写 `port_scan.sh`，接收IP参数，扫描常见端口（21, 22, 23, 80, 443, 3306, 3389, 8080）。

```bash
#!/bin/bash
if [ -z "$1" ]; then echo "用法: $0 <IP>"; exit 1; fi
for port in 21 22 23 80 443 3306 3389 8080; do
    nc -z -w1 $1 $port 2>/dev/null && echo "[+] 端口 $port 开放" || echo "[-] 端口 $port 关闭"
done
```

**思考题5：**
为什么 `/etc/shadow` 的权限是 `600`，而 `/etc/passwd` 是 `644`？如果把shadow改成644会有什么安全风险？

---

## 🎁 彩蛋：Linux中那些有趣的事

1. **彩蛋命令**：输入 `sl`（需安装）——把ls打成sl时，会有一列火车从屏幕上开过。
2. **sudo的来历**：superuser do。有人戏称"sorry, user died occasionally"。
3. **Linus的脾气**：Linux创始人以邮件列表中怼人闻名。"我是个混蛋，我道歉……我对不够聪明的人没耐心。"
4. **rm -rf /**：一个实习生在生产服务器上敲了这条命令，然后在Slack问"我刚才是不是犯了个错？"——是的，无法挽回的错。