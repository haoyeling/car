# AGX 多人赛车项目备份

[下载赛车资料](https://github.com/haoyeling/car/releases/tag/racing-20261215) · [只下载截止快照和提交包](https://github.com/haoyeling/car/releases/download/racing-20261215/AGX-01-Final.zip)

2026 年 12 月 15 日 23:59:23（北京时间），参赛页显示当前版本为 `v15 · 5e421d52ba73`。平台显示的 12 位摘要与本地 V19 一致。V20 是后续候选版。截止前的排行榜快照记录全站名次，课程排名以课程方结算为准。

## 找到参赛包

解压 `AGX-01-Final.zip`，打开 `AGX_Backup_20261215/20261215_235721_415401_BJT/`。

- `v19_final_5e421d52ba73.zip` 包含车手源码、赛车设计和三条赛道的权重。
- `active_version.json` 记录参赛页版本，`README.md` 汇总榜单和回放。
- `Team36_Report/brief/racing_finishes.csv` 位于解压后的顶层目录下，列出了 V19 上传后到比赛截止前的六场比赛。

## 还原完整项目

从上方发布页的 **Assets** 下载所有 33 个 `AGX-*.zip`，逐个解压到同一个空目录，合并同名文件夹。各卷均可独立解压。GitHub 自动生成的 Source code 压缩包只包含仓库说明。

| 文件名前缀 | 内容 | 卷数 |
| --- | --- | ---: |
| AGX-01-Final | 提交包、三次截止前备份和比赛记录 | 1 |
| AGX-02-Project | 项目说明、赛道资源、模拟器、训练日志、早期版本、发布记录和独立 R1 实验 | 4 |
| AGX-03-Intel | 对手分析、比赛原始回放与统计 | 4 |
| AGX-04-V4-Study | V4 研究、比赛档案与分析 | 6 |
| AGX-05-V5-V17 | V5 至 V17 的代码和实验数据 | 4 |
| AGX-06-V18 | V18 的代码、轨迹和评测 | 11 |
| AGX-07-V19-V20 | V19、V20 的代码、遥测、测试与评测 | 3 |

[FILES.csv](https://github.com/haoyeling/car/releases/download/racing-20261215/FILES.csv) 按文件列出所属卷、相对路径、字节数与 SHA-256。[SHA256SUMS.txt](https://github.com/haoyeling/car/releases/download/racing-20261215/SHA256SUMS.txt) 用于校验下载的各卷和文件清单。

备份保留原始回放、训练记录、实验缓存和发布包。已排除本机虚拟环境、已安装的依赖目录、解释器缓存和工具缓存。部分开发笔记中的本机用户目录名和工具会话标识已隐去。
