# 正式模型与数据集：权重累加版

两个独立项目分别为 `Neuro-RGNN/` 与 `FDGNN/`；三个任务的数据统一存放在 `datasets/`。物理储池冻结模型位于 `Neuro-RGNN/models/`。本目录只含所选正式算法与参数，不含参数搜索、消融、能耗或原始器件建模数据。

环境版本见独立文档 `ENVIRONMENT.md`，正式参数见 `FORMAL_PARAMETERS.md`。

在本目录运行全部任务并核对准确率：

```bat
python reproduce.py --model all --dataset all --workers 8
```

也可双击 `run_all.bat`。运行单个任务或模型：

```bat
python reproduce.py --model neuro --dataset cora
python reproduce.py --model fdgnn --dataset cora
```

`--workers`仅控制图分类数据的并行进程数，可降至1或2；不会改变正式参数。CORA为单张图。移动整个目录后可继续使用相对路径运行。两个模型也可独立执行，详见各自README。

| 模型 | MUTAG | COLLAB | CORA |
|---|---:|---:|---:|
| Neuro-RGNN | 88.8012% | 75.0600% | 89.8000% |
| FDGNN | 85.0877% | 74.4200% | 87.8000% |

MUTAG和COLLAB为十折测试准确率均值；CORA为固定500节点测试集准确率。输出位于各模型 `results/`，每次重跑会替换相应结果。所有状态均从数据重新计算，不读取预存状态或预测完成分类。

CORA的Neuro-RGNN为固定1433→16输入投影、一次物理更新、16→16固定符号权重累加，随后原始1433维与更新16维拼接。其C=0.03；FDGNN的C=0.015。分类结果及混淆矩阵均由本目录代码实际生成的预测统计得到。
