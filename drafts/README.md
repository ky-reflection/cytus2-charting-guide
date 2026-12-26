# Cytus II 写作资料与交接入口

这里保存作者口述、访谈问题、整理底稿和写作试稿。作者提供创作判断与案例，AI 负责组织文字。材料与正文草稿一起在 [正式仓库的 draft 分支](https://github.com/ky-reflection/cytus2-charting-guide/tree/draft) 公开同步。MkDocs 只从 `docs/` 构建站点，本目录不进入站点。

## 新上下文的阅读顺序

先读仓库根目录的 [AGENTS.md](../AGENTS.md)，再读 [SESSION.md](SESSION.md) 的当前进度，随后按本次任务查阅问题、原话和整理稿。当前用户的新指令优先于归档时的状态。

| 文件 | 用途 |
| --- | --- |
| [SESSION.md](SESSION.md) | 已回答和未回答的题号、当前停留位置、续接方式与容易写错的要点 |
| [author-interview.md](author-interview.md) | 稳定的问题编号与作者原话，是整理时的核对依据 |
| [interview-notes.md](interview-notes.md) | 按主题组织的论点，允许依据新增口述继续修订 |
| [reading-plan.md](reading-plan.md) | 新的章节组织讨论稿和常见配置图例设想 |
| [writing-outline.md](writing-outline.md) | 原章节提纲，供查找访谈材料和案例缺口 |
| [sostenuto-supplement.md](sostenuto-supplement.md) | 初探的局部补充试稿及留给后文的设计论点 |

`author-interview.md` 中的“已有口述材料”与整理稿性质不同：前者保留作者原话，后者是 AI 对这些原话的组织。遇到含义、强度或条件不一致时，回查原话及后续解释。

## 每轮怎样继续

1. 先按 [AGENTS.md](../AGENTS.md) 的同步流程取得正式仓库 `draft` 分支的最新提交，再根据 `SESSION.md` 和本次用户输入确定要处理的回答或任务。最近未答问题只是候选，作者可以继续回答其他题号。
2. 新回答追加到 `author-interview.md` 的原话区，标明题号。保留原话中的限定与口语表达。
3. 将论点归入 `interview-notes.md`，保留它的适用情境；遇到尚未解释的术语或设计判断，记录具体缺口。
4. 必要时更新 `writing-outline.md` 或局部试稿。具体案例、时间定位和配置由作者材料支持。
5. 更新 `SESSION.md` 中的题号状态、最近问题和待讨论事项。核对本轮变更，提交并推送到正式仓库的 `draft` 分支，使其他工作区能取得更新。

原有 Q01 至 Q43 保持题号。若增加问题，从现有最大编号之后追加；同一题的后续回答可以追加补充记录。合并不同工作区的记录时保留双方原话，核对题号和状态，再更新整理稿。

## 在另一台电脑继续

首次取用时可直接克隆写作分支。

```sh
git clone --branch draft https://github.com/ky-reflection/cytus2-charting-guide.git
```

已有正式仓库的工作区可直接跟踪该仓库的 `draft`。旧写作仓库的工作区如有尚未同步的记录，请先保留，再按题号核对并迁入正式仓库。跨设备同步只需访问正式仓库。

从 [交接状态](SESSION.md) 确认当前进度。说“继续”时按作者的输入接着访谈或整理正文。说 `packup` 时更新交接，核对本地和远端提交。详见 [协作说明](../AGENTS.md)。
