# ai-camera-director：AI 运镜导演

「AI 视频不完全指南」系列 skill 之一。

基于 Renoise MCP 的 AI 运镜出片流程。装好以后，你只要用一句话说想拍什么，Agent 会帮你拆分镜、选运镜、出首帧图、写提示词，再调用 Renoise 生成视频。每一步都会停下来等你确认，花积分之前会先报价。

适合拍一镜到底的长镜头、跑酷追逐、产品展示、开头转场、多角色短剧，也可以拿同一个提示词对比两个模型的效果。

---

## 开始之前，你需要准备

- 一个 Renoise 账号：https://renoise.tv
- 一个能用 MCP 的 Agent。下面以 **Claude Code** 为例，其他 Agent 见第 2 步末尾。

整个安装分 5 步，按顺序做，每一步都有「怎么确认成功」。

---

## 第 1 步：注册 Renoise 账号

1. 打开 https://renoise.tv ，注册并登录。
2. 在账户页面确认有积分。生成图片和视频都要消耗积分。

✅ **成功的标志**：能登录 Renoise，账户里有积分余额。

---

## 第 2 步：安装 Renoise MCP

MCP 是让 Agent 能直接调用 Renoise 的连接器，不需要 API key。

**Claude Code**

在终端里运行：

```bash
claude mcp add --scope user --transport http renoise https://renoise.tv/api/public/mcp
```

`--scope user` 表示在任何文件夹里打开 Claude Code 都能用。如果只想在当前文件夹用，就去掉这一段。

✅ **成功的标志**：终端显示 `Added HTTP MCP server renoise ...`

**Claude 桌面版 / 网页版**

打开下面这个链接，连接器设置会自动填好 Renoise 的名称和地址，点 **Add** 即可：

https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Renoise&connectorUrl=https%3A%2F%2Frenoise.tv%2Fapi%2Fpublic%2Fmcp

在网页版添加后，桌面版也能用。

**其他 Agent（Codex、Cursor、Antigravity 等）**

在 Agent 的 MCP 设置里添加一个远程（HTTP）MCP 服务器：

- 名称：`renoise`
- 地址：`https://renoise.tv/api/public/mcp`

具体在哪里添加，请参考你所用 Agent 的 MCP 文档。

---

## 第 3 步：登录授权

**Claude Code**

1. 启动 Claude Code：在终端输入 `claude`
2. 在对话框里输入 `/mcp`，回车
3. 在列表里选中 `renoise`，选择 **Authenticate**
4. 浏览器会打开 Renoise 的页面，登录并点授权
5. 回到终端，看到 renoise 显示为已连接

**Claude 桌面版 / 网页版**：第一次使用时，会弹出 Renoise 的登录页面，登录并授权即可。

✅ **成功的标志**：在对话里问 Agent：

```text
调用 Renoise 的 get_account，告诉我账号名、套餐和剩余积分。
```

它能答出你的账号名、套餐和剩余积分，就说明连上了。

---

## 第 4 步：安装这个 skill

**方式一：一行命令安装（推荐）**

在终端里运行：

```bash
npx skills add lonely-dance-lab/ai-video-guide --skill ai-camera-director
```

运行后它会列出 Agent 让你选：用方向键移动，**按空格勾选**你用的 Agent（比如 Claude Code），再按回车确认。直接回车不勾选的话，只会装到通用目录 `~/.agents/skills/`。

skill 会装在通用目录 `~/.agents/skills/` 里，多个 Agent 共用这一份。**Claude Code 不读这个目录**，如果装完后 Claude Code 说看不到这个 skill，运行下面这行，给它建一个快捷方式（软链接）：

```bash
ln -s ~/.agents/skills/ai-camera-director ~/.claude/skills/ai-camera-director
```

以后用 `npx skills update` 更新 skill，快捷方式指向的是同一份文件，会跟着更新。

需要电脑上装有 Node.js。运行时提示找不到 `npx`，先到 https://nodejs.org 下载安装 Node.js，再运行一次。

**方式二：手动下载**

先下载仓库，再把 skill 文件夹复制到 Agent 的 skills 目录：

```bash
git clone https://github.com/lonely-dance-lab/ai-video-guide.git
cp -r ai-video-guide/skills/ai-camera-director ~/.claude/skills/
```

用其他 Agent 的话，把第二行最后的目录换成对应的 skills 目录：

| Agent | skills 目录 |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |
| Antigravity | `~/.gemini/config/skills/` |
| 通用目录（很多 Agent 都会读） | `~/.agents/skills/` |

不会用 git 的话，可以在仓库页面点 **Code → Download ZIP**，解压后找到 `skills/ai-camera-director` 文件夹，整个放进上面的目录。

✅ **成功的标志**：重新打开 Agent，问它：

```text
你能看到 ai-camera-director 这个 skill 吗？
```

它回答能看到，就装好了。

如果你的 Agent 不支持 skill，可以把 `SKILL.md` 的全部内容复制下来，贴在对话的最开头，效果一样。

---

## 第 5 步：开始做第一条视频

把下面这段话发给 Agent，方括号里换成你想拍的内容：

```text
用 ai-camera-director 帮我做一条 [时长] 秒的视频。
内容：[一句话说清楚：谁、在哪、发生什么]
感觉：[动感 / 治愈 / 史诗 / 悬疑]
模型用 [HappyWan / 不指定]。先出分段表给我看，这一步不要花积分。
```

举个例子：

```text
用 ai-camera-director 帮我做一条 45 秒的视频。
内容：夜晚城市里，一个男生从夜市一路跑酷到楼顶，最后跳上一辆行驶中的货车。
感觉：动感，一镜到底。
模型用 HappyWan。先出分段表给我看，这一步不要花积分。
```

之后它会按下面的顺序一步步走。每一步做完都会告诉你做了什么、花了多少积分、你需要看哪里。你回复「继续」，它才会往下做。

| 步骤 | 做什么 | 花积分吗 |
| --- | --- | --- |
| Step 0 | 读余额，问清楚拍什么、多长、什么感觉，选模型 | 不花 |
| Step 1 | 按时长拆段，每段选一种运镜，出分段表给你确认 | 不花 |
| Step 2 | 固定主角、场景、风格的描述 | 不花 |
| Step 3 | 出首帧图，或者角色、场景参考图 | 少量 |
| Step 4 | 按「运镜 + 主体动作 + 环境 + 节奏」写分段提示词 | 不花 |
| Step 5 | 报价给你看，你确认后才生成视频 | 主要花费 |
| Step 6 | 检查结果，有问题先找原因再改，满意了再升到高清 | 看情况 |

**花积分的规则**：每次生成前，它都会列出模型、时长、分辨率、提示词和总价，你在对话里回复「确认」才会提交。第一轮默认用 480P 测试，满意了再升到 720P 或 1080P。

---

## 常见问题

**问 Agent 时它说没有 get_account 这个工具？**
MCP 还没连上。回到第 2 步和第 3 步检查。Claude Code 用户先输入 `/mcp`，看 renoise 是不是已连接；没连接就重新选 **Authenticate**。

**装好了，但 Claude Code 说看不到这个 skill？**
多半是只装到了通用目录。按第 4 步方式一里的 `ln -s` 那行建个快捷方式，再开一个新对话问一次。

**装好了 skill，但 Agent 不按步骤走？**
先问它能不能看到 ai-camera-director。能看到的话，在第一句话里明确写「用 ai-camera-director」。

**提交被拒了？**
生成模型对真人明星、知名 IP、血腥、军警类内容审核很严。换成原创的角色和场景就可以了。

**可以只要提示词，自己去网页上生成吗？**
可以。跟 Agent 说「只写分段表和提示词，不要生成」，它会把每一段的提示词整理给你，你复制到 Renoise 网页里生成就行。

---

## 文件说明

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 主流程和规矩 |
| `references/camera-moves.md` | 运镜字典：适合拍什么、怎么写、什么时候别用 |
| `references/prompt-templates.md` | 首帧图、长镜头、多角色、转场、产品的提示词模板 |
| `references/model-notes.md` | HappyWan、Seedance 2.5 等模型的注意事项和价格参考 |
| `references/troubleshooting.md` | 出问题时怎么找原因、怎么改 |

## 许可

MIT
