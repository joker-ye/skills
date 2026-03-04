# joker-ye' Skills

一个精选的、用于全栈 Vue/TypeScript 开发的代理技能集合，通过 CLI 工具从上游存储库同步的技能。
[Agent Skills](https://agentskills.io/home)

## Installation

```bash
npx skills add rockcookies/skills --skill='*' -g
```

或安装特定技能:

```bash
npx skills add rockcookies/skills --skill='vue-best-practices' -g
```

在 skills 中了解更多关于 CLI 的使用方法。 [skills](https://github.com/vercel-labs/skills).

## Skills

### 手动维护的技能

> 由 jokerye 维护的主观工作流程和规范。

| Skill | Description |
|-------|-------------|
| [evo-archiving](skills/evo-archiving) | 实施后更新架构文档和账本以存档变更，确保 AI 上下文连续性 |
| [evo-brainstorming](skills/evo-brainstorming) | 在开始任何创意工作前，探索用户意图、需求和设计 |
| [evo-executing-plans](skills/evo-executing-plans) | 执行书面实施计划，批量执行和审查检查点 |
| [evo-writing-plans](skills/evo-writing-plans) | 在接触代码之前，为多步骤任务编写全面的实施计划 |
| [git-master](skills/git-master) | 精通原子提交、变基和历史管理的 Git 专家，带风格检测 |
| [node-dev](skills/node-dev) | 现代 JavaScript/TypeScript 运行时开发规范和工具 |

### 专有技能

从外部仓库同步，这些仓库维护自己的技能。

| Skill | Description | Source |
|-------|-------------|--------|
| [tsdown](skills/tsdown) (Official) | tsdown - TypeScript library bundler powered by Rolldown | [rolldown/tsdown](https://github.com/rolldown/tsdown) |
| [turborepo](skills/turborepo) (Official) | Turborepo - high-performance build system for monorepos | [vercel/turborepo](https://github.com/vercel/turborepo) |
| [vueuse-functions](skills/vueuse-functions) (Official) | VueUse - 200+ Vue composition utilities | [vueuse/skills](https://github.com/vueuse/skills) |
| [vue-best-practices](skills/vue-best-practices) | Vue 3 + TypeScript best practices | [vuejs-ai/skills](https://github.com/vuejs-ai/skills) |
| [vue-router-best-practices](skills/vue-router-best-practices) | Vue Router best practices | [vuejs-ai/skills](https://github.com/vuejs-ai/skills) |
| [vue-testing-best-practices](skills/vue-testing-best-practices) | Vue testing best practices | [vuejs-ai/skills](https://github.com/vuejs-ai/skills) |
| [find-skills](skills/find-skills) | Discover and install agent skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| [skill-creator](skills/skill-creator) | Create, modify, and benchmark agent skills | [anthropics/skills](https://github.com/anthropics/skills) |
| [frontend-design](skills/frontend-design) | Production-grade frontend interfaces with high design quality | [anthropics/skills](https://github.com/anthropics/skills) |
| [web-design-guidelines](skills/web-design-guidelines) | Web Interface Guidelines compliance and UX audits | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |

## 工作原理

该项目使用一个 CLI 工具（ pnpm start ）来管理供应商技能仓库：:

1. **`pnpm start vendor`** - Clone/update external git repositories into `vendor/`
2. **`pnpm start sync`** - Copy skill files from vendor repos into `skills/`
3. **`pnpm start cleanup`** - Remove orphaned vendor repositories

存储库源和技能映射在 meta.ts 中配置。 [meta.ts](meta.ts).

## 开发

```bash
# Install dependencies
pnpm install

# Clone vendor repositories
pnpm start vendor

# Sync skills from vendors
pnpm start sync

# Clean up orphaned vendors
pnpm start cleanup
```

## 致谢

Project structure and workflow inspired by [antfu/skills](https://github.com/antfu/skills).

## License 许可证

MIT
