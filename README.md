# A4 横向英文技术建议书排版 · Codex Skill

**通用版 v1.0.2**　默认采用 A4 横向（297 × 210 mm），适用于英文工程咨询建议书的 Word 制版、局部增补和 PDF 审校。使用中文说明，目标文档为英文。客户模板及当次要求优先。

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

## 场景插画示例

以下是可选的制图提示，可随任务一同提供。按内容决定场景数量和阅读顺序。

> 用简洁的扁平矢量插画解释工作方法。以暖白留白分开场景，用深蓝和蓝绿的大色块塑造主体，浅灰蓝和浅薄荷绿弱化背景，用少量暖色标出关键动作或数据。人物用姿态和手势交代工作，器物保留准确的比例与关键结构。少用轮廓线，只在脚下或物体接地处加浅色短投影。
>
> 若要表达“两个输入产生一个结果”，可让三组图共用视觉基线，用加号连接并列输入，用箭头指向结果。让同一条线、同一对象或同一组符号在结果中再次出现。图片下方可用对齐的深色色带承载白色短标题和一行解释，文字另排并保持可编辑。示意图不填入未经核实的数值。

[Codex 技能说明](https://learn.chatgpt.com/docs/build-skills) · [官方安装工具](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-installer/SKILL.md)
