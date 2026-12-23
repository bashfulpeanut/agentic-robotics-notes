# Task04｜监控、结束确认与恢复

## 一、学习目标与环境

本次实验延续 Task03 的反馈编排，研究动作结果的独立验证、失败恢复、终止条件及结束前确认。目标是在 SO-101 机械臂仿真中将红色积木稳定地叠放在绿色积木上。

实验环境：Linux、Python 3.12.16、MuJoCo 3.8.1、NumPy 2.5.5、Pillow 12.3.0，使用课程官方 SO-101 模型、叠积木任务、实验 4 代码及独立评分器。以下数据均来自本次实际仿真运行，代码策略和官方预录决策重放均未调用在线大模型。图像为最终仿真状态的渲染，不是实物机械臂照片。记录中的时间是仿真时间，不是电脑实际运行耗时。

## 二、学习内容

Task03 根据观测和工具执行结果选择下一步；Task04 在此基础上增加了三层判断：

- **动作效果验证（verify）**：调用后重新观测，把结果写入 `achieved`。移动检查夹持点与目标位置的距离；夹爪张合检查实际宽度。
- **恢复（recovery）**：动作未达到预期时，可重新观察、重试绝对目标、调整抓取方向，或者重新开始失败的阶段。
- **结束确认（confirm）**：决策方提出结束时，再定位红、绿积木，核实任务是否达成；确认不是 true 时拒绝结束，并把原因反馈给决策方。独立评分器另行检查最终物理状态，不以决策文字为依据。

| 字段 | 含义 |
| --- | --- |
| accepted | 请求是否通过入口门控并被受理 |
| finished | 工具动作是否正常执行结束 |
| achieved | 动作的预期物理效果是否达成；true、false 或 null（未知） |

对于移动，课程代码用 2 mm 的位置误差容限验证效果；对于抓取，闭合后夹爪宽度大于 28 mm 作为夹持到物体的依据。即便局部动作成功，积木仍可能在搬运中滑落，因此放下后还需定位并确认整体任务。

## 三、同一失败场景对照：关闭、开启阶段重试

控制变量为随机种子 594、任务、模型及初始布局，其余保持相同，仅修改阶段重试次数。

| 设置 | 结束状态 | 工具调用记录条数 | 仿真用时 | 独立评分 |
| --- | --- | ---: | ---: | --- |
| --retries 0 | give_up | 13 | 6.460 s | 失败 |
| --retries 1 | give_up | 34 | 15.980 s | 失败 |
| --retries 2 | done | 51 | 23.660 s | 成功 |

统计口径为原始 JSONL 中的 tool_call 行数，包含结束确认的内部调用。第三组 51 条中有 49 次编号调用及 2 次 confirm 内部定位；因此不能直接把决策轮数当成工具调用数。

### 1. 关闭阶段重试

[完整原始日志](records/retry-off-seed-594/record.jsonl) · [可读日志](records/retry-off-seed-594/record-readable.txt) · [独立评分](records/retry-off-seed-594/grader.txt)

日志中松开夹爪后重新定位，调用 12、13 发现红色积木中心高度约 0.0158 m，绿色积木仍可见。预期叠放高度为 0.048 m，允许误差 ±0.005 m，因此判定放置阶段失败。由于重试预算为 0，最终 give_up。评分器报告红色积木不在绿色积木上。

![关闭阶段重试的最终仿真状态](records/retry-off-seed-594/final.png)

### 2. 开启阶段重试

[完整原始日志](records/retry-on-seed-594/record.jsonl) · [可读日志](records/retry-on-seed-594/record-readable.txt) · [独立评分](records/retry-on-seed-594/grader.txt)

第一次失败仍发生于调用 12、13；但下一步不再是放弃，而是调用 14、15 重新定位红、绿积木，重新开始流程。第二次失败发生于调用 33、34，红色积木中心高度约 0.0159 m；随后调用 35、36 再次定位。第三次放置后，调用 47 观测到红色积木中心高度约 0.0476 m，调用 48 定位不到被覆盖的绿色积木。收回机械臂后，结束确认再次定位两块积木，confirm 为 true，流程才以 done 结束。独立评分器也通过。

![开启两次阶段重试的最终仿真状态](records/retry-on-seed-594/final.png)

关键改变下一步的反馈是**放置后红块高度仍接近桌面高度**，而不是工具本身报异常。这表明一次动作执行完成不等于任务成功。重试一次的对照仍失败，说明重试预算影响成功率，但不是无限次重试；本场景需两次重试（共三次尝试）才成功。

[仅允许重试一次的可读日志](records/retry-once-seed-594/record-readable.txt) · [评分](records/retry-once-seed-594/grader.txt)

注意：--retries 0 关闭的是阶段重试，而非工具内部的所有局部恢复机制。

## 四、超时记录：区分受理、结束与达成

将移动时限设为 3 秒，分别运行种子 11 与 602，均在第 8 次移动调用出现超时。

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

第一组表明超时不等于没到位：虽然工具未正常结束，但观测满足误差容限，故可继续下一步。第二组超时后还有 101.3 mm 的误差，必须再次尝试。这里的目标是绝对坐标，再次发出同一目标不会累加位移；不能把这种重试规则直接用于所有相对位移或有不可逆副作用的指令。

## 五、什么时候重试，什么时候放弃

在种子 51 中，开启 --resend 对同一受阻的下降目标反复发送。调用 5、6、7 均被受理且正常执行结束，却未达到目标，错误距离依次约 9、8、7 mm。由于连续三次调用失败，循环以 budget 结束，评分失败。

[原始日志](records/consecutive-failure-seed-51/record.jsonl) · [可读日志](records/consecutive-failure-seed-51/record-readable.txt) · [独立评分](records/consecutive-failure-seed-51/grader.txt)

由此得到以下区别：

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

seed 3 则展示确认规则的局限：红块中心 z = 0.0477 m，绿块因遮挡定位不到，确认规则认为已叠放。但日志真实物理状态中，红绿中心水平距离约 18 mm，评分器判定失败。仅依据高度和遮挡不能完整证明稳定叠放。

![确认通过但独立评分失败的最终状态](records/replay-seed-3/final.png)

这说明 confirm 用来限制智能体过早结束，独立评分则用于客观评估；二者不能互相替代。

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

每次实验运行后，先将 out/seed-编号 复制到单独的目录，再运行下一组同 seed 实验，避免覆盖记录。使用以下命令查看记录、运行独立评分：

```bash
python ../harness/record.py out/seed-594/record.jsonl
python ../grader/stack.py out/seed-594
```

本次保留了每组的原始 JSONL、可读记录、终端结束输出、评分结果、run.json、最终物理状态 final_state.npy 和最终画面。所有记录见 [records](records/)。

## 八、学习总结

这一章让我意识到机器人智能体的可靠性不只取决于决策模型，而更取决于执行结果能否被观测、验证与反馈。动作超时不一定是失败，执行结束也不一定代表目标达成。恢复策略应该基于实际观测，对失败原因采取不同处理方式，并设置重试次数与任务预算避免无效循环。

结合无人小车项目，后续可以将摄像头场景判断、运动控制和动作确认拆分开来：小车发出转向或前进指令后，由传感器重新检查位置与障碍物情况；若未达预期，重新获取观测并规划，若持续失败则停止并等待处理。这样能够避免模型判断与真实执行脱节。

本次复现中，特别需要注意同一随机种子的输出目录可能被后续运行覆盖。课程可进一步增加自动分组归档功能，并明确区分工具调用次数和决策轮数；结束确认也可以补充相对位置及稳定性等证据，降低误判风险。

## 参考资料

- [Datawhale Agentic Robotics 开源仓库](https://github.com/datawhalechina/agentic-robotics)
- [第 4 章／实验 4：监控、结束确认与恢复](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-04.html)
- [实验 4 原始代码](https://github.com/datawhalechina/agentic-robotics/tree/main/experiments/04)
- [循环与结束确认 loop.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/04/loop.py)
- [叠积木流程 stack_flow.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/04/stack_flow.py)
- [独立评分器 stack.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/grader/stack.py)

课程代码、预录决策及模型的版权与许可遵循原课程仓库。本笔记为基于官方实验的实际复现及分析。
