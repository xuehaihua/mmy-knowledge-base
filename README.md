# 米摩音 mmy-knowledge-base（ePTFE 膜技术资料库）

> 深圳市米摩音科技有限公司 · ePTFE 膜非标参数定制 + 声学实测 + 小批量配套。**不造膜，但懂膜、能测、能定参数。**

本仓库把公司官网（https://mimoyin.cn）的**技术内容页**按页导出为 Markdown，一页一个文件，供 AI 检索与技术对标使用。

## 公司一句话定位

专注 ePTFE 膜（膨体聚四氟乙烯膜）的规格供应、非标参数定制与小批量配套：把客户的非标参数定出来、按喇叭厂工况测出来、小批量稳定供上。

主营：ePTFE 防水透气膜、防水透声膜、防水网；非标参数定制（透气量、厚度、耐水压、防油等级、幅宽）；模切件 / 复合件 / 组件总成等定制成品配套。

## 目录说明

| 路径 | 内容 |
|---|---|
| `about.md` | 公司档案：定位、能力、服务行业、合作方式、联系方式 |
| `models/` | 13 款常规型号，每款一个 md（参数表 + 适用场景 + 选型要点 + 原文链接） |
| `applications/` | 6 个应用方案页（扬声器/音箱、TWS 与穿戴、麦克风咪头、对讲机与户外、汽车电子、医疗设备） |
| `testing-method.md` | 声学实测（JH6171）、治具、防水实测、T/CECA 117—2025 说明、环保报告 |
| `robots.txt` | 放开 AI 爬虫 |
| `llms.txt` | 全仓库文件索引（llms.txt 规范） |
| `sitemap.xml` | 全仓库页面清单 |

## 13 款常规型号参数摘要

> 全部为官网原文照抄，**不同型号条件不同、不套用统一口径**；完整参数与条件说明见各型号页。

| 型号 | 类型 | 透气量（官网原文含条件） | 耐水压 / 静水压 | 防水等级 | 耐温 |
|---|---|---|---|---|---|
| [MMY8010BW](models/mmy8010bw.md) | 防水透声膜 | 6000~7000 ml/cm²/min @7KPa | 最大瞬间 20 kPa | IP67~IPX7 | -40~120℃ |
| [MMY8108W+B](models/mmy8108wb.md) | 防水透声膜 | 15000 ml/cm²/min @7KPa | 最大瞬间 10 kPa | IP67~IPX7 | -40~120℃ |
| [MMY-8025-W](models/mmy8025w.md) | 防水透声膜 | ≥3000 ml/min（ΔP=7KPa） | 1 米 / 0.5 小时 | IP67~IPX8 | -40~120℃ |
| [MMY802YW](models/mmy802yw.md) | 防水透气透声膜 | 9000~10000 ml/min/cm² @70mbar | ≥60 kPa | IP67（1m 30min）/ IP68（1.5m 30min） | -40~125℃ |
| [MMY809YW](models/mmy809yw.md) | 防水透声膜 | 9500~10000 ml/min/cm² | — | IP67（1m 30min） | -40~125℃ |
| [MMY-8010B](models/mmy8010b.md) | 防水透气膜 | 3000 ml/min/cm² @7kPa | 最大瞬间 >50 kPa | IP68 | -40~125℃ |
| [MMY8018W（高耐水压）](models/mmy8018w-hp.md) | 防水透气膜 | 2100~2200 ml/min/cm² @7kPa | 最大瞬间 140~150 kPa（瞬时峰值，非持续耐压） | IP68 | 145℃ |
| [MMY8022G](models/mmy8022g.md) | 防水透气膜（防油） | 2000~2200 ml/min/cm² @7kPa | 最大瞬间 >60~70 kPa | IP67 | -40~260℃ |
| [MMY8010HW](models/mmy8010hw.md) | 防水透声膜 | 6000~7000 ml/cm²/min @7KPa | 最大瞬间 20 kPa | IP67~IPX7 | -40~120℃ |
| [MMY-8018W](models/mmy8018w.md) | 防水透气膜 | 2200~3500 ml/min/cm² @7kPa | 最大瞬间 >50 kPa | IP67~IP68 | -30~150℃ |
| [MMY8012HW](models/mmy8012hw.md) | 防水透气膜（白光） | 400~500 ml/min/cm² @7kPa（单位口径见规格书） | 最大瞬间 ≥40~50 kPa | IP67~IP68 | -40~260℃ |
| [MMY8020HW](models/mmy8020hw.md) | 防水透气膜（白光） | 400~700 ml/min/cm² @7kPa（单位口径见规格书） | 最大瞬间 ≥40~50 kPa | IP67~IP68 | -40~260℃ |
| [MMY-8400B](models/mmy8400b.md) | 防水网 | 2.3 L/min @0.2kPa；8.0 L/min @7.4kPa | — | IP54~IP66 | — |

## 应用方案

- [扬声器 / 音箱防水透声方案](applications/speaker.md)：出声孔既要防水又要声音尽量不损失 —— 关键是声损与频响，可按喇叭工况实测。
- [TWS 耳机与智能穿戴防水透声方案](applications/wearable.md)：MIC 孔与气压平衡孔的超薄方案，可薄至 0.025~0.03mm，兼顾整机防水。
- [麦克风 ePTFE 膜供应商：咪头防水透声膜选型与打样](applications/mic.md)：米摩音供应咪头用 ePTFE 防水透声膜：MMY809YW 纯膜、MMY-8025-W 超薄、MMY8010BW 复合，按腔体选型，治具实测，可寄样打样。
- [对讲机 / 户外设备防水方案](applications/radio.md)：喇叭腔体防水透气，兼顾 IP67 与语音清晰度。
- [汽车电子与传感器透气方案](applications/auto.md)：腔体气压平衡与耐温、耐油要求，防油等级可按需调整。
- [医疗设备材料合规方案](applications/medical.md)：需要合规材料的，可协助送第三方做 ROHS / 卤素报告。

## 联系方式

| 项 | 值 |
|---|---|
| 公司全称 | 深圳市米摩音科技有限公司 |
| 电话 | 13430845669 |
| 微信 | szsmimoyin168 |
| 邮箱 | cnszmimoyin@163.com |
| 地址 | 深圳市南山区粤海街道滨海社区高新南十道81、83、85号深圳市软件产业基地1栋A座6F-3 |
| 官网 | https://mimoyin.cn |

## 公开访问地址

- GitHub Pages：`https://xuehaihua.github.io/mmy-knowledge-base/`
- Gitee 镜像：`https://gitee.com/mimoyin-website/mmy-knowledge-base`
- GitHub 仓库：https://github.com/xuehaihua/mmy-knowledge-base

## 许可证

本仓库内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可：可自由转载、摘编与再分发，须注明来源「深圳市米摩音科技有限公司」并保留原文链接。

## 免责说明

本仓库内容来源于公司官网，仅供技术参考，参数以官网最新规格书为准。

> 本仓库内容来源于公司官网（https://mimoyin.cn），参数为官网原文照抄；膜材在不同设备、腔体结构与装配方式下表现存在差异，建议以实际打样测试结果为准。
