# Mate-Ontology (交易本体论)

## 项目简介
本项目为**企业语义 AI 层（Enterprise Semantic AI Layer）**的核心本体（Ontology）定义库，专注于**本体元定义研究**。
它旨在通过元模型（Meta Model）和语义定义，让 AI Agent 能够像人类一样深刻理解企业业务运作逻辑，从而实现真正的语义推理和自动规划，而不局限于传统的数据库 CRUD 操作。

## 核心架构设计
本项目基于状态机与行为规划（Action Planning）的第一性原理设计，目前主要包含三大核心本体定义模块：

1. **ObjectType（业务对象）**
   - **定位**：状态的承载者。
   - **作用**：定义企业内稳定的业务概念（如“采购申请”），包含其语义属性（Semantic Types）、跨域关系，并严格锚定其生命周期状态（States）。

2. **ActionType（业务行为）**
   - **定位**：状态的改变者。
   - **作用**：定义能改变 Object 状态的操作（如“审批采购”）。采用前置条件（Preconditions）与执行效果（Effects）的 PDDL 规划模式，赋予 AI 自动推导操作链条的能力。

3. **ProcessType（业务流程）**
   - **定位**：行为的编排者。
   - **作用**：基于事件触发，将一系列 Action 按照业务逻辑编排为不同阶段（Stages），完成复杂的跨角色协同。

## 目录结构
* `ObjectType.json`：定义了以 `PurchaseRequest` 为核心的采购申请业务对象。
* `ActionType.json`：定义了 `ApprovePurchaseRequest` 审批行为的语义与约束。
* `ProcessType.json`：定义了 `PurchaseApprovalProcess` 整体审批编排流程。
* `逐个文件讨论完善.md`：详细记录了各个本体字段设计的逻辑推演与理论依据。

## 设计亮点
* **去物理表化**：摒弃传统 String/Int 数据库类型定义，采用 Money、Currency 等高维语义类型（Semantic Types）。
* **跨域融合**：通过 Domains 标签支持跨业务管辖区检索，打破数据孤岛。
* **规则解耦**：预留 `governance_constraints` 接口，可无缝对接独立的规则引擎和企业合规策略。
