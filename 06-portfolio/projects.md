# 项目作品集

> 面向雇主的项目展示页。每个项目以STAR结构呈现。  
> ⚠️ `[方括号]` 需要 Jianan 填充

---

## 1. R·Agent — 医疗器械法规文档自动化（核心项目）

**Situation**  
医疗器械企业需要持续维护CER（临床评价报告）/ PTR（上市后技术报告），每次产品变更需逐份比对60+份法规文档（MEDDEV 2.7/1等），人工比对耗时长、易遗漏、语义判断一致性差。

**Task**  
设计一套自动化系统，实现法规文档差异智能定位、合规分析辅助，提升效率同时保持可追溯审计。

**Action**
- 主导架构决策：确定性workflow做骨架（Script+Config+Skill）+ Agent只进高判断窄环节
- 设计Multi-Agent分工：解析/调研/生成/评估/协调五层
- 建立Prompt Engineering体系：两阶段调用、本地化定位符、Few-shot+CoT、5类Badcase自检
- 搭建Harness Engineering可观测层：run_id贯穿、分层后处理、JSONL账本

**Result**
- 70%自动化覆盖率，90%+准确率
- 约8天/项目时间节省
- 5类Badcase自检机制有效降低幻觉和误标记

**技术栈**: Python, LLM (GPT/DeepSeek/GLM), Multi-Agent, Prompt Engineering, Git

---

## 2. Follow Builders — AI Builders 信息雷达

**Situation**  
AI领域信息更新极快，需要持续跟踪顶级builders的动态、视频、文章，从中提取有价值的方法论和趋势判断。

**Task**  
搭建自动化信息采集→分析→摘要→分发的pipeline。

**Action**
- 监控X/Twitter + YouTube上20+顶级AI builders
- 自动采集新内容，LLM提取核心观点和方法论
- 每日生成结构化摘要
- GitHub + Newsletter双渠道分发

**Result**
- 持续运营中，日均追踪20+builders
- GitHub开源：[follow-builders](https://github.com/Jianan-Huang0609/follow-builders)
- 配套 Newsletter：[follow-builders-newsletter](https://github.com/Jianan-Huang0609/follow-builders-newsletter)

**技术栈**: Python, LLM, API集成, GitHub Actions, Newsletter

---

## 3. OpenClaw 多Agent协作体系

**Situation**  
单一Agent难以覆盖从信息采集→学习研究→内容创作→工作管理→个人成长的多种需求。

**Task**  
设计多Agent协作系统，实现任务分解→分配→执行→汇报的全链路。

**Action**
- 设计L3协调层（SAM）+ L2执行层（Andrew/Rex/Lulu/Alex）架构
- 建立A2A通信协议、任务账本、EOD汇报机制
- 落地子Agent生命周期管理（心跳、日预算、故障恢复）

**Result**
- 4个专项Agent持续运行
- 支撑了小红书内容创作、技术学习、项目管理的日常运转

---

## 4. 小红书 AI 内容运营

**Situation**  
AI工具/工作流内容竞争激烈，需要差异化定位。

**Task**  
建立"AI工作流玩家"定位，以真实工作场景输出有价值的内容。

**Action**
- 分析头部账号的选题、文案、数据模式
- 基于真实Agent工作流/工具使用场景创作内容
- 迭代：从纯知识分享 → 工作流演示 → 系统化教程

**Result**
- 累计粉丝：[X]
- 单篇最高：[X] 曝光 / [X] 互动
- 沉淀在 [xhs-content-lab](https://github.com/Jianan-Huang0609/xhs-content-lab)

---

## 5. AI Agent PM Lab

**Situation**  
Agent产品开发要求PM同时理解用户需求、技术实现、架构设计、商业拓展。市面缺乏系统化的思考框架。

**Task**  
建立一个个人精进项目，按PM/架构师/PO/BD四个角色记录和迭代思考。

**Action**
- 搭建四角色目录结构 + CLAUDE.md自动上下文
- 沉淀19道Agent面试题及深度解析
- 含记忆导出（真实CER项目的架构决策记录）

**Result**
- [ai-agent-pm-lab](https://github.com/Jianan-Huang0609/ai-agent-pm-lab) 开源
- 面试备战19题涵盖架构/评估/工程/管理全方位
