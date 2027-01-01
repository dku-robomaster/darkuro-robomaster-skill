# 资料来源

## 随包原始资料

随包资料为 23 份规则、参赛手册、制作规范、通信协议及裁判系统原始 PDF，另有 1 份战队岗位说明 PDF，以及用户提供的 `RMU2027官方规则答疑.xlsx` 原件。查看 [原始资料目录](bundled-library.md) 和 `bundled-library.json`；用 `scripts/pdf_catalog.py` 定位后直接打开原件。

原项目的 `2026/` 目录内有一份 2027 RMUC 英文参赛手册。赛季判断应依据文件名和原文。往年文件仅用于明确的历史参考与比较。

## 官方入口

| 用途 | 网址 |
| --- | --- |
| 比赛公告 | https://www.robomaster.com/zh-CN/resource/announcement/competition |
| 规则 / 资料中心 | https://bbs.robomaster.com/wiki/20204847/811012?source=7 |
| 参赛攻略 | https://bbs.robomaster.com/wiki/6723 |
| 论坛与开源方案 | https://bbs.robomaster.com/ |
| 2027 物资购买 | https://www.robomaster.com/zh-CN/resource/pages/announcement/1930 |
| 2027 赞助权益 | https://www.robomaster.com/zh-CN/resource/pages/announcement/1931 |
| 2027 代表队伍名单 | https://www.robomaster.com/zh-CN/resource/pages/announcement/1929 |

这些编号公告具有赛季范围，后续赛季从官方公告列表查找适用版本。战队浏览入口为 https://rm.mimihuka.space/ ，英文界面为 https://rm.mimihuka.space/en/index.html 。网站历史抓取日期不能充当实时核验日期。

## 核对方法

先限定用户指定赛季（如有）、赛项、机器人类型和资料类型，再在适用的同类资料中优先读取年份更高的文件；同一年份优先读取版本号更高的文件，版本号按数字分段比较（例如 V1.10.0 高于 V1.9.0），同年同版本优先读取文件名发布日期更晚的文件。版本或日期缺失时不得推定为最新版。不同赛项或资料类型不能仅凭版本号互相替代；中英文版本需核对对应关系，不能假定内容完全一致。旧版保留用于明确的历史查询、差异比较或新版未覆盖的内容；用户指定旧赛季或旧版本时按指定范围读取。文件名仅用于筛选和排序，仍须打开原件确认适用范围、版本、图表及附注。

明确赛季、赛事和机器人类型，再比较适用规则、参赛手册、制作规范、通信协议、勘误与官方答疑。遇到冲突说明适用范围和版本，不套用笼统的优先级。引用 PDF 具体章节或页码，并检查原文图表与附注；引用 XLSX 时注明工作表名与单元格范围。访问失败时如实说明，不宣称手中副本是最新版本。

使用论坛或外校开源方案时记录作者、日期、许可、BOM 和已知缺陷，再按当季要求核验。讲座、CAD、库存、采购和项目记录由成员按需提供，不从公开资料推断队内状态。
