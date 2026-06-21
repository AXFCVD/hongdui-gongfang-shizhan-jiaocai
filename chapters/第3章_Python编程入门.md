---
title: "Python 编程入门"
author: AXFCVD
difficulty: ⭐
type: 基础验证型
prerequisites: "第1章"
word_count: ~2.5万字
file_size: 34889 bytes
last_updated: 2026-06-21
---
# 第3章 Python编程入门

> ⭐ | 基础验证型 | 前置依赖：第1章 | 预计2.5万字

---

## 引子：一个脚本干掉一下午的活

小王是某公司的安全实习生。领导让他检查50台服务器的SSH配置是否安全——逐台登录、查看配置、记录结果。手动做？一下午。

老同事小李看了他一眼，打开终端敲了10分钟Python脚本，跑了3分钟，50台服务器的检查报告就出来了。

小王惊呆了："这也行？"

小李说："不会写脚本的安全工程师，永远只能当'人肉工具'。"

这就是你学Python的原因：**它不是让你变成程序员，而是让你从重复劳动中解放出来，把时间花在真正需要脑子的地方。**

---

## 本章你将学到

- Python基础语法——变量、条件、循环（从零开始，不跳步）
- 函数与模块——把代码组织成可复用的"工具"
- 文件操作——读写文件、处理CSV和JSON（安全日志分析的基础）
- 网络编程——用Python发HTTP请求、建立Socket连接
- 正则表达式——在海量文本中精准提取信息
- 异常处理——让你的脚本不会因为一个小错误就崩溃

---

## 3.1 为什么要学Python——安全工具链中的Python生态

### 安全圈的"通用语"

Python在安全领域的地位，就像英语在国际交流中的地位——你可以不说，但你很难避开。

| 知名安全工具 | 用途 | Python？ |
|-------------|------|---------|
| SQLMap | SQL注入自动化 | ✅ 纯Python |
| Impacket | Windows协议攻击 | ✅ 纯Python |
| Pwntools | CTF/Pwn开发 | ✅ Python库 |
| Scapy | 网络包构造 | ✅ Python库 |
| BloodHound | 域环境分析 | ✅ 数据收集用Python |
| Nmap脚本引擎 | 虽然Nmap是C++，但NSE脚本用Lua | 部分 |
| Metasploit | Ruby写的，但也有Python模块 | 部分 |

**为什么是Python而不是别的语言？**
- **语法简单**：接近英语自然表达，零基础也能快速上手
- **库丰富**：网络安全需要的功能几乎都有现成的库
- **跨平台**：Kali、Ubuntu、Windows都能跑
- **社区大**：遇到问题Google一下就有答案
- **胶水语言**：可以轻松调用系统命令、连接数据库、发网络请求

> **【老司机提示】**
> 不要被"编程"两个字吓到。你不需要成为Python高手，只需要学会基本语法和几个常用库，就能写出实用的安全脚本。就像你不需要成为厨师也能学会做几道菜一样。

---

## 3.2 第一个Python程序——解释器、IDE选择、print与input

### Python的两种运行方式

**方式1：交互模式（REPL）——边敲边看结果**

```bash
$ python3
Python 3.11.0 (main, Oct 24 2022)
>>> print("Hello, Hackers!")
Hello, Hackers!
>>> 1 + 1
2
>>> exit()
```

适合快速测试单行代码。`>>>` 是Python的提示符，你在它后面输入代码。

**方式2：脚本模式——写成文件运行**

```bash
# 创建文件
cat > hello.py << 'EOF'
#!/usr/bin/env python3
print("Hello, Hackers!")
print("我叫", end="")
name = input("你叫什么名字？")
print(f"欢迎你，{name}！")
EOF

# 运行
python3 hello.py
```

> **【老司机提示】**
> Kali自带Python3，直接用 `python3` 命令。注意是 `python3` 不是 `python`——有些系统中 `python` 指向Python2（已经淘汰了）。

### print——让程序说话

`print()` 是最基本的输出函数，把括号里的内容显示在屏幕上：

```python
# 输出文字（用引号括起来）
print("Hello World")

# 输出数字（不需要引号）
print(42)

# 输出多个内容（用逗号分隔，会自动加空格）
print("端口", 80, "开放")

# 格式化输出（f-string，推荐用法）
port = 80
service = "HTTP"
print(f"端口 {port} 运行着 {service}")

# 不换行输出（默认print会换行，end="" 可以不换行）
print("正在扫描", end="")
print("...", end="")
print("完成")
```

输出：
```
Hello World
42
端口 80 开放
端口 80 运行着 HTTP
正在扫描...完成
```

### input——让程序接收输入

```python
name = input("请输入你的名字：")
print(f"你好，{name}！")

target = input("请输入目标IP：")
print(f"即将扫描 {target}")
```

`input()` 会暂停程序，等用户输入内容并按回车。括号里的文字是提示信息。用户输入的内容会被存到等号左边的变量中。

---

## 3.3 数据类型与变量——字符串、整数、列表、字典、元组

### 变量：给数据贴标签

变量就像一个盒子，你把数据放进去，然后给盒子贴个标签（变量名），以后用标签就能找到数据。

```python
target_ip = "192.168.1.100"    # 字符串（用引号）
port = 80                       # 整数（不用引号）
is_alive = True                 # 布尔值（True/False）

print(f"目标：{target_ip}:{port}")
print(f"是否在线：{is_alive}")
```

**变量命名规则：**
- 只能包含字母、数字、下划线
- 不能以数字开头
- 区分大小写（`name` 和 `Name` 是不同变量）
- 有意义的名字（`target_ip` 好，`x` 差）

### Python的基本数据类型

| 类型 | 示例 | 说明 |
|------|------|------|
| `str`（字符串） | `"hello"`, `'192.168.1.1'` | 文本，用引号包裹 |
| `int`（整数） | `42`, `80`, `-1` | 没有小数点的数 |
| `float`（浮点数） | `3.14`, `0.5` | 有小数点的数 |
| `bool`（布尔） | `True`, `False` | 真或假 |

**类型转换：**
```python
# input() 永远返回字符串！
port_str = input("请输入端口：")  # 用户输入 "80"
port_int = int(port_str)           # 转成整数 80
print(port_int + 1)                # 81

# 整数转字符串
count = 42
print("共发现 " + str(count) + " 个开放端口")
```

> **【老司机提示】**
> `input()` 返回的永远是字符串。如果你要做数学运算，必须先用 `int()` 或 `float()` 转换。这是新手最常犯的错误之一：
> ```python
> a = input("输入数字：")  # 输入 5
> b = input("输入数字：")  # 输入 3
> print(a + b)              # 输出 "53"（字符串拼接）而不是 8！
> print(int(a) + int(b))    # 输出 8（数学运算）
> ```

### 字符串操作

字符串是安全脚本中最常用的数据类型——日志、URL、命令输出都是字符串。

```python
# 创建字符串
target = "192.168.1.100"
url = "https://www.example.com/login"

# 字符串拼接
full_target = target + ":80"      # "192.168.1.100:80"

# 字符串长度
print(len(target))                 # 13

# 切片（从0开始数）
print(target[0:7])                 # "192.168"（取第0到第6个字符）

# 查找子串
print("168" in target)             # True
print(target.startswith("192"))    # True
print(target.endswith(".100"))     # True

# 分割
ip_parts = target.split(".")       # ["192", "168", "1", "100"]
print(ip_parts[0])                 # "192"

# 替换
log = "Failed password for root from 192.168.1.100"
clean_log = log.replace("root", "admin")

# 去除空白
user_input = "  admin  "
print(user_input.strip())          # "admin"

# 大小写
print("SQLMAP".lower())            # "sqlmap"
print("error".upper())             # "ERROR"

# 格式化（f-string，最推荐）
ip = "192.168.1.100"
port = 22
print(f"扫描 {ip} 的端口 {port}")  # "扫描 192.168.1.100 的端口 22"
```

### 列表（list）：有序的数据集合

列表就像一个有序的收纳柜，可以放任意数量的元素。

```python
# 创建列表
ports = [21, 22, 80, 443, 3306, 8080]
targets = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]
mixed = ["admin", 80, True, 3.14]   # 可以混合类型

# 访问元素（从0开始）
print(ports[0])        # 21（第一个）
print(ports[-1])       # 8080（最后一个）
print(ports[1:4])      # [22, 80, 443]（切片）

# 添加元素
ports.append(9090)     # [21, 22, 80, 443, 3306, 8080, 9090]

# 删除元素
ports.remove(8080)     # 删除值为8080的元素

# 列表长度
print(len(ports))      # 6

# 检查元素是否存在
print(80 in ports)     # True
print(8080 in ports)   # False

# 排序
ports.sort()           # 升序排列
ports.reverse()        # 反转

# 遍历列表
for port in ports:
    print(f"检查端口 {port}")
```

> **【老司机提示】**
> 列表在安全脚本中无处不在：
> - 存放要扫描的IP列表
> - 存放要测试的端口列表
> - 存放日志中的每行记录
> - 存放扫描结果
>
> 记住这个模式：`for item in list:` — 遍历列表是Python中最常见的操作。

### 字典（dict）：键值对的数据集合

字典就像一本通讯录——通过名字（键）查找电话号码（值）。

```python
# 创建字典
service = {
    "port": 80,
    "name": "HTTP",
    "version": "nginx/1.18.0",
    "is_secure": False
}

# 访问值
print(service["port"])           # 80
print(service.get("name"))       # "HTTP"
print(service.get("os", "未知")) # 如果键不存在，返回默认值"未知"

# 添加/修改
service["os"] = "Linux"
service["port"] = 8080

# 遍历字典
for key, value in service.items():
    print(f"{key}: {value}")

# 获取所有键和值
print(service.keys())            # dict_keys(['port', 'name', ...])
print(service.values())          # dict_values([80, 'HTTP', ...])
```

**字典在安全中的应用——解析Nmap扫描结果：**

```python
# 模拟Nmap扫描结果
scan_result = {
    "192.168.1.1": {
        "ports": [22, 80, 443],
        "os": "Linux"
    },
    "192.168.1.2": {
        "ports": [80, 3389],
        "os": "Windows"
    }
}

# 遍历结果
for ip, info in scan_result.items():
    print(f"{ip} ({info['os']}): 端口 {info['ports']}")
```

输出：
```
192.168.1.1 (Linux): 端口 [22, 80, 443]
192.168.1.2 (Windows): 端口 [80, 3389]
```

### 元组（tuple）：不可修改的列表

元组和列表类似，但创建后不能修改：

```python
# 创建元组
common_ports = (21, 22, 23, 25, 80, 443, 3306, 3389)

# 访问（和列表一样）
print(common_ports[0])   # 21

# 不能修改！
# common_ports[0] = 99   # 报错：TypeError
```

> **【老司机提示】**
> 什么时候用元组？当你有一组不会改变的数据时（如固定的端口列表、固定的协议号），用元组比列表更安全——防止误修改。实际编程中列表用得更多。

---

## 3.4 流程控制——if/elif/else、for/while、break/continue

### if 条件判断：让程序做选择

```python
port = int(input("请输入端口号："))

if port < 1024:
    print("这是知名端口（0-1023）")
elif port < 49152:
    print("这是注册端口（1024-49151）")
else:
    print("这是动态端口（49152-65535）")
```

**比较运算符：**
| 运算符 | 含义 | 示例 |
|--------|------|------|
| `==` | 等于 | `port == 80` |
| `!=` | 不等于 | `status != "open"` |
| `>` | 大于 | `count > 100` |
| `<` | 小于 | `port < 1024` |
| `>=` | 大于等于 | `score >= 60` |
| `<=` | 小于等于 | `retry <= 3` |

**逻辑运算符：**
```python
# and：两个条件都满足
if port >= 1 and port <= 1024:
    print("知名端口")

# or：满足一个就行
if status == "open" or status == "filtered":
    print("端口可能开放")

# not：取反
if not is_secure:
    print("警告：连接不安全！")
```

**安全实战：判断端口状态**
```python
import subprocess

target = "192.168.1.1"
port = 22

# 用Python执行系统命令检查端口
result = subprocess.run(
    ["nc", "-z", "-w1", target, str(port)],
    capture_output=True
)

if result.returncode == 0:
    print(f"[+] 端口 {port} 开放")
else:
    print(f"[-] 端口 {port} 关闭")
```

### for 循环：重复执行

```python
# 遍历列表
ports = [21, 22, 80, 443, 3306]
for port in ports:
    print(f"扫描端口 {port}")

# 遍历字典
services = {22: "SSH", 80: "HTTP", 443: "HTTPS"}
for port, name in services.items():
    print(f"端口 {port}: {name}")

# range() 生成数字序列
for i in range(1, 11):    # 1到10
    print(f"第 {i} 次尝试")

# 嵌套循环（扫描多个IP的多个端口）
targets = ["192.168.1.1", "192.168.1.2"]
ports = [22, 80, 443]
for ip in targets:
    for port in ports:
        print(f"扫描 {ip}:{port}")
```

### while 循环：条件满足就继续

```python
# 重试机制
retry = 0
max_retry = 3
while retry < max_retry:
    print(f"第 {retry + 1} 次尝试连接...")
    # 这里放连接代码
    retry += 1

print("达到最大重试次数")
```

### break 和 continue

```python
# break：立即退出循环
for port in range(1, 65536):
    if port == 80:
        print("找到端口80，停止扫描")
        break

# continue：跳过本次，继续下一次
for port in range(1, 101):
    if port % 2 != 0:    # 跳过奇数
        continue
    print(f"偶数端口：{port}")
```

### 实战：批量端口扫描脚本

```python
#!/usr/bin/env python3
# simple_port_scanner.py - 批量端口扫描器
import subprocess
import sys

def scan_port(target, port):
    """检查单个端口是否开放"""
    result = subprocess.run(
        ["nc", "-z", "-w1", target, str(port)],
        capture_output=True
    )
    return result.returncode == 0

def main():
    target = input("请输入目标IP：")
    ports = [21, 22, 23, 25, 80, 443, 445, 3306, 3389, 8080]

    print(f"\n开始扫描 {target}...")
    print("-" * 30)

    open_ports = []
    for port in ports:
        if scan_port(target, port):
            print(f"[+] 端口 {port} 开放")
            open_ports.append(port)
        else:
            print(f"[-] 端口 {port} 关闭")

    print("-" * 30)
    print(f"扫描完成，发现 {len(open_ports)} 个开放端口")
    print(f"开放端口：{open_ports}")

if __name__ == "__main__":
    main()
```

> **【老司机提示】**
> `if __name__ == "__main__":` 是Python的惯用写法，意思是"如果这个文件是直接运行的（不是被别人import的），就执行main()函数"。这让你的脚本既能直接运行，也能被其他脚本导入使用。养成这个习惯。

---

## 3.5 函数与模块——def、参数、返回值、import

### 函数：把代码打包成"工具"

函数就是一个有名字的代码块。你把常用的逻辑打包成函数，需要时直接调用，不用重复写。

```python
# 定义函数
def greet(name):
    """打招呼函数（三引号是文档说明）"""
    print(f"你好，{name}！欢迎来到安全的世界。")

# 调用函数
greet("小王")    # 你好，小王！欢迎来到安全的世界。
greet("小李")    # 你好，小李！欢迎来到安全的世界。
```

### 参数和返回值

```python
# 有返回值的函数
def is_port_open(target, port):
    """检查端口是否开放，返回True/False"""
    import subprocess
    result = subprocess.run(
        ["nc", "-z", "-w1", target, str(port)],
        capture_output=True
    )
    return result.returncode == 0

# 使用返回值
if is_port_open("192.168.1.1", 22):
    print("SSH端口开放！")
else:
    print("SSH端口关闭")
```

### 默认参数

```python
def scan_port(target, port, timeout=1):
    """带默认超时时间的端口扫描"""
    import subprocess
    result = subprocess.run(
        ["nc", "-z", f"-w{timeout}", target, str(port)],
        capture_output=True
    )
    return result.returncode == 0

# 使用默认超时
scan_port("192.168.1.1", 80)         # timeout=1

# 自定义超时
scan_port("192.168.1.1", 80, 5)      # timeout=5
```

### 模块：别人写好的工具

Python的强大在于海量的内置和第三方模块。用 `import` 导入就能使用。

```python
# 导入整个模块
import os
print(os.getcwd())                    # 当前工作目录

# 导入模块中的特定函数
from os.path import exists
if exists("/etc/passwd"):
    print("文件存在！")

# 导入并起别名
import subprocess as sp
result = sp.run(["whoami"], capture_output=True, text=True)
print(result.stdout.strip())

# 第三方模块（需要先安装：pip install requests）
import requests
response = requests.get("http://example.com")
print(response.status_code)           # 200
```

**安全常用模块：**

| 模块 | 用途 | 示例 |
|------|------|------|
| `os` | 系统操作 | `os.system("ls")` |
| `subprocess` | 执行系统命令 | `subprocess.run(["nmap", "-sV", target])` |
| `socket` | 网络连接 | 端口扫描、Banner抓取 |
| `requests` | HTTP请求 | Web漏洞探测 |
| `re` | 正则表达式 | 日志分析、数据提取 |
| `json` | JSON处理 | API交互 |
| `csv` | CSV处理 | 批量数据导入导出 |
| `hashlib` | 哈希计算 | 密码破解、文件校验 |

> **【老司机提示】**
> `os` 和 `subprocess` 的区别：
> - `os.system("command")` — 执行命令，不捕获输出
> - `subprocess.run(["cmd", "arg"], capture_output=True, text=True)` — 执行命令，捕获输出，推荐用法
>
> 实战中 `subprocess.run` 更好用，因为你可以拿到命令的输出然后进一步处理。

---

## 3.6 文件操作——open、read/write、with语句、CSV/JSON处理

### 读写文件

```python
# 读取文件全部内容
with open("/etc/passwd", "r") as f:
    content = f.read()
    print(content)

# 逐行读取（处理大文件时推荐）
with open("/var/log/auth.log", "r") as f:
    for line in f:
        if "Failed password" in line:
            print(line.strip())

# 写入文件
with open("scan_result.txt", "w") as f:      # "w" 覆盖写入
    f.write("扫描结果\n")
    f.write("端口22: 开放\n")

with open("scan_result.txt", "a") as f:      # "a" 追加写入
    f.write("端口80: 开放\n")
```

**`with` 语句的好处：** 自动帮你关闭文件，即使中间出了错也不会忘记关闭。

### 实战：SSH暴力破解检测脚本

```python
#!/usr/bin/env python3
# ssh_brute_detect.py - 检测SSH暴力破解
from collections import Counter

def detect_ssh_brute(log_file, threshold=5):
    """检测SSH暴力破解：同一IP失败超过threshold次就报警"""
    failed_ips = []

    with open(log_file, "r") as f:
        for line in f:
            if "Failed password" in line:
                # 从日志行中提取IP
                # 格式: Failed password for root from 192.168.1.100 port 22 ssh2
                parts = line.split()
                if "from" in parts:
                    ip_index = parts.index("from") + 1
                    ip = parts[ip_index]
                    failed_ips.append(ip)

    # 统计每个IP的失败次数
    ip_count = Counter(failed_ips)

    print("=== SSH暴力破解检测报告 ===")
    for ip, count in ip_count.most_common():
        status = "[!] 疑似暴力破解" if count >= threshold else ""
        print(f"  {ip}: {count}次 {status}")

# 使用
detect_ssh_brute("/var/log/auth.log")
```

### JSON处理

JSON是API和配置文件最常用的数据格式：

```python
import json

# 解析JSON字符串
json_str = '{"name": "nmap", "version": "7.94", "ports": [22, 80, 443]}'
data = json.loads(json_str)      # 字符串 → 字典
print(data["name"])              # "nmap"
print(data["ports"][0])          # 22

# 字典转JSON字符串
result = {"target": "192.168.1.1", "open_ports": [22, 80]}
json_output = json.dumps(result, indent=2, ensure_ascii=False)
print(json_output)

# 读取JSON文件
with open("config.json", "r") as f:
    config = json.load(f)

# 写入JSON文件
with open("scan_result.json", "w") as f:
    json.dump(result, f, indent=2)
```

### CSV处理

```python
import csv

# 读取CSV（如导出的漏洞报告）
with open("vulns.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(f"漏洞: {row['name']} | 严重性: {row['severity']}")

# 写入CSV（如扫描结果）
with open("ports.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["IP", "Port", "Service"])    # 表头
    writer.writerow(["192.168.1.1", 22, "SSH"])
    writer.writerow(["192.168.1.1", 80, "HTTP"])
```

> **【老司机提示】**
> JSON适合存结构化数据（配置、API响应），CSV适合存表格数据（漏洞列表、扫描结果）。渗透测试报告经常需要导出为CSV格式给客户。

---

## 3.7 网络编程基础——socket模块、HTTP请求（requests库）

### socket：网络通信的基础

socket是Python内置的网络通信模块，可以直接建立TCP/UDP连接。

**用socket做端口扫描：**
```python
import socket

def scan_port(target, port, timeout=1):
    """用socket检查端口是否开放"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((target, port))  # 返回0表示成功
        sock.close()
        return result == 0
    except:
        return False

# 扫描
target = "192.168.1.1"
for port in [21, 22, 80, 443, 3306]:
    if scan_port(target, port):
        print(f"[+] {target}:{port} 开放")
    else:
        print(f"[-] {target}:{port} 关闭")
```

**抓取Banner（服务指纹）：**
```python
import socket

def grab_banner(target, port, timeout=2):
    """抓取服务Banner"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        sock.connect((target, port))
        sock.send(b"HEAD / HTTP/1.1\r\nHost: " + target.encode() + b"\r\n\r\n")
        banner = sock.recv(1024).decode(errors="ignore").strip()
        sock.close()
        return banner
    except:
        return None

# 抓取常见端口的Banner
target = "192.168.1.1"
for port in [22, 80, 21]:
    banner = grab_banner(target, port)
    if banner:
        print(f"[+] {port}: {banner[:100]}")  # 只显示前100字符
```

### requests：HTTP请求的瑞士军刀

`requests` 是最流行的HTTP库，比Python内置的urllib好用一百倍。

```bash
# 先安装
pip3 install requests
```

```python
import requests

# GET请求
response = requests.get("http://example.com")
print(response.status_code)    # 200
print(response.text[:200])     # 前200字符的HTML

# 带参数的GET请求
response = requests.get(
    "http://example.com/search",
    params={"q": "admin", "page": 1}
)

# POST请求（登录表单）
response = requests.post(
    "http://example.com/login",
    data={"username": "admin", "password": "123456"}
)

# 自定义请求头
headers = {
    "User-Agent": "Mozilla/5.0",
    "X-Custom": "test"
}
response = requests.get("http://example.com", headers=headers)

# 带Cookie
cookies = {"session": "abc123"}
response = requests.get("http://example.com/admin", cookies=cookies)

# 忽略SSL证书警告
response = requests.get("https://self-signed.example.com", verify=False)
```

### 实战：Web目录扫描器

```python
#!/usr/bin/env python3
# dir_scanner.py - 简单的Web目录扫描器
import requests

def scan_directory(target_url, wordlist):
    """扫描Web目录"""
    found = []
    for word in wordlist:
        url = f"{target_url}/{word}"
        try:
            response = requests.get(url, timeout=3, allow_redirects=False)
            if response.status_code == 200:
                print(f"[200] {url}")
                found.append(url)
            elif response.status_code == 403:
                print(f"[403] {url} (禁止访问)")
                found.append(url)
            elif response.status_code == 301 or response.status_code == 302:
                print(f"[{response.status_code}] {url} → {response.headers.get('Location', '')}")
        except requests.exceptions.RequestException:
            pass
    return found

# 常见目录字典
common_dirs = [
    "admin", "login", "wp-admin", "backup", ".git",
    "robots.txt", "sitemap.xml", ".env", "config",
    "phpinfo.php", "info.php", "test", "api"
]

target = input("请输入目标URL（如 http://192.168.1.1）：")
print(f"\n开始扫描 {target}...\n")
results = scan_directory(target, common_dirs)
print(f"\n发现 {len(results)} 个有效路径")
```

> **【老司机提示】**
> requests库的超时参数 `timeout` 非常重要。如果不设置，脚本可能会因为网络问题无限等待。实战中建议设3-5秒。

---

## 3.8 正则表达式——re模块、常见安全场景中的正则匹配

### 正则表达式：文本搜索的核武器

正则表达式（Regex）是一种强大的模式匹配语法。如果说 `grep` 是搜索文本的瑞士军刀，那正则就是瑞士军刀上的激光瞄准器。

### 基础语法

| 语法 | 含义 | 示例 | 匹配 |
|------|------|------|------|
| `.` | 任意单个字符 | `a.c` | "abc", "a1c", "a c" |
| `*` | 前面的字符出现0或多次 | `ab*c` | "ac", "abc", "abbc" |
| `+` | 前面的字符出现1或多次 | `ab+c` | "abc", "abbc"（不匹配"ac"） |
| `?` | 前面的字符出现0或1次 | `ab?c` | "ac", "abc" |
| `[]` | 字符集 | `[aeiou]` | 任意一个元音字母 |
| `\d` | 数字 | `\d+` | "123", "42" |
| `\w` | 字母/数字/下划线 | `\w+` | "hello", "test_123" |
| `\s` | 空白字符 | `\s+` | 空格、Tab、换行 |
| `^` | 行首 | `^root` | 以root开头的行 |
| `$` | 行尾 | `bash$` | 以bash结尾的行 |
| `{n}` | 前面的字符出现n次 | `\d{4}` | 恰好4位数字 |
| `{n,m}` | 出现n到m次 | `\d{1,3}` | 1到3位数字 |
| `()` | 捕获组 | `(\d+\.\d+\.\d+\.\d+)` | 捕获IP地址 |

### 在Python中使用正则

```python
import re

# 基本匹配
text = "Failed password for root from 192.168.1.100 port 22 ssh2"

# 提取IP地址
ip_pattern = r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'
ip = re.search(ip_pattern, text)
if ip:
    print(f"找到IP: {ip.group()}")    # 192.168.1.100

# findall：找到所有匹配
text = "端口22和端口80和端口443都是开放的"
ports = re.findall(r'端口(\d+)', text)
print(ports)    # ['22', '80', '443']

# 替换
text = "我的密码是 secret123，请不要告诉任何人"
censored = re.sub(r'密码是 \S+', '密码是 ******', text)
print(censored)    # 我的密码是 ******，请不要告诉任何人
```

### 安全场景中的正则

```python
import re

# 1. 从日志中提取所有IP
log = """Jan  1 00:00:01 server sshd[1234]: Failed password for root from 192.168.1.100
Jan  1 00:00:02 server sshd[1234]: Failed password for admin from 10.0.0.50
Jan  1 00:00:03 server sshd[1234]: Accepted password for user from 172.16.0.1"""

ips = re.findall(r'from (\d+\.\d+\.\d+\.\d+)', log)
print(ips)    # ['192.168.1.100', '10.0.0.50', '172.16.0.1']

# 2. 提取URL中的域名
url = "https://www.example.com:8080/path?param=value"
domain = re.search(r'https?://([^/:]+)', url)
if domain:
    print(f"域名: {domain.group(1)}")    # www.example.com

# 3. 匹配邮箱
text = "联系 admin@company.com 或 security@example.org"
emails = re.findall(r'[\w.+-]+@[\w-]+\.[\w.]+', text)
print(emails)    # ['admin@company.com', 'security@example.org']

# 4. 检测SQL注入特征
user_input = "' OR 1=1 --"
sql_patterns = r"('|--|;|union|select|drop|insert|update|delete)"
if re.search(sql_patterns, user_input, re.IGNORECASE):
    print("[!] 检测到SQL注入特征")
```

### 实战：日志分析脚本（用正则提取）

```python
#!/usr/bin/env python3
# log_analyzer.py - Web日志分析
import re
from collections import Counter

def analyze_web_log(log_file):
    """分析Apache/Nginx访问日志"""
    # Apache日志格式正则
    pattern = r'(\d+\.\d+\.\d+\.\d+) - - \[(.+?)\] "(\w+) (.+?) .+?" (\d+)'

    ip_counter = Counter()
    status_counter = Counter()
    attack_urls = []

    with open(log_file, "r") as f:
        for line in f:
            match = re.match(pattern, line)
            if match:
                ip, time, method, url, status = match.groups()
                ip_counter[ip] += 1
                status_counter[status] += 1

                # 检测可疑URL
                if re.search(r'(union|select|\.\.\/|<script|eval)', url, re.IGNORECASE):
                    attack_urls.append((ip, url[:80]))

    # 输出报告
    print("=== Web日志分析报告 ===\n")
    print("访问量TOP 5:")
    for ip, count in ip_counter.most_common(5):
        print(f"  {ip}: {count}次")

    print("\n状态码分布:")
    for status, count in status_counter.most_common():
        print(f"  {status}: {count}次")

    if attack_urls:
        print(f"\n[!] 发现 {len(attack_urls)} 条可疑请求:")
        for ip, url in attack_urls[:10]:
            print(f"  {ip}: {url}")

# 使用
analyze_web_log("/var/log/apache2/access.log")
```

> **【老司机提示】**
> 正则表达式的 `r''` 前缀（raw string）很重要，它告诉Python不要处理字符串中的反斜杠。写正则时养成习惯加上 `r''`，省去很多转义的麻烦。
>
> 正则表达式调试工具推荐：https://regex101.com/ — 在线测试，支持Python语法，还能解释每部分的含义。

---

## 3.9 异常处理与调试——try/except、pdb基础

### 为什么需要异常处理？

没有异常处理的脚本，遇到一个小错误就会直接崩溃：

```python
# 这段代码会在文件不存在时崩溃
f = open("不存在的文件.txt")    # FileNotFoundError!
content = f.read()
```

加上异常处理，脚本就能优雅地应对错误：

```python
try:
    f = open("不存在的文件.txt")
    content = f.read()
except FileNotFoundError:
    print("文件不存在，跳过")
except PermissionError:
    print("没有权限读取")
except Exception as e:
    print(f"发生了未知错误：{e}")
finally:
    print("无论是否出错都会执行（清理工作）")
```

### 常见异常类型

| 异常 | 原因 | 示例 |
|------|------|------|
| `FileNotFoundError` | 文件不存在 | `open("不存在.txt")` |
| `PermissionError` | 权限不足 | 读取/etc/shadow（非root） |
| `ValueError` | 值错误 | `int("abc")` |
| `TypeError` | 类型错误 | `"abc" + 123` |
| `ConnectionError` | 网络连接失败 | 无法连接目标 |
| `TimeoutError` | 超时 | 网络请求超时 |
| `KeyError` | 字典键不存在 | `d["不存在的键"]` |

### 安全脚本中的异常处理

```python
import socket

def safe_scan(target, port, timeout=1):
    """带异常处理的端口扫描"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((target, port))
        sock.close()
        return result == 0
    except socket.timeout:
        print(f"  [!] {target}:{port} 超时")
        return None
    except socket.error as e:
        print(f"  [!] {target}:{port} 错误: {e}")
        return None
    except KeyboardInterrupt:
        print("\n用户中断扫描")
        sock.close()
        exit()

# 使用
result = safe_scan("192.168.1.1", 80)
if result is True:
    print("端口开放")
elif result is False:
    print("端口关闭")
else:
    print("无法确定")
```

### 调试：pdb

当脚本出bug时，Python内置的调试器pdb可以帮你逐行执行代码，查看变量值：

```python
# 方法1：在代码中插入断点
def vulnerable_function():
    x = 10
    breakpoint()         # Python 3.7+，程序会在这里暂停
    y = x / 0            # 除以零
    return y

# 方法2：命令行启动调试器
# python3 -m pdb script.py
```

**pdb常用命令：**
| 命令 | 作用 |
|------|------|
| `n` | 执行下一行 |
| `s` | 进入函数内部 |
| `c` | 继续执行到下一个断点 |
| `p 变量名` | 打印变量值 |
| `q` | 退出调试器 |
| `l` | 显示当前代码 |

> **【老司机提示】**
> 实战中，最常用的调试方法不是pdb，而是 `print()` 大法——在关键位置加 `print()` 输出变量值，看看程序走到哪了、数据对不对。简单粗暴但有效。

---

## 本章小结

| 知识点 | 核心内容 | 安全应用 |
|--------|---------|---------|
| 变量和数据类型 | str/int/list/dict | 存储和处理扫描数据 |
| 流程控制 | if/for/while | 批量扫描、条件判断 |
| 函数和模块 | def/import | 代码复用、调用安全工具库 |
| 文件操作 | open/read/write | 日志分析、报告生成 |
| 网络编程 | socket/requests | 端口扫描、Web探测 |
| 正则表达式 | re模块 | 从日志中提取攻击特征 |
| 异常处理 | try/except | 让脚本更健壮 |

**核心心法：**
- Python不是让你变成程序员，而是让你从重复劳动中解放
- 先能跑起来，再优化——不要追求完美代码
- `print()` 是最简单的调试工具
- 遇到报错不要慌，读错误信息→Google→解决，这是编程的日常

---

## 思考与练习

**练习1：IP扫描脚本**
编写脚本 `ping_scan.py`，接收一个网段（如 `192.168.1`），ping该网段的1-254所有IP，输出在线的主机。

参考答案：
```python
#!/usr/bin/env python3
import subprocess

subnet = input("请输入网段（如 192.168.1）：")
for i in range(1, 255):
    ip = f"{subnet}.{i}"
    result = subprocess.run(["ping", "-c", "1", "-W", "1", ip],
                          capture_output=True)
    if result.returncode == 0:
        print(f"[+] {ip} 在线")
```

**练习2：日志解析**
编写脚本，从 `/var/log/auth.log` 中提取所有失败登录的用户名和IP，统计每个IP失败了多少次。

**练习3：简单Web探测器**
编写脚本，用 `requests` 库访问一个URL列表文件中的所有URL，检查哪些返回200、哪些返回403、哪些无法访问。

**练习4：密码强度检查器**
编写函数 `check_password_strength(password)`，检查密码是否满足：长度>=8、包含大小写字母、包含数字、包含特殊字符。返回一个强度评分。

**思考题5：**
为什么安全脚本中一定要加异常处理？举一个没有异常处理的脚本可能在真实场景中崩溃的例子。

参考答案：比如扫描一个不存在的IP时socket会抛出超时异常；读取日志时文件可能被删除；网络请求时目标可能宕机。没有异常处理的脚本遇到任何一个错误就会停止运行，导致后面的任务全部中断。

---

## 🎁 彩蛋

1. **Python名字的由来**：Python不是蟒蛇的意思——它的创始人Guido van Rossum是BBC喜剧《Monty Python's Flying Circus》的粉丝，用这部剧的名字命名了这门语言。

2. **"Python之禅"**：在Python中输入 `import this`，你会看到Python的设计哲学。其中最著名的一条："There should be one-- and preferably only one --obvious way to do it."（做一件事应该有且只有一种显而易见的方式。）

3. **1行代码的暴力破解检测**：学了本章之后，你可以用1行Python代码统计SSH暴力破解次数：
   `print(len([l for l in open("/var/log/auth.log") if "Failed password" in l]))`

4. **Python彩蛋**：试试在Python交互模式中输入 `import antigravity` — 会打开一个xkcd漫画，画的是一个人飘在空中，旁边有人说"你已经用Python飞起来了"。
