# 上海交大校园服务开发 Wiki

这里记录 Dela 在接入交大校园服务时验证过的接口、字段和坑。目标不是做导航站，而是让你**只读这一页和对应的手册页**，就能写出自己的课程工具、课表工具、邮箱客户端、水源阅读器或校园 Agent。

> [!IMPORTANT]
> 这不是学校官方文档，也不是接口永久可用的承诺。每个结论都标了证据和日期；校园平台会改字段、改权限、改登录方式，动手前请按页面顶部的「最后验证」复核。

## 这份 Wiki 适合谁

| 你想做的事 | 从这里开始 |
| --- | --- |
| 下载课件、整理作业 DDL | [Canvas](Canvas) → [课程资料下载器](Recipe-Course-Downloader) |
| 做课表、日历、上课提醒 | [教学信息服务网](Timetable) → [课表与 DDL 日历](Recipe-Calendar) |
| 看/下载课堂录像，做复习工具 | [课堂视频](Classroom-Video) |
| 读水源、做课程情报 | [水源社区](Shuiyuan) |
| 做邮件客户端或未读提醒 | [交大邮箱](Mail) |
| 在本地工具里接大模型 | [致远一号](Zhiyuan) |
| 做实验室/社团的正式应用 | [Open API](Open-API)、[InfoPlus](InfoPlus) |
| 做部门/单位的数据交换 | [数据资源 API](Data-API) |
| 同步云盘、跑 HPC/云主机 | [交大云盘](Pan)、[计算与网络](Compute) |
| 聚合新闻、教务通知 | [校园公开信息](Campus-Info) |
| 先搞清楚「我到底能拿到什么」 | [接口生态地图](Atlas) |

## 数据源全景

| 数据 | 平台 | 认证 | 个人可得性 | 稳定性 | 手册 |
| --- | --- | --- | --- | --- | --- |
| 课程、课件、作业、提交、讨论 | Canvas | 个人 Access Token | 高，几分钟 | 高 | [Canvas](Canvas) |
| 课表、学期；成绩/考试仅线索 | 教学信息服务网 | 校园会话 Cookie | 高，需人工登录 | 低 | [教学信息服务网](Timetable) |
| 课堂录像、转写、PPT、AI 总结 | 课堂视频 | 校园会话 Cookie | 高，需人工登录 | 低 | [课堂视频](Classroom-Video) |
| 论坛主题、搜索、私信、通知 | 水源社区 | User API Key（需站点许可） | 高，但需书面许可 | 中 | [水源社区](Shuiyuan) |
| 邮件收发、附件、文件夹 | 交大邮箱 | 邮箱密码 | 高 | 高 | [交大邮箱](Mail) |
| 大模型推理 | 致远一号 | API Key | 高，需申请 | 中 | [致远一号](Zhiyuan) |
| 身份、组织、教学、校园卡、财务 | Open API | OAuth 2.0 + scope | 低，单位/教职工申请 | 高 | [Open API](Open-API) |
| 流程、待办、表单、附件 | InfoPlus | User/System Token | 低，应用审批 | 高 | [InfoPlus](InfoPlus) |
| 校级账号、教职工、本科教学、论文、资产 | 数据资源 API | Client Credentials + 字段审批 | 极低，部门业务 | 高 | [数据资源 API](Data-API) |
| 云盘文件、同步、分享 | 交大云盘 | jAccount / UserToken | 中，无公开 API | 低 | [交大云盘](Pan) |
| 云主机、HPC、Slurm | jCloud / 交我算 | 账号、SSH、项目 Token | 中，需申请 | 高 | [计算与网络](Compute) |
| 新闻、教务通知、图书馆、班车、食堂、场馆 | 多个站点 | 混合 | 高 | 低 | [校园公开信息](Campus-Info) |

「个人可得性」指一个普通学生按公开流程能不能拿到，不代表学校批准。「稳定性」指接口契约是否容易变，不是数据是否准确。

## 三条阅读路径

**路线 A：先做一个能跑的小工具（推荐）**

1. [Canvas](Canvas) 拿 Token，读课程和文件。
2. 照 [课程资料下载器](Recipe-Course-Downloader) 写第一版。
3. 遇到分页、302、限流，查 [分页、限流与错误](Practice-Network)。

**路线 B：做课表、DDL 和提醒**

1. [教学信息服务网](Timetable) 登录并读课表。
2. [Canvas](Canvas) 读作业 `due_at`。
3. 照 [课表与 DDL 日历](Recipe-Calendar) 生成日历。

**路线 C：做实验室/社团的正式应用**

1. 先读 [接口生态地图](Atlas)，确认你的数据在哪一层。
2. 读 [jAccount 与校园会话](Auth)，搞清楚申请门槛。
3. 再进 [Open API](Open-API)、[InfoPlus](InfoPlus) 或 [数据资源 API](Data-API)。

## 阅读约定

- **[官方]** 学校或上游平台的公开文档；**[实测]** 我们实际跑过；**[社区]** 公开项目验证过但不是我们跑的；**[待验证]** 只进待验证清单，不写成事实。完整定义和组合标签见[阅读约定与证据等级](Conventions)。
- 日期统一 `YYYY-MM-DD`，时间默认 `Asia/Shanghai`。所有「最后验证」都是那一天的行为，不是永久承诺。
- 代码以 TypeScript/Node 和 `curl` 为主，Python 只在关键处给片段。示例里不出现真实 Token、Cookie、学号或姓名。
- 每页尽量回答四个问题：**能拿到什么、怎么拿、哪里会坏、什么不要做**。

## 最近验证

- **2026-10-06**：课堂视频补测转写、AI 总结、PPT 与双路 MP4；课堂录像数据只需要校园 Cookie，不需要 JWT/LTI。见 [课堂视频](Classroom-Video)。
- **2026-09-21**：水源楼层点赞可用、取消点赞被 403、`discourse-reactions` 插件不存在。见 [水源社区](Shuiyuan)。
- **2026-09-15**：Canvas 个人 Token 覆盖 5 学期 48 门课；分页上限 50、401 双义、S3 签名 1 小时。见 [Canvas](Canvas)。

## 参与

这份 Wiki 的页面契约、证据要求和发布流程见 [贡献指南](Contributing)。发现接口变了，最有用的是带上：**请求、响应、日期、账号权限范围**。不要贴 Token、Cookie 和个人数据。

---

最后复核：2026-10-25。
