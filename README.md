# Spec-Driven Development（SDD）核心

面向人类与 Agent 的 spec 体系，目标：**少读代码、少耗 token、少幻觉、可判定完成**。

---

## 1. 五要素

| # | 要素 | 回答什么 | 没有它会怎样 |
| --- | --- | --- | --- |
| 1 | **导航图** | 系统分几层、数据怎么走、做某任务先读哪 | Agent 全库搜索、重复读上下文 |
| 2 | **硬约束** | MUST / MUST NOT、不变量、接口契约 | Agent 发明架构（如自建 Runner） |
| 3 | **决策边界** | 场景 A → 必须走路径 B | Agent 在多种「看起来都行」里乱选 |
| 4 | **验收标准（AC）** | 什么叫做完：改哪些文件、跑哪些测试 | 停在「能编译」 |
| 5 | **参考锚点** | 分场景点名可信模板（可选） | 搜索空间大；**无稳定模板时可省略** |

**优先级**：1 + 2 + 3 是核心；4 必须有；5 在有可信、分类型模板时再加。

---

## 2. 三层 Spec 分工

不要把 design 写成 implementation，不要把 concept 写成代码注释。

| 层 | 路径约定 | 写什么 | 不写什么 |
| --- | --- | --- | --- |
| **Concept** | `spec/concept/` | 术语、边界、与外部系统关系 | 线程顺序、成员变量、代码路径 |
| **Design** | `spec/design/` | 端到端流程、生命周期、线程模型、失败语义 | 实现细节、枚举表堆砌、空话（生态定位、历史感慨） |
| **Implementation** | `spec/implementation/` | 模块接口、核心逻辑、禁止项、AC、决策表 | 逐步代码流转、成员变量百科 |

**Agent 默认阅读顺序**：索引 → concept（不懂的词）→ design（建立流程感）→ implementation（动手约束）→ 参考实现（仅当 implementation 点名）。

---

## 3. 导航图怎么写

必备结构：

1. **子系统 README**（如 `spec/ebpf/README.md`）
   - 阅读顺序表
   - **任务路由表**：任务 → 必读 spec → 参考代码（一行一条）

2. **一张总流程图**（design 层）
   - 输入从哪进、输出从哪出、与框架的衔接点（如 ProcessQueue）

3. **术语与框架的桥**
   - 子系统概念如何映射到全局概念（如 CommonEvent → PipelineEventGroup）

---

## 4. 硬约束怎么写

用可检验的句子，不用软性建议：

- ✅ **禁止**为 eBPF Input 新建 `XxxInputRunner`
- ✅ **禁止**在 perf/FFI 回调内 `PushQueue` 到 ProcessQueue
- ❌ 「建议优先考虑原生实现」（Agent 无法执行）

每条约束最好对应一类真实发生过或高概率的错误。

---

## 5. 决策边界怎么写

**if 场景 → then 路径** 表，覆盖 Agent 容易分叉的点：

| 场景 | 路径 |
| --- | --- |
| 新增 eBPF 类 Input | `EBPFServer::EnablePlugin`，不建 Runner |
| 元数据未就绪 | `RetryableEventCache`，不 sleep / 不阻塞回调 |
| 出数 | `ProcessQueueManager::PushQueue`，不经 `ProcessorRunner::PushQueue` 包装（eBPF 路径） |
| 热更新 Stop(false) | `SuspendPlugin`；Stop(true) → `DisablePlugin` |

决策边界解决「有多种实现」但「只有一种正确」的问题。

---

## 6. 验收标准（AC）怎么写

每个 **任务型** implementation 文档末尾固定 checklist，例如：

- [ ] 配置非法时 `Init` 返回 false，无半初始化
- [ ] `PluginRegistry` 已注册
- [ ] 对应 unittest 编译通过
- [ ] （用户可见插件）文档 / E2E 已更新

**做完 = checklist 全绿**，不是 diff 看起来合理。

---

## 7. 参考锚点（有条件使用）

**前提**：存在少量、稳定、分类型的可信实现。

写法：挂在任务路由表，**一行一场景**，不单独写「圣经」：

```text
新增安全类 eBPF Input  → InputProcessSecurity + ProcessSecurityManager
新增 L7 协议           → HttpParser + HttpRecord
```

**不引用**：过时实现、与 spec 冲突的代码、仍在剧烈重构的唯一样本。

---

## 8. Agent 阅读协议（固定流程）

```text
1. 读子系统 README → 确认任务落在哪条路由
2. 读 design 总流程 → 建立「数据从哪来到哪去」
3. 读 implementation 约束 + 决策表 → 明确禁止项与必选路径
4. 仅当路由表指定时，打开参考 .cpp 对齐结构
5. 按 AC 自检 → 提交前逐项勾选
```

**禁止**：跳过 1–3 直接从代码 grep 开写。

---

## 9. 反模式（Spec 本身也要避免）

| 反模式 | 后果 |
| --- | --- |
| 36 行枚举表当 design 正文 | 有信息无理解 |
| design 与 concept 两套互不衔接的心智模型 | 读者拼不出全貌 |
| implementation 抄 .h 成员变量表 | 占 token，不约束行为 |
| 只有原则没有 AC | 无法判定完成 |
| 锚点指向错误/唯一过时代码 | 比没有锚点更糟 |

---

## 10. 与本仓库的对应

| 全局 | 子系统示例 |
| --- | --- |
| `spec/concept/data_model.md` | `spec/concept/ebpf.md` |
| `spec/design/framework/` | `spec/design/ebpf/` |
| `spec/implementation/framework/` | `spec/implementation/ebpf/` |
| — | `spec/ebpf/README.md`（导航 + 任务路由） |

新子系统 spec 按同一套五要素 + 三层分工扩展；单篇文档变动时同步更新子系统 README 路由表。
