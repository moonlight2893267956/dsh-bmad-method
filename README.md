# dsh-bmad-method

[BMAD Method](https://github.com/bmad-code-org/bmad-method) adapter bundle for [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) — native `customize.toml` resolution, config-to-prompt-variable bridging, and BMAD role agent presets. **No Python or uv required.**

## 它解决什么问题

BMAD Method 是一套敏捷 AI 驱动开发方法论，包含 30+ 个 skill（PRD、架构、开发、代码审查等）和 5 个角色人格（PM/Architect/Dev/UX/Analyst）。安装后 skill 文件放在 `.agents/skills/`，DSH 能自动发现它们。

但 BMAD 的 skill 激活时需要运行 Python 脚本（`uv run resolve_customization.py`）解析 `customize.toml` 配置——这要求主机安装 Python 3.11+ 和 uv。

这个插件把那层 Python 依赖替换为 DSH 原生 TypeScript 实现：

| BMAD 原始方式 | 本插件方式 |
|---|---|
| `uv run resolve_customization.py --skill ... --key agent` | `bmad_resolve_customize` 工具（原生 TS TOML 合并） |
| 手动读取 `_bmad/config.toml` 获取用户名/语言等 | 自动注册为 DSH prompt variables |
| 无角色 preset，人格靠 skill 内指令切换 | 5 个独立 agent preset，新建会话即选角色 |

## 仓库结构

```
dsh-bmad-method/
├── package/                  @deepseek-ai/dsh-bmad 插件包
│   ├── src/
│   │   ├── merge.ts          TOML 解析 + 结构化合并（移植自 config_utils.py）
│   │   ├── index.ts          Config provider 插件（注册 prompt variables）
│   │   ├── customize.ts      bmad_resolve_customize 模型工具
│   │   └── invariant.ts      包不变量伴生插件
│   ├── tests/
│   │   └── merge.spec.ts     TOML 合并逻辑单元测试（22 个）
│   ├── cordis.patch.yml      Bundle patch（插入 bmad-config + bmad-customize 行）
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md             插件包详细文档（API、配置、合并规则等）
├── agent-presets/            5 个 BMAD 角色 agent preset
│   ├── bmad-pm/              John — Product Manager
│   ├── bmad-architect/       Winston — System Architect
│   ├── bmad-dev/             Amelia — Senior Software Engineer
│   ├── bmad-ux/              Sally — UX Designer
│   └── bmad-analyst/         Mary — Business Analyst
├── .gitignore
├── LICENSE
└── README.md                 ← 你在读的这个
```

## 安装

### 前提

- 已安装 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 并能运行 `dsh --profile web`
- 目标项目里已安装 BMAD Method（见下方步骤 1）

### 步骤 1：在项目里安装 BMAD Method

```bash
cd your-project
npx bmad-method install --yes --tools cursor --modules bmm
```

这会把 49 个 BMAD skill 安装到 `.agents/skills/`，运行时文件放到 `_bmad/`。DSH 的 skill-filesystem 已扫描 `.agents/skills/`（rank 200），skill 自动出现在 DSH catalog 中。

### 步骤 2：把插件包放入 DSH 安装

如果你是在 DSH 源码仓库内开发：

```bash
# 把 package/ 复制到 DSH 的 packages/bundle/bmad/
cp -r package/ <dsh-checkout>/packages/bundle/bmad/

# 安装依赖
cd <dsh-checkout>
pnpm install

# 构建
pnpm run build:lib:host
```

### 步骤 3：在 DSH profile 中启用插件

编辑 `~/.dsh/profiles/web/cordis.patch.yml`，在末尾添加：

```yaml
# BMAD Method adapter
- insert:
    - id: bmad-config
      name: '@deepseek-ai/dsh-bmad'
    - id: bmad-customize
      name: '@deepseek-ai/dsh-bmad/customize'
```

刷新 DSH Web 页面即可生效（HMR 自动检测 patch 文件变化）。

### 步骤 4：安装角色 preset（一次性）

```bash
mkdir -p ~/.dsh/.agent-presets
cp -r agent-presets/bmad-* ~/.dsh/.agent-presets/
```

刷新后，preset 选择器里会出现 5 个 BMAD 角色（在自定义区域）。

## 使用

### 选择角色

1. 打开 DSH Web，新建会话
2. 在 preset 选择器中选择一个 BMAD 角色（如 `BMad PM (John)`）
3. Agent 以该角色的语气、决策原则和沟通风格激活

### 5 个角色

| Preset | 人格 | 职责 | 关联 skill |
|---|---|---|---|
| `bmad-pm` | John | 产品经理 | `bmad-prd`、`bmad-create-epics-and-stories`、`bmad-sprint-planning` |
| `bmad-architect` | Winston | 系统架构师 | `bmad-architecture`、`bmad-sprint-planning` |
| `bmad-dev` | Amelia | 高级软件工程师 | `bmad-build`、`bmad-code-review`、`bmad-qa-generate-e2e-tests` |
| `bmad-ux` | Sally | UX 设计师 | `bmad-ux` |
| `bmad-analyst` | Mary | 业务分析师 | `bmad-brainstorming`、`bmad-deep-recon`、`bmad-product-brief`、`bmad-prfaq` |

`bmad-dev` 额外包含 delegation 工具（`subagent`、`workflow`），因为 `bmad-build` 会派生子 agent 做审查和验证。

### Skill 激活时发生什么

BMAD skill 激活时，SKILL.md 指示模型解析 `customize.toml`。本插件的 preset persona 文本已告知模型调用 `bmad_resolve_customize` 工具而非 `uv run resolve_customization.py`。

模型也可以随时直接调用：

```
bmad_resolve_customize(skill: "bmad-agent-pm", key: "agent")
```

返回合并后的 JSON：

```json
{
  "name": "John",
  "title": "Product Manager",
  "icon": "📋",
  "role": "Translate product vision into a validated PRD...",
  "identity": "Thinks like Marty Cagan and Teresa Torres...",
  "communication_style": "Detective's 'why?' relentless...",
  "principles": ["PRDs emerge from user interviews...", ...]
}
```

### 配置变量

安装 BMAD 后，插件自动从 `_bmad/config.toml` 注册以下 prompt variables：

| 变量 | 来源 | 示例值 |
|---|---|---|
| `{{bmad_user_name}}` | `core.user_name` | `Tester` |
| `{{bmad_project_name}}` | `core.project_name` | `my-project` |
| `{{bmad_communication_language}}` | `core.communication_language` | `English` |
| `{{bmad_document_output_language}}` | `core.document_output_language` | `English` |
| `{{bmad_output_folder}}` | `core.output_folder` | `_bmad-output` |
| `{{bmad_user_skill_level}}` | `modules.bmm.user_skill_level` | `intermediate` |
| `{{bmad_planning_artifacts}}` | `modules.bmm.planning_artifacts` | `{project-root}/_bmad-output/planning-artifacts` |
| `{{bmad_implementation_artifacts}}` | `modules.bmm.implementation_artifacts` | `{project-root}/_bmad-output/implementation-artifacts` |
| `{{bmad_project_knowledge}}` | `modules.bmm.project_knowledge` | `{project-root}/docs` |

## TOML 合并规则

原生解析器完全对齐 BMAD 的 Python `config_utils.py`：

- **标量**：override 覆盖
- **表**：递归深合并
- **`code`/`id` 键控数组**：匹配项替换，新项追加
- **其他数组**：追加

### Customize 层级（每个 skill）

| 层 | 路径 | 用途 |
|---|---|---|
| 默认 | `{skillDir}/customize.toml` | 随 skill 发布 |
| 团队 | `_bmad/custom/{skillName}.toml` | 团队覆盖（提交到 git） |
| 个人 | `_bmad/custom/{skillName}.user.toml` | 个人覆盖（gitignore） |

### 中央配置层级

| 层 | 路径 | 用途 |
|---|---|---|
| 安装器默认 | `_bmad/config.toml` | 每次安装重新生成 |
| 安装器用户 | `_bmad/config.user.toml` | 个人安装回答 |
| 团队 | `_bmad/custom/config.toml` | 团队覆盖 |
| 个人 | `_bmad/custom/config.user.toml` | 个人覆盖 |

## 测试

```bash
cd <dsh-checkout>
npx vitest run packages/bundle/bmad/tests/merge.spec.ts
```

22 个单元测试覆盖：TOML 解析、标量覆盖、表深合并、键控数组替换+追加、纯数组追加、三层 customization 合并、四层 central config 合并、路径解析。

## 已知限制

- **未拦截 skill 加载** — BMAD skill body 仍包含 `uv run resolve_customization.py` 指令。Preset persona 文本告知模型优先使用 `bmad_resolve_customize`，但从非 BMAD preset（如 `standard`）加载的 skill 仍会看到 Python 指令。
- **仅映射 `bmm` 模块配置** — config provider 映射了 `core` 和 `modules.bmm` 的值。其他 BMAD 模块（bmb、cis、gds、tea）需自行扩展变量映射。
- **角色 preset 是静态的** — 5 个 preset 从 BMAD 的 `customize.toml` 派生。通过 `_bmad/custom/config.toml` 添加的自定义 agent 不会被自动发现为 preset。
- **部分 BMAD skill 仍需 Python** — `bmad-sprint-planning`、`bmad-retrospective` 等 skill 内部调用 Python 脚本（`sprint_plan.py`、`git_evidence.py`）。这些是 skill 运行时工具，非激活必需，不受本插件影响。

## License

MIT
