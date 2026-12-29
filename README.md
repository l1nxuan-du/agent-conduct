# agent-conduct

这里收录了我日常用的大部分 Agent 指令，欢迎一起讨论。我希望把需求说清楚之后，Agent 能主动核实情况、完成任务并验证结果，遇到需要我拿主意的事再来问我。

我把日常约定和各类任务的指南索引放在[共享入口](library/instructions.md)里。比如，设计界面时读[设计指南](library/instruction-sets/design-guides.md)，写文案时读[写作与交流](library/instruction-sets/writing.md)。

## 使用前

> [!WARNING]
> **使用这套指令可能显著增加 Token 用量，产生额外费用。**
>
> 当工具支持且你已授权委派时，主 Agent 会在交付前请另一个 Agent 独立复核。纯问答、单次只读查询和复核本身不触发这条约定。

在你授权的范围内，Agent 可能不经事先询问就直接做出可撤销的修改。超出授权或涉及重大取舍时，应先征得你的同意。如果只想听建议，可以直接说「只分析，不改文件」。

## 用 Magpie 管理指令

我用 [Magpie](https://github.com/yetone/magpie) 把同一份入口同步给多个 Agent。专项指南留在本机，供 Agent 按需读取。

1. 把仓库里的 [instruction-sets](library/instruction-sets/) 整个目录复制到 `~/.config/magpie/library/` 下，保留子目录结构。已有同名文件时先对照合并。
2. 打开 Magpie 的「资源库 → 指令」，把 [instructions.md](library/instructions.md) 的内容合并到默认共享指令里。如果指南放在别处，把「按需读取」里的路径改成 Agent 能访问的实际目录。
3. 确认默认指令集已启用，适用范围包含你要使用的 Agent。为该 Agent 开启共享指令并保存。

新开一个会话，用下面的问题检查配置。

> 按你的日常约定，改写一篇文章前该读哪份指南？请打开它，贴出第一段。

检查 Agent 是否实际读取了你放置的 `writing.md`，返回的第一段应以「先看作者想说什么」开头。

---

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) · Copyright © 2026 linxuan-du
