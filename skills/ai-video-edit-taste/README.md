# ai-video-edit-taste：AI 剪辑不 low 配方

「AI 视频不完全指南」系列 skill 之一。

现在的 AI 剪辑工具都会剪，但不知道什么叫剪得好。你说「加个吸引人的特效」，它只能猜，同一句话这次做得高级、下次土到不行，只能反复抽卡。

这个 skill 把「什么叫好」写成了带数字的规则：开场前 3 秒怎么抓人，几秒换一次画面，字幕每行几个字、多大、放哪，动效多快、怎么进场，音乐比人声小多少，效果 low 了怎么跟 AI 说。装好以后，Agent 会先出剪辑表给你确认，再按规则给剪辑工具下指令，做完自己逐条自查，你只看自查过的版本。

它管的是**下限**：保证不土、不乱、不拖、字看得清、不挡脸、声音不难受。片子最终好不好看，还取决于内容和素材本身。

适合口播、知识分享、教程、产品介绍、AI 生成素材混剪，15 秒到 3 分钟，竖屏横屏都适用。不适合剧情短片和 MV。

---

## 里面有什么

| 部分 | 内容 |
| --- | --- |
| 开场 | 6 种文案钩子 + 10 种画面手法，每种都写了什么时候用、怎么跟 AI 说、容易做 low 的地方 |
| 节奏和镜头 | 按时长定切换频率、口播放大景别的比例、口播怎么去停顿、跟着音乐卡点的规则 |
| 字幕和花字 | 竖屏横屏每行字数、字号、安全区、断句、停留时间（参考 Netflix 中文字幕规范） |
| 动效 | 四种动效性格、时长、缓动、出场顺序（参考 Material Design 动效规范） |
| 声音 | 人声、音乐、音效的音量关系，音乐自动压低，各平台响度 |
| 转场和结尾 | 什么时候不用转场、好用的几种、结尾怎么收 |
| AI 素材混剪 | 挑镜头、查手和脸的瑕疵、统一色调 |
| 拆参考视频 | 把一条参考视频拆成表，再改写成指令 |
| 迭代话术 | 「土」「拖」「没力气」这类感觉，翻译成 AI 听得懂的具体改法 |
| 平台规格 | 抖音、小红书、视频号、X、YouTube、B 站各自要注意什么 |
| 自查清单 | 交片前 40 条检查，包括 AI 剪辑工具最容易翻车的地方 |

---

## 安装

**方式一：一行命令安装（推荐）**

```bash
npx skills add lonely-dance-lab/ai-video-guide --skill ai-video-edit-taste
```

运行后用方向键移动，**按空格勾选**你用的 Agent，再按回车确认。

skill 会装在通用目录 `~/.agents/skills/` 里。**Claude Code 不读这个目录**，装完后如果 Claude Code 说看不到这个 skill，运行：

```bash
ln -s ~/.agents/skills/ai-video-edit-taste ~/.claude/skills/ai-video-edit-taste
```

需要电脑上装有 Node.js。提示找不到 `npx` 的话，先到 https://nodejs.org 安装 Node.js。

**方式二：手动下载**

```bash
git clone https://github.com/lonely-dance-lab/ai-video-guide.git
cp -r ai-video-guide/skills/ai-video-edit-taste ~/.claude/skills/
```

其他 Agent 把最后的目录换成对应的 skills 目录：

| Agent | skills 目录 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| 通用目录（很多 Agent 都会读） | `~/.agents/skills/` |

不会用 git 的话，在仓库页面点 **Code → Download ZIP**，解压后把 `skills/ai-video-edit-taste` 文件夹整个放进上面的目录。

✅ **成功的标志**：重新打开 Agent，问它「你能看到 ai-video-edit-taste 这个 skill 吗？」，它回答能看到就装好了。

---

## 怎么用

**用法一：Agent 自己能剪**

Agent 能直接操作剪辑工具或剪辑软件时，把下面这段话发给它，方括号换成你的内容：

```text
用 ai-video-edit-taste 帮我剪这条视频。
素材：[素材在哪]
平台和画幅：[抖音竖屏 / X 横屏 / ……]
时长：[30 秒左右]
给谁看、看完要干嘛：[……]
参考视频：[有就给路径，没有就写无]
先出剪辑表给我确认，再开始剪。
```

**用法二：在 AI 剪辑工作台里用**

剪辑工具里有自己的 AI 助手时：

1. 工具支持添加 skill 或自定义规则的，把 `SKILL.md` 和需要的分册内容加进去。
2. 不支持的，先让你的 Agent 按这个 skill 出剪辑表和每一段的指令，再把指令一段一段发给剪辑工具。
3. 效果不满意时，打开 `references/10-iteration.md`，找到你的感觉对应的那一行，照着说。

**只想拆一条参考视频**

```text
用 ai-video-edit-taste 拆一下这条参考视频：[路径]
按 09 的表格拆，总结它的固定套路，再改写成我能发给剪辑工具的指令。
```

---

## 文件说明

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 总原则、工作流程、全片统一规范、按需读取索引 |
| `references/01-brief-and-structure.md` | 开工前确认什么、一条短视频的结构、剪辑表格式 |
| `references/02-opening.md` | 开场前 3 秒：文案钩子和画面手法 |
| `references/03-pacing-and-cuts.md` | 切换频率、景别放大、口播清理、卡点、章节卡 |
| `references/04-text.md` | 字幕、花字、字号、安全区 |
| `references/05-motion.md` | 动效性格、时长、缓动、出场顺序 |
| `references/06-sound.md` | 人声、音乐、音效、响度 |
| `references/07-transitions-and-ending.md` | 转场和结尾 |
| `references/08-ai-footage.md` | AI 生成素材混剪 |
| `references/09-reference-breakdown.md` | 拆参考视频 |
| `references/10-iteration.md` | 迭代话术、工具做不到精确数字时怎么说 |
| `references/11-platforms.md` | 各平台规格 |
| `references/checklist.md` | 交片自查清单 |
| `references/sources.md` | 参考资料出处 |

文中的数字一部分来自正式规范（Netflix 字幕规范、广播安全区标准、Material Design、WCAG），一部分是短视频从业者的经验值，已在文中标明。这是第一版，会根据实际使用持续更新。

## 许可

MIT
