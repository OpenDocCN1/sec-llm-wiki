---
title: Bash readline savestring() 空指针解引用漏洞分析
description: 深度分析 Bash readline 库中 savestring() 函数因未校验 NULL 指针直接调用 strlen() 导致的本地拒绝服务漏洞，涵盖根因溯源、PoC
  复现、补丁细节及变量表查询不一致的深层逻辑缺陷。
category: program-analysis
tags:
- Bash
- readline
- savestring
- NULL指针解引用
- 本地拒绝服务
- 漏洞分析
- 360 SRC
- PoC复现
date: 2014-12-03
updated: '2026-11-20'
---

## 漏洞概述

**影响组件**：Bash readline 库 `savestring()` 函数  
**影响版本**：Bash 4.3 及更早版本（至少可追溯至 Bash 1.14.7）  
**漏洞类型**：空指针解引用 → 本地拒绝服务  
**危害等级**：低危（本地 DoS，需交互式 Shell 触发）  
**发现来源**：360 安全应急响应中心（360 SRC）Bash Fuzz 项目  
**修复状态**：已在最新版本中修复（2014-12-03 披露时已修复）

## 核心缺陷代码

文件：`bash-4.3/lib/readline/savestring.c`（历史版本对应 `bash-1.14.7/lib/readline/readline.c`）

```c
char *savestring (s)
     char *s;
{
  char *ret;

  ret = (char *)xmalloc (strlen (s) + 1);  // 直接对 s 调用 strlen，未做 NULL 校验
  strcpy (ret, s);
  return ret;
}
```

**补丁修复**：

```diff
- ret = (char *)xmalloc (strlen (s) + 1);
+ ret = (char *)xmalloc (NULL == s ? 1 : strlen (s) + 1);
```

## PoC 复现

以下两条命令均可触发崩溃：

```bash
# PoC 1：嵌套命令替换 + declare -i
bash -c '>$(ss=111 declare -i ss )'

# PoC 2：重定向 + 反引号命令替换 + declare -i
bash -c 'vvv=1 unset vvv >>`declare -i vvv`'
```

执行后 Bash 进程因 `SIGSEGV` 退出，典型崩溃栈指向 `savestring → strlen`。

## 根因深度分析

### NULL 指针传播链

调用链路：  
`declare_internal()` → `bind_variable()` → `bind_tempenv_variable()` → `savestring(NULL)` → `strlen(NULL)` → **Crash**

关键节点在 `bind_tempenv_variable()` 中：

```c
var = temporary_env ? hash_lookup (name, temporary_env) : (SHELL_VAR *)NULL;
/* 此处在 temporary_env 中成功查找到变量 "ss"，返回非 NULL */
...
savestring(value);  /* 但随后传入的 value 却为 NULL */
```

### 变量表查询不一致——深层逻辑缺陷

漏洞成因的核心在于 **两处变量查询使用了不同的哈希表**：

| 查询位置 | 查询函数 | 使用的表 | 结果 |
|----------|----------|----------|------|
| `declare_internal()` → `find_variable()` | `find_variable_internal()` | `vc` 表（全局/局部变量表） | **未找到 → 返回 NULL** |
| `bind_tempenv_variable()` | `hash_lookup()` | `temporary_env` 表（临时环境变量表） | **找到 → 返回非 NULL** |

**为何走向不同的表？**  
决策变量 `search_tempenv` 与 `expanding_redir` 交织：

```c
/* find_variable_internal() 的分支条件 */
search_tempenv = force_tempenv || (expanding_redir == 0 && subshell_environment);

/* 而 expanding_redir 在重定向语境下被置 1 */
expanding_redir == 1  →  search_tempenv = 0  →  查询 vc 表（找不到 ss）
```

但在 `bind_tempenv_variable()` 中**固定查询 `temporary_env`**，导致前后判断矛盾，最终将 `NULL` 传入 `savestring()`。

### 关键变量 `expanding_redir` 置位路径

PoC 中的重定向语法（`>`、`>>`、反引号命令替换）触发解析器进入重定向处理流程，将 `expanding_redir` 设为 `1`，从而改变变量查询策略，造成上述不一致。

## 衍生同类问题（彩蛋）

文章指出同一逻辑缺陷在至少两处复现：

| 文件 | 函数/代码片段 | 问题描述 |
|------|---------------|----------|
| `builtins/setattr.def` | `var = bind_variable (name, (char *)NULL, 0);` | 直接传 `NULL` 给 `bind_variable`，后续同理落入 `savestring` |
| `builtins/declare.def` | `var = mkglobal ? bind_global_variable (name, (char *)NULL, 0) : bind_variable (name, (char *)NULL, 0);` | 同上 |
| `variables.c` | `make_variable_value()` 中 `else if (*value)` | 解引用 `NULL` 指针读取首字节 |

## 修复建议与防御启示

1. **防御性编程**：所有对外部可控指针解引用前必须显式校验 `NULL`。
2. **统一变量查询视图**：同一逻辑上下文中，变量查找应使用一致的命名空间/哈希表，避免 `temporary_env` 与 `vc` 表分离导致的语义不一致。
3. **Fuzzing 价值**：该漏洞由 360 SRC “Bash Fuzz 项目”发现，印证了 [[fuzzing-fundamentals|模糊测试]] 在挖掘经典组件深层逻辑漏洞中的有效性；可参考 [[fuzzing-gimp-aflpp-0day-discovery|AFL++ 实战]] 类方法论持续投入。
4. **历史漏洞对比**：Bash 曾因 [[0w1club-training-shellshock-cgi-exploitation|Shellshock (CVE-2014-6271)]] 引发全球风暴，本漏洞虽仅为本地 DoS，但揭示了同一代码库中变量管理、重定向解析的复杂交互面仍存隐患。

## 交叉引用

- [[fuzzing-fundamentals]] — 模糊测试核心概念与方法论
- [[fuzzing-gimp-aflpp-0day-discovery]] — AFL++ 实战挖掘 0day 案例
- [[0w1club-training-shellshock-cgi-exploitation]] — Shellshock 漏洞原理与 CGI 攻击面
- [[vulnhub-doubletrouble-writeup]] — Shellshock + Dirty COW 完整攻击链复现
- [[cve-2014-6271-shellshock-analysis]] — （若存在）Shellshock 根因详解

## 时间线

| 日期 | 事件 |
|------|------|
| 2014-12-03 | 360 SRC 微信公众号发布分析文章，漏洞已报告官方并修复 |
| 2014-12-03+ | Bash 上游合并补丁（`NULL == s ? 1 : strlen(s) + 1`） |

## 参考资料

- 360 安全应急响应中心原文：《Bash 3处本地拒绝服务0day分析》（微信公众号 qihusrc，2014-12-03）
- Bash 源码仓库 `lib/readline/savestring.c` 历史提交记录

## 来源

- [360安全应急响应中心-201408-202303_268](../sources/360安全应急响应中心-201408-202303_268.md)
