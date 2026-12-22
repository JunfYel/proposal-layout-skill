# A4 横向英文技术建议书排版 · Codex Skill

**通用版 v1.0.3**　默认采用 A4 横向（297 × 210 mm），适用于英文工程咨询建议书的 Word 制版、局部增补和 PDF 审校。使用中文说明，目标文档为英文。客户模板及当次要求优先。

[阅读视觉与排版规范](proposal-layout/references/proposal-layout.md) · [查看技能内容](proposal-layout/SKILL.md) · [下载 ZIP](https://github.com/JunfYel/proposal-layout-skill/archive/refs/heads/main.zip)

## 安装

在 Codex 中发送下面这一行，按提示完成安装。公开下载无需仓库写入权限。

```text
$skill-installer install https://github.com/JunfYel/proposal-layout-skill/tree/main/proposal-layout
```

安装后新开对话，选用 **A4 横向英文技术建议书排版** 或输入 `$proposal-layout`。若技能未显示，重启 Codex 后再试。

**手动安装**　下载并解压 ZIP，找到直接包含 `SKILL.md`、`agents` 和 `references` 的内层 `proposal-layout` 文件夹。将整个文件夹放到下列一个位置即可。更新时先核对旧版和自定义修改，避免同时安装多个同名副本。

| 使用范围 | 安装后应有的文件 |
| --- | --- |
| 仅当前项目 | `<项目根目录>/.agents/skills/proposal-layout/SKILL.md` |
| 当前用户 · macOS / Linux | `~/.agents/skills/proposal-layout/SKILL.md` |
| 当前用户 · Windows | `%USERPROFILE%\.agents\skills\proposal-layout\SKILL.md` |

## 使用示例

**检查安装**　不需要提供文件。预期回答应包括四边各 15 mm，双栏默认栏距 8 mm，图题通常在下，复杂流程图可按阅读顺序上置。

> $proposal-layout 请根据配套规范说明默认页边距、双栏栏距和复杂流程图题注的位置。

**只读审校**　附上待审 PDF，并说明页码范围。

> $proposal-layout 请只读审校这份英文建议书 PDF，列出文件页序、印刷页码、问题和最小修改建议。请说明实际检查范围，不改原件。

**制作 Word**　提供源稿和适用的客户模板。文件编辑、导出与逐页预览取决于本机可用工具。

> $proposal-layout 请按客户模板排版这份英文建议书，保留原文、数据和源文件，另存可编辑的 Word 版本。导出 PDF 后逐页检查，并说明未能验证的事项。

## 插画风格

插画以简洁、低饱和度的扁平矢量风格为主。用平涂色块和留白突出主体，线条轻简，阴影柔和。人物动作自然，物体保留易于辨认的关键结构。同组插画在色彩与细节上保持协调。

A4 横向指纸张方向。插画的构图与表达形式可根据内容、阅读顺序和可用空间自由选择。

[Codex 技能说明](https://learn.chatgpt.com/docs/build-skills) · [官方安装工具](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-installer/SKILL.md)
