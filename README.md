# AI Media Prompt Generator

基于 **MiniMax H3（Video & Image）**、**MOSS-Image** 和 **Krea 2** 官方文档与迁移规范制作的 Antigravity 自定义技能仓库。

## 目录结构

```text
.agents/skills/ai-media-prompt-generator/
├── SKILL.md
└── references/
    ├── minimax-h3-video.md   # MiniMax H3 视频官方提示词规范 (T2VA / I2VA / FL2VA / L2VA / Ref2VA)
    ├── minimax-h3-image.md   # MiniMax H3 图片官方提示词规范 (T2I / Edit)
    ├── moss-image.md         # MOSS-Image 官方规范 (Caption / Native JSON Layout)
    └── krea-2-migration.md   # Krea 2 官方提示词与迁移规范
```

## 克隆到本地 E 盘

在本地 Windows 终端（PowerShell / CMD）中运行：

```powershell
git clone https://github.com/s041219zy-lang/ai-media-prompt-generator.git E:\ai-media-prompt-generator
```

克隆完成后：
- 在本地 Antigravity App / IDE / CLI 中直接打开 `E:\ai-media-prompt-generator` 文件夹，即可自动加载 `.agents/skills/ai-media-prompt-generator` 技能。
- 如果希望在**本地所有项目**中全局使用，可将 `.agents/skills/ai-media-prompt-generator` 文件夹复制到 `%USERPROFILE%\.gemini\config\skills\`。
