---
title: PHP 代码执行漏洞：成因、四大危险函数利用原理与防御对策
description: 系统梳理 PHP 代码执行漏洞成因，深度解析 eval、assert、preg_replace/e 修饰符、create_function
  四大危险函数的利用原理、攻击案例与防御对策，面向 Web 安全入门与代码审计基础。
category: program-analysis
tags:
- PHP
- 代码执行
- RCE
- eval
- assert
- preg_replace
- create_function
- 代码审计
- Web安全
- 漏洞分析
date: 2024-01-15
updated: '2026-11-20'
---

## 概述

代码执行漏洞是 Web 应用中最危险的漏洞类型之一。PHP 作为广泛使用的服务端脚本语言，提供了多个能够动态执行代码的函数。当开发者未对用户可控输入进行严格过滤便直接传入这些函数时，攻击者即可构造恶意 Payload 实现任意代码执行（RCE），进而完全控制 Web 服务器。

本页面系统梳理 PHP 代码执行漏洞的成因、四大核心危险函数的利用原理与实战案例、代码审计排查方法以及防御加固体系，旨在为 Web 安全入门者与代码审计从业者提供结构化知识基线。

---

## 一、漏洞成因分析

### 核心成因

PHP 内置多个**代码执行类函数**，设计初衷是处理动态数据、模板渲染、动态函数创建等场景。漏洞产生的根本条件为：

| 条件 | 说明 |
|------|------|
| **存在危险函数调用** | 代码中直接或间接调用 `eval()`、`assert()`、`preg_replace()`（配合 `/e` 修饰符）、`create_function()` 等 |
| **用户输入可控** | 函数参数直接或间接来源于 `$_GET`、`$_POST`、`$_REQUEST`、`$_COOKIE`、`$_SERVER` 等超全局变量 |
| **缺乏有效过滤/校验** | 未对输入进行类型限制、白名单校验、特殊字符转义或语法合法性检查 |
| **执行上下文可达** | 危险函数所在代码路径可被外部请求触达（非仅限内部 CLI/定时任务） |

### 典型代码模式

```php
// 典型漏洞模式：直接拼接用户输入
eval($_POST['code']);
assert($_GET['expr']);
preg_replace('/pattern/e', $_GET['replace'], $subject);
create_function('$a,$b', $_GET['body']);
```

### 扩展攻击面

- **变量覆盖** 导致原本不可控变量变为可控：`extract()`、`parse_str()`、`import_request_variables()`、全局变量注册等
- **二次开发/插件机制** 中引入用户自定义代码片段（如模板引擎、规则引擎、动态配置）
- **反序列化魔术方法** (`__wakeup`、`__destruct`、`__toString`) 触发危险函数调用链，参考 [[php伪协议与反序列化利用]]、[[thinkphp5-deserialization-chain-analysis]]

---

## 二、四大危险函数深度解析

### `eval()` — 代码执行的“瑞士军刀”

#### 函数原型
```php
mixed eval ( string $code_str )
```
将 `$code_str` 作为 PHP 代码执行。**返回值**为代码中 `return` 的值，若无 `return` 则返回 `NULL`；代码执行出错返回 `FALSE`。

#### 利用原理
- 接收字符串参数，直接送入 Zend 引擎编译执行
- 执行上下文继承当前作用域，可访问当前所有变量、函数、类
- **无沙箱隔离**，权限等同于当前 PHP 进程

#### 经典攻击案例

**一句话 WebShell**
```php
<?php eval($_POST['cmd']); ?>
```
攻击者 POST `cmd=system('id');` 即可执行任意系统命令。

**变种绕过：动态函数名/编码混淆**
```php
$func = 'ev'.'al';
$func(base64_decode($_POST['payload']));
```

#### 实战关联
- [[php-webshell-fundamentals-chopper-analysis]]：详细记录基于 `eval()` 的中国菜刀/蚁剑/哥斯拉流量交互与免杀对抗
- [[attack-defense-world-beginner-web-writeup]]：第 11 关命令执行利用 `eval`
- [[ctf-show-php-command-execution-bypass-techniques]]：第 9-23 关命令执行绕过技术大全

#### 审计排查关键字
```bash
grep -rn "eval\s*\(" --include="*.php" .
```

---

### `assert()` — 断言伪装的代码执行

#### 函数原型
```php
bool assert ( mixed $assertion [, string $description ] )
```
- PHP 5 / 7.0-：`$assertion` 为字符串时**会被当作 PHP 代码执行**
- PHP 7.1+：默认 `zend.assertions=1`、`assert.exception=0` 时仍执行字符串代码；`zend.assertions=-1`（生产环境推荐）则完全禁用断言求值

#### 利用原理
- 开发者常误以为 `assert()` 仅用于调试断言，忽略其代码执行特性
- 字符串参数直接送入 `eval` 同等执行路径
- **绕过 `disable_functions`**：`assert` 通常不在禁用列表

#### 经典攻击案例

```php
// assert.php?c=phpinfo()
<?php assert($_GET["c"]); ?>
```

**利用 `assert` 绕过 `disable_functions` 执行系统命令**
```php
assert("system('id')");           // 直接执行
assert("eval('system(\"id\")');"); // 嵌套 eval
```

#### 实战关联
- [[ctf-show-php-command-execution-bypass-techniques]]：`assert` / 短标签闭合绕过技术
- [[xd-security-pentest-basic-stage-notes]]：基础阶段代码执行排查清单

#### 审计排查关键字
```bash
grep -rn "assert\s*\(" --include="*.php" .
```

---

### `preg_replace()` + `/e` 修饰符 — 正则替换中的代码执行

#### 函数原型
```php
mixed preg_replace ( mixed $pattern, mixed $replacement, mixed $subject [, int $limit = -1 [, int &$count ]] )
```

#### `/e` 修饰符行为
- **仅 PHP 5.4 及以下** / **PHP 5.5.0+ 弃用** / **PHP 7.0.0+ 移除**
- 当 `$pattern` 包含 `/e` (PREG_REPLACE_EVAL) 时，`$replacement` 会被**作为 PHP 代码执行**，执行结果作为替换字符串
- 执行上下文同 `eval`，可使用 `$0`、`$1` 等引用捕获组

#### 利用原理
```php
// 漏洞代码
echo preg_replace("/test/e", $h, "just test");
// 请求：preg_replace.php?h=phpinfo()
// 结果：执行 phpinfo()，返回值替换 "test"
```

**构造任意代码执行**
```php
// Payload: system('id')
// 正则匹配任意字符，替换为命令执行结果
preg_replace('/.*/e', $_GET['cmd'], 'x');
```

#### 版本差异与绕过
| PHP 版本 | `/e` 支持 | 替代方案 |
|----------|-----------|----------|
| ≤ 5.4 | 原生支持 | — |
| 5.5 - 5.6 | 弃用警告 `E_DEPRECATED` | `preg_replace_callback` |
| ≥ 7.0 | **已移除**，报 `Unknown modifier 'e'` | 仅存在于遗留代码/旧版环境 |

**CTF/实战绕过技巧**：利用 `preg_replace` 回调特性、`create_function` 组合、字符编码混淆，参考 [[attack-defense-world-master-advanced-writeup]]（preg_replace RCE 题目）、[[ctf-show-php-command-execution-bypass-techniques]]。

#### 审计排查关键字
```bash
grep -rn "preg_replace\s*\([^)]*/e" --include="*.php" .
grep -rn "PREG_REPLACE_EVAL" --include="*.php" .
```

---

### `create_function()` — 动态匿名函数构造陷阱

#### 函数原型
```php
string create_function ( string $args, string $code )
```
- 创建一个**匿名函数**（Lambda），返回函数名字符串（如 `"\0lambda_1"`）
- **PHP 7.2.0 弃用**，**PHP 8.0.0 移除**，推荐使用原生匿名函数 `fn() => ...` 或 `function() {}`

#### 利用原理
- `$code` 参数**直接拼入函数体字符串**并 `eval` 定义
- 参数名 `$args` 亦可参与构造，形成双重注入点
- **无需调用即可执行**：定义阶段即触发语法解析，可利用语法闭合注入代码

#### 经典攻击案例

**场景一：调用执行**
```php
// function.php?code=phpinfo();
$vul_get = $_GET["code"];
$newfunc = create_function('$a,$b', $vul_get);
$newfunc(2, M_E);  // 触发执行
```

**场景二：无需调用，定义即执行（语法闭合注入）**
```php
// function.php?code=;}phpinfo();/*
$vul_get = $_GET["code"];
$newfunc = create_function('$a,$b', $vul_get);
// 生成代码相当于：
// function __lambda_func($a,$b) { ; } phpinfo(); /* }
```
语法结构闭合后，`phpinfo();` 成为全局代码，**定义时即执行**。

#### 实战关联
- [[ctf-show-php-command-execution-bypass-techniques]]：`create_function` 绕过技术
- [[php-non-alphanumeric-webshell-construction]]：非字母数字 WebShell 构造中利用动态函数创建

#### 审计排查关键字
```bash
grep -rn "create_function\s*\(" --include="*.php" .
```

---

## 三、代码审计排查方法论

### 静态分析清单

| 步骤 | 动作 | 工具/命令 |
|------|------|-----------|
| 1. 全局危险函数搜索 | `grep -rn "eval\|assert\|preg_replace\|create_function" --include="*.php" .` | grep/ripgrep |
| 2. 变量回溯 | 追踪函数参数来源，判断是否受 `$_GET/$_POST/$_REQUEST/$_COOKIE/$_SERVER` 等污染 | IDE/手工/静态分析器 (Psalm, PHPStan, RIPS) |
| 3. 过滤/校验识别 | 检查是否存在 `is_numeric`、`ctype_alnum`、白名单正则、`htmlspecialchars`、`addslashes` 等防护 | 代码阅读 |
| 4. 上下文可达性分析 | 确认漏洞代码路径可被 Web 请求触达（非仅 CLI/测试脚本） | 路由分析、入口文件梳理 |
| 5. 组合利用链挖掘 | 变量覆盖 (`extract`/`parse_str`/`$$`)、反序列化魔术方法、模板引擎渲染等间接触发 | 关联 [[code-audit-global-protection-blindspots]]、[[php伪协议与反序列化利用]] |

### 常见绕过模式识别

| 绕过类型 | 典型代码特征 | 检测思路 |
|----------|--------------|----------|
| **编码混淆** | `base64_decode`、`gzuncompress`、`str_rot13`、`chr` 拼接 | 识别解码函数链，还原原始 Payload |
| **动态函数名** | `$func='ev'.'al'; $func(...);` | 字符串拼接追踪、变量值静态推导 |
| **变量覆盖** | `extract($_POST); eval($code);` | 搜索 `extract`/`parse_str`/`import_request_variables`/变量变量 `$$` |
| **反序列化触发** | `__destruct` 中 `eval($this->code)` | 关联 [[thinkphp5-deserialization-chain-analysis]]、[[wecenter-v334-phar-deserialization-sqli]] |

### 推荐审计工具链

- **RIPS** / **PHPStan** / **Psalm** — 静态分析引擎，可配置污点追踪规则
- **Fortify** / **Checkmarx** — 商业级 SAST
- **手工 + IDE** — PhpStorm + Xdebug 动态调试验证

---

## 四、防御与加固体系

### 代码层面：源头消除

| 措施 | 实施要点 |
|------|----------|
| **禁用危险函数** | `php.ini`: `disable_functions = eval,assert,create_function,preg_replace,exec,shell_exec,system,passthru,popen,proc_open,pcntl_exec` |
| **禁止 `/e` 修饰符** | 迁移至 `preg_replace_callback`，PHP ≥ 7.0 已强制移除 |
| **使用原生匿名函数** | 替代 `create_function`：`$fn = function($a,$b) { ... };` |
| **严格输入校验** | 白名单校验、类型强制转换 `(int)$_GET['id']`、正则限制格式 |
| **最小权限原则** | Web 进程以非 root 用户运行，禁用危险系统调用 |

### 配置层面：纵深防御

```ini
; php.ini 关键加固项
disable_functions = eval,assert,create_function,exec,shell_exec,system,passthru,popen,proc_open,pcntl_exec,putenv,ini_set,dl,openlog,syslog,readlink,symlink,popepassthru,stream_socket_server,fsockopen,pfsockopen
expose_php = Off
display_errors = Off
log_errors = On
error_log = /var/log/php_errors.log
open_basedir = /var/www/:/tmp/:/var/tmp/
session.cookie_httponly = 1
session.cookie_secure = 1
session.use_strict_mode = 1
```

### 运行时保护：RASP / WAF / 容器化

| 方案 | 作用 |
|------|------|
| **RASP (Runtime Application Self-Protection)** | Hook 危险函数入口，实时拦截恶意参数（如 OpenRASP、百度 OpenRASP、阿里云应用安全） |
| **WAF 规则** | 特征匹配拦截 `eval(`、`assert(`、`base64_decode(` 等高危模式，需结合语义分析降低误报 |
| **容器/沙箱隔离** | 以只读根文件系统、无 `CAP_SYS_ADMIN`、网络命名空间隔离运行 PHP-FPM |
| **审计日志与告警** | 记录所有危险函数调用堆栈，SIEM 关联分析异常调用 |

### 应急响应排查清单

参考 [[security-incident-response-webshell-case-study]]、[[xd-security-incident-response-notes]]：

1. **确认入口**：Web 日志分析异常 POST/GET 参数、User-Agent、Referer
2. **落地样本溯源**：查找可疑 `.php`、`.phtml`、`.user.ini`、`.htaccess`、PHAR 文件
3. **进程/内存检查**：`ps aux`、`lsof -p`、`netstat -antp`、内存马扫描 ([[memory-scanning-tools-evasion-techniques]])
4. **横向影响评估**：数据库、Redis、内网服务、定时任务、SSH 授权密钥
5. **根因修复**：补丁升级、代码修复、配置加固、凭据轮换
6. **复盘报告**：攻击链还原、损失评估、改进措施跟踪

---

## 五、实战演练与靶场推荐

| 靶场/平台 | 相关关卡 | 核心技术点 |
|-----------|----------|------------|
| **CTF-show** | Web 入门 9-23 关 | `eval`/`assert`/`preg_replace/e`/`create_function` 绕过大全 | [[ctf-show-php-command-execution-bypass-techniques]] |
| **攻防世界** | 新手区/高手区 | 命令执行、preg_replace RCE、PHP 反序列化 | [[attack-defense-world-beginner-web-writeup]]、[[attack-defense-world-master-advanced-writeup]] |
| **BUUCTF** | Web 专题 | 代码执行、文件包含、反序列化组合链 | [[buuctf-web-writeup-collection]] |
| **Upload-Labs** | Pass-13~19 | 条件竞争、.htaccess、解析漏洞结合代码执行 | [[upload-labs-file-upload-bypass-writeup]] |
| **Pikachu** | RCE/文件包含/反序列化模块 | `eval`/`assert`/`preg_replace` 实战复现 | [[pikachu-target-writeup-part4]]、[[pikachu-target-writeup-part5]] |
| **XD安全课程** | Day29-30、Day37-39、Day83-85 | RCE、SSRF、反序列化、SSTI、PHP 弱类型绕过 | [[xd-security-csrf-ssrf-rce-notes-day29-30]]、[[xd-security-deserialization-xxe-notes-day37-39]]、[[xd-security-ctf-flag-notes-day83-85]] |

---

## 六、知识图谱交叉引用

### 上游关联（漏洞成因与代码模式）
- [[code-audit-art-series-intro]] — 代码审计方法论总纲，四大漏洞类别定位
- [[code-audit-global-protection-blindspots]] — 全局防护盲点：变量覆盖、编码转换、二次注入等间接导致危险函数参数可控
- [[code-audit-file-operation-vulnerabilities]] — 文件操作漏洞审计，常与代码执行组合利用（写入 WebShell 后 `eval` 连接）
- [[php-file-inclusion-vulnerability]] — LFI/RFI 与 `php://filter`、`php://input` 伪协议配合代码执行
- [[php伪协议与反序列化利用]] — 反序列化魔术方法触发 `eval`/`assert` 链

### 下游关联（利用后渗透与持久化）
- [[php-webshell-fundamentals-chopper-analysis]] — 一句话 WebShell 客户端交互、流量加密、持久化技术（`.user.ini`、PHAR、内存马）
- [[php-webshell-obfuscation-av-evasion]] — WebShell 混淆免杀：算术表达式拆分、XOR 拆分、Unicode 编码绕过
- [[php-non-alphanumeric-webshell-construction]] — 非字母数字 WebShell 构造技术
- [[backdoor-persistence-techniques]] — 后门持久化七大类技术体系
- [[memory-scanning-tools-evasion-techniques]] — 内存扫描对抗：FOLIAGE、Ekko、Inceptor 等 UDRL 技术

### 实战案例与靶场复现
- [[attack-defense-world-beginner-web-writeup]] — 基础命令执行入门
- [[attack-defense-world-master-advanced-writeup]] — `preg_replace/e` RCE 进阶
- [[ctf-show-php-command-execution-bypass-techniques]] — 系统性绕过技术大全
- [[xd-security-pentest-basic-stage-notes]] — 渗透测试基础阶段知识清单
- [[vulnhub-platform-resource-index]] — 实战靶机资源合集

---

## 七、版本演进与兼容性对照表

| 函数 / 特性 | PHP 5.4 | PHP 5.5 | PHP 5.6 | PHP 7.0 | PHP 7.1 | PHP 7.2 | PHP 8.0+ |
|-------------|---------|---------|---------|---------|---------|---------|----------|
| `eval()` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `assert()` 字符串求值 | ✅ | ✅ | ✅ | ✅ | ⚠️ 受 `zend.assertions` 控制 | ⚠️ | ⚠️ |
| `preg_replace /e` | ✅ | ⚠️ `E_DEPRECATED` | ⚠️ | ❌ 移除 | ❌ | ❌ | ❌ |
| `create_function()` | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ 弃用 | ❌ 移除 |
| 推荐替代 | — | — | — | `preg_replace_callback` | — | 原生匿名函数 `fn()` | 原生匿名函数、箭头函数 |

> ⚠️ 遗留代码库迁移建议：优先清理 `create_function` 与 `/e`，其次评估 `assert` 字符串断言是否可改为布尔表达式，最后通过 `disable_functions` 禁用 `eval`/`assert` 并配合 RASP 运行时防护。

---

## 八、总结

PHP 代码执行漏洞虽老但始终高危，核心在于**危险函数 + 可控输入 + 无过滤**的三要素耦合。防御策略应遵循**源头消除 > 配置加固 > 运行时防护 > 应急响应**的纵深防御体系：

1. **代码层**：禁用/替换危险函数、严格白名单校验、消除变量覆盖隐患
2. **配置层**：`disable_functions`、`open_basedir`、错误回显关闭、会话加固
3. **运行时**：部署 RASP、WAF 语义规则、容器化最小权限隔离
4. **审计层**：建立静态分析流水线、定期人工代码审计、CTF/靶场实战演练
5. **应急层**：WebShell 溯源清单、内存马检测、横向影响评估、复盘闭环

掌握四大危险函数的利用原理与绕过技术，既是代码审计入门的必修课，也是红蓝对抗中攻防博弈的核心战场之一。

## 来源

- [360安全应急响应中心-201408-202303_297](../sources/360安全应急响应中心-201408-202303_297.md)
