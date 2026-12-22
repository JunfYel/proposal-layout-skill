# A4 横向英文技术建议书排版 · Agent Skill

**通用版 v1.1.1**　默认采用 A4 横向（297 × 210 mm），适用于英文工程咨询建议书的 Word 制版、局部增补和 PDF 审校。规范以中文撰写，适用于支持 Agent Skills 的工具。客户模板及当次要求优先。

[阅读视觉与排版规范](proposal-layout/references/proposal-layout.md) · [查看技能内容](proposal-layout/SKILL.md)

## 推荐安装 · 把链接发给 Agent

将下面两行一起复制到所用工具的对话框，按提示确认安装。

```text
请从下面的 GitHub 链接安装 proposal-layout 技能，保留配套规范。安装后请从已安装的规范中查出默认页边距和双栏栏距。若不能直接安装，请说明原因并给出适合当前工具的导入步骤。
https://github.com/JunfYel/proposal-layout-skill/tree/main/proposal-layout
```

安装后，在技能列表中确认已显示 `proposal-layout`。新开对话，附上文件并输入「请使用 proposal-layout 审校这份英文建议书」。

直接安装取决于客户端能否访问 GitHub、写入技能目录并启用技能。WorkBuddy 内置的对话安装仅覆盖技能市场，豆包工作的入口也可能因版本而异。若 Agent 无法直接安装，可按下方说明上传技能包或使用终端。

## 备选安装方式与调用

### Codex、Claude Code、Cursor 和 Gemini CLI

**终端安装**　已安装 Node.js、npx 和 Git 的用户，在目标项目目录打开终端，执行下面的命令。按提示选择所用工具和安装范围。

```sh
npx skills add JunfYel/proposal-layout-skill --skill proposal-layout
```

也可在命令末尾加上下表中的 `-a` 选项指定工具。默认安装到当前项目，增加 `-g` 可供个人跨项目使用。安装时选一种方式即可。

| 工具 | 终端安装选项 | 在对话中调用 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `-a codex` | 选择技能或输入 `$proposal-layout`，接着写任务 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `-a claude-code` | 输入 `/proposal-layout`，接着写任务 |
| [Cursor](https://cursor.com/docs/context/skills) | `-a cursor` | 在 Agent 对话框输入 `/`，搜索并选中 `proposal-layout`，再写任务 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `-a gemini-cli` | 用 `/skills reload` 刷新，`/skills list` 核对。用自然语言请求使用 `proposal-layout`，按提示确认启用 |

**Codex 快捷安装**　也可以直接在 Codex 对话框发送下面这一行。

```text
$skill-installer install https://github.com/JunfYel/proposal-layout-skill/tree/main/proposal-layout
```

**Gemini CLI 原生安装**　也可以直接在终端执行下面的命令。

```sh
gemini skills install https://github.com/JunfYel/proposal-layout-skill.git --path proposal-layout
```

**手动安装与更新**　[下载仓库 ZIP](https://github.com/JunfYel/proposal-layout-skill/archive/refs/heads/main.zip) 并解压，复制直接包含 `SKILL.md` 和 `references` 的内层 `proposal-layout` 文件夹。Codex、Cursor 和 Gemini CLI 可放在项目根目录下的 `.agents/skills/`，Claude Code 放在 `.claude/skills/`。其他兼容工具按各自的技能目录说明放置。个人安装可使用主目录下的对应位置。更新前保留自定义修改，避免同名副本。安装后新开会话，若未显示可重启工具。

### WorkBuddy 和豆包工作

这两款桌面工具可直接上传技能包，无需终端。收到单独的 `proposal-layout.zip` 时可直接选择它。若使用[仓库 ZIP](https://github.com/JunfYel/proposal-layout-skill/archive/refs/heads/main.zip)，请先解压，找到直接包含 `SKILL.md` 的内层 `proposal-layout` 文件夹。客户端接受文件夹时选择该文件夹，只接受 ZIP 时将该文件夹单独压缩后上传。

| 工具 | 安装 | 调用 |
| --- | --- | --- |
| [WorkBuddy](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | 打开「专家·技能·连接器 → 技能 → 添加技能 → 上传技能」，选择本地技能包 | 在「已安装」确认已启用，新建对话并在任务中写明使用 `proposal-layout` |
| [豆包工作电脑版](https://docs.modelflare.dev/zh/guides/clients/doubao-work/) | 打开「插件·技能·伙伴 → 技能 → 添加 → 上传技能」。部分版本在「我的技能 → 新建」下 | 等待安全检测通过，在新任务中选择 `proposal-layout`，再输入任务 |

两者都可以先用下面的验证问题确认是否读到了规范。不同版本的菜单名称可能略有不同。

## 使用示例

按所用工具的方式选中或调用技能后，发送以下任一任务。能否直接编辑文档、导出或逐页预览，取决于当前环境的文件权限与可用工具。

**验证安装**　无需提供文件。预期回答为四边各 15 mm，双栏默认栏距 8 mm。图题通常在下，复杂流程图可按阅读顺序上置。

> 请根据 proposal-layout 的配套规范说明默认页边距、双栏栏距和复杂流程图题注的位置。

**只读审校**　附上待审 PDF，并说明页码范围。

> 请只读审校这份英文建议书 PDF，列出文件页序、印刷页码、问题和最小修改建议。请说明实际检查范围，不改原件。

**制作 Word**　提供源稿和适用的客户模板。

> 请按客户模板排版这份英文建议书，保留原文、数据和源文件，另存可编辑的 Word 版本。导出 PDF 后逐页检查，并说明未能验证的事项。

**定稿检查**　附上 Word 源稿、导出的 PDF 和可用的 SVG 源文件。

> 请对照 Word 逐页检查 PDF 的字体和字距，特别留意矢量图中的字母粘连或重叠。保留可编辑源文件，必要时仅将异常的 SVG 文字转为轮廓后重新嵌入。重新导出并复核，说明修复位置和实际检查范围。

## 插画风格

插画以简洁、低饱和度的扁平矢量风格为主。用平涂色块和留白突出主体，线条轻简，阴影柔和。人物动作自然，物体保留易于辨认的关键结构。同组插画在色彩与细节上保持协调。

A4 横向指纸张方向。插画的构图与表达形式可根据内容、阅读顺序和可用空间自由选择。

[Agent Skills 标准](https://agentskills.io/specification) · [通用安装工具说明](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
