# Task03｜从顺序脚本到反馈编排

## 1. 实验目标与环境

本次学习围绕 Harness（智能体运行框架）中的编排机制展开：将按固定步骤执行的机械臂脚本改为根据动作反馈动态决策的循环，并验证预录模型决策重放及预算控制。

实验使用课程官方 SO-101 叠积木场景，任务为将红色积木放到绿色积木上。使用 Python 3.12.16、MuJoCo 3.8.1、NumPy 2.5.5、Pillow 12.3.0，官方机械臂模型的 25 个文件均通过课程清单的散列校验。以下数据与截图来自在 Linux 仿真环境中执行课程代码生成的日志和独立评分器；模型重放无需 API 密钥，未发出在线模型请求。

## 2. 固定顺序脚本与反馈编排对照

两种方式均选用相同初始场景（seed=51），沿用 Task02 的入口门控。只改变任务编排方式。

| 对照项 | 固定顺序脚本（实验2） | 反馈编排（实验3） |
| --- | --- | --- |
| 工具调用次数 | 12 | 16 |
| 第5次调用 | 下降时未到达目标 | 下降时未到达目标 |
| 第6次调用 | 直接闭合夹爪 | 先抬高夹爪 |
| 最终仿真时刻 | 9.530 s | 11.325 s |
| 结束状态 | 固定步骤执行完毕 | done |
| 独立评分器 | 失败 | 成功 |

### 关键反馈分析

第5次调用是下降抓取红色积木。两组均返回 accepted=true、reached=false、position_error=0.009（单位米，即9 mm）。这说明请求通过了门控，但机械臂在动作执行中受阻。

固定脚本不处理此返回结果，第6次仍闭合夹爪，使绿色积木偏移，后续在旧坐标释放红色积木，评分器判定失败。

反馈编排读取 reached=false，改变原先直接闭合夹爪的下一步，通过以下动作恢复：

| 次数 | 实际调用与观察 | 结果 |
| --- | --- | --- |
| 5 | 下降至 z=0.012 m | 未到达，误差9 mm |
| 6 | 抬升至 z=0.060 m | 到达 |
| 7 | 重新定位红色积木 | 获得更新后的坐标和朝向 |
| 8 | 相对原朝向转动约90° | 误差5.6 mm |
| 9 | 从新方向再次下降 | 到达，误差0.1 mm |
| 10 | 闭合夹爪 | 夹爪宽度0.033 m |

两组的最终结果如下（原始日志见各目录）：

| 固定脚本（失败） | 反馈编排（成功） |
| --- | --- |
| ![固定脚本](records/sequential-seed-51/final.png) | ![反馈编排](records/feedback-seed-51/final.png) |
| [原始记录](records/sequential-seed-51/record.jsonl) | [原始记录](records/feedback-seed-51/record.jsonl) |

**结论：真正改变下一步的是第5次调用的 reached=false，而不是 accepted。** accepted 仅说明调用被受理，reached 则表示位置是否达到目标。反馈编排增加了4次工具调用，但避免了失败，说明增加少量恢复动作可以提高任务可靠性。第8次虽然未完全到位，代码只检查该步的 accepted，说明手写规则还不能覆盖所有异常。

## 3. 大模型预录决策的离线重放

采用官方 recorded/seed-2.jsonl 作为决策输入，并以相同的仿真初始场景 seed=2 重放。Harness 仍在本地执行工具调用、门控和记录，而不是把历史工具返回值直接当作当前结果。

| 调用编号 | 请求 | 实跑结果 |
| --- | --- | --- |
| 7 | 移至绿色积木上方 z=0.070 m | accepted=true，reached=true |
| 8 | 夹持积木时下降到 z=0.030 m | accepted=false，门控拒绝，机械臂不移动 |
| 9 | 将下降高度修正为 z=0.046 m | accepted=true，reached=true |

第8次调用不满足夹爪闭合时目标高度至少为0.04 m的前提。课程预录模型的下一次决策将高度修正为0.046 m（绿色积木顶面0.032 m加抓取相对高度0.014 m），随后完成放置。此处观察的是原始模型决策中的纠偏过程及本次物理重放结果，而非本次重新调用在线大模型。

本次重放共13轮决策、12次工具调用，其中1次被门控拒绝。结束原因为 done，仿真时刻8.935 s，独立评分器确认叠放成功。预录决策记录中的模型用时合计17.21 s，这不是此次离线重放真实等待模型的耗时。

![模型重放最终状态](records/replay-seed-2/final.png)

[重放记录](records/replay-seed-2/record.jsonl) · [评分结果](records/replay-seed-2/grader.txt)

## 4. 预算耗尽与循环如何结束

保持 seed=51，设置 --max-turns 10。

本次共执行10轮决策和10次工具调用，在第10次闭合夹爪后，仿真时刻为6.225 s，夹爪开口0.033 m，尚未抬起红色积木。执行记录末行的 reason 为 budget，说明轮次预算已消耗完毕。独立评分器判定叠放失败。

循环的轮次计数由0开始，每轮决策前检查预算，达到上限便退出。因此第10次调用已经执行，第11轮不会继续决策；程序也不会自动收回机械臂。

结束原因可分为以下五类：

- done：决策模块认为流程已完成。
- give_up：决策模块判断无法继续完成任务。
- budget：轮次或时间达到上限。
- cancelled：检测到外部取消请求。
- error：观测或决策出现异常。

done 并不等于任务实际成功，还需独立评分器检查最终积木状态；budget 仅表示循环为何结束，而不是成功或失败的判断。

![预算耗尽时状态](records/budget-seed-51/final.png)

[预算耗尽原始记录](records/budget-seed-51/record.jsonl) · [评分结果](records/budget-seed-51/grader.txt)

## 5. 学习心得与项目思考

通过本次实验，我理解了入口门控与执行反馈的区别：门控用于判断一个动作是否符合执行条件，但不能保证执行过程中一定没有碰撞；编排循环则利用返回结果更新后续决策。

编排循环的结构可以概括为：读取观测 → 生成决策 → 门控检查 → 执行工具 → 保存反馈 → 下一轮决策。决策模块可以替换为规则、模型或预录记录，而循环的整体结构仍然一致。

这一思想也可以应用到无人小车环境理解项目中。例如，模型给出前进建议后，应结合动作执行反馈和新的环境观测判断是否继续前进；如果遇到障碍，可调整方向或重新规划，并通过重试次数、运行时间预算和停止机制限制循环，避免无意义的重复执行。后续还需要增加实际效果验证和异常恢复机制，不能仅凭决策模块声明完成就判定任务成功。

## 6. 复现命令与记录

在已配置课程环境的 experiments 目录下激活虚拟环境，按顺序执行下列命令。注意：预算实验会覆盖反馈编排的 out/seed-51，运行前先备份完整结果。

```bash
cd 02
python run_with_gate.py 51
python ../grader/stack.py out/seed-51
python ../harness/record.py out/seed-51/record.jsonl

cd ../03
python run.py 51
python ../grader/stack.py out/seed-51
python ../harness/record.py out/seed-51/record.jsonl
cp -r out/seed-51 out/feedback-seed-51

python run.py 2 replay
python ../grader/stack.py out/replay-seed-2
python ../harness/record.py out/replay-seed-2/record.jsonl

python run.py 51 --max-turns 10
python ../grader/stack.py out/seed-51
python ../harness/record.py out/seed-51/record.jsonl
```

原始记录分别位于本目录下 records/sequential-seed-51、records/feedback-seed-51、records/replay-seed-2 和 records/budget-seed-51；每组包含执行记录、结束状态、评分结果和最终画面。

## 7. 参考资料

- [Datawhale 机器人智能体开源仓库](https://github.com/datawhalechina/agentic-robotics)
- [实验2：工具和门控](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-02.html)
- [实验3：编排](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-03.html)
- [官方预录模型决策 seed-2.jsonl](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/03/recorded/seed-2.jsonl)
- [SO-101 模型来源：MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie/tree/98a70c569c4c1b6da467a20012f766ee1f8dc521/robotstudio_so101)

课程材料版权及许可见原仓库（CC BY-NC-SA 4.0）；SO-101 模型采用 Apache-2.0 协议。本文为学习实践和运行记录。
