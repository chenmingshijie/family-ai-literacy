# AGENTS.md

本仓的硬规则。任何 agent、任何一次改动，先读这一页。

## 一、署名铁律（不可协商）

对外件上只出现一个署名：

**宸铭视界 · 破壁小海马**

以下字样一律不得出现，任何页面、任何位置：

- 某某机构 / 某某机构 / 某某机构 / 某某技术部门 / 某某研究部门
- 轻松陪娃用 AI（该名称与题库已整体迁至 `chenmingshijie/k12-kg-viz`，本仓与之无关）
- 任何雇主、学校、集团、部门名称

**提交前必须跑一次扫描，三处全部 0 命中才允许 commit 与 push：**

```
python E:\work\_scan3.py
```

扫的是 `E:\github\family-ai-literacy`、同步盘 `1129发布版`、`E:\work\family-ai-literacy\01_源与构建\发布版_20261129`。

历史存证允许带旧名，但只能待在：`E:\work\family-ai-literacy\05_归档\` 与 `E:\BaiduSyncdisk\AI素养赋能培训课程\_归档_旧件_20261129\`。这两个位置不进 git、不进发布包、不发给任何人。

## 二、编号两段制

- `0-` 段：组织者侧（0-1 家长对齐会、0-2B 开场稿、0-3 工具卡使用总表、0-4B 四站路线图、讲师手册）
- `FL01`—`FL11`：只收**发到家长手上、要填、要带走**的实物卡
- 路线图不占 FL 编号。它是挂在墙上的图，不是第十二张卡

改编号 = 改五处（仓、首页、总表、同步盘说明、zip），改之前先想清楚。

## 三、四站骨架（不可擅改）

一场家长会（= 第 1 站现场，12 分钟）+ 一场课（第 2 站，15′+45′）+ 三次半场（第 3 站，各 60′）+ 六讲（第 4 站，各 90′）。

第三站是**三次半场**，不是三讲；第四站才是六讲。上一站没做完，不进下一站；两站之间至少隔一周。

## 四、口径

- 66 天写「平均 66 天（18—254 天区间）」
- 不承诺提分、不打分、不排名、不收原件、不评价孩子
- 对外统一：「我们在做，过程可见，归因明确」
- 对外页不写「成效未证 / 成效待测 / 未在校内开展」

## 五、构建链

- 卡面：`E:\work\family-ai-literacy\02_卡面_FL\`（`_cards_FL.css` + `build_fl_1.py` / `build_fl_2.py` + `render_pdf.py`）
- 路线图与总表：`E:\work\family-ai-literacy\04_设计与文档\路线图\`
- 导读：`E:\work\family-ai-literacy\04_设计与文档\_build_daodu.py`（md → HTML → PDF，playwright + msedge）
- 讲义 PPT / 讲师手册 docx：改源后必须用 Word / PowerPoint 重导 PDF，PDF 不能单独改

## 六、Windows 环境注意

- PowerShell 5.1：`Get-ChildItem -Include` 不带 `-Recurse` 不生效，批量复制用 `"$dir\*.*"`
- 中文路径的 `file://` 必须用 `pathlib.Path.as_uri()`
- `git push` 把进度打到 stderr，PowerShell 里会报 NativeCommandError，实际成功（看 `xx..yy main -> main`）
- 改 PDF 里的文字要真正删文本层（`add_redact_annot(fill=None)` + `apply_redactions`），只画色块盖住会让旧字还在抽取结果里