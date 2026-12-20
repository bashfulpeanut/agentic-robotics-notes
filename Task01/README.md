# Task01｜环境准备、独立评分与执行记录

## 一、学习内容与实验环境

本次课程学习了机器人智能体的基本架构与评价方法，重点是区分程序的执行状态与任务实际效果，通过独立评分器和执行日志建立可重复的实验基线。

沿用之前的 SO-101 叠积木仿真记录：Linux、Python 3.12、MuJoCo 3.8.1，CPU 环境。机械臂模型已下载，环境准备后运行叠积木脚本，能够生成运行记录和仿真画面。

## 二、实验过程及结果

任务目标：将红色积木稳定地放在绿色积木上。对种子 1（正常布局）与种子 51（受阻布局）运行同一套固定顺序脚本，并交给独立评分器验证。

| 场景 | 脚本显示 | 独立评分 |
| --- | --- | --- |
| 种子 1 | 完成 | 成功，红色积木稳定叠放 |
| 种子 51 | 完成 | 失败，红色积木不在绿色积木上 |

| 种子 1：成功 | 种子 51：失败 |
| --- | --- |
| ![种子1最终画面](records/Task01-Seed1.png) | ![种子51最终画面](records/Task01-Seed51.png) |
| [执行日志](records/Task01-Seed1.jsonl) | [执行日志](records/Task01-Seed51.jsonl) |

## 三、失败原因分析

根据种子 51 的历史运行记录：

| 步骤 | 动作 | 绿色积木偏移 | 观察 |
| --- | --- | ---: | --- |
| 3 | 下降夹爪 | 2.2 mm | 夹爪碰到绿色积木，离目标约 9 mm |
| 4 | 闭合夹爪 | 20.8 mm | 绿色积木进一步偏移 |
| 8 | 松开夹爪 | 20.8 mm | 红色积木落回桌垫 |

固定脚本记录的绿色积木坐标已经不再准确，但后续放置动作仍使用初始坐标，因此放置失败。尽管全部动作运行完毕，评分器根据实际积木状态仍然判定失败。

独立评分器的意义在于用客观结果判断任务是否真正完成，而不是仅凭程序打印的“完成”作出判断。执行记录则能帮助定位失败的具体步骤，作为后续门控、编排和异常恢复实验的比较基线。

## 四、学习心得

通过本次实验，理解了脚本正常结束与任务成功是两个不同的概念。评价机器人智能体时，除了记录调用过程，还需要独立验证任务目标是否实现，并保留正常与失败场景供后续对照。

这一思路也适用于无人小车项目：例如，控制程序返回“前进完成”不能直接证明小车已经到达目标位置，仍应通过新的环境观测或传感器反馈验证实际效果。

## 五、复现实验

在课程仓库的 experiments 目录中，使用已配置的 Python 虚拟环境执行：

```bash
cd 01
python run.py 1
python ../grader/stack.py out/seed-1
python run.py 51
python ../grader/stack.py out/seed-51
python ../harness/record.py out/seed-51/record.jsonl
```

本页由之前保存的 Task01 仿真记录整理而成，本次归档没有重新运行仿真。

- [环境准备输出](records/00_setup-output.txt)
- [两次评分结果及逐步运行记录](records/task01-output.txt)
- [种子 1 成功过程动图](records/Setup-Seed1.gif)
- [种子 51 失败过程动图](records/Task01-Seed51.gif)

## 六、参考资料

- [Datawhale 机器人智能体课程仓库](https://github.com/datawhalechina/agentic-robotics)
- [实验准备与运行说明](https://datawhalechina.github.io/agentic-robotics/simulation/setup.html)
- [实验 1：评分器和执行记录](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-01.html)
- [原实验所用课程源码版本](https://github.com/datawhalechina/agentic-robotics/tree/9cd63634d5cc784199ff4636484c9e45aaa4110d/team-learning/01-harness-so101)
