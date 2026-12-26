# AI 视频不完全指南

「AI 视频不完全指南」系列文章配套的开源 skill 合集。每篇文章讲 AI 视频制作的一个环节，配一个可以直接装进 Agent 使用的 skill。

## Skill 列表

| Skill | 做什么 | 需要 |
| --- | --- | --- |
| [ai-camera-director](skills/ai-camera-director/) | AI 运镜导演：首帧图 + 分段运镜 + 四段式提示词，一句话出分镜并生成视频 | Renoise MCP |
| [ai-video-edit-taste](skills/ai-video-edit-taste/) | AI 剪辑不 low 配方：开场、节奏、字幕花字、动效、声音的带数字规则，加迭代话术和交片自查清单 | 无，任意 Agent 或 AI 剪辑工具 |

每个 skill 的安装和使用步骤，见各自文件夹里的 README。

## 通用安装方式

一行命令安装（需要 Node.js）：

```bash
npx skills add lonely-dance-lab/ai-video-guide --skill <skill 名>
```

运行后选择要装给哪个 Agent 即可。

也可以手动下载：

```bash
git clone https://github.com/lonely-dance-lab/ai-video-guide.git
cp -r ai-video-guide/skills/<skill 名> ~/.claude/skills/
```

其他 Agent 把 `~/.claude/skills/` 换成对应的 skills 目录：

| Agent | skills 目录 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| 通用目录 | `~/.agents/skills/` |

## 许可

MIT
