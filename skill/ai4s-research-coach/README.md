# AI4S 思路教练 · 通用 Skill

一个 `SKILL.md` 走所有支持 Skill 约定的平台。下载这一个文件夹即可，不用改内容。

## 怎么装

把 `ai4s-research-coach/` 整个目录放到对应位置：

| 平台 | 放到哪 |
| --- | --- |
| Claude Code / 通用 Agent | `~/.claude/skills/` 或项目 `.claude/skills/` |
| Trae CN | 项目根 `.trae/skills/` |
| Qoder CN | 项目根 `skills/`，或走插件导入 |
| ZCode | `~/.zcode/skills/` 或 `~/.agents/skills/` |
| MiniMax Code | 插件目录，或 `skills/` |
| DeepSeek Harness | 仓库 `.agents/skills/` |
| WorkBuddy | 左侧【专家·技能·连接器】→【技能】→【添加技能】→【创建技能】上传 zip |

## 结构

```
ai4s-research-coach/
├── SKILL.md              技能定义（YAML frontmatter + 指令正文）
├── references/           7 份知识文档，SKILL.md 里用 @references/ 引用
├── LICENSE               CC BY-NC 4.0
├── NOTICE.md             致谢与来源
└── README.md
```

## 内容

- 把 AI4S / 科学计算的跳跃想法排成问题、前提、推理链、证据链和结论边界
- 检查论文里的真值、基线、消融、统计显著性和结论强度是否对得上
- 中英文表达改写，去套话

## 许可

CC BY-NC 4.0，免费开放。个人学习、教学、研究和非商业分享、改编都可以，注明出处即可。
商业用途需书面许可。

作者：张世豪（无敌暴龙战神），在读研究生。内容仅代表个人学习整理，水平有限，欢迎指正。
开源仓库：https://github.com/windyduan/AI4S-Writen
