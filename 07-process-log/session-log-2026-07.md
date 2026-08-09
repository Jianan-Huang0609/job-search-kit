# Session 记录 — 求职简历项目（2026-07 起）

> 本文件两部分：**Part 1** 逐字复制本 session 内用户写过的所有 prompt（不改写、不总结、不优化，每段标注用途）；**Part 2** 记录 AI 侧的操作流程（工具 / skill / 实际调用顺序）。不确定的地方标注「不确定」，未脑补。
>
> 说明：用户消息前有时会被 IDE 注入 `<ide_opened_file>` / `<ide_selection>` 上下文标签，以及系统注入的日期变更、后台任务通知——这些**不是用户手写的 prompt**，已排除。下方仅为用户实际键入的文字。

---

## Part 1 · 用户 Prompt 逐字复制

### Prompt 1
**用途：拉取仓库到本地 + 提出改简历需求**

> https://github.com/Jianan-Huang0609/job-search-kit 拉一下这个项目到本地的这个文件夹。我最近想要换一下工作，然后我可能要让你帮我针对我意向的这个项目去改一下简历。

---

### Prompt 2
**用途：要求抓取猎聘收藏夹岗位（title + JD）**

> 我放了一个我自己简历的 docs，然后我不知道这个网站是我现在已经登录的猎聘的网站，里面有我收藏的很多 AI 相关的岗位。
>
> 你能逐个帮我抓取过来吗？就是它的 title、它的 job description 之类的。 https://c.liepin.com/job/record/favorite

---

### Prompt 3
**用途：纠正简历模板事实错误（以 docx 为准）+ 告知已登录**

> 仓库里的 resume-cn.md 模板写的是"黄健安"、职位"AI产品经理"、公司描述是 R·Agent/CER，跟这份 docx 的姓名和履历对不上。这些都是不对的，根据我的那个 docs 来。然后我在窗口里已经登录好了，你看一下收藏夹里的东西。

---

### Prompt 4
**用途：确认简历里的 AI 项目内容属实 + 说明时间跨度**

> 这些都是真的。但这相当于从去年（2024 年）开始，到今年 4 月份，再到现在这段时间内做的内容。

---

### Prompt 5
**用途：定义两个求职方向 + 要求补充搜索 + 要求做简历挖掘/gap 分析**

> 对的，就是一些注册那些先不看了。我的方向其实有两个：
>
> 1. 比较互联网的 AI 产品经理、Solution 解决方案架构师，也就是大厂的部分。
> 2. 医疗相关的，我也想做 AI 方向的。虽然可能和我的医疗背景相关，但我对合规、法规、医械流程等内容会比较感兴趣，或者说这算是我的一个优势。
>
> 我想要投的就是这两个大方向。同类的，你可以帮我在猎聘上再搜一搜吗？能找到更多当然最好了。
>
> 拿到这些 JD 之后，我们要反过来看一下我的简历有哪些可以挖掘的地方。比如在附件上找到这些关键词和他们想要的能力，以及有哪些部分是我需要去进一步学习和优化的。

---

### Prompt 6
**用途：讨论 A/B 方向取舍、职业纠结（学姐/联影、留 vs 走、迷茫焦虑）**

> 互联网大厂如华为、腾讯、阿里、蚂蚁、字节等，我觉得公司都很好，而且 AI 方向也不错。但我可能只能做产品经理，也就是非技术岗的那个部分。
>
> 至于方向 B，我也想看一些比较好的岗位。医疗数字化产品经理这个方向还不错吧；还有一个很纠结的事情，就是我之前有一个认识的学姐，她在联影智能做销售总监。我本来要跟着她干的，但是好像感觉没谈拢，我那个项目割了她，等了两个月最后没接那个 offer。
>
> 我现在再去找她可能也不太有机会了。而且我也不确定自己要不要去那家公司，感觉人数也不那么多，也不一定幸福。就在她身边，总感觉是被使唤的丫鬟，有什么事情都要从头做、从头学。哎呀算了，也没有活法要处了。
>
> 主要就是 A、B 两个方向的选择：
>
> 1. 方向 A：做战略转型之类的。我感觉他要的 AI 能力比较高，而且组织架构可能会很复杂，我不太确定。
> 2. 方向 B：留在现在的 role。我可能会在 Q 的范围内持续做 AI 的工具功能，期间也可能会有一些岗位新招。虽然我下面肯定也会有一些职责权限，但我确实感觉 scope 有点小，看不到未来发展的方向。
>
> 但确实我现在是嫡系，而且在这个平台上我算是最拔尖的，当然是在 Q 的方向里。
>
> 我也不确定要不要放弃现在西门子的这个平台机会，外部我也想看一看。其实就还是有点迷茫，有点焦虑。

---

### Prompt 7
**用途：提供 Title 转型时间 + R·Agent 完整时间线与量化成果 + 要求写两份简历、简化旧内容、询问博主/黑客松是否要放**

> 我觉得我在西门子的 Title 应该其实从去年 10 月份就转成 AIPM 了，但是合同还没有正式落下来，但是我的职责和功能已经变了，所以可以先写上。
>
> 另外一个点的话，R agent 其实是从去年 8 月份我就有了这个 idea 开始做 POC，然后 11 月份 POC 正式成立，开始做项目 Kickoff，今年 1 月正式 Kick off，做啊做啊做，4 月份的出版上线，然后产品有内部使用，真实开始生效。
>
> 今年 7 月份开始做第二个方向，就是 intelligence 和其他 business line 的泛化。另外一个部分就是做节省的部分，达到流程的 80%，然后从原来的 40 天 mandates 降低到 20 天 mandates 的 effort，节省了大概 300 个 mandates 每年。然后做的内容包括 CER（即 Our agent literature review），还包括一致性核查、QT Wiki 这样子的 chatbox。
>
> 这是我现在有的，所以我们可以往两个方向去写：
> 1. 大厂相关的
> 2. 医疗相关的
>
> 写两份 resume 出来。然后原来旧版的那个 resume 就是大学里面的事情或者实习的事情，可以稍微简化一点。还有我不确定我外部做那个AI博主或者说做那个AI application或者说拿个骇客松的比赛啊就是得奖啊这些要不要放上去骇客松的话我做的是一个嗯DI，IS虹口区的一个创智学院联合孵化的，嗯，然后我们是拿了最加潜力奖吧，然后有一万块钱的奖金，做的是open，claude结合roboticsarms的一个结合

---

### Prompt 8
**用途：澄清单位——mandates 即 mandays（人天）**

> 就是 mandays

---

### Prompt 9
**用途：说明黑客松/博主为业余 + 同意做 gap 分析 + 补充 Hackathon 主办方与时间、小红书数据**

> 这些其实是我业余跑的，但是我们可以再打磨一下，再决定要不要写进去。
>
> 然后剩余的那个 gap 分析，我觉得还是可以做的。两处要确认的 Hackathon 主办方市虹口区人才工作局主办方是上海创新创意设计研究院。然后联合举办的是上海工程技术大学。时间是 2026 年 2 月，我们在 27 号周五到 3 月 1 号周日，也就是周末的时间，参加了比赛，评出了奖项。小红书账号的情况如下：
> 1. 粉丝数：1,000+
> 2. 浏览量：20 万
> 3. 点赞量：4.4 万

---

### Prompt 10
**用途：要求用 MD 写出 A/B 两版简历 + 三项 To Do（格式内容 / 叙事逻辑 / 投递方向）+ 授权提交 git**

> 今天希望你帮我把 A 版和 B 版的简历先写出来，采用 MD 的形式，方便我们一步步修改。
>
> 我们需要做的事情（To Do）如下：
>
> 1. 制定简历格式、样式和内容。
> 2. 列出后续在 A 方向和 B 方向准备的叙事逻辑。
> 3. 提供建议投递的方向。
>
> 我们的最终成功目标是真实地投递简历，之后我会持续追踪并查看效果。好的，你可以提交一个git版本。

---

### Prompt 11
**用途：要求把 GitHub 信息 + Handover 信息总结成 Prompt（供别的 Agent 接手开发）**

> 先把这个项目的 GitHub 信息和 Handover 信息总结成 Prompt 给到我，我会让别的 Agent 持续再做开发的。

---

### Prompt 12
**用途：授权 push 到远端**

> 好的，先帮我 push 上去。

---

### Prompt 13
**用途：要求逐字导出所有 prompt + 记录操作流程，输出 md 发到仓库（即本文件）**

> 把这个 session 里我所有写过的 prompt 逐字复制出来，然后不要改写，不要总结，不要优化，每一段标注用途。
>
> 然后在这个过程当中你是怎么样操作的？你用的工具 skill 和实际的调用顺序，帮我记录一下。记不出、不清楚的部分就写"不确定"，不要脑补。输出成一个 md，帮我发送到那个仓库。

---

## Part 2 · AI 操作流程记录

> 说明：工具调用以 Bash 为主（浏览器自动化通过 `agent-browser` CLI 在 Bash 中执行）。同一回合内多个独立调用有时并行发出，**并行调用之间的精确先后顺序不确定**；跨回合的主干顺序是确定的。

### 会话启动（非我主动触发）
- SessionStart hook 自动注入 `superpowers:using-superpowers` skill 内容（系统行为，非我调用）。
- 一批工具为「延迟加载」，需要时用 `ToolSearch` 拉取 schema 后才能调用。

### 阶段 A — 克隆仓库（对应 Prompt 1）
调用顺序：
1. `Bash` — `ls /Users/jianan/Resume`（看目标目录是否为空）
2. `Bash` — `git ls-remote`（确认远端可访问）
3. `Bash` — `git clone` 到 /Users/jianan/Resume
4. `Bash` — `git log` + `ls` + `find`（查看结构）
5. `Read` — README.md
6. `Read` — 01-resume/resume-cn.md

### 阶段 B — 定位简历 docx + 打开猎聘（对应 Prompt 2）
1. `Bash` — `ls` Resume + `git status`（发现 `黄佳楠简历中文版.docx`）
2. `Bash` — `ls` ~/Downloads、~/Desktop（找简历文件，并行）
3. `Bash` — `unzip` docx 到 scratchpad 查看内部结构
4. `Skill` — 调用 `agent-browser-clawdbot`（本 session 唯一一次主动 Skill 调用）
5. `Bash` — Python 从 docx 提取纯文本（读到真实履历）
6. `Bash` — `which agent-browser` + `session list`
7. `Bash` — `agent-browser open` 收藏页 → 超时被转后台，后台命令返回 `Page.navigate` 超时
8. `Bash` — `agent-browser close` 后 `--headed` 重开 → 被重定向到登录页
9. `Bash` — `agent-browser close` 后打开登录页，提示用户手动登录

### 阶段 C — 抓取收藏夹（对应 Prompt 3）
1. `Bash` — `get url` / `get title`（确认已登录，落在 c.liepin.com）
2. `Bash` — `state save liepin-auth.json` + 打开收藏页
   - ⚠️ 注：因 shell 工作目录被重置，该 auth 文件后来落到了仓库根目录，属意外泄漏。后在阶段 J 删除并加入 .gitignore，**未进入任何 commit**。
3. `Bash` — `get html body` → 存 fav.json
4. `Bash` — 多次 Python 解析（首次 JSON 结构判断错误，随即更正）
5. `Bash` — 试 `curPage` 翻页参数（无效，三页返回相同）
6. `Bash` — snapshot 找分页控件 + 查 HTML 找到 `ant-pagination` 结构
7. `Bash` — 依次 `click .ant-pagination-item-{1,2,3}` 抓 list1/2/3.json（成功，得 57 条）
8. `Bash` — 查看单个 job card HTML 结构
9. `Write` — `parse_list.py`
10. `Bash` — 运行，解析出 57 个岗位元信息（title/薪资/城市/公司/经验/学历）
11. `Bash` — 打开一个详情页，定位 JD 容器 `job-intro-container`
12. `Write` — `fetch_details.py`
13. `Bash` — 后台运行，逐个抓 57 份 JD（首轮 33 份成功、24 份空）

### 阶段 D — 排查空 JD + 讨论（对应 Prompt 4）
1. `Bash` — 查后台输出，统计 24/57 为空
2. `Bash` — 打开一个空 JD 页调试，发现为「该职位已暂停招聘」
3. `Write` — `retry_zeros.py`（带状态识别）
4. `Bash` — 后台重试 24 个（结论：全部确为「已暂停招聘」，JD 已下架）

### 阶段 E — 分类 + 补充搜索 + 词频（对应 Prompt 5）
1. `Bash` — `tail`/`sleep` 检查后台（其中一次 `sleep 45` 被拦截）
2. `ToolSearch` — `select:Monitor,TodoWrite`（加载这两个延迟工具的 schema）
3. `TodoWrite` — 建 6 项任务清单
4. `Bash` — 列出全部 57 岗位表格
5. `Bash` — `until` 循环后台等待 retry 结束
6. `Write` — `search.py`（16 组关键词，A/B 各 8 组，限定上海 dqs=020）
7. `Bash` — 后台运行搜索（得 419 个不重复岗位）
8. `Bash` — 对已有 33 份 JD 做方向 A/B 词频统计

### 阶段 F — 打分筛选 + 抓新 JD + 落盘收藏夹（对应 Prompt 6）
1. `Bash` — 读 search.log（16 组结果）
2. `Bash` — 校验搜索解析质量
3. `Write` — `filter.py`（排除算法/开发/销售/注册等，按可达性打分）
4. `Bash` — 运行，419 → 筛到 193（A 147 / B 46）
5. `Write` — `fetch_shortlist.py`
6. `Bash` — 后台抓 91 份新 JD（B 全部 46 + A 前 45，全部成功）
7. `Write` — `gen_targets.py`
8. `Bash` — 生成 `03-job-targets/favorites-liepin.md`
9. `Bash` — 对 91 份新 JD 做能力要求维度统计
   - 顺带更正了我上一回合一个基于收藏夹样本的错误说法（「大厂都要 5-10 年」在 193 岗大盘里不成立）

### 阶段 G — 写两版简历 + 底稿（对应 Prompt 7 提供信息、Prompt 8 澄清 mandays 后落笔）
> 时间线确认在 Prompt 7 回合完成；三份简历文件在 Prompt 8「就是 mandays」之后写入。
1. `Write` — 重写 `01-resume/resume-cn.md`（事实底稿，替换掉姓名/履历全错的旧模板）
2. `Write` — `01-resume/resume-A-互联网AI产品.md`
3. `Write` — `01-resume/resume-B-医疗AI合规.md`
4. `TodoWrite` — 更新进度

### 阶段 H — 补确认信息 + gap 分析（对应 Prompt 9）
1. `Edit` ×2 — resume-cn.md 回填 Hackathon 主办方/时间、小红书数据
2. `Edit` ×2 — resume-A、resume-B 回填 Hackathon 信息
3. `Write` — `gen_shortlist_md.py`
4. `Bash` — 生成 `03-job-targets/search-results.md`（193 岗 + 91 份 JD）
5. `Bash` — 抽取 JD 中具体工具/技能词做统计
6. `Bash` — 读若干 B 类高分 JD 原文
7. `Write` — `02-role-framework/gap-analysis.md`
8. `TodoWrite` — 收尾

### 阶段 I — 打磨简历 + 写策略 + 首次提交（对应 Prompt 10）
1. `Read` — resume-A（精确定位待改段落）
2. `Edit` — resume-A（补 RAG / 评测体系 / 竞品调研 / PRD）
3. `Edit` — resume-B（同类词补齐）
4. `Write` — `02-role-framework/narrative-and-strategy.md`（样式规范 + A/B 叙事 + 三批投递策略 + 追踪表设计）
5. `Bash` — `git status` / 分支 / 身份检查（发现 `liepin-auth.json` 出现在仓库根目录）
6. `Bash` — `rm liepin-auth.json`（删除泄漏的认证文件）
7. `Write` — `.gitignore`（排除 auth/cookie/session/.DS_Store/scratchpad）
8. `Bash` — `git config` 身份 + `git add -A`
9. `Bash` — 校验暂存区无 auth 文件
10. `Bash` — `git commit`（commit `6df1a05`）
11. `Bash` — `git log` 确认

### 阶段 J — 交接 Prompt（对应 Prompt 11）
1. `Bash` — `git remote -v` + 状态（发现本地 ahead 1，未推送）
2. `Bash` — `find` 列出全部 md 文件（核对交接清单）
3. 输出交接 Prompt 文本（未落文件）

### 阶段 K — 推送（对应 Prompt 12）
1. `Bash` — 校验 commit `6df1a05` 内无认证文件
2. `Bash` — `git push origin main`（`28b7fc0..6df1a05`）
3. `Bash` — `git status` 确认同步

### 阶段 L — 本文件（对应 Prompt 13）
1. `Write` — 生成本 `07-process-log/session-log-2026-07.md`
2. 提交 + 推送（见文末 commit）

---

### 工具 / Skill 使用汇总
- **实际用到的工具**：`Bash`（绝大多数，含所有 `agent-browser` 浏览器自动化与 Python 解析脚本）、`Read`、`Write`、`Edit`、`Skill`、`ToolSearch`、`TodoWrite`。
- **主动调用的 Skill**：仅 `agent-browser-clawdbot`（1 次，用于猎聘抓取）。
- **被动加载的 Skill**：`superpowers:using-superpowers`（SessionStart hook 注入，非我调用）。
- **ToolSearch 调用**：1 次，`select:Monitor,TodoWrite`（其中 Monitor 加载后实际未使用）。
- **未使用**：Artifact、Agent（子代理）、WebFetch/WebSearch、AskUserQuestion、Monitor、ScheduleWakeup 等。

### 明确标注「不确定」的部分
- 同一回合内并行 Bash 调用之间的**精确先后顺序**不确定（例如「ls Downloads」与「unzip docx」等并行调用）。
- 阶段 D/E 交界处，检查后台输出的若干 `tail`/`sleep`/`until` 调用的**确切次数与顺序**不确定。
- 部分 Python 解析脚本内**中途试错的重跑次数**（如 JSON 结构判断更正）记忆为「至少一次更正」，确切重跑次数不确定。
- 后台任务（fetch/search）**完成通知到达的确切时点**与我恢复处理的对应回合，边界不确定。
