# Task05｜记忆：旧坐标失效与重新定位

## 一、学习内容与实验环境

这一章接着 Task04 的监控与恢复继续学习。上一章中，机械臂放置失败后可以重试，但如果重试时仍然使用已经失效的坐标，就有可能再次失败。因此这一章主要研究如何保存观测结果、判断记忆是否还有效，以及如何从之前的执行记录中总结经验。

实验仍使用课程提供的 SO-101 机械臂叠积木场景，目标是将红色积木稳定地放在绿色积木上。使用 Linux 仿真环境辅助复现，Python 3.12.16、MuJoCo 3.8.1、NumPy 2.5.5、Pillow 12.3.0。以下是本次实际运行的记录，不是实体机械臂测试，也没有发起在线大模型请求。

本章的记忆可以分为三部分：

- **历史（history）**：保存已经执行的动作和返回结果，用来回看之前为什么失败。
- **状态（state）**：记录当前已知的物体位置、来源、测量时间和有效条件。
- **经验（experience）**：从具体任务的执行记录中总结可以在以后使用的做法，并保留适用条件及出处。

与直接把坐标保存在变量中不同，状态记录可以通过 `void` 标记失效。之后如果需要使用该坐标，就可以先重新测量。

## 二、同一场景对照实验

以 seed=594 为例，保持初始场景、机械臂、任务流程和阶段重试上限（2 次）一致，只修改实验 5 的重新定位策略。

| 对照项 | 沿用旧坐标（never） | 失效后重测（void） |
| --- | ---: | ---: |
| 工具调用次数（含结束确认） | 51 | 17 |
| 所有定位调用次数（含结束确认） | 16 | 7 |
| 放置前专门重测绿块次数 | 0 | 1 |
| 因放置失败而回到初始定位阶段的次数 | 2 | 0 |
| 放置次数 | 3 | 1 |
| 放置目标水平偏差 | 17.5 / 20.0 / 3.4 mm | 0.0 mm |
| 最终仿真用时 | 23.660 s | 8.365 s |
| 独立评分 | 成功 | 成功 |

这里的“放置次数”按放置阶段松开夹爪的实际操作次数统计。“放置前重测”仅指进入放置阶段后、松开夹爪之前主动重新定位绿色积木，不包含初始定位、失败后重新开始时的定位和结束前确认。所有定位调用则包括这些定位以及定位不到积木的调用。

两组最后都完成了任务，但失效后重测组第一次放置就成功，比沿用旧坐标少了 34 次工具调用。这里使用同一个实验 5 程序的两个模式做对照，而不是把实验 4 的预录数字当作本次结果。

### 1. 沿用旧坐标

- 第 2 次调用获取绿色积木原始坐标。
- 第 5 次调用下降去抓红色积木，绿色积木被推偏，但放置阶段仍然读取原来的坐标。
- 第 9 次下降到放置高度时，目标相对绿色积木实际中心偏离 17.5 mm；第 10 次松开夹爪后放置失败。
- 第二次放置时的偏差为 20.0 mm，再次失败；第三次偏差缩小到 3.4 mm，最终通过评分。

[原始日志](records/stale-seed-594/record.jsonl) · [可读记录](records/stale-seed-594/record-readable.txt) · [轨迹分析](records/stale-seed-594/trace.txt) · [评分](records/stale-seed-594/grader.txt)

### 2. 失效后重测

第 5 次下降后，系统将绿色积木的坐标标记为失效；第 8 次调用重新定位绿色积木后，使用更新后的坐标放置，第 10 次下降时目标相对真实绿色积木中心的偏差约为 0.0 mm（取一位小数）。最终一次放置就成功。

[原始日志](records/remeasure-seed-594/record.jsonl) · [可读记录](records/remeasure-seed-594/record-readable.txt) · [轨迹分析](records/remeasure-seed-594/trace.txt) · [评分](records/remeasure-seed-594/grader.txt)

| 沿用旧坐标（第三次放置后） | 失效后重测（首次放置后） |
| --- | --- |
| ![旧坐标组最终画面](records/stale-seed-594/final.png) | ![重测组最终画面](records/remeasure-seed-594/final.png) |

## 三、是哪次动作让旧观测失效？

查看失效后重测组的日志：

| 调用 | 时间（仿真秒） | 观测与状态变化 |
| --- | ---: | --- |
| 2：locate(green) | 0.000 | 测得绿块中心 (0.1398, -0.1049) m，来源 observed |
| 4：move_gripper | 1.690 | 夹爪移动到红块上方，高度约 0.060 m；绿块位置基本不变 |
| 5：move_gripper | 2.420 | 夹爪下降至 0.012 m；绿块变为 (0.1316, -0.1203) m；原状态新增 void |
| 8：locate(green) | 3.750 | 更新绿块坐标及测量时间，去掉失效标记 |
| 10：move_gripper | 5.475 | 根据新坐标下降放置，目标水平偏差约 0.0 mm |
| 14：locate(green) | 6.615 | 绿块被红块盖住，status 变成 hidden，保留先前坐标 |

关键是第 5 次调用。绿块中心移动约 17.5 mm，虽然机械臂自身的移动结果显示 `achieved=true`，但附近积木的位置已经发生变化。

实验中的作废规则是：动作后的夹持点高度低于 40 mm，并且已知物体中心与夹持点的水平距离处于 20–75 mm 之间（不含两端），则将该物体位置标记为可能失效。本次绿块原位置离夹持点约 71.9 mm，触发了这条规则。再次用到坐标时，先测量再放置。

需要注意，这个判断说明可能发生碰撞，并不是用传感器直接确认接触；日志中的 `blocks` 是仿真真实位置，用于事后分析，实际机械臂不能直接读取。机器人自己能够使用的是工具返回的观测、动作结果和作废标记。

## 四、补充对照：重测范围与结束确认

### 1. 缩小警戒范围

将默认警戒外半径 75 mm 缩小到 50 mm，其余参数不变。第 5 次下降没有及时标记绿块失效，第一次放置偏离 17.5 mm，失败后才重新执行。

| 模式 | 放置前专门重测 | 放置次数 | 工具调用 | 评分 |
| --- | ---: | ---: | ---: | --- |
| 50 mm 警戒外半径 | 1 | 2 | 38 | 成功 |
| 75 mm 默认警戒外半径 | 1 | 1 | 17 | 成功 |
| 每次放置前都重测（always，75 mm） | 1 | 1 | 17 | 成功 |

同一场景中 always 和 void 的结果相同，因为第一次放置前确实发生了失效。不能仅用这一组实验判断按需重测在所有场景下究竟节省多少调用。50 mm 的结果说明，失效条件设置得不合理也会漏掉问题。

[缩小警戒范围日志](records/narrow-seed-594/record-readable.txt) · [评分](records/narrow-seed-594/grader.txt) · [每次重测日志](records/always-seed-594/record-readable.txt) · [评分](records/always-seed-594/grader.txt)

### 2. 看不见不等于物体不在原处

Task04 中 seed=3 存在结束确认通过、独立评分失败的情况。这里重放实验 4 官方预录决策，使用实验 5 的状态记忆进行结束确认。

收回机械臂时红色积木被碰偏，绿色积木被遮挡。新规则借助保留的绿块位置，查出水平偏差约 18.3 mm，超过 13 mm 的判断阈值，拒绝确认。由于预录决策没有后续补救动作，程序以 error 结束，评分失败，并不是恢复成功。

[重放日志](records/replay-seed-3/record-readable.txt) · [评分](records/replay-seed-3/grader.txt)

这也说明 hidden 和 void 不一样：被遮挡并不代表坐标失效，未作废的观测可以保留供对齐检查。如果确实作废，就不应直接认为原位置仍然可信。

## 五、从日志中提炼一条经验

- **适用条件（when）**：抓取一块积木时，夹爪在邻近物体附近下降，导致后续放置目标的坐标被标记为失效，且相机仍能重新观测该目标。
- **处理方式（do）**：先完成安全抬升，在搬运到目标上方之前重新定位目标积木，用新坐标替换失效状态，再执行下降和放置。如果无法重新定位，不直接使用已失效的旧坐标。
- **出处（from）**：SO-101 叠积木任务，seed=594。旧坐标组调用 5、9、10 与失效重测组调用 5、8、10；旧目标的首次放置偏差 17.5 mm，更新坐标后偏差约 0.0 mm，评分成功。

将上述经验按课程的 when、do、from 格式保存为 [experience.json](experience.json)。这是基于本次对照日志归纳的候选经验，适用于类似的静态叠积木场景，尚未用在线大模型进行跨回合验证；应用到其他机器人前需要核对自身的夹爪尺寸、测量精度和作废条件。

## 六、运行方法及记录

在配置好课程环境后，进入 experiments/05：

```bash
python run.py 594 --relocate never
python run.py 594 --relocate void
python run.py 594 --near 0.05
python run.py 594 --relocate always
python run.py 3 replay --record ../04/recorded/seed-3.jsonl
```

前四条命令使用相同 seed，会覆盖 out/seed-594。每次运行后先备份整个目录，再进行下一组实验。以下命令用于查看单组记录和评分：

```bash
python ../harness/record.py out/seed-594/record.jsonl
python trace.py out/seed-594/record.jsonl
python ../grader/stack.py out/seed-594
```

五组原始日志、可读日志、终端输出、独立评分和最终仿真图片都已放在 [records](records/) 中。

## 七、学习总结

这一章比较有意思的地方在于，记忆并不是保存得越多就越好，还要判断保存的信息是否仍然有效。实验中第 5 次动作本身是成功的，但同时让另一个积木的位置发生了变化。如果只看动作返回值而不更新与它相关的状态，就会继续使用错误的坐标。

结合目前的无人小车大创项目，摄像头之前识别到的障碍物位置也不一定一直有效。小车移动、转向，或者外部环境发生变化后，需要考虑之前的图像和位置记录是否仍适用。相比每次都从头分析全部场景，可以先维护带时间和来源的信息，在可能失效时重新获取观测。具体的有效条件还需要根据小车的传感器、坐标系和实际运动情况设计。

## 参考资料

- [Datawhale 机器人智能体开源仓库](https://github.com/datawhalechina/agentic-robotics)
- [实验 5：记忆](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-05.html)
- [实验 5 源代码](https://github.com/datawhalechina/agentic-robotics/tree/main/experiments/05)
- [状态管理 state.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/05/state.py)
- [机器人状态更新 tools.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/robots/so101/tools.py)
- [叠积木流程 stack_flow.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/05/stack_flow.py)
- [实验 4 的 seed=3 预录决策](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/04/recorded/seed-3.jsonl)

课程代码、预录决策及模型的版权与许可见课程原仓库。本文为学习和仿真复现记录。
