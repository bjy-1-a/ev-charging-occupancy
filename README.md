# 充电桩长时间占用风险预测

在慢充订单接入时，根据当时已知的接入时段、场所和历史记录，预测该订单的连接时长是否会**严格超过 240 分钟**。分析对象为接入前已有至少一笔已结束慢充订单的可识别账号。

## 文件与数据来源

- [期末大作业_代码.ipynb](./期末大作业_代码.ipynb) 包含数据清洗、特征构造、探索性分析、调参、验证、测试和稳健性分析。已保留运行结果，元数据中含压缩的原始数据副本。
- [requirements.txt](./requirements.txt) 列出模型和数据分析依赖的版本。
- [Figshare 数据集 v1](https://doi.org/10.6084/m9.figshare.22495141.v1) 由 Lee、Baek 与 Kim 于 2023 年发布，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。[下载原始 ChargingRecords.csv](https://ndownloader.figshare.com/files/39952252)。
- [数据论文](https://doi.org/10.1038/s41597-024-02942-9) 为 Baek、Lee 与 Kim 发表于 *Scientific Data* 的 *A dataset for multi-faceted analysis of electric vehicle charging transactions*（2024，11，262）。

原始 CSV 有 72,856 笔订单、13 个字段，覆盖 2021 年 9 月 30 日至 2022 年 9 月 30 日。程序会核对文件的 SHA-256 校验值。

```text
d541259bed55e2a9bc3413756954e7a059b50f9c9031f1dfc6ec87cbf3afd358
```

## 复现步骤

使用 Python 3.13.9 和 JupyterLab 4.4.7。下载本仓库的 ZIP 并解压，在解压后的目录中打开终端。

1. 创建并激活独立的 Python 环境。macOS 或 Linux 可执行下列命令。

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   Windows PowerShell 可使用 `py -3.13 -m venv .venv` 和 `.\.venv\Scripts\Activate.ps1`。

2. 在同一环境中安装依赖并启动 JupyterLab。

   ```bash
   python -m pip install -r requirements.txt jupyterlab==4.4.7
   python -m jupyterlab
   ```

3. 打开 `期末大作业_代码.ipynb`，选择该环境的 Python 内核，按顺序运行全部单元。建议保留原文件名。代码依次查找指定文件、同目录 CSV、Notebook 内嵌副本和 Figshare 在线文件。
4. 在 `results/` 查看生成的 CSV 和 PNG。图表需要系统提供中文字体，例如 Arial Unicode MS、微软雅黑或 Noto Sans CJK SC。

如果在线下载不稳定，可事先把上面的原始 CSV 下载到 Notebook 所在目录，保持文件名和内容不变。不要用表格程序另存 CSV，以免校验失败。macOS 上若 XGBoost 提示找不到 `libomp.dylib`，请先安装 OpenMP 运行库并重启内核。

## 分析流程

1. `ChargingData` 校验数据并根据起止日期和时刻重建时长，处理重复记录和无效时间，保留 57,866 笔慢充订单。
2. `FeatureEngineer` 按接入时刻构造特征。只有在当前接入前已断开的订单才计入历史。筛选后共 24,464 笔分析订单。
3. `ModelBench` 对逻辑回归、随机森林、CatBoost、XGBoost 各搜索 6 组候选参数，每组检查 0.01 至 0.99 的 99 个概率阈值。随机种子为 `20261214`。
4. 2022 年 4–5 月用于调参，6–7 月用于验证，8–9 月用于测试。按接入时间划分评分样本，各窗口末尾预留 4 天。各期用该期开始前已断开的订单重新训练。

## 结果核对

测试集有 4,856 笔订单，其中 1,370 笔连接超过 4 小时。以下数值来自 Notebook 的测试输出。

| 模型 | 精确率 | 召回率 | F1 |
| --- | ---: | ---: | ---: |
| 逻辑回归 | 71.67% | 74.60% | 73.10% |
| 随机森林 | 74.52% | 71.53% | 73.00% |
| CatBoost | 72.12% | 75.91% | 73.97% |
| XGBoost | 71.71% | 76.06% | 73.82% |

调参明细、验证集比较、测试集结果、历史次数分组和时长定义敏感性分析分别见输出目录中编号 11、12、13、14、15 的表。耗时会随硬件、线程配置和软件环境而变。
