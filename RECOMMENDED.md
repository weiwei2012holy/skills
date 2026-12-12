# 推荐的外部技能

本仓库只收录自己写的技能（见 [README](README.md)）。这里记录经过**实际安装、跑通验证**的外部技能项目：好用，但由各自上游维护，**不复制进本仓库**，请始终从上游安装，以便拿到更新。

## 已验证

| 项目 | 技能 | 用途 | 关键依赖 |
|---|---|---|---|
| [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | [`motion-showreel`](https://github.com/ConardLi/garden-skills/tree/main/skills/motion-showreel) | 用代码做图形 / 文字 / 界面动画视频，产出 MP4 + 可重建源码，最长 20 分钟。适合动效作品集、产品片、UI 动效、Logo 片头、动态排版、讲解视频。 | Node 18+、ffmpeg + ffprobe、Playwright（可复用本机 Chrome / Edge）、tone.js |
| 同上 | [`beautiful-article`](https://github.com/ConardLi/garden-skills/tree/main/skills/beautiful-article) | 把 URL / PDF / DOCX / Markdown / 截图编成可离线打开和分享的**单文件 HTML 网页文章**（reacticle 组件 + 主题），默认 100% 信息保留的长文。 | Node 18+、每个文章工作区独立 `npm install`、Chromium 系浏览器（仅 PDF 导出需要） |

上游同仓库还有 `web-design-engineer`、`web-video-presentation`、`figure-studio`、`kb-retriever`、`gpt-image-2`——尚未在本机验证，按需试用。

## 安装

与本仓库技能同一套办法：clone 一次，再把**每个**技能目录链接进 Agent 技能根。

```bash
git clone https://github.com/ConardLi/garden-skills.git ~/Project/garden-skills

mkdir -p ~/.dsh/skills          # DeepSeek Harness；Claude Code 用 ~/.agents/skills
for s in motion-showreel beautiful-article; do
  ln -s ~/Project/garden-skills/skills/$s ~/.dsh/skills/$s
done
```

Windows（PowerShell，目录联接不需要管理员权限）：

```powershell
git clone https://github.com/ConardLi/garden-skills.git "$env:USERPROFILE\Project\garden-skills"

New-Item -ItemType Directory "$env:USERPROFILE\.dsh\skills" -Force
'motion-showreel', 'beautiful-article' | ForEach-Object {
  New-Item -ItemType Junction -Path "$env:USERPROFILE\.dsh\skills\$_" `
    -Target "$env:USERPROFILE\Project\garden-skills\skills\$_"
}
```

**只链接技能目录这一层。** 技能根下一层的 `SKILL.md` 才会被发现，把 `garden-skills` 整个链接过去不会被识别；嵌套的 `**/SKILL.md` 一律忽略。以后上游新增技能，补一条链接即可，`git pull` 不需要重建。

## 依赖

`motion-showreel` 自带环境自检，装完跑一次就知道缺什么：

```bash
node ~/Project/garden-skills/skills/motion-showreel/scripts/check-env.mjs
```

全绿会打印 `ready`。

- **Playwright + Tone**：`cd <skill>/scripts && npm ci`。装到技能目录下的 `node_modules/`，已被上游 `.gitignore` 忽略。
- **浏览器**：不下载 Playwright 自带 Chromium 也能跑，脚本会回退到本机 Chrome / Edge；也可用 `CHROME_PATH` 显式指定。
- **ffmpeg / ffprobe**：必须进 PATH。Windows：`scoop install ffmpeg` 或 `winget install ffmpeg`。
- 可选 `librosa`：用户自带音乐时，节拍检测更稳。

## Windows 上的坑

- 技能的 `scripts/*.sh` 是 bash 脚本，要用 **Git bash**（`C:\Program Files\Git\bin\bash.exe`）执行；PATH 上的 `bash.exe` 若是 WSL 那个则跑不了。
- 在受限沙箱里 spawn 浏览器会 `EPERM`、msys 会报 `couldn't create signal pipe`，看起来像依赖缺失——换完整权限重跑即可。
- `beautiful-article` 的 `scripts/html-to-pdf.sh` 会把 MSYS 路径（`/tmp/...`、`file:///c/...`）直接传给 `chrome.exe`，在 Windows 上必然报「浏览器返回成功但输出文件不存在」。绕过办法是自己调 Chrome：

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --headless=new --disable-gpu --no-sandbox --hide-scrollbars \
  --no-pdf-header-footer --virtual-time-budget=5000 --print-to-pdf-no-header \
  --print-to-pdf="C:\path\to\out.pdf" "file:///C:/path/to/article.html"
```

需要保留技能自带的打印样式（TOC、分页等）时，把 `scripts/pdf-print-overrides.css` 的内容注入 `</head>` 之前再打印。

## 验证记录

2026-12-12 · Windows 11 · Node 24.3 · ffmpeg 9.1 · Chrome 158（headless 渲染与 WebGL 正常）· playwright 1.63.0 · tone 15.1.22 · `check-env.mjs` 全绿
