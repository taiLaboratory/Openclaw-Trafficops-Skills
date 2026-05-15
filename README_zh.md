# OpenClaw TrafficOps Skills — 交通运营 AI 技能库

[![技能数量](https://img.shields.io/badge/skills-50-brightgreen?style=for-the-badge)](registry.yaml)
[![已完成](https://img.shields.io/badge/complete-10-blue?style=for-the-badge)](skills/)
[![大类](https://img.shields.io/badge/categories-6-orange?style=for-the-badge)](docs/taxonomy.md)
[![平台](https://img.shields.io/badge/platform-OpenClaw%20%7C%20NanoClaw-purple?style=for-the-badge)](#安装方法)

面向 OpenClaw 风格 Agent 的交通运营工作流技能库。

50 个规划技能 · 10 个 Phase 1 已完成技能 · 交通事件管理 · 出行信息发布 · 施工区 · 道路天气 · 隧道运营 · 运营中心通用工具

[English](README.md) | [中文](README_zh.md)

---

## 项目简介

OpenClaw TrafficOps Skills 是一个 curated + skillized 的交通运营技能库。它面向交通运营、事件处置、出行信息发布、施工区协调、道路天气响应、隧道运营和运营中心通用工作流，把通用 Agent 转换为更懂运营流程的辅助工具。

本项目不是交通全领域百科，也不是视觉感知 benchmark，更不是自动 skill 生产系统。v1 的目标是先建立一个可安装、可检索、可扩展的 skill registry。

每个已完成 skill 都是一个独立模块，包含 `SKILL.md`，并覆盖：

- 可触发的简短 description
- scenario tags
- inputs / outputs
- steps 或 checklist
- source_basis
- human_review_required
- 正例和误触发反例
- eval checks

---

## 为什么需要这个技能库？

| 没有交通运营技能 | 使用 OpenClaw TrafficOps Skills |
| --- | --- |
| 泛化事故摘要 | 带 unknowns 和 next update 的 TIM triage summary |
| 临时整理车道影响 | 结构化 lane / shoulder / ramp / direction 影响评估 |
| 出行提示冗长不稳定 | 面向人工审核的简短 VMS message draft |
| 施工区记录散乱 | 包含安全、通行和协调需求的 work-zone impact summary |
| 天气描述缺少运营视角 | 带 monitoring needs 和 escalation triggers 的 weather impact assessment |
| 隧道事件按普通道路处理 | 明确关注 ventilation、smoke/fire、evacuation 的 tunnel escalation note |

---

## 安装方法

### 方法一：克隆仓库

```bash
git clone https://github.com/taiLaboratory/Openclaw-Trafficops-Skills.git
cd Openclaw-Trafficops-Skills
```

### 方法二：复制到工作区 skills 目录

复制全部技能：

```bash
mkdir -p <your-workspace>/skills
cp -r skills/* <your-workspace>/skills/
```

只复制某个大类：

```bash
mkdir -p <your-workspace>/skills
cp -r skills/tim/* <your-workspace>/skills/
```

只复制需要的技能：

```bash
mkdir -p <your-workspace>/skills
cp -r skills/tim/incident-triage-summary <your-workspace>/skills/
cp -r skills/traveler-info-control/vms-message-drafter <your-workspace>/skills/
cp -r skills/common/incident-timeline-builder <your-workspace>/skills/
```

### 方法三：使用 registry.yaml 检索

[registry.yaml](registry.yaml) 是路由和发现的主入口，包含 category、status、path 和 scenario_tags。

状态说明：

- `complete`：Phase 1 已可用技能
- `planned`：已预留的后续扩展槽位
- `deprecated`：仅为兼容保留

---

## 仓库结构

```text
openclaw-trafficops-skills/
├── README.md
├── README_zh.md
├── registry.yaml
├── docs/
│   ├── taxonomy.md
│   ├── sources.md
│   ├── contribution-guide.md
│   └── quality-bar.md
├── skills/
│   ├── tim/
│   ├── traveler-info-control/
│   ├── work-zone/
│   ├── weather/
│   ├── tunnel/
│   └── common/
├── references/
└── evals/
```

---

## 技能大类

| 大类 | 数量 | Phase 1 已完成 | 来源基础 | 示例 |
| --- | ---: | ---: | --- | --- |
| `tim` | 12 | 4 | FHWA Traffic Incident Management | 事件摘要、严重度、车道阻断、初始响应 |
| `traveler-info-control` | 8 | 2 | MUTCD | VMS 文案、车道控制状态 |
| `work-zone` | 8 | 1 | NOCoE 与 FHWA 施工区材料 | 施工区影响摘要 |
| `weather` | 7 | 1 | FHWA Road Weather Management | 天气影响评估 |
| `tunnel` | 7 | 1 | FHWA 隧道相关资料 | 隧道事件升级说明 |
| `common` | 8 | 1 | 项目内部 skill engineering 规则 | 事件时间线生成 |
| 总计 | 50 | 10 | 混合来源 | registry-backed skill library |

---

## Phase 1 已完成技能

| 技能 | 大类 | 功能 |
| --- | --- | --- |
| [incident-triage-summary](skills/tim/incident-triage-summary/) | `tim` | 从原始记录生成事件初筛摘要 |
| [incident-severity-classifier](skills/tim/incident-severity-classifier/) | `tim` | 进行内部运营严重度分类 |
| [lane-blockage-assessment](skills/tim/lane-blockage-assessment/) | `tim` | 结构化车道、路肩、匝道和方向影响 |
| [initial-response-checklist](skills/tim/initial-response-checklist/) | `tim` | 生成初始事件响应 checklist |
| [vms-message-drafter](skills/traveler-info-control/vms-message-drafter/) | `traveler-info-control` | 草拟可供人工审核的 VMS 信息 |
| [lane-control-status-summary](skills/traveler-info-control/lane-control-status-summary/) | `traveler-info-control` | 汇总车道控制状态 |
| [work-zone-impact-summary](skills/work-zone/work-zone-impact-summary/) | `work-zone` | 汇总施工区通行、安全与协调影响 |
| [weather-impact-assessment](skills/weather/weather-impact-assessment/) | `weather` | 评估道路天气对运营的影响 |
| [tunnel-incident-escalation](skills/tunnel/tunnel-incident-escalation/) | `tunnel` | 生成隧道事件升级说明 |
| [incident-timeline-builder](skills/common/incident-timeline-builder/) | `common` | 从乱序记录生成事件时间线 |

---

## 规划中的完整 Registry

v1 registry 预留 50 个小而专的 skill 槽位：

- `tim`：12 个
- `traveler-info-control`：8 个
- `work-zone`：8 个
- `weather`：7 个
- `tunnel`：7 个
- `common`：8 个

完整机器可读列表见 [registry.yaml](registry.yaml)。

---

## Smoke Evals

每个大类都有一个 smoke eval CSV，位于 [evals/](evals/)。这些文件不是正式 benchmark，而是用于检查路由、触发边界和输出稳定性。

| 文件 | 用途 |
| --- | --- |
| [tim-smoke.csv](evals/tim-smoke.csv) | TIM 路由 prompt |
| [traveler-info-smoke.csv](evals/traveler-info-smoke.csv) | 出行信息与控制类 prompt |
| [work-zone-smoke.csv](evals/work-zone-smoke.csv) | 施工区 prompt |
| [weather-smoke.csv](evals/weather-smoke.csv) | 道路天气 prompt |
| [tunnel-smoke.csv](evals/tunnel-smoke.csv) | 隧道运营 prompt |
| [common-smoke.csv](evals/common-smoke.csv) | 通用工具 prompt |

---

## 来源基础

本项目按大类映射到公开运营资料来源：

- `tim`：FHWA Traffic Incident Management
- `traveler-info-control`：MUTCD
- `work-zone`：NOCoE Work Zone Best Practices 和 FHWA work-zone materials
- `weather`：FHWA Road Weather Management Program
- `tunnel`：FHWA Tunnel Library、NTIS、TOMIE 等资料
- `common`：项目内部 skill engineering 与运营中心文档规范

链接和说明见 [docs/sources.md](docs/sources.md) 与 [references/](references/)。

---

## 本项目不做什么

- 不做视觉交通感知 benchmark
- 不做现场设备控制或资源调度
- 不替代 agency SOP、主管审核或现场指挥
- v1 不做自动 skill generation
- 不做大而全的交通百科知识库

---

## 贡献方式

新增或扩展 skill 前，请先阅读 [docs/quality-bar.md](docs/quality-bar.md) 和 [docs/contribution-guide.md](docs/contribution-guide.md)。

新 skill 应该满足：

- 小而专，聚焦一个运营工作流
- 能从简短用户请求稳定触发
- 有 source_basis 或 agency SOP 依据
- 明确声明 human review 条件
- 至少有一条 smoke eval prompt

---

## 路线图

### Phase 1

- 完成仓库骨架
- 写 taxonomy、sources、quality 文档
- 注册首批 50 个 skill
- 完成 10 个高优先级 skill
- 增加 smoke eval 模板

### Phase 2

- 扩展到 30 个完整 skill
- 增加安装与检索辅助说明
- 扩展 smoke eval 覆盖

### Phase 3

- 扩展到 50 个完整 skill
- 清理命名、标签和描述
- 增加 demo workflow：incident summary -> lane closure note -> VMS message -> shift handoff

