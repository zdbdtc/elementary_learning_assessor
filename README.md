# elementary-learning-assessor

面向小学生的多学科学习效果检测Skill，覆盖学科启动、教材整理、自适应练习、作业批改、订正、掌握评估和长期学习记录。

## 使用

将整个目录交给能够读取项目文件或Skill的助手，从[SKILL.md](SKILL.md)进入。例如：

> 按 elementary-learning-assessor 检查今天的数学。

> 按 elementary-learning-assessor 做一次英语学习检查，包含听力、口语和对话。

可提供教材／年级、章节／页码、教材照片、学校作业或考试范围；已有资料直接复用，不需要家长每天自行拆知识点。新增学科或学期直接进入[自主启动流程](references/new-subject-onboarding.md)。

## 文件导航与规则归属

| 文件 | 负责内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 总入口、按需读取、共同教学流程、反馈条件、掌握状态、复习和时长 |
| [数学](subjects/math.md)、[中文](subjects/chinese.md)、[国語](subjects/japanese.md)、[英语](subjects/english.md) | 学科专属教学、题型、语言、评估和交付要求 |
| [资料读取](references/cloud-storage.md) | 存储分工、每册索引与来源核查、学年／月份、目录增量、学校计划 |
| [记录策略](references/recording-policy.md) | 文件身份、保存模式、真实计数、统计口径、切换和写入核验 |
| [三次交卷](references/submission-batch-archiving.md)、[每日归档](references/daily-archiving.md) | 对应已选模式的操作步骤 |
| [任务接续](references/scheduled-task-chat-continuity.md) | 实际Chat绑定、自动发卷门槛、读取失败重试 |
| [学校证据](references/school-homework-evidence.md) | 教师首判、独立性、订正与去重 |
| [书面评价](references/written-work-evaluation.md) | 内容、布局、字形及原图保全 |
| [个性化](references/personalization.md) | 学习者资料、可选兴趣情境和公开新闻 |
| [启动流程](references/new-subject-onboarding.md) | 新学科／新教材A→D执行 |
| [资料模板](profile/learner-profile.template.md)、[进度模板](progress/progress.md)、[日志模板](progress/study_log.md) | 授权私有副本的空白结构 |

每条规则在所属模块完整定义，其余文件只引用；README不维护另一套执行阈值。

## 兼容与隐私

可作为提示型Skill由ChatGPT、Claude、DeepSeek、Kimi等能读取这些文件的助手使用，原生安装路径和实际工具因平台而异。按实际音频、图片、联网和文件能力选择替代流程，不假定某个模型或功能必然可用。

公开仓库只存通用规则和空白模板。真实资料及动态学习记录按[存储职责](references/cloud-storage.md#存储职责与访问边界)保留在授权私有位置；模板更新不代表孩子记录已更新，也不能替换其唯一原档案。平台权限仍然有效，失败与未完成状态必须如实说明。
