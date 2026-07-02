# AI Product UI Workflow

作者：十二-Leo

`ai-product-ui-workflow` 是一套面向产品经理、UI 设计师和独立开发者的 Codex Skill，用来把一个产品想法按阶段推进成可交付的 UI 资产。

它不是一条“万能提示词”，而是一套可复用流程：

```text
产品想法 -> PRD -> 黑白原型 -> 主视觉稿 -> 视觉规范/可选 IP 规范 -> 全页面 UI
```

## 适合谁

- 不熟练使用 AI，但想把产品想法快速整理成 PRD 的产品经理
- 想用 AI 提升原型、视觉探索和规范整理效率的 UI 设计师
- 想从想法快速走到可开发 UI 的独立开发者
- 想制作 AI 产品设计教程、案例演示或交付流程的人

## 这个 Skill 能做什么

- 从一句产品想法生成结构化 PRD
- 从 PRD 生成黑白低保真 HTML 原型
- 用“黑白原型 + 风格参考图”生成高保真主视觉稿
- 从主视觉稿提取视觉规范 Markdown
- 可选生成 IP 形象规范与素材包规划
- 结合原型和规范生成最终全页面 UI 或 Figma-ready 设计稿
- 为教程或短视频整理讲解流程与公开提示词模板

## 核心方法

这套流程的关键不是直接让 AI 画最终 UI，而是分阶段降低不确定性：

1. 先把产品想法整理成 PRD，明确用户、场景、页面和流程。
2. 再生成黑白原型，先确认页面结构，不急着做视觉。
3. 在黑白原型确定后，让用户决定是否继续。
4. 如果继续，把黑白原型和风格参考图一起交给 AI，迁移风格但保留结构。
5. 从选定视觉稿中提取设计规范，再生成完整页面。

注意：IP 形象规范是可选模块。只有产品确实包含角色、吉祥物、贴纸、头像或插画系统，或者用户明确要求时，才生成 IP 规范。

## 安装方法

把这个仓库 clone 到 Codex 的 skills 目录中。

### Windows PowerShell

```powershell
$skills = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME "skills" } else { Join-Path $env:USERPROFILE ".codex\skills" }
git clone https://github.com/2558497967long-droid/ai-product-ui-workflow.git (Join-Path $skills "ai-product-ui-workflow")
```

如果你使用 SSH：

```powershell
$skills = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME "skills" } else { Join-Path $env:USERPROFILE ".codex\skills" }
git clone git@github.com:2558497967long-droid/ai-product-ui-workflow.git (Join-Path $skills "ai-product-ui-workflow")
```

安装后重启 Codex，或开启新对话，让 Codex 重新发现 skill。

## 使用方法

在 Codex 中直接调用：

```text
Use $ai-product-ui-workflow 帮我把这个产品想法做成 PRD 和黑白原型：一个给孩子睡前陪伴的 App。
```

也可以指定只跑某个阶段：

```text
Use $ai-product-ui-workflow 基于这个 PRD 生成黑白低保真 HTML 原型。
```

生成黑白原型后，skill 会停下来询问是否继续进入高保真视觉阶段。如果不继续，它会整理当前 PRD 和原型交付路径并结束本次流程。

如果要继续生成视觉稿，可以这样说：

```text
继续。请把黑白原型和这张风格参考图结合，生成 3 个主页面的高保真视觉方向。
```

如果要制作教程或短视频文案：

```text
Use $ai-product-ui-workflow 把这套流程整理成适合小红书/抖音的口播文案和 PPT 分页脚本。
```

## 文件说明

```text
ai-product-ui-workflow/
  SKILL.md
  agents/
    openai.yaml
  references/
    prompt-templates.md
```

- `SKILL.md`：Codex 读取的核心工作流说明，包含阶段、产物、质量检查和停靠点。
- `agents/openai.yaml`：Codex UI 中展示 skill 时使用的名称、简介和默认提示。
- `references/prompt-templates.md`：公开提示词模板，适合教程、销售页或用户学习时引用。

## 推荐项目产物结构

使用 skill 处理一个真实项目时，建议按下面结构输出：

```text
project-name/
  00-source/
  01-prd/
  02-wireframe/
  03-visual-direction/
  04-specs/
  05-final-ui/
  06-handoff/
```

这样每个阶段的产物都能独立检查，也方便后续接入 Figma 或继续修改。

## 公开提示词

提示词模板位于：

[references/prompt-templates.md](references/prompt-templates.md)

这些模板可以公开给用户学习，也可以放进教程、课程、图文笔记或短视频配套资料中。

## 注意事项

- 不要跳过 PRD 和黑白原型，直接让 AI 画最终 UI。
- 黑白原型阶段只解决结构，不解决视觉风格。
- 高保真阶段必须同时提供结构来源和风格来源。
- 视觉规范必须从选定视觉稿中提取，不要写成泛泛的设计理论。
- 如果用户不需要 IP 系统，不要强行生成 IP 角色。

## License

目前未指定开源协议。公开使用或二次分发前，请先确认作者授权方式。
