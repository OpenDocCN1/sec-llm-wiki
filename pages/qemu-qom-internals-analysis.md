---
title: QEMU QOM (QEMU Object Model) 内部机制深度解析
description: 深度解析 QEMU QOM 的模块注册机制、type_init 宏展开与 constructor 属性行为、module_call_init
  调用链、TypeImpl 哈希表构建、Class 初始化递归逻辑及 TYPE_ISA_SERIAL 继承链实例，涵盖 Type 哈希表构建、Class 初始化与动态转型、Object
  实例创建与属性系统、Realize 机制等核心内容。
category: program-analysis
tags:
- QEMU
- QOM
- Object Model
- TypeInfo
- TypeImpl
- Class Hierarchy
- Object Construction
- Polymorphism
- Virtualization
- Source Code Analysis
date: 2024-01-15
updated: '2026-11-20'
---

## 概述

QEMU Object Model (QOM) 是 QEMU 设备模拟框架的核心基础设施，提供了类似 C++ 的面向对象能力：单继承、多态、动态类型转换、属性系统等。本文基于 QEMU 源码（以 qemu-2.8 为基准版本）深度剖析 QOM 的三大核心构造阶段——**Type 注册与哈希表构建**、**Class 初始化与继承体系**、**Object 实例创建与属性实现**，并总结其**双重多态机制**（Class-based 与 Prototype-based）。

> 参考文献：Paolo Bonzini, *QOM exegesis and apocalypse*, KVM Forum 2014

---

## 一、模块注册机制：type_init 宏与 Constructor 属性

### type_init 宏展开

在 `hw/` 目录下的设备模拟代码中，几乎每个 `.c` 文件都包含一个全局的 `type_init(xxxxxxxxx)` 调用，用于向 QOM 模块注册类型。例如：

```c
type_init(serial_register_types)  // 注册 serial 设备类型
```

`type_init` 实际是 `module_init` 宏的封装：

```c
#define module_init(function, type) \
    static void __attribute__((constructor)) do_qemu_init_##function(void) \
    { \
        register_module_init(function, type); \
    }
```

因此 `type_init(serial_register_types)` 会展开为：

```c
static void __attribute__((constructor)) do_qemu_init_serial_register_types(void)
{
    register_module_init(serial_register_types, MODULE_INIT_QOM);
}
```

**关键点**：`__attribute__((constructor))` 使该函数在 `main()` 执行**之前**自动运行，完成注册动作。

### register_module_init 与 init_type_list

```c
void register_module_init(void (*fn)(void), module_init_type type)
{
    init_type_list[type] = g_slist_prepend(init_type_list[type], fn);
}
```

所有通过 `type_init` 注册的函数被链接在全局数组 `init_type_list[MODULE_INIT_QOM]` 形成的单链表上。

### module_call_init 调用链

QEMU `main()` 早期调用：

```c
module_call_init(MODULE_INIT_QOM);
```

```c
void module_call_init(module_init_type type)
{
    GSList *list;
    for (list = init_type_list[type]; list; list = list->next) {
        void (*fn)(void) = list->data;
        fn();  // 依次调用每个注册函数
    }
}
```

以 `serial` 为例，调用链为：

```
module_call_init(MODULE_INIT_QOM)
    → serial_register_types()
        → type_register_static(&serial_isa_info)
            → type_register()
                → type_register_internal()
                    → type_new()
```

---

## 二、Type 层：TypeInfo 与 TypeImpl 哈希表构建

### TypeInfo 定义

每个 QOM 类型通过静态 `TypeInfo` 结构体描述元数据：

```c
static const TypeInfo serial_isa_info = {
    .name          = TYPE_ISA_SERIAL,
    .parent        = TYPE_ISA_DEVICE,
    .instance_size = sizeof(SerialState),
    .class_init    = serial_isa_class_initfn,
    .instance_init = serial_isa_instance_init,
    .class_size    = sizeof(SerialISAKlass),
};
```

关键字段：

| 字段 | 含义 |
|------|------|
| `name` | 类型唯一标识字符串（如 `"isa-serial"`） |
| `parent` | 父类型名称（单继承） |
| `instance_size` | 实例对象大小 |
| `class_size` | Class 结构体大小 |
| `class_init` | Class 初始化回调（填充虚函数表、注册属性） |
| `instance_init` | 实例初始化回调（构造函数链） |

### TypeImpl 与全局哈希表 `types`

`type_new()` 将 `TypeInfo` 转换为运行时结构 `TypeImpl` 并插入全局哈希表：

```c
typedef struct TypeImpl {
    const char *name;
    TypeImpl *parent;                 // 父类型指针（解析后）
    size_t instance_size;
    size_t class_size;
    void (*class_init)(ObjectClass *, void *);
    void (*instance_init)(Object *);
    ObjectClass *class;               // 指向已初始化的 Class
    bool class_initialized;
    GSList *interfaces;               // 实现的接口列表
    // ...
} TypeImpl;
```

**构建流程**（`type_register_internal` → `type_new`）：

1. 分配 `TypeImpl`，复制 `TypeInfo` 字段
2. 若 `parent` 非空，通过 `type_get_by_name()` 解析父类型指针，建立父子链
3. `g_hash_table_insert(types, ti->name, ti)` 插入全局哈希表 `types`（key 为类型名，value 为 `TypeImpl*`）

> 此时仅完成**类型元数据注册**，**Class 尚未初始化**。

---

## 三、Class 层：Class 初始化与继承体系

### 触发时机：object_class_foreach

`main()` 中选择机器类型时触发全量 Class 初始化：

```c
main()
    → select_machine()
        → find_default_machine()
            → object_class_get_list()
                → object_class_foreach()
```

```c
void object_class_foreach(void (*fn)(ObjectClass *klass, void *opaque), void *opaque)
{
    g_hash_table_foreach(type_table_get(), object_class_foreach_tramp, NULL);
}

static void object_class_foreach_tramp(gpointer key, gpointer value, gpointer opaque)
{
    TypeImpl *ti = value;
    type_initialize(ti);  // 惰性初始化每个类型的 Class
}
```

### type_initialize 递归初始化逻辑

```c
static void type_initialize(TypeImpl *ti)
{
    if (ti->class_initialized) return;

    // 1. 递归初始化父 Class
    if (ti->parent) {
        type_initialize(ti->parent);
    }

    // 2. 分配 Class 内存
    ti->class = g_malloc0(ti->class_size);
    ti->class->type = ti;

    // 3. 接口继承处理
    if (ti->interfaces) { ... }
    if (ti->parent && ti->parent->class->interfaces) { ... }

    // 4. 父 Class 基础初始化（如有）
    if (ti->parent && ti->parent->class_base_init) {
        ti->parent->class_base_init(ti->class, ti->parent->class_data);
    }

    // 5. 调用本类型 class_init，覆盖/扩展虚函数、注册属性
    if (ti->class_init) {
        ti->class_init(ti->class, ti->class_data);
    }

    ti->class_initialized = true;
}
```

关键点：
- **父 Class 先初始化**，子 Class 通过 `memcpy` 隐式继承父虚函数指针（因 Class 结构体首字段嵌入父 Class）
- `class_base_init` 用于基类通用初始化，`class_init` 用于子类特化

### Class 结构体布局与单继承内存模型

以 `vmxnet3` 为例，Class 继承链：

```
VMXNET3Class → PCIDeviceClass → DeviceClass → ObjectClass
```

每个子 Class 结构体**以父 Class 为首字段嵌入**：

```c
struct VMXNET3Class {
    PCIDeviceClass parent_class;  // 必须在首位
    // vmxnet3 专有虚函数指针...
};
```

此布局保证：
- `ObjectClass*` 可安全向下转型为任意子 Class 指针
- `memcpy(child_class, parent_class, parent_class_size)` 即可完成虚函数表继承

### 实例：TYPE_ISA_SERIAL 继承链

从 `serial_isa_info` 向上溯源：

```
TYPE_ISA_SERIAL ("isa-serial")
    → parent = TYPE_ISA_DEVICE ("isa-device")   [hw/isa/isa-bus.c]
        → parent = TYPE_DEVICE ("device")       [hw/core/qdev.c]
            → parent = TYPE_OBJECT ("object")   [qom/object.c]
```

另一根类型为 `TYPE_INTERFACE`。无论哪个类型最先初始化，递归最终都会初始化到 `TYPE_OBJECT`。

`serial_isa_class_initfn` 示例：

```c
static void serial_isa_class_initfn(ObjectClass *klass, void *data)
{
    DeviceClass *dc = DEVICE_CLASS(klass);  // 安全向下转型
    dc->props = serial_isa_properties;      // 注册属性
    dc->realize = serial_isa_realize;       // 覆盖 realize 虚函数
    // ...
}
```

`DEVICE_CLASS(klass)` 等宏底层调用 `object_class_dynamic_cast()` 实现**运行时类型安全检查**。

### 动态类型转换机制

```c
ObjectClass *object_class_dynamic_cast(ObjectClass *class, const char *typename)
{
    TypeImpl *target_type = type_get_by_name(typename);
    TypeImpl *src_type = class->type;

    if (type_is_ancestor(src_type, target_type)) {
        return class;  // 安全转换
    }
    return NULL;       // 转换失败
}
```

`type_is_ancestor()` 沿父链向上遍历比对，实现类似 C++ `dynamic_cast` 的运行时检查。

---

## 四、Object 层：实例构造与属性系统

### 对象创建入口

命令行 `-device vmxnet3` 触发调用链：

```
main()
    → qemu_opts_foreach("device", device_init_func)
        → qdev_device_add()
            → dev = DEVICE(object_new(driver))
```

### object_new 完整流程

```c
Object *object_new(const char *typename)
{
    TypeImpl *ti = type_get_by_name(typename);
    type_initialize(ti);          // 确保 Class 已初始化
    return object_new_with_type(ti);
}

Object *object_new_with_type(TypeImpl *ti)
{
    Object *obj = g_malloc0(ti->instance_size);
    object_initialize_with_type(obj, ti);
    return obj;
}

void object_initialize_with_type(Object *obj, TypeImpl *ti)
{
    // 1. 递归初始化父对象（构造函数链：父先子后）
    if (ti->parent) {
        object_initialize_with_type(obj, ti->parent);
    }

    // 2. 绑定 Class 指针
    obj->class = ti->class;
    obj->ref = 1;

    // 3. 调用实例初始化回调
    if (ti->instance_init) {
        ti->instance_init(obj);
    }
}
```

**实例继承链内存布局**（以 `vmxnet3` 为例）：

```
VMXNET3State
  |-- PCIDevice
        |-- DeviceState
              |-- Object (含 class 指针、ref、properties 等)
```

每个父类型的 `instance_init` 均被调用，实现**构造函数链式调用**。

### 核心 instance_init 实现

| 类型 | instance_init 关键逻辑 |
|------|------------------------|
| `Object` | 初始化 `type` 属性、空属性字典 |
| `DeviceState` | 注册 `realized`、`hotpluggable` 等布尔属性 |
| `PCIDevice` | 注册 PCI 相关属性（`vendor_id`、`device_id` 等） |

### 动态属性系统：Prototype-based 多态

属性在 **Class 初始化阶段** 通过 `class->props` 静态声明，在 **实例创建阶段** 动态实例化：

```c
// Class 初始化时注册属性元数据
static Property vmxnet3_properties[] = {
    DEFINE_PROP_UINT32("vectors", VMXNET3State, vectors, 0),
    // ...
};

void vmxnet3_class_init(ObjectClass *klass, void *data)
{
    DeviceClass *dc = DEVICE_CLASS(klass);
    dc->props = vmxnet3_properties;  // 关联到 DeviceClass
}
```

实例创建后，`object_new()` 内部遍历 `class->props` 为**每个实例**分配独立属性存储。这就是 **Prototype-based 多态** 的体现：Class 仅声明元数据，实例拥有独立副本。

### Realize 机制：完成设备功能初始化

对象创建后处于“未实例化”状态，需显式调用 `realize`：

```c
qdev_device_add() {
    // ...
    object_property_set_bool(dev, "realized", true, &err);
}

→ object_property_set_bool()
   → object_property_set_qobject()
      → object_property_set()
         → property_set_bool()
            → device_set_realized()   // DeviceClass 的 realize 虚函数
               → vmxnet3_realize()    // 具体设备实现
```

`vmxnet3_realize()` 中完成：
- PCI 配置空间初始化
- MMIO/IOPORT 区域注册
- 中断机制设置
- 后端网络连接建立（如 `netdev`）

---

## 五、总结：三阶段构造与双重多态

### 三大构造阶段对比

| 阶段 | 时机 | 作用域 | 核心动作 |
|------|------|--------|----------|
| **Type 注册** | `main()` 前（构造函数） | 全局 | `TypeInfo` → `TypeImpl` 哈希表，建立类型继承拓扑 |
| **Class 初始化** | `main()` 中首次用到 | 全局/每类型一次 | 分配 Class、父 Class `memcpy`、虚函数表填充、属性注册 |
| **Object 创建** | 运行时按需（`-device`/热插拔） | 每实例 | 递归 `instance_init`、属性实例化、Class 指针绑定、Realize |

### 双重多态机制

> **Paolo Bonzini 评价**：“QEMU 在对象方面的多态是 class-based 的，而属性方面是动态构造的，每个实例可能都有不同的属性，这是 prototype-based 的多态。”

| 维度 | 多态类型 | 实现方式 |
|------|----------|----------|
| **方法调度** | Class-based | 单继承 + 虚函数表（Class 结构体首字段嵌入父 Class），`memcpy` 继承虚函数指针 |
| **属性系统** | Prototype-based | Class 仅声明属性元数据（`Property[]`），实例创建时动态分配属性存储，每实例独立 |

### 关键数据结构关系图

```
TypeInfo (静态)
    ↓ type_register_static()
TypeImpl (全局哈希表 types)
    ↓ type_initialize() (惰性)
ObjectClass / 具体 Class (VMXNET3Class 等)
    ↓ memcpy 父 Class + class_init()
    ┌─────────────────────────────────────┐
    │ 虚函数表：realize, reset, 等        │
    │ props: Property[] 属性元数据声明     │
    └─────────────────────────────────────┘
    ↓ object_new() (运行时按需)
Object 实例 (VMXNET3State 等)
    ↓ object_initialize_with_type()
    ┌─────────────────────────────────────┐
    │ class 指针 → Class                  │
    │ 父对象嵌入链                        │
    │ 独立属性存储 (Prototype-based)       │
    └─────────────────────────────────────┘
    ↓ object_property_set_bool(realized=true)
Realize 完成设备功能初始化
```

---

## 六、相关技术页面交叉引用

- [[d3ctf-2021-d3dev-qemu-escape-writeup]] — D3CTF 2021 QEMU 虚拟机逃逸题目分析，涉及自定义 PCI 设备 MMIO 越界读写、泄露 QEMU 基址、覆盖函数指针劫持控制流，展示 QOM 设备模型在实战漏洞利用中的攻击面
- [[process-injection-tampering-techniques]] — 进程镂空/篡改技术对比，包含 QEMU 用户态模拟器场景下的内存注入与规避技术关联

---

## 七、参考资料

1. QEMU 设备模拟文档
2. Paolo Bonzini, *QOM exegesis and apocalypse*, KVM Forum 2014
3. QEMU 源码：`qom/object.c`、`qom/object_interfaces.c`、`hw/core/qdev.c`、`include/qom/object.h`
4. 微信归档文章：《qemu源码分析之QOM介绍（上）》

## 来源

- [360安全应急响应中心-201408-202303_253](../sources/360安全应急响应中心-201408-202303_253.md)
