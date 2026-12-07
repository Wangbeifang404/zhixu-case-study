# 知序星航 · 项目案例

这是一份用于求职/接单的作品集说明，汇总「知序星航」K12 英语学习平台的设计与交付思路。可运行代码见：

- [zhixuxinghang-platform](https://github.com/Wangbeifang404/zhixuxinghang-platform) — 全栈平台（React + Spring Boot + PostgreSQL + Docker）
- [zhixuxinghang-content-pipeline](https://github.com/Wangbeifang404/zhixuxinghang-content-pipeline) — 教材/题库结构化与音频生成工具链

## 项目背景

面向中小学英语培训和托管场景，把单元学习、单词预习、测试复习、教师布置任务和学习进度追踪做成一套可交付给机构使用的系统。使用方关心三件事：学生是否真的在学、老师布置与批改是否省力、机构能否统一管理账号和内容。

## 我的角色

需求梳理、产品设计、前后端开发、内容工具链、部署交付，基本由我一人串起来。过程中大量使用 AI 工具辅助编码、方案推演和文档整理，交付物是可运行系统，而不是概念稿。

## 关键难点与做法

**1. 学习内容结构化**
教材、词表、试卷格式各异。做法是把内容生产从平台里拆出去，形成 mode0–mode8 的独立工具链，每阶段可单独运行和人工复核，再以统一数据契约导入平台。见 [内容生产工具链](https://github.com/Wangbeifang404/zhixuxinghang-content-pipeline)。

**2. 三种角色的权限与数据边界**
学生只看自己的学习数据，教师只看所辖机构的学生，管理员管账号、教材范围与内容。后端拆成 gateway / config / user / learning-content / test 五个服务，把鉴权、内容、测试分析分开。

**3. 学习闭环而不是单点功能**
单词预习 → 单元学习 → 测试 → 复习 → 错题与进度反馈，串成完整链路，教师端能按单元布置任务并查看分析结果。

**4. 交付与运维**
用 Docker Compose 编排多服务，配套部署、HTTPS 证书申请与续签、备份脚本，让一套系统可以在新机器上按步骤装起来。

## 界面预览

首页落地页（设计稿）：

![落地页](assets/landing-page-hero-refined.png)

学生端与教师端信息架构：

![角色页面](assets/landing-page-student-teacher.png)

移动端适配：

![移动端](assets/landing-page-mobile.png)

更细的设计推导见 `docs/` 下的设计规格。

## 说明

截图为设计稿与本地测试环境，不含真实客户、学生信息或教材原文。
