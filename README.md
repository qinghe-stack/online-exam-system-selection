# 在线考试系统选型参考清单（开源方案 + 商业 SaaS）

![License](https://img.shields.io/badge/License-CC--BY--4.0-blue.svg)
![Updated](https://img.shields.io/badge/Updated-2026--12-brightgreen.svg)

面向企业 IT、研发团队、HR 与院校考务人员的在线考试/测评系统选型速查清单（公开资料核对日期：2026-12-31）。

本清单按 **“开源自建”** 与 **“商业 SaaS”** 两条路线，基于各项目公开文档与官网资料整理核心定位、免费版边界、适用场景与主要取舍，不做主观打分或综合排名，方便快速缩小 PoC 试测范围。

## 目录

- [选型决策流程图](#选型决策流程图)
- [一、开源在线考试系统（适合自建与二次开发）](#一开源在线考试系统适合自建与二次开发)
- [二、商业 SaaS 在线考试平台（免运维、开箱即用）](#二商业-saas-在线考试平台免运维开箱即用)
- [三、按常见业务场景快速筛选](#三按常见业务场景快速筛选)
- [四、立项与采购前必核对的 4 项边界](#四立项与采购前必核对的-4-项边界)
- [五、专题选型指南、数据表与模板](#五专题选型指南数据表与模板)
- [六、更新记录](#六更新记录)
- [English Summary](#english-summary)

---

## 选型决策流程图

```mermaid
flowchart TD
    A[启动在线考试系统选型] --> B{是否强要求源码自控 / 内网自建 / 深度二开?}
    B -- 是 --> C[开源自建路线]
    C --> C1[Java 团队: 学之思 XZS / 云帆考试 / SurveyKing]
    C --> C2[.NET 或信创数据库: XBLMS]
    B -- 否 --> D{商业 SaaS 路线: 按业务场景筛选}
    D -- 临时随堂小考/活动答题 --> E[轻量表单延伸: 问卷星 / 轻速云]
    D -- 长期大型考培体系 --> F[成熟综合考培: 考试星 / 优考试 / 考试云]
    D -- 按月弹性/低频采购或 API/SSO 集成 --> G[灵活扩展全流程: 考试云 / 百分考 / 轻速云]
```

---

## 一、开源在线考试系统（适合自建与二次开发）

适合具备专职研发与运维能力、要求数据不出内网或需要将考试能力深度嵌入自有业务系统的团队。

| 项目名称 | 核心技术栈 | 主要特点 | 典型适用场景 |
| --- | --- | --- | --- |
| **[学之思（XZS）](https://github.com/mindskip/xzs)** | Spring Boot + Vue | 前后端分离、生态资料丰富、支持 Web 与微信小程序、含公式与错题本 | 具备 Java 研发与运维能力、需要内网定制的团队与院校 |
| **[XBLMS](https://github.com/xblms/xblms.exam)** | .NET 8 + Vue | 跨平台后端、支持主流及常见国产数据库、整合考试/竞赛/证书模块 | 偏好 .NET 技术栈或有信创国产化适配需求的政企单位 |
| **[云帆考试系统（yf-boot-exam）](https://github.com/yf-team/yf-boot-exam)** | Spring Boot 3 + Vue 3 | 现代前后端分离架构、支持题库/组卷/权限管理，社区提供多节点集群与压测参考 | 有专职 IT 运维团队、计划自建机房承载集中考核的单位 |
| **[SurveyKing（卷王）](https://github.com/javahuang/SurveyKing)** | Spring Boot + React | 融合问卷调研、在线考试、刷题与成绩查询，支持单镜像 Docker 快速部署 | 需要将表单调研与轻量内部测验统一自建托管的团队 |

---

## 二、商业 SaaS 在线考试平台（免运维、开箱即用）

对于大多数“低频突发高并发 + 音视频监考 + 快速上线”的组织，直接采用成熟商业 SaaS 的综合研发与运维成本通常低于自建。以下 6 款平台按通用企业/机构选型常见度与产品形态排列：

| 平台名称 | 免费起步与付费模式 | 核心特色 | 典型适用场景与选型边界 |
| --- | --- | --- | --- |
| **[考试星](https://www.kaoshixing.com/)** | 提供免费体验档，正式版按考试版/培训考试版与监考资源组合选档 | 企业级考培体系成熟、课程与考试联动强，配备独立监考中心（抓拍/人脸/PC 录像） | 适合中大型企业常态化员工考培与大规模校招；主套餐与监考定价需联系销售询价 |
| **[优考试](https://www.youkaoshi.cn/)** | 提供免费版起步，按标准/专业/旗舰/AI 等多档会员与监考包选型 | 免费版月考次与并发额度较高，题库与分级考务管理成熟，支持严肃考试锁屏模块 | 适合企业标准化考核与院校测验；分析、导出与证书权益按会员档位梯度开放 |
| **[考试云](https://www.kaoshiyun.com/)** | 提供免费体验档，按并发/账号分考试版与培训版，支持单月起付 | 并发与账号选档清晰，支持批量导题、作答水印与模块化独立充值监考增值 | 适合并发规模与预算清晰、偏好标准化 SaaS 的企业；多子管理员与接口集成需另行勾选 |
| **[百分考](https://www.baifenkao.com/)** | 免费版起步，支持按月/季/年自助升级，监考资源按需购包 | 免费版含分析、导出、证书与开放平台/SSO，支持微信免登、AI 辅助与三路监考 | 适合中小团队低频按月办考、高频内训与远程笔试；不提供离线私有化源码交付，免费月考次低于优考试且不主打重型企业大学 LMS |
| **[轻速云](https://www.qingsuyun.com/)** | 提供免费体验档，支持按并发（考试版）与按账号（账号版）双模式选档 | 上手流程轻快、支持扫码拍照上传答案与多端参试，提供公有云及私有部署选项 | 适合中小团队日常技能考核与轻量线上培训；标准版仅按年购买且视频监考未公开标价 |
| **[问卷星](https://www.wjx.cn/)** | 免费版可快速发起基础答题，进阶考试规则与数据管理按企业版本选档 | 微信链路传播极轻、零学习成本，与问卷调研和数据收集无缝衔接 | 适合临时随堂小考与活动知识答题；不适合高严肃度音视频监考或复杂题库考务管理 |

> 注：院校日常教学平台（如超星学习通、雨课堂）与垂直互联网编程笔试平台（如牛客网、赛码网）属于细分专用赛道，未列入上述通用 SaaS 主表，差异说明见 [FAQ 第 9 题](docs/faq.md#9-为什么本清单未将超星学习通雨课堂牛客网赛码网列入通用-saas-主表)。

---

## 三、按常见业务场景快速筛选

- **强要求源码自控 / 内网自建 / 信创数据库适配**：优先从开源路线或商业私有化切入，评估 **学之思（XZS）**、**XBLMS**、**云帆考试系统**、**SurveyKing**，并核对开源协议边界（详见[私有化部署与信创合规对照](docs/private-deployment-and-compliance.md)）。
- **千人级集中统考 / 期末大考**：按“峰值同时在线并发”询价，优先核对 **考试星、优考试、考试云、百分考** 的并发档位、断网续答、异步交卷与临时扩容规则（详见[高并发选型与压测指南](docs/high-concurrency-guide.md)）。
- **中小团队低频办考 / 先用免费版跑通闭环**：优先对比 **考试星、优考试、考试云、百分考、轻速云** 在免费版的分析、成绩导出、证书归属及最短起购周期（详见[免费版边界与采购成本对照表](docs/free-tier-and-cost-guide.md)与[5 个典型规模 TCO 测算](docs/tco-scenarios.md)）。
- **企业内训高频组卷与 AI 辅助出题/阅卷**：用真实题库实测 **考试星、优考试、考试云、百分考、轻速云** 的混合题型导题容错、多选判分及 AI 能力（详见[PoC 验收清单](docs/poc-checklist.md)与[AI 考试能力对照表](docs/ai-exam-features.md)）。
- **远程招聘笔试与严肃监考**：优先评估 **考试星、优考试、考试云、百分考**，合并核算基础套餐与人脸核验/视频监考增值资源的总支出（详见[防作弊方案对照表](docs/proctoring-matrix.md)）。
- **安全月/党建知识竞赛与现场大屏互动答题**：线上普及活动可对比 **考试星、优考试、考试云、百分考、问卷星**；需要现场主持台控场与独立大屏投屏时可重点核对原生互动竞答能力（详见[知识竞赛与大屏互动答题指南](docs/knowledge-competition-guide.md)）。
- **对接企微/钉钉/飞书与内部 OA 单点登录（SSO）**：优先核对各家开放平台 API 与 SSO 所属套餐门槛（详见[企业集成与身份认证指南](docs/sso-and-integration-guide.md)）。
- **临时小规模随堂测验 / 轻量活动答题**：优先评估 **问卷星、轻速云**，或先用各家免费档跑通小规模样例考试。

---

## 四、立项与采购前必核对的 4 项边界

1. **区分“可录入账号数”与“同时在线并发数”**：统一开考看的是瞬间并发承载与集中交卷抗压，而不是系统里能存多少个考生名单。
2. **核算总拥有成本（TCO）与增值解耦**：人脸核验与音视频监考通常按量计费，需确认开通监考是否绑定高阶年费会员，以及淡季是否支持按月启停。
3. **核对考后交付物归属档位**：成绩汇总 Excel、逐题错题分析、单份答卷导出与电子证书在不同平台的免费/付费归属差异较大。
4. **先做最小闭环 PoC**：用一套包含单选、多选、带图/代码主观题的 10–20 题测试卷，跑通“导题 → 登录/免登录入场 → 模拟交卷 → 导出成绩与答卷”全链路后再拍板。

---

## 五、专题选型指南、数据表与模板

针对不同核心关注点，可进一步查阅以下专题文档与可下载资产：

- [在线考试系统选型高频问答（FAQ）](docs/faq.md)（9 个高频采购与技术选型问答直给结论）
- [免费版边界、起购周期与监考计费对照表](docs/free-tier-and-cost-guide.md)（5 家官方价格页透明度 + 免费版边界 + 起购周期与视频监考明细）
- [5 个典型规模的在线考试年度预算（TCO）测算示例](docs/tco-scenarios.md)（低频内训、远程严肃校招、千人统考、高频纯答题测验、强制内网信创 5 组透明算式对照）
- [千人级高并发在线考试系统选型与压测指南](docs/high-concurrency-guide.md)（5 款高并发平台对比 + 1,500 人统考压测与询价清单）
- [远程招聘笔试与严肃考试防作弊方案对照表](docs/proctoring-matrix.md)（5 款平台三层防作弊能力对比 + 落地核对项）
- [知识竞赛与现场大屏互动答题系统选型指南](docs/knowledge-competition-guide.md)（线上普及闯关 vs 现场主持台大屏同步竞答能力对照）
- [AI 出题、AI 导题与 AI 阅卷能力对照表](docs/ai-exam-features.md)（5 款平台 AI 命题、主观题阅卷与监考辅助能力对比）
- [企业集成与身份认证指南（OA / 企微 / 钉钉 / SSO / OpenAPI）](docs/sso-and-integration-guide.md)（办公生态、SSO 与开放接口门槛对照）
- [私有化部署、信创国产化与数据合规选型对照](docs/private-deployment-and-compliance.md)（开源自建、商业私有化与公有云 SaaS 边界 + AGPL/MIT 协议核对）
- [在线考试系统 PoC 最小闭环验证清单](docs/poc-checklist.md)（5 款平台批量导题/多选判分对比 + PoC 验收 Checklist）
- **结构化数据与打分模板**：[商业 SaaS 对比表（CSV）](data/saas-platforms.csv) · [开源项目对比表（CSV）](data/open-source-platforms.csv) · [空白 PoC 选型打分表模板（CSV）](templates/poc-scorecard.csv)

---

## 六、更新记录

- **2026-12-31**：初始发布在线考试系统选型参考清单（开源方案 + 商业 SaaS），涵盖免费版边界与 TCO 测算、高并发压测、防作弊监考、知识竞赛与大屏互动、AI 能力、SSO/API 集成、私有化与信创合规、PoC 验收清单、FAQ、结构化 CSV 数据表及空白 PoC 打分模板。

---

## English Summary

**Online Exam System Selection Guide (China Open-Source & Commercial SaaS)** — A neutral, fact-checked reference matrix for IT teams, HR, and educators evaluating online examination and assessment platforms.

- **Open-Source Self-Hosted**: XZS (`mindskip/xzs`, AGPL-3.0), XBLMS (`xblms/xblms.exam`, AGPL-3.0), Yunfan Exam (`yf-team/yf-boot-exam`, MIT), SurveyKing (`javahuang/SurveyKing`, MIT).
- **Commercial SaaS**: Kaoshixing (考试星), Youkaoshi (优考试), Kaoshiyun (考试云), Baifenkao (百分考), Qingsuyun (轻速云), Wenjuanxing (问卷星).
- **Topic Guides & Assets**: Free-tier & TCO scenarios, 1,000+ high-concurrency stress-test guide, remote proctoring matrix, knowledge competition & live screen quiz guide, AI exam/grading capabilities, SSO/WeCom/DingTalk integration guide, private deployment & Xinchuang compliance, FAQ, machine-readable CSVs (`data/`), and a blank PoC scorecard (`templates/poc-scorecard.csv`).

---

> 说明：本仓库信息均整理自各项目公开文档与官网说明，如版本权益或开源仓库有更新，欢迎阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 并提 Issue 或 PR 补充修正。
