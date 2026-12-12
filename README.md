# skills

个人 AI Agent 技能库（DeepSeek Harness / Claude Code 兼容格式）。

每个技能是一个目录，含 `SKILL.md`（YAML frontmatter：`name` / `description`）和可选的 `references/` 资源。

## 技能列表

| 技能 | 用途 |
|---|---|
| [`narrative-article`](narrative-article/) | 把任何「有人物、有冲突、有转折」的题材写成人看的故事。八阶段流水线 + 两道硬闸门，产出 1500–2000 字系列长文。内置历史人物类型包。 |

## 安装

本仓库是**自建技能的唯一定义源**，通过符号链接接入 Agent 目录——只有一份真身，改完立即生效，不会出现"两份副本漂移"。

```bash
ln -s ~/Project/skills/narrative-article ~/.agents/skills/narrative-article
```

验证：

```bash
ls -l ~/.agents/skills/narrative-article
# lrwxr-xr-x ... narrative-article -> ~/Project/skills/narrative-article
```

**约定**：只收录自己写的技能。第三方技能（`longbridge-*`、`shadcn`、`beautiful-article` 等）由各自上游管理，不进本仓库——值得装的见 [`RECOMMENDED.md`](RECOMMENDED.md)。

## 推荐的外部技能

经过实际安装验证的外部技能项目，由上游维护、不复制进本仓库：

| 项目 | 技能 | 用途 |
|---|---|---|
| [`ConardLi/garden-skills`](https://github.com/ConardLi/garden-skills) | `motion-showreel` | 用代码做动效 / 产品片 / 动态排版视频，产出 MP4 + 可重建源码 |
| 同上 | `beautiful-article` | 把 URL / PDF / DOCX / Markdown 编成可离线分享的单文件 HTML 长文 |

安装步骤、依赖和 Windows 注意事项见 [`RECOMMENDED.md`](RECOMMENDED.md)。

**新增技能时**：

```bash
mkdir ~/Project/skills/<新技能>          # 在这里写
ln -s ~/Project/skills/<新技能> ~/.agents/skills/<新技能>
cd ~/Project/skills && git add . && git commit -m "feat: 新增 <新技能>" && git push
```

## 结构约定

```
<skill-name>/
├── SKILL.md          # 必需：入口 + 流水线 + 硬性约束
└── references/       # 可选：按需加载的详细文档
    ├── *.md
    └── genres/       # 题材类型包（如适用）
        ├── README.md # 统一接口定义
        └── <genre>.md
```

## narrative-article 的设计

三层分工，加新题材只写一个文件：

- **SKILL.md** —— 八阶段流水线、两道闸门、质检协议
- **references/** —— 跨题材的技艺（定调、写作、评审）
- **references/genres/** —— 题材包（矿脉、结构、判词、证据、剂量）

每个 genre 必须实现固定七段接口，详见 [`narrative-article/references/genres/README.md`](narrative-article/references/genres/README.md)。
