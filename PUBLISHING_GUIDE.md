# music-education-research-writer 发布说明

这份文档回答两件事：

1. GitHub 仓库应该怎么整理，应该上传哪个文件夹或哪些内容
2. GitHub / SkillHub / ClawHub 页面上，这个 Skill 应该怎么写说明

## 一句话结论

如果你要上传到 GitHub：

- 不要上传外层的 `GPT_CodeX/`
- 也不要把 `music-education-research-writer/` 再套一层父目录
- 直接把 `music-education-research-writer/` 里面的内容，作为 GitHub 仓库根目录上传

如果你要上传到 SkillHub / ClawHub：

- SkillHub 优先上传 `dist/music-education-research-writer.zip`
- ClawHub / OpenClaw 风格页面优先上传 `dist/music-education-research-writer.skill`
- 如果页面只接受 `.zip`，就上传 `.zip`

## 发布流程图

```mermaid
flowchart LR
    A["本地源码目录<br/>music-education-research-writer/"] --> B["GitHub 仓库源码"]
    A --> C["dist/music-education-research-writer.zip"]
    A --> D["dist/music-education-research-writer.skill"]
    B --> E["GitHub Releases"]
    C --> F["SkillHub 上传"]
    D --> G["ClawHub / OpenClaw 上传"]
    C --> G
```

## 1. GitHub 仓库应该怎么放

### 推荐仓库名

```text
music-education-research-writer
```

### 推荐仓库结构

GitHub 仓库根目录建议直接长这样：

```text
music-education-research-writer/
├── SKILL.md
├── README.md
├── PUBLISHING_GUIDE.md
├── .gitignore
├── references/
├── templates/
├── examples/
├── tests/
└── scripts/
```

### 你应该上传什么

如果是上传到 GitHub 仓库，推荐上传这些内容：

- `SKILL.md`
- `README.md`
- `PUBLISHING_GUIDE.md`
- `.gitignore`
- `references/`
- `templates/`
- `examples/`
- `tests/`
- `scripts/`

### 不建议作为源码仓库主内容上传什么

- 不要上传外层目录 `GPT_CodeX/`
- 不要只上传 `dist/`
- 不要把压缩包当作 GitHub 仓库源码本体

### `dist/` 怎么处理更合适

推荐做法：

- 源码仓库里不把 `dist/` 当作主要开发内容
- 用 GitHub Releases 上传：
  - `music-education-research-writer.zip`
  - `music-education-research-writer.skill`

这也是为什么仓库里已经放了 `.gitignore`，默认忽略 `dist/`

## 2. 最推荐的上传方式

### 方式 A：GitHub 仓库

适合展示源码、README、结构和长期维护。

上传内容：

- 上传 `music-education-research-writer/` 内部所有源码内容作为仓库根目录

### 方式 B：GitHub Releases

适合给别人直接下载可安装包。

上传内容：

- `dist/music-education-research-writer.zip`
- `dist/music-education-research-writer.skill`

### 方式 C：SkillHub

适合直接发布为可浏览、可上传、可安装的 Skill 页面。

推荐上传：

- `dist/music-education-research-writer.zip`

### 方式 D：ClawHub / OpenClaw 兼容上传

推荐上传：

- `dist/music-education-research-writer.skill`

如果页面只接受 `.zip`：

- 上传 `dist/music-education-research-writer.zip`

## GitHub / Hub 的关系图

```mermaid
flowchart TD
    A["源码说明<br/>SKILL.md + README + references + templates"] --> B["GitHub 仓库"]
    A --> C["打包脚本生成 zip / skill"]
    C --> D["SkillHub 页面"]
    C --> E["ClawHub 页面"]
    B --> F["给用户浏览源码"]
    D --> G["给用户浏览与安装"]
    E --> H["给兼容平台导入与分发"]
```

## 3. GitHub 页面应该怎么写

GitHub 页面最重要的是 3 个位置：

1. 仓库名称
2. 仓库简介
3. `README.md`

### 仓库名称

```text
music-education-research-writer
```

### 仓库简介

可直接用这一句：

```text
A publishable agent skill for music education and social science research: literature reviews, theory models, research gap analysis, and corpus-guided academic writing with citation integrity.
```

### 推荐 GitHub Topics

```text
agent-skill, academic-writing, literature-review, music-education, education-research, social-science, research-gap-analysis, theory-modeling, openclaw, skillhub
```

## 4. SkillHub / ClawHub 页面应该怎么写

页面说明建议分成四层：

1. 一句话简介
2. 它能做什么
3. 它适合谁
4. 它和通用 academic-writing skill 的区别

### 推荐短简介

```text
Helps conduct music education and social science academic research by turning user-provided corpora into literature reviews, theory models, and research gap analyses with strict evidence hierarchy and citation integrity.
```

### 推荐中文版一句话说明

```text
一个面向音乐教育与社科研究的学术写作 Skill，可基于用户提供的文献、课堂材料和 iMA 导出资料生成文献综述、理论模型和研究空白分析，并严格区分证据等级。
```

### 推荐卖点文案

- 面向音乐教育、教育研究、AI 音乐教育研究，而不是通用论文润色
- 默认先判断、再筛选、再建框架、再局部扩写，避免 token 浪费
- 支持 iMA 导出材料、本地 `research_corpus`、课堂观察、问卷、访谈、研究日志
- 严格禁止伪造作者、年份、期刊、DOI 和政策文件
- 支持中文核心期刊、CSSCI、普通高中音乐课程与中国教育情境

## 5. 可直接复制的页面说明模板

### 模板 A：GitHub 仓库首页短说明

```md
# music-education-research-writer

A publishable agent skill for music education and social science research. It helps transform user-provided literature, iMA exports, classroom observations, policy texts, and research notes into structured literature reviews, theory models, and research gap analyses with strict citation integrity.
```

### 模板 B：SkillHub / ClawHub 页面简介

```md
## What This Skill Does

This skill supports music education, education research, and AI-plus-music-education research. It helps users work from real materials rather than fabricated citations.

It is especially useful for:

- literature review structuring
- theory and concept model building
- research gap identification
- opening-report argumentation
- Chinese core-journal topic framing

## Why It Is Different

Unlike generic academic-writing skills, this skill is designed for:

- music education and social science methodology
- evidence hierarchy and citation integrity
- iMA-exported materials and local research corpora
- Chinese high-school music curriculum and education context

## Safe Defaults

- does not fabricate authors, journals, years, DOI values, or policy documents
- does not default to full-paper generation
- screens large corpora before deep analysis
- optimizes for research value per token
```

## 6. 使用步骤说明文档

下面这段适合直接贴到 GitHub README、SkillHub 详情页、ClawHub 详情页，或者另存为教程文档。

```md
# 使用步骤

## Step 1：准备材料

将材料放入 `research_corpus/`，例如：

```text
research_corpus/
├── literature/
├── policy/
├── notes/
├── observations/
├── interviews/
├── questionnaires/
└── manifest.md
```

可包含：

- PDF 文献
- Markdown 笔记
- Word 文档
- iMA 导出内容
- 课堂观察记录
- 问卷和访谈材料

## Step 2：调用 Skill

推荐先这样说：

```text
请用 Standard Mode。先不要写成长文。请先判断任务类型、筛选高相关材料、建立研究框架，再决定是否扩写。
```

## Step 3：先拿到结构化结果

默认输出通常包括：

- 任务诊断
- 材料筛选
- 研究框架
- 文献综述结构
- 理论模型草案
- 研究空白矩阵

## Step 4：按需深入

如果你要继续，可以再发：

```text
请用 Deep Mode，把文献综述部分扩写成论文正文。
```

或者：

```text
请继续把理论模型展开成正式开题报告论证。
```

## Step 5：检查证据

输出中应重点看：

- 是否区分了 `A-E` 证据等级
- 是否标注了 `待核验`
- 是否列出 `需要补充的文献清单`
- 是否说明每段结论来自哪些材料
```

## 7. 页面上最适合展示的内容顺序

如果你不想写太多介绍，推荐页面按这个顺序排：

1. 一句话简介
2. 适用场景
3. 三个核心能力
4. 使用步骤
5. 安全与学术诚信说明

## 8. 最精简版页面说明

如果页面字数很少，可以直接用下面这段：

```md
music-education-research-writer is a research-focused skill for music education and social science writing. It helps synthesize user-provided literature, iMA exports, classroom observations, policy texts, and research notes into literature reviews, theory models, and research gap analyses. It emphasizes citation integrity, evidence hierarchy, Chinese education context, and token-efficient staged output instead of one-shot full-paper generation.
```

## 9. 我建议你实际怎么上传

### 上传到 GitHub 时

上传这个文件夹里的源码内容作为仓库根目录：

```text
/Volumes/AlfredLi-1T/GPT_CodeX/music-education-research-writer
```

但在 GitHub 仓库里，建议展示的是其中的源码内容本身，而不是再包一层父目录。

### 上传到 SkillHub 时

优先上传：

```text
/Volumes/AlfredLi-1T/GPT_CodeX/music-education-research-writer/dist/music-education-research-writer.zip
```

### 上传到 ClawHub / OpenClaw 风格页面时

优先上传：

```text
/Volumes/AlfredLi-1T/GPT_CodeX/music-education-research-writer/dist/music-education-research-writer.skill
```

## 10. 当前可核对的公开说明

截至 `2026-04-27`，我核对到这些公开信息：

- SkillHub 的 My Skills 页面写明支持 `Upload ZIP or SKILL.md`，可直接上传 ZIP 或 SKILL.md。
  来源：[SkillHub My Skills](https://www.skillhub.club/app/skills)
- ClawHub 官方说明指出 `.skill` 是标准 ZIP，且如果页面只接受 `.zip`，可以直接改用 `.zip` 扩展名上传。
  来源：[ClawHub Skill Provenance](https://clawhub.ai/skills/skill-provenance)
- OpenClaw 文档说明 Skill 是一个包含 `SKILL.md` 的目录，`SKILL.md` 的 frontmatter 至少应包含 `name` 和 `description`。
  来源：[OpenClaw Skills Docs](https://github.com/openclaw/openclaw/blob/main/docs/tools/skills.md)

## 11. 发布前最后检查

- GitHub 仓库根目录是否直接看到 `SKILL.md`
- `README.md` 是否可直接帮助别人理解用途
- `dist/` 里的 `.zip` / `.skill` 是否已重新打包
- 页面说明是否强调“基于真实材料，不伪造文献”
- 页面说明是否写清楚适用方向：音乐教育、教育研究、AI 音乐教育、中文核心期刊语境

## 12. 最后建议

最稳的发布方式是：

1. GitHub 建源码仓库
2. GitHub Releases 上传 `.zip` 和 `.skill`
3. SkillHub 上传 `.zip`
4. ClawHub / OpenClaw 上传 `.skill`

这样源码展示、安装分发、平台兼容性都会比较好。
