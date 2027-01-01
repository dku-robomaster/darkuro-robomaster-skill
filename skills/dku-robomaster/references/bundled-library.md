# 原始资料文件目录

本版更新于 2027-01-01。通过原始文件名选择 PDF 或 XLSX，然后直接阅读原件；文件目录不包含资料正文。

## 定位文件

- `python3 scripts/pdf_catalog.py list`：列出随包 PDF 和 XLSX。
- `python3 scripts/pdf_catalog.py find 2027 规范`：按文件名筛选。
- `python3 scripts/pdf_catalog.py find RMU2027 答疑`：定位规则答疑工作簿。
- 规则原件位于 `assets/rules-originals/`，岗位说明位于 `assets/division-roles-original.pdf`。

## 读取优先级

先限定用户指定赛季（如有）、赛项、机器人类型和资料类型，再在适用的同类资料中优先读取年份更高的文件；同一年份优先读取版本号更高的文件，版本号按数字分段比较（例如 V1.10.0 高于 V1.9.0），同年同版本优先读取文件名发布日期更晚的文件。版本或日期缺失时不得推定为最新版。不同赛项或资料类型不能仅凭版本号互相替代；中英文版本需核对对应关系，不能假定内容完全一致。旧版保留用于明确的历史查询、差异比较或新版未覆盖的内容；用户指定旧赛季或旧版本时按指定范围读取。文件名仅用于筛选和排序，仍须打开原件确认适用范围、版本、图表及附注。

目录工具的 `list` 和 `find` 按年份、数字版本号、文件名发布日期依次降序排列；排序不判断文件适用范围，也不证明已覆盖官方最新修订。

## 原始文件

| 文件 | 大小 MiB |
| --- | ---: |
| RoboMaster 2027 机甲大师高校系列赛机器人制作规范手册V1.1.0（20261230）.pdf | 18.891 |
| RoboMaster 2027 机甲大师超级对抗赛比赛规则手册V1.1.0（20261230）.pdf | 21.668 |
| RoboMaster 2027 机甲大师超级对抗赛参赛手册V1.1.0（20261217）.pdf | 1.129 |
| RoboMaster 2027 机甲大师高校系列赛通信协议 V1.0.0（20261029）.pdf | 3.276 |
| RoboMaster 2026 机甲大师高校联盟赛（上海站）参赛手册V2.0.pdf | 4.4 |
| RoboMaster_2026_University_Championship_Rule_Manual_V2.1.0（20260717）.pdf | 14.4 |
| RoboMaster_2026_University_League_Participant_Manual_V1.1.0（20251225）.pdf | 1.0 |
| RoboMaster_2026_University_League_Rule_Manual_V1.2.0（20260113）.pdf | 3.9 |
| RoboMaster_2026_University_Series_Robot_Specification_Manual_V1.2.0（20260107）.pdf | 7.0 |
| RoboMaster_2026_机甲大师高校系列赛机器人制作规范手册V1.3.0（20260209）.pdf | 7.0 |
| RoboMaster_2026_机甲大师高校联盟赛比赛规则手册_V1.2.0（20260109）.pdf | 3.8 |
| RoboMaster_2026_机甲大师高校联盟赛（华北站）参赛手册V2.0.pdf | 3.7 |
| RoboMaster_2027_University_Championship_Participant_Manual_V1.0.0（20261020）.pdf | 4.5 |
| RoboMaster_2026_University_Series_Communication_Protocol_V2.0.0（20260630）.pdf | 2.0 |
| RoboMaster_2026_机甲大师高校系列赛通信协议_V2.0.0（20260626） (1).pdf | 1.9 |
| RoboMaster_2027_University_League_Participant_Manual_V1.0.0（20261020）.pdf | 4.4 |
| RoboMaster_2027_机甲大师高校系列赛机器人制作规范手册V1.0.0（20261015） (1).pdf | 17.4 |
| RoboMaster_2027_机甲大师高校联盟赛参赛手册V1.0.0（20261015） (1).pdf | 1.1 |
| RoboMaster_2027_机甲大师高校联盟赛比赛规则手册_V1.0.0（20261015） (1).pdf | 12.8 |
| RoboMaster_Referee_System_Serial_Port_Protocol_V1.9.0（20250704）.pdf | 1.5 |
| RoboMaster_裁判系统_FAQ_V2.4（20260130）.pdf | 0.7 |
| RoboMaster_裁判系统串口协议附录_V1.9.0（20250703） (1).pdf | 1.4 |
| RoboMaster_裁判系统用户手册V1.5.pdf | 4.3 |
| division-roles-original.pdf | 0.0 |
| RMU2027官方规则答疑.xlsx | 0.262 |

2026/ 子目录包含一份 2027 RMUC 英文手册。适用年份以文件名和原文为准。SHA-256 与原项目相对来源路径见 `bundled-library.json`。当前规则须另查官方最新版本与勘误。

规则答疑 XLSX 保留用户提供的原始文件，来源路径见 JSON 目录。回答时读取相关工作表和单元格，并引用工作表名与单元格范围；收录日期不代表官方最新版本。
