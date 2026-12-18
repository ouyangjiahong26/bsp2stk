# Issue tracker：GitHub

本仓库的 issue 和任务要求存放在 GitHub Issues 中。所有操作使用 `gh` CLI。

## 约定

- 认证：运行前先 `gh auth status` 确认已登录，未登录时执行 `gh auth login`。个人访问令牌需要 `repo` 范围，令牌存在系统密钥环里，不写进仓库。
- 创建 issue：`gh issue create --title "..." --body-file body.md`。多行正文先写进文件再传入，不塞进命令行参数。
- AI 贡献标记：AI 提交的 issue 与 PR 标题以 `[AI Generated][<类型>]` 开头（类型是大写标签，如 `[FIX]`、`[DOCS]`）。AI 写的评论在最后一行加标记，语言跟正文一致，写明 harness 与模型：中文用 `> 本评论由 <Harness> 的 <模型> 完成。` 或 `> 本评论由 <Harness> 的 <模型> 辅助完成。`，英文用 `> Written by <Harness> using <model>.` 或 `> Drafted by <Harness> using <model>, edited by a human.`
- 读取 issue：`gh issue view <number> --json number,title,body,labels,comments,state,author,createdAt`，用 `jq` 过滤评论，同时获取标签和元数据。
- 列出 issue：`gh issue list --state open`，按需加 `--label`、`--state` 过滤。列表不带正文与评论，要哪条再按上一条读。
- 评论 issue：`gh issue comment <number> --body-file body.md`。
- 添加 / 移除标签：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- 列出标签：`gh label list --limit 200`。
- 创建标签：`gh label create <名称> --color <六位十六进制色值> --description "<含义>"`。已有同名标签要改颜色或说明时加 `--force`。
- 关闭：`gh issue close <number> --comment "..."`

从 `git remote -v` 推断仓库，`gh` 在 clone 内运行时自动识别。

## issue / PR / 评论的格式

文字质量由注入 `AGENTS.md` 的写作要求管，本节管结构与流程。分类、标签与推进面板见下文各节，本节不重复。

### 提案先行

- 动手写代码之前先发 issue 提案，末尾写明是否已有可用实现，得到维护者回应再动手。错别字、修法唯一的明显 bug 等小改动可以直接提 PR。
- 发 issue 前先搜：文档、README、既有 issue 与 PR。已有答案或已有进行中的讨论，评论到既有帖子里，不发新帖。

### issue

- 标题说清对象和目的，不写方案。
- 正文三段：Problem 讲现状与问题，用文档、代码行、真实实例作证据，不写抽象抱怨。Proposal 讲打算怎么改，具体到可判断（关键参数与默认值、保守用户退回现状的开关、为什么安全），有多个选项时给推荐和理由。上下文列出相关的前序 issue、commit、ADR。
- 需要维护者决策的点单独列出（待决策），没写就视为没有。后续在 PR 里落地的，合并前回 issue 评论决策结果。决策记在 issue，不记在 PR 描述里。

### PR

- 创建：`gh pr create --title "..." --body-file body.md --base master`。
- 标题回应 issue 标题：解决哪个 issue，就用它的词说同一件事，不按实现手段另起名字。
- Closes 置顶，其后五段：Summary 一段话讲做了什么。Motivation 为什么值得做，呼应 issue 的 Problem。Changes 逐个文件讲改动点与动机。Why this is safe 说明不变量未动、退路与边界情况。Test plan 逐项报结果，只报事实（命令、数字、截图），既存失败标注 pre-existing。
- 与 issue 方案不一致的落法单独交代。对不上账的，`Closes` 改 `Refs`。

### 评论

- 按身份说话：维护者评审外部 PR 时给结论（我认可 / 需要改 / 此条撤回），不用商量式的口气，也不替对方解释动机。
- 先立主线再展开：先说这条 issue / PR 在解决什么问题，用文件职责与流程对账作支撑。修了什么，先讲因果再讲改法。
- 收尾简短闭环。靠分析说服，不靠篇幅。不用引号包裹术语，不用破折号，不用装饰性符号。
- 不代改他人提交的内容：别人的 issue 正文、PR 描述、评论有问题，以评论提出请作者自己改。维护者直接改的只有 PR 标题、标签、里程碑这类元数据。
- AI 生成的 issue、PR 与评论按“约定”一节的标记规则标识。

## bot 评审与 CI 读取约定

本仓库的 PR 由 bot 评审。本仓库的取值如下。

- bot 用户名：`cislunarspace-bot`
- 结论标题行：`## 结论`
- 可合并判定词：`可以合并`
- 阻塞判定词：`改掉`

结论在 `repos/ouyangjiahong26/bsp2stk/pulls/<number>/reviews` 里该 bot 的评审正文中。标题行是正文第一行非空内容，判定句取标题行之后的第一行非空内容。

`merge-pr` 自带的 `scripts/pr-status.js` 与 `scripts/pr-wait.js` 已按本节口径实现，认证走 `gh`，结论按 `commit_id` 对齐当前 head，检查按 head sha 读取，调用方直接用脚本。下面保留手工读取命令供核对。

- bot 只读 diff 与周边代码，不运行测试、构建、脚本。批准不等于检查通过，测试与检查以 CI 为准。策略为 `cislunarspace` 时，bot 在评审开始时按改动类型给 PR 打 `kind/*` 标签，仓库里要有这些标签。
- 触发评审的有四种 PR 事件：`opened`、`reopened`、`ready_for_review`、`synchronize`（推送新提交）。草稿 PR 与 bot 自己开的 PR 不评审。
- 评论里出现“重新评审”“复审”这类明确要求再审的词会排入一轮，PR 作者与维护者不 @ bot 也行。只 @ bot 是提问，bot 只读回答，不触发评审。
- 评审正文依次是 `## 结论`、`## 改动`、`## 评审范围`、`## 意见`、`## 未做`，有未锚定意见或合并前检查时分别增加 `## 未锚定意见`、`## 合并前检查`，没有行内意见时省略 `## 意见`。
- 判定句有三种。可合并时是 `可以合并。` 或 `可以合并，另有 N 条建议不影响合并。`。要求修改时是 `改掉下列各项后可合并。` 或 `改掉 N 条阻塞、M 条应改后可合并。`。需要维护者决定时是 `需要维护者决定是否纳入。`。
- 行内意见以 `阻塞项：`、`应改项：`、`建议：` 开头。有前两类意见时结论一定是要求修改，bot 提交 `CHANGES_REQUESTED`。两类都没有时结论是批准或评论，bot 相应提交 `APPROVED` 或 `COMMENTED`，`COMMENTED` 不算批准。`建议` 不改变结论。GitHub 上 bot 提交评审时不解决新开的建议会话，要到下一轮评审不再报出这条意见时才由 bot 标为已解决，规则集要求会话全部解决时得当轮由人处理。
- 上一轮的意见这一轮仍然成立时，bot 在原会话里回复，原会话已解决的会重新打开。上一轮的意见这一轮不再报出时，bot 把原会话标为已解决。
- 以“已收到”开头的评论是排队回执，不是结论。回执可以按部署关闭，没有回执不影响评审。
- 同一 PR 的评审、回答、补充共用一个队列位，串行执行。评审进行中推送新提交时，这一轮停止，不发布旧 head 的结论，改以新 head 重新评审。

### 等待评审

按 head 对齐，不按时间戳判断。GitHub API 返回 UTC 时间，本地 `date` 用本地时区，两边直接比较会漏掉刚到的评审。

读 `gh api "repos/ouyangjiahong26/bsp2stk/pulls/<number>/reviews?per_page=100" --paginate`，按下面三步取结论：

1. 取 PR 当前的 head：`gh pr view <number> --json headRefOid --jq .headRefOid`。
2. 只留该 bot 的、`commit_id` 等于当前 head 的、正文非空的评审。bot 在评审会话里的回复是一条空正文的 `COMMENTED` 评审，`commit_id` 仍是当时的 head，不排除就会盖掉同一 head 上的批准。
3. 取其中最后一条的状态。`APPROVED` 是通过，`CHANGES_REQUESTED` 是阻塞意见，`COMMENTED` 是需要维护者决定，按未批准处理。

等待期间 head 变化时改等新 head，不按旧 head 报通过。规则集开启 `dismiss_stale_reviews_on_push`（推送后驳回过期批准）时，推送后旧批准失效，要重新等评审。

用“更新分支”把默认分支并入 PR 分支后，GitHub 把此前各条批准的 `commit_id` 改成新的合并提交，批准仍然有效。这时读到当前 head 已批准，可能只是旧批准被改了指向。CI 由评审通过后派发的仓库仍要等新 head 的派发运行，见下一节。

## CI 与检查

必需检查：无。规则集未配置，PR 上的检查不阻断合并。

CI 的触发方式：PR 事件直接触发。`.github/workflows/ci.yml` 在 `pull_request` 时运行 `python -m compileall -q src tests` 语法检查。完整测试在发布工作流 `.github/workflows/release.yml` 中于打 `v*` 标签时运行。

PR 事件直接触发时，检查挂在 PR 上。用 `gh pr checks <number> --watch` 等检查结束，等不到或要看原始数据时用 `gh api "repos/ouyangjiahong26/bsp2stk/commits/<sha>/check-runs"`。

## 合并约定

合并方式：`squash`。`/merge-pr` 与 `/issue-pipeline` 先取调用参数，没给时读这一行，两者都没有就用 `squash`。合并后本地分支不在 base 历史中，`/merge-pr` 删本地分支用 `git branch -D`。

`gh pr merge <number> --squash`、`--merge`、`--rebase` 与取值一一对应。squash 用 `--subject` 显式给出提交标题，用 `--body-file` 给出正文。省略 `--subject` 时平台拿 PR 标题当提交标题，标题里的 AI 标记就进了提交历史。

仓库设置：允许 squash、merge、rebase 三种合并方式，合并后不自动删除源分支。读取命令是 `gh repo view --json mergeCommitAllowed,rebaseMergeAllowed,squashMergeAllowed,deleteBranchOnMerge`。

## 分支规则

`master` 未配置规则集或分支保护。

## Pull request 作为分诊渠道

PR 作为请求渠道：否。

设为 `是` 时，PR 与 issue 走相同的标签和状态，使用 `gh pr` 等价命令：

- 读取 PR：`gh pr view <number> --json number,title,body,labels,author,comments,state,createdAt`，`gh pr diff <number>` 看 diff。
- 列出待分诊的外部 PR：`gh pr list --state open --json number,title,body,labels,author,comments`，再对每个 PR 运行 `gh api repos/ouyangjiahong26/bsp2stk/pulls/<number> --jq .author_association`，只保留 `CONTRIBUTOR`、`FIRST_TIME_CONTRIBUTOR` 或 `NONE` 的（去掉 `OWNER`、`MEMBER`、`COLLABORATOR`）。
- 评论 / 打标签 / 关闭：`gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

## 编号空间

GitHub 的 issue 与 PR 共用一个编号序列，`#42` 可能是其中任一。解析引用时运行 `gh api "repos/ouyangjiahong26/bsp2stk/issues/42" --jq '.pull_request != null'`，结果为 `true` 的是 PR。不要按编号猜类型，也不要先猜一种再回退到另一种。

## 工作状态

本项目技能不读写看板或项目字段。工作状态用标签表达，状态流转见 `/triage` 的角色与流转规则。

## 产品验证

`qa-loop` 与 `issue-pipeline` 从这里取产品验证的方式。

- 证据形态：`命令产物`。
- 证据命令：`uv run pytest`。

验证评论写明所用命令、产物路径、提交 SHA。

## 当技能说“发布到 issue tracker”时

创建一个 GitHub issue。

## 当技能说“读取某个 issue”时

运行 `gh issue view <number> --json number,title,body,labels,comments,state,author,createdAt`。
