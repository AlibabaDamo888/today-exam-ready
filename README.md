# today-exam-ready

```yaml
skill: exam-ready
repo: https://github.com/AlibabaDamo888/today-exam-ready
for: Today (todayai.cn) local skill
category: learning
what: "按考试大纲逐条从你给的材料里提炼可直接用于答题的内容，不解释全貌，不补材料以外的东西；有考试时间限制时给取舍。"
use_when:
  - "考试前按大纲梳理考点"
  - "把讲义/笔记/PDF 提炼成答题要点"
  - "时间紧要做取舍（triage）"
not_for:
  - "系统学一门课（用 teach）"
  - "没有材料凭空讲教材"
  - "替你做小抄（只给要点与自测）"
triggers:
  - "按大纲帮我过一遍考点"
  - "要考试了 提炼一下重点"
  - "这份讲义整理成考点"
skill_path: ~/.today/skills/user/exam-ready/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-exam-ready.git ~/.today/skills/user/exam-ready
commands:
  - "读 references/upstream-skill.md 的每个考点输出格式"
input: "材料（PDF/讲义/笔记）+ 大纲（文字或主题列表）；可选：题型、剩余时间"
output: "按大纲逐条：定义 / 3–5 要点 / 关键词加粗 / 图 2 句 / 可写进答案的句子 / 1 道自测题"
runtime: "纯提示词（读 PDF 用内置文件读）"
upstream: https://github.com/github/awesome-copilot
upstream_stars: "42,499"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [github/awesome-copilot](https://github.com/github/awesome-copilot)（2026-12-28：42,499 ★ · MIT）。

上游强调「不解释全貌、不补课外内容、不让去看别的章节」。Today 版保留此纪律，并补「时间不够时的取舍」说明。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-exam-ready.git ~/.today/skills/user/exam-ready
```

把材料和大纲一起给（或放进工作区），说「按大纲帮我过一遍考点」。没有大纲就先问一句。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无需脚本。已核对 YAML 摘要可解析、技能已装入 `~/.today/skills/user/exam-ready/`。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  upstream-skill.md
```

## 致谢

- 上游：[github/awesome-copilot](https://github.com/github/awesome-copilot)

## 许可证

MIT，见 `LICENSE`。
