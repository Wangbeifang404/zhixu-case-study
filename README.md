# 知序星航 · K12 英语学习平台（交付案例）

> 面向中小学英语培训与托管机构的一套学习系统：学员端 + 教师端 + 机构管理 + 内容生产工具链。
> **1 人完成需求梳理、产品设计、前后端开发、内容工具链与部署上线**，已交付给一家培训机构实际使用。

- 可运行代码：[zhixu-platform](https://github.com/Wangbeifang404/zhixu-platform)（React + Spring Boot + PostgreSQL + Docker）
- 内容工具链：[zhixu-content-pipeline](https://github.com/Wangbeifang404/zhixu-content-pipeline)（Python，教材/题库结构化与音频生成，mode0–mode8）

---

## 一、为什么做这套系统

机构和老师的日常痛点很具体：

| 角色 | 原来的问题 | 系统要解决的事 |
|---|---|---|
| 机构管理者 | 账号散、内容版本乱、看不到整体进度 | 统一账号、教材范围与内容管理 |
| 教师 | 布置任务、批改、统计靠手工和表格 | 按单元布置、自动统计、查看薄弱点 |
| 学生 | 单词背了忘、不知道错在哪 | 预习 → 学习 → 测试 → 复习的闭环 |

一句话：**把“学生是否真的在学、老师是否省力、机构能否统一管理”这三件事做成可交付的系统，而不是概念稿。**

## 二、我的角色

从 0 到上线基本由我一个人串起来：

- 需求梳理与产品设计（页面、流程、权限、数据模型）
- 前后端开发（React + TypeScript / Spring Boot 微服务）
- 内容生产工具链（PDF/Excel → 结构化词条 → 音频）
- 部署与运维（Docker Compose、Nginx、HTTPS、备份）
- 过程中大量使用 AI 工具辅助编码、方案推演和文档整理

## 三、系统结构

```mermaid
flowchart LR
  subgraph 客户端
    S[学员端 Web]
    T[教师端 Web]
    A[机构管理后台]
  end
  subgraph 网关与微服务
    G[Gateway]
    U[user 账号与权限]
    C[learning-content 教材与词库]
    X[test 测试与错题]
    F[config 机构配置]
  end
  DB[(PostgreSQL)]
  OSS[静态资源 / 音频]
  P[内容工具链 Python<br/>mode0–mode8]

  S --> G
  T --> G
  A --> G
  G --> U
  G --> C
  G --> X
  G --> F
  U --> DB
  C --> DB
  X --> DB
  F --> DB
  C --> OSS
  P --> C
```

- 后端按职责拆成 **gateway / config / user / learning-content / test** 五个服务，鉴权、内容、测试分析互不耦合。
- 内容生产与平台运行**解耦**：工具链离线跑，产出统一数据契约后再导入平台。

## 四、四个关键难点与做法

**1. 学习内容结构化**
教材、词表、试卷格式各异。做法是把内容生产从平台里拆出去，做成 mode0–mode8 的独立流水线：PDF 预处理 → 结构化抽取 → 人工复核 → 音频生成 → 单元元数据 → 篇章与例句 → 合并入库。每个阶段可单独运行、可回滚、可人工校对。

**2. 三种角色的权限与数据边界**
学生只看自己的学习数据；教师只看所辖机构的学生；管理员管账号、教材范围与内容。权限在网关和服务层双重校验，避免越权读取。

**3. 学习闭环而不是单点功能**
单词预习 → 单元学习 → 测试 → 复习 → 错题与进度反馈，串成完整链路；教师端能按单元布置任务并查看分析结果。

**4. 可复现的交付与运维**
Docker Compose 编排多服务，配套部署文档、HTTPS 证书申请与续签、数据库备份脚本，让一套系统能在新机器上按步骤装起来——这是“能交付给第二个客户”的前提。

## 五、界面预览

> 截图为设计稿与本地测试环境，不含真实客户、学生信息或教材原文。

| 落地页 | 学员/教师端 |
|---|---|
| ![落地页](assets/landing-page-hero-refined.png) | ![学员与教师端](assets/landing-page-student-teacher.png) |

移动端：

![移动端](assets/landing-page-mobile.png)

## 六、技术栈

| 层 | 选型 |
|---|---|
| 前端 | React 18 + Vite + TypeScript，多角色路由与权限控制 |
| 后端 | Spring Boot 微服务（5 个模块），REST API，JWT 鉴权 |
| 数据库 | PostgreSQL，DDL 与种子数据分离 |
| 部署 | Docker Compose + Nginx + HTTPS，端口与卷按环境隔离 |
| 内容工具链 | Python，PDF/Excel 解析、词条结构化、音频生成、批量校验 |
| 工程化 | 环境变量模板、备份脚本、上线检查清单、版本变更记录 |

## 七、交付物

- 完整源码与可运行环境（[zhixu-platform](https://github.com/Wangbeifang404/zhixu-platform)）
- 内容生产工具链（[zhixu-content-pipeline](https://github.com/Wangbeifang404/zhixu-content-pipeline)）
- 部署文档：`DEPLOYMENT.md`
- 上线检查清单：`上线事项清单.md`
- 设计文档：
  - [学员端 UI 统一设计](docs/2026-05-03-student-ui-unification-design.md)
  - [单词任务创建设计](docs/2026-07-01-student-word-task-creation-design.md)

## 八、这套案例能说明什么

- 能独立完成一个**多角色、多服务、要上线**的业务系统，而不是只会写页面
- 能把**非结构化内容**（教材/试卷）变成可入库的数据资产
- 有**交付意识**：部署文档、备份、上线清单、版本记录齐全
- 会用 AI 提效，但交付物是能跑的系统

## 九、说明

- 仓库为脱敏后的公开版本：不含真实客户、学生信息、教材原文与生产配置。
- 品牌名与域名尚未最终确定，仓库中的“知序星航”为项目工作名。
- 如需完整交付过程或更多截图，可以通过 GitHub 联系我。
