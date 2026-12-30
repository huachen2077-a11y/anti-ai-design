# anti-ai-design — 跨载体去 AI 味设计与验收 Skill

用**负向约束、量化排版与可访问性硬指标、3 轮人工减法及 6 项发布前自检**，去掉海报、X 长文 `5:2` 封面、内容型博客、工具交互与动态视频中的“AI 味”。

核心前提：**设计是信息降噪，不是堆叠装饰**——突出 10% 核心信息、弱化 30% 辅助信息、删掉 60% 冗余元素。

## 实测对比（Before / After）

同一主题（《镜头语言的克制》 / `AIGC 短片如何去掉廉价炫技感`）、同一 X 长文 `5:2` 画幅（`1500×600`，2× 导出 **`3000×1200` PNG**）：

### 反例 v0：无约束“帮我做高级一点”默认输出
![反例 v0：无约束 AI 味封面](./examples/v0-ai-slop.png)

### 成片 v1：走完 `anti-ai-design` 4 步链路后
![成片 v1：去 AI 味 5:2 封面](./examples/v1-anti-ai.png)

**实测核验指标（v1）**：
- **配色（60-30-10）**：`#121316` 暗炭底 + `#F5F5F5` / `#B8BFC8` 灰白文字 + `#E59A3C` 单一暖钨丝光强调色
- **字阶反差**：主标题 `80px` / 副标题 `24px` = **`3.33:1`**（满足海报/封面 ≥ `3:1`）
- **WCAG 对比度（对 `#121316`）**：主标题 `#F5F5F5` **`17.04:1`**、副标题 `#B8BFC8` **`10.02:1`**、署名 `#9CA3AF` **`7.32:1`**、标注 `#8B929E` **`5.93:1`**（全部 ≥ `4.5:1`）
- **减法与主体避让**：删去 4 枚徽章、CTA 按钮、双层玻璃框与冗余修饰；左 42% 主体朝右打光引导视线，右 58% 仅保留 3 层左对齐文字

## 包含文件

```text
anti-ai-design/
├── SKILL.md                          # 核心 4 步流程（负向约束 → 硬参数 → 3 轮减法 → 6 项自检）
├── agents/
│   └── openai.yaml                   # Codex / Agent UI 中文展示名与简介
├── references/
│   ├── medium-playbooks.md           # 4 类载体分水岭（平面/X 5:2 封面、博客、工具、视频动效）
│   └── negative-prompts.md           # 3 套可直接复制的负向约束与 6 项评审模板
├── examples/
│   ├── v0-ai-slop.png                # 实测反例（3000×1200）
│   └── v1-anti-ai.png                # 实测成片（3000×1200）
├── README.md
├── LICENSE
└── .gitignore
```

## 安装与使用

### 1. 作为本地 Skill 安装（Antigravity / Codex）

```bash
git clone https://github.com/huachen2077-a11y/anti-ai-design.git ~/.agents/skills/anti-ai-design
```

Windows (PowerShell)：

```powershell
git clone https://github.com/huachen2077-a11y/anti-ai-design.git "$env:USERPROFILE\.agents\skills\anti-ai-design"
```

### 2. 日常直接调用方式

- **从零生成**：`帮我做一张 X 长文 5:2 封面，主题是《xxx》，按 anti-ai-design 走一遍。`
- **成品挑刺**：发截图、网页代码或视频分镜 + `用 anti-ai-design 跑 6 项终极自检并直接修好。`
- **网页版 AI 通用**：打开 [references/negative-prompts.md](./references/negative-prompts.md) 复制模板粘贴即可。

## 配套协同

若做网页或看板界面，推荐与姊妹仓库搭配使用（分工互补、不冲突）：
- **[ui-layout-skeleton](https://github.com/huachen2077-a11y/ui-layout-skeleton)**：锁死 6 大官方设计系统栅格、8px 离散间距与组件层级
- **`anti-ai-design`（本仓库）**：锁死跨载体负向约束、WCAG `4.5:1` 对比度、`44×44px` 触控热区、中文 `1.6–1.8` 行高与 6 项发布前验收

## 灵感参考

本技能将通用设计原理（格式塔亲密性、60-30-10 配色）、可访问性标准（WCAG 对比度）与交互规范（菲茨定律 `44×44px` 热区）重构为独立的工程化工作流。部分跨载体整理思路受社区公开讨论启发，包括 X 创作者 [`@tutuMochi`](https://x.com/tutuMochi/status/2137183809544319305) 关于如何去除设计“AI 味”的长文分享。所有文档与示例图均为独立重写与自制。

## License

[MIT](./LICENSE)
