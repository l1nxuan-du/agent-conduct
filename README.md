# agent-conduct

这里收录了我日常用的大部分 Agent 指令。我希望把需求说清楚之后，Agent 能主动核实情况、完成任务并验证结果，遇到需要我拿主意的事再来问我。

[共享入口](library/instructions.md)里有「用英语思考，中文回答」这样的日常约定，也列出了 Agent 做不同任务时该读的指南。你可以直接从[视觉与交互设计](library/instruction-sets/design-guides.md)或[写作与交流](library/instruction-sets/writing.md)里挑几条自己用得上的指令。

欢迎一起讨论。想反馈问题、分享经验或修订指令，可以参考[如何提交 Issue 和 PR](CONTRIBUTING.md)。

## 使用前

> [!WARNING]
> **使用这套指令可能显著增加 Token 用量，产生额外费用。**
>
> 当工具支持且你已授权委派时，这套指令要求主 Agent 在交付前请另一个 Agent 独立复核。纯问答、单次只读查询和复核本身不触发这条约定。

在你授权的范围内，Agent 可能不经事先询问就直接做出可撤销的修改。超出授权或涉及重大取舍时，应先征得你的同意。如果只想听建议，可以直接说「只分析，不改文件」。

## 用 Magpie 管理指令

我用 [Magpie](https://github.com/yetone/magpie) 把同一份入口同步给多个 Agent。专项指南留在本机，供 Agent 按需读取。

先在 Magpie 的「资源库 → 指令」里确认共享范围。给 Agent 开启共享时，**如果只启用了一套指令，Magpie 会自动把这套指令分给它。** 启用了多套时，Magpie 会让你选一套。

1. 把仓库里的 [instruction-sets](library/instruction-sets/) 整个目录复制到 `~/.config/magpie/library/` 下，保留子目录结构。已有同名文件时先对照合并。
2. 把 [instructions.md](library/instructions.md) 的内容合并到选定的指令集里。如果指南放在别处，把「按需读取」里的路径改成 Agent 能访问的实际目录。
3. 保存并启用这套指令。确认要使用的 Agent 已开启共享，再展开指令集，检查是否选中了该 Agent。

新开一个会话，用下面的问题检查配置。

> 按你的日常约定，改写一篇文章前该读哪份指南？请打开它，贴出第一段。

检查 Agent 是否实际读取了你放置的 `writing.md`，返回的第一段应以「先看作者想说什么」开头。

---

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) · Copyright © 2026 linxuan-du
