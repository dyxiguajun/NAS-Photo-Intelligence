<h1 align="center">NAS Photo Intelligence</h1>

<p align="center">给 NAS 照片建立只读索引，找出重复文件和待复核的相似照片。</p>

<p align="center">
  <a href="docs/ARCHITECTURE.md">架构</a> ·
  <a href="docs/phases/README.md">阶段报告</a> ·
  <a href="docs/datarestore-audit/README.md">数据恢复审计</a> ·
  <a href="docs/AI_REVIEW.md">外部审查入口</a>
</p>

同一张照片可能在不同目录里出现，也可能经过重编码、改尺寸或裁剪。这个工具按显式清单读取照片，在本机写入 SQLite 和报告，原始媒体只读。任务可中断并从已保存的进度继续。

## 报告里有哪些证据

| 工作 | 输出 |
| --- | --- |
| **元数据索引** | 记录来源、文件属性、时间证据和异常标签。 |
| **字节重复** | 用完整 SHA-256 建立重复组。 |
| **像素相同** | 按指定解码和规范化规则比较像素。 |
| **视觉相似** | 用感知哈希找候选，供人工逐对复核，不能据此删除文件。 |
| **整理预演** | 在独立审计库和报告目录中模拟整理、比对清单并做构建前检查，不迁移或删除原件。 |

真实 NAS 上的视觉验证使用了 28 个明确列出的文件。26 张生成指纹，2 个跳过，找到 1 对待人工确认的候选。样本范围和结果见 [Phase 3 报告](docs/phases/PHASE3_REPORT.md)。

## 从公开仓库开始

在 macOS 或 Linux 上，从仓库根目录用 Python 3.11+ 查看命令。CLI 依赖 `fcntl`、`resource` 等 Unix 模块，不能直接在原生 Windows Python 上运行。若要做图像分析，建议使用 CI 覆盖的 Python 3.12 或 3.13；[视觉依赖](requirements-visual.txt)中的固定版本要求 Python 3.12+。

```sh
python3 nas_photo_cli.py --help
python3 nas_photo_cli.py scan --help
python3 nas_photo_cli.py duplicates --help
python3 nas_photo_cli.py similarity --help
python3 nas_photo_cli.py organize --help
```

### 读取照片之前

1. 把仓库放在本地磁盘，输出目录留在项目内，不能与媒体源重叠。按[配置模板](config/example.json)准备本机的 `config/local.json`，核对设备、来源路径和读取预算。元数据提取使用 ExifTool，视频探测使用 FFmpeg 的 `ffprobe`。
2. 按[清单样例](config/manifest.example.json)列出获准读取的 `source_id` 和 `relative_path`。`scan`、`duplicates hash` 和 `similarity analyze` 都需要用 `--manifest` 指定清单。若只想验证环境，可先按[测试说明](docs/AI_REVIEW.md#6-如何运行测试)使用合成数据。
3. 要评估整理方案，先看 `organize` 下的 `simulate`（模拟整理）、`reconcile`（核对两份清单）和 `prepare-build`（构建预检）各自的 `--help`。默认审计库是 `reports/datarestore-audit/analysis.sqlite3`，与索引库 `data/index.sqlite3` 分开。预演报告不是执行迁移或删除的授权。

[交接记录](HANDOFF.md)收录各阶段背景，[维护状态](docs/maintenance/STATE.md)是有日期的核对记录，不代表当前运行状态。生产照片、原始数据库、真实清单和本机配置不进入版本库。

## 许可

项目自有代码和文档采用 [MIT + NO CLAUDE (MITNC-1.0)](LICENSE)。公开访问不代表向 Anthropic 或许可第 2 条列明的其他被排除方授予使用权。第三方工具和依赖保留各自的许可。
