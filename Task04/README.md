# Task04｜监控、结束确认与恢复

## 一、学习内容与实验环境

这一章接着 Task03 的反馈编排继续学习，主要解决两个问题：机械臂执行完一个动作后，怎么知道动作真的做成了；如果没有成功，接下来应该怎么办。实验仍然是将红色积木稳定地放到绿色积木上。

实验使用课程提供的 SO-101 机械臂模型和实验 4 代码，在 Linux 环境中辅助复现（Python 3.12.16、MuJoCo 3.8.1、NumPy 2.5.5、Pillow 12.3.0）。共运行 8 组实验，用课程评分器检查结果。以下日志和截图均来自仿真实际运行，表中时间为仿真时间；预录决策重放不需要调用在线大模型。

## 二、动作效果如何验证

Task03 会根据工具返回的结果调整下一步，Task04 则增加了对实际执行效果的检查。这里主要涉及三个部分：

- **动作效果验证（verify）**：调用后重新观测，把结果写入 `achieved`。移动检查夹持点与目标位置的距离；夹爪张合检查实际宽度。
- **恢复（recovery）**：动作未达到预期时，可重新观察、重试绝对目标、调整抓取方向，或者重新开始失败的阶段。
- **结束确认（confirm）**：智能体认为任务完成后，再定位红、绿积木。如果没有确认成功，就将原因返回给智能体，继续处理。最终结果还需要用独立评分器检查。

| 字段 | 含义 |
| --- | --- |
| accepted | 请求是否通过入口门控并被受理 |
| finished | 工具动作是否正常执行结束 |
| achieved | 动作的预期物理效果是否达成；true、false 或 null（未知） |

例如，移动夹爪时，位置误差不超过 2 mm 才算到达目标；夹爪闭合后，宽度大于 28 mm 才认为夹住了物体。但夹住积木也不代表一定能完成叠放，因为积木在搬运过程中还可能掉下来。所以放置结束后仍需要重新定位积木。

## 三、同一失败场景对照：关闭、开启阶段重试

选择相同的失败场景（seed=594），分别将阶段重试次数设置为 0、1、2，其他条件保持不变。

| 设置 | 结束状态 | 工具调用记录条数 | 仿真用时 | 独立评分 |
| --- | --- | ---: | ---: | --- |
| --retries 0 | give_up | 13 | 6.460 s | 失败 |
| --retries 1 | give_up | 34 | 15.980 s | 失败 |
| --retries 2 | done | 51 | 23.660 s | 成功 |

表中调用次数按原始日志的 `tool_call` 统计。第三组的 51 次调用包括 49 次普通调用和结束确认时的 2 次定位。

### 1. 关闭阶段重试

[完整原始日志](records/retry-off-seed-594/record.jsonl) · [可读日志](records/retry-off-seed-594/record-readable.txt) · [独立评分](records/retry-off-seed-594/grader.txt)

查看第 12、13 次调用可以发现，松开夹爪后红色积木的中心高度只有约 0.0158 m，绿色积木也仍然可见。这时红色积木实际上落在桌面附近，没有达到预期的叠放高度 0.048 m（允许误差 ±0.005 m）。由于没有阶段重试次数，程序返回 `give_up`，评分失败。

![关闭阶段重试的最终仿真状态](records/retry-off-seed-594/final.png)

### 2. 开启阶段重试

[完整原始日志](records/retry-on-seed-594/record.jsonl) · [可读日志](records/retry-on-seed-594/record-readable.txt) · [独立评分](records/retry-on-seed-594/grader.txt)

开启两次重试后，第一次放置仍然失败，但程序没有直接结束。从日志中可以看到：

- 第 12、13 次调用：检查积木位置，发现叠放失败；第 14、15 次重新定位积木。
- 第 33、34 次调用：第二次放置仍失败，红块中心高度约 0.0159 m；第 35、36 次再次定位。
- 第 47、48 次调用：红块中心高度约 0.0476 m，绿块被遮挡，符合叠放的判断条件。

最后收回机械臂，再次进行结束确认。`confirm` 为 true，程序返回 `done`，独立评分器也判定成功。

![开启两次阶段重试的最终仿真状态](records/retry-on-seed-594/final.png)

这组对照最明显的区别在于，**程序发现放置后的红块高度仍接近桌面时，会重新定位并抓取，而不是直接认定放置完成。** 只允许一次重试仍然失败；这个场景直到第三次尝试才成功。

[仅允许重试一次的可读日志](records/retry-once-seed-594/record-readable.txt) · [评分](records/retry-once-seed-594/grader.txt)

补充：`--retries 0` 关闭的是阶段重试，并不代表工具内部的所有恢复操作都被关闭。

## 四、超时记录：区分受理、结束与达成

将移动时限设为 3 秒，分别运行 seed=11 和 seed=602。两组都在第 8 次工具调用（移动夹爪）时出现超时，但下一步的处理不同。

| 信息 | seed 11：超时但已到位 | seed 602：超时且未到位 |
| --- | --- | --- |
| 调用编号与时间 | 8，8.34 s | 8，8.41 s |
| accepted | true | true |
| finished | false | false |
| achieved | true | false |
| 目标坐标（m） | (0.1571, -0.0952, 0.0600) | (0.0673, -0.1742, 0.0600) |
| 观测坐标（m） | (0.1570, -0.0950, 0.0598) | (0.1464, -0.1109, 0.0598) |
| 位置误差 | 约 0.3 mm（由四舍五入坐标估算） | 日志明确记录 101.3 mm |
| 下一步 | 调用 9：下降至放置高度 0.046 m | 调用 9：原目标再次移动 |
| 最终独立评分 | 成功 | 成功 |

[seed 11 原始日志](records/timeout-arrived-seed-11/record.jsonl) · [可读日志](records/timeout-arrived-seed-11/record-readable.txt) · [评分](records/timeout-arrived-seed-11/grader.txt)

[seed 602 原始日志](records/timeout-not-arrived-seed-602/record.jsonl) · [可读日志](records/timeout-not-arrived-seed-602/record-readable.txt) · [评分](records/timeout-not-arrived-seed-602/grader.txt)

第一组虽然超时，但夹爪已经到达目标附近，误差在 2 mm 以内，因此继续下降放置。第二组超时后距离目标还有 101.3 mm，所以程序重新执行了移动指令。

这里重试的是绝对坐标，不是让机械臂在当前位置再移动相同的距离。因此不能把这种处理方式直接用于相对位移或不可逆的操作。

## 五、什么时候重试，什么时候放弃

在种子 51 中，开启 --resend 对同一受阻的下降目标反复发送。调用 5、6、7 均被受理且正常执行结束，却未达到目标，错误距离依次约 9、8、7 mm。由于连续三次调用失败，循环以 budget 结束，评分失败。

[原始日志](records/consecutive-failure-seed-51/record.jsonl) · [可读日志](records/consecutive-failure-seed-51/record-readable.txt) · [独立评分](records/consecutive-failure-seed-51/grader.txt)

结合前面几组记录，可以总结出程序的处理方式：

- 局部动作未到位：对允许安全重复的动作，先尝试同一绝对目标；仍失败则反馈给阶段恢复逻辑。
- 抓取下降受阻：通常抬起、重新定位、换方向，而不是盲目重复。
- 阶段未达到目标：在阶段预算内重新执行相关流程；次数耗尽则 give_up。
- 循环连续失败达到 3 次，或达到总时间、轮数预算：由编排层以 budget 主动终止。
- achieved 为 null 不直接计作一次调用失败，但未知不能视为完成；结束确认仅接受 true。

## 六、结束确认与独立评分的区别（预录决策重放）

| 预录决策 | 结束确认 | 独立评分 |
| --- | --- | --- |
| seed 16 | 7.09 s 第一次确认 false，重新定位与抓放；13.08 s 第二次 true，done | 成功 |
| seed 3 | 10.33 s 确认 true，done | 失败 |

[seed 16 重放日志](records/replay-seed-16/record-readable.txt) · [评分](records/replay-seed-16/grader.txt) · [seed 3 重放日志](records/replay-seed-3/record-readable.txt) · [评分](records/replay-seed-3/grader.txt)

seed 16 中，大模型预录决策第一次提出完成时，系统发现红色积木仍处于桌面高度，拒绝结束并反馈原因。后续决策重新尝试，第二次确认通过。

seed 3 的结果比较有意思：程序检测到红色积木的高度为 0.0477 m，而且看不到绿色积木，因此通过了结束确认。但实际记录中红绿积木中心的水平距离约 18 mm，最终评分还是失败。只检查高度和遮挡并不能保证积木已经稳定地叠在一起。

![确认通过但独立评分失败的最终状态](records/replay-seed-3/final.png)

所以即使 `confirm` 通过，也不一定意味着任务真正成功，仍然需要根据独立评分结果进行判断。

## 七、复现步骤

按[官方环境准备](https://datawhalechina.github.io/agentic-robotics/)配置 Python 3.12 和仿真依赖、下载机器人模型。在课程仓库中执行：

```bash
cd experiments/04
python run.py 594 --retries 0
python run.py 594 --retries 1
python run.py 594 --retries 2
python run.py 11 --move-limit 3
python run.py 602 --move-limit 3
python run.py 51 --resend
python run.py 16 replay
python run.py 3 replay
```

注意，相同 seed 的不同实验可能使用同一个输出目录，运行下一组之前需要先复制保存上一组记录。使用以下命令查看日志和评分：

```bash
python ../harness/record.py out/seed-594/record.jsonl
python ../grader/stack.py out/seed-594
```

每组的运行日志、评分结果、最终状态文件和截图均保存在 [records](records/) 中。

## 八、学习总结

这次实验比较重要的一点是，动作执行完了和动作成功了其实是两回事。尤其是超时的两组实验，返回的 `finished` 都是 false，但实际位置不同，后续处理也不同。不能简单地认为报超时就应该重复执行。

这和目前的无人小车大创项目也有联系。模型给出前进或转向的建议后，小车实际有没有按预期移动，可以再结合摄像头和其他传感器获取的信息进行判断。如果遇到障碍，就重新获取图像并调整决策；连续失败时也需要有停止机制，而不是一直重复同一条指令。

另外，seed 3 的结果说明当前结束确认还有改进空间。例如除了检查红块的高度，还可以结合两块积木的相对位置和稳定性来判断。复现时也需要注意备份相同 seed 的实验记录，避免被下一次运行覆盖。

## 参考资料

- [Datawhale Agentic Robotics 开源仓库](https://github.com/datawhalechina/agentic-robotics)
- [第 4 章／实验 4：监控、结束确认与恢复](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-04.html)
- [实验 4 原始代码](https://github.com/datawhalechina/agentic-robotics/tree/main/experiments/04)
- [循环与结束确认 loop.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/04/loop.py)
- [叠积木流程 stack_flow.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/04/stack_flow.py)
- [独立评分器 stack.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/grader/stack.py)

课程代码、预录决策及模型的版权与许可见原课程仓库。本文为课程学习和仿真复现记录。
