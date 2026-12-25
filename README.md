# agent-conduct

这是我日常使用 Agent 时使用的指令集（大部分）。公开用于互相交流讨论与学习。致力于以较低的学习成本制作高质量的项目

日常约定放在一份简短的[共享入口](library/instructions.md)里（也就是常用的 [AGENTS.md](http://AGENTS.md) ）。

## [推荐]用 Magpie 管理指令

参照下方目录，让 AI 或自行在本机搭建与我相同的目录结构。

1. &#x20;把 `instruction-sets/` 按原层级放到 Magpie 的 `library/` 下。如果配置目录不同，同步调整[共享入口](library/instructions.md)中的路径。
2. **主入口（AGENTS.md/instructions.md）：** 在 Magpie 中把 `instructions.md` 的内容合并到默认共享指令，其余文件由 Agent 按需读取。

## 目录结构

```text
~/.config/magpie/
└── library/
    ├── instructions.md
    └── instruction-sets/
        ├── development-habits.md
        ├── project-architecture.md
        ├── project-architecture-planning.md
        ├── project-architecture-repo.md
        ├── project-architecture-workflow.md
        ├── project-architecture-plugins.md
        ├── project-architecture-ops.md
        ├── project-architecture-docs.md
        ├── orchestration.md
        ├── routing.md
        ├── review-guide.md
        └── instruction-maintenance-constraint.md
```

## 许可

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) · Copyright © 2026 linxuan-du
