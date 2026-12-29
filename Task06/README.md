# Task06｜分层设计与小组结营

## 一、学习内容与分层图

这一章接着前面的编排、监控和记忆机制继续学习。之前的叠积木实验中，机械臂大多可以在收到下一条指令后再行动。但如果目标一直在移动，上层作出决定时用到的坐标就可能已经过时。分层设计主要解决上层决策较慢、下层控制需要持续运行的问题。

![机器人智能体分层设计图](layers.png)

| 层次 | 主要职责 | 本次实验中的对应部分 |
| --- | --- | --- |
| 决策层（Decision） | 理解任务，选择抓取对象、放置目标并决定何时恢复或停止 | 代码编排模拟上层；可替换为大模型 |
| 策略层（Policy） | 根据最新观测生成动作或动作块，例如学习得到的抓取策略 | 本实验未使用训练策略；此层为可选设计 |
| 控制层（Control） | 将目标转换为关节控制指令，持续执行与监测 | 手写跟踪、逆运动学和关节控制，每 0.02 s 更新一次下层动作 |

Harness 负责把上层任务与下层动作衔接起来，包括门控、时间限制、状态查询和反馈。本次实验实际使用的是上层编排加手写高频下层，不是实际训练了一个策略模型。图中的策略层表示今后可以接入的模块。

如果上层有 1 s 的决策延迟，下层以 50 Hz 运行，这 1 s 内下层可以更新约 50 次。上层不需要在每次关节控制时都重新给出指令。

## 二、上层没有及时给出新指令时，下层怎么处理？

在课程实验中，上层通过三个工具管理下层动作：

- `grasp(color)`：启动一段抓取动作，返回时动作可能仍在执行。
- `query(wait)`：查询运行情况；如果动作仍在执行，就续一次有效期。若动作已停下，返回停止原因、位置、夹爪宽度等信息。
- `stop()`：请求停止，不能单凭这个返回值判断机械臂已经停稳。

下层执行的是已收到的指令，但它不是无限有效的。每个控制周期会检查取消、结束条件、执行上限、指令有效期及途中异常。有效期到了且没有得到续期，就停止旧动作，转为保持当时姿态，并记录 `stopped_by=expired`。旧指令不会因为上层恢复连接而自动继续执行；需要重新观测后由上层选择下一步。

几个时间限制比较容易混淆：

| 限制 | 默认值（本实验） | 含义 |
| --- | --- | --- |
| 位置时效 | 0.5 s（默认传送带速度） | 移动物体的观测过时后，不能直接沿用旧坐标 |
| 执行上限 limit | 8 s | 一段下层动作自启动起最多运行多久 |
| 指令有效期 valid | 6 s | 从启动或最近一次查询开始，多久没有续期就停止 |
| 决策时效 max_age | 默认不检查 | 可配置；过时的上层决定在执行前被拒绝 |

有效期被续期不会重置执行上限。机械臂保持姿态不等于断电或绝对安全；如果换成移动小车，下层失联后的预设动作应根据真实底盘设计为安全减速、停车等，具体时限也需要实测，不能直接照搬机械臂的参数。

## 三、实际仿真对照

实验使用 SO-101 和传送带场景，红色积木以默认 10 mm/s 移动，目标仍然是叠到绿色积木上。环境为 Linux、Python 3.12.16、MuJoCo 3.8.1、NumPy 2.5.5、Pillow 12.3.0。以下为辅助实际仿真运行生成的结果，未使用实体机器人，也未调用在线模型。时间均指仿真时间。

### 1. 布局 1：上层延迟 1 秒

| 设置 | 调用次数（含确认） | 结束时刻 | 结束原因 | 独立评分 |
| --- | ---: | ---: | --- | --- |
| 单层、无位置时效检查 | 23 | 39.050 s | give_up | 失败 |
| 单层、有位置时效检查 | 6 | 7.700 s | give_up | 失败 |
| 高频下层抓取 | 14 | 18.895 s | done | 成功 |

单层无时效检查时，第 6、15、22 次调用闭合夹爪均未夹住积木。首次定位发生在 1.00 s，10.13 s 闭合时积木已移出原位置约 91.3 mm；后两次偏移分别为 115.9 mm 和 90.4 mm。三次闭合宽度均为 24.9 mm，最终放弃。

加上 0.5 s 的位置时效后，虽然不再盲目使用旧坐标，但 1 s 的决策延迟仍让每次重新定位结果失效，重测三次后放弃。

采用高频下层时，第 3 次调用在 3.00 s 启动抓取；第 5 次查询返回 `stopped_by=condition`、`seconds=2.94`、`achieved=true`、夹爪宽 32.7 mm。下层利用最新位置持续追踪，最后完成叠放。

| 单层沿用旧坐标（失败） | 高频下层（成功） |
| --- | --- |
| ![单层最终状态](records/stale-seed-1/final.png) | ![分层最终状态](records/lower-seed-1/final.png) |

[旧坐标日志](records/stale-seed-1/record-readable.txt) · [抓空偏差](records/stale-seed-1/chase.txt) · [时效检查日志](records/ttl-seed-1/record-readable.txt) · [高频下层日志](records/lower-seed-1/record-readable.txt)

### 2. 布局 3：模拟上层停顿 30 秒

| 指令有效期 | 第 4 次 query 的返回 | 下层已执行时间 | 最终结果 |
| --- | --- | ---: | --- |
| 1 s | expired，achieved=false，宽 71.6 mm | 1.00 s | give_up，评分失败 |
| 默认 6 s | condition，achieved=true，宽 32.7 mm | 3.16 s | done，评分成功 |

两组都在 0.00 s 启动抓取，首次 query 到 30.00 s 才真正执行。有效期设为 1 s 时，下层仅执行了 1 s 就停止并保持姿态，并没有持续执行 30 s。上层恢复以后，尝试重新抓取时第 8、9 次调用被门控拒绝，因为积木已滑出可达范围，最终失败。

有效期为 6 s 时，下层在 3.16 s 已完成抓取并保持姿态等待，恢复查询后继续完成任务。这个结果并不说明有效期越长越好：它需要结合任务风险与正常动作耗时来确定。

| 1 s 到期停止，任务失败 | 6 s 内完成抓取，任务成功 |
| --- | --- |
| ![过期组](records/stall-expired-seed-3/final.png) | ![默认有效期组](records/stall-default-seed-3/final.png) |

[1 s 日志](records/stall-expired-seed-3/record-readable.txt) · [评分](records/stall-expired-seed-3/grader.txt) · [6 s 日志](records/stall-default-seed-3/record-readable.txt) · [评分](records/stall-default-seed-3/grader.txt)

## 四、恢复案例：达到执行上限后继续完成

在布局 3 中模拟 1 s 决策延迟，并将下层执行上限缩短至 1.5 s。

| 调用 | 仿真时间 | 返回与后续处理 |
| --- | ---: | --- |
| 5：query | 5.520 s | limit，执行了 1.52 s，夹爪宽 71.6 mm，achieved=false |
| 7：get_robot_state | 7.805 s | 抬升后仍为空爪，重新定位并换方向抓取 |
| 11：query | 12.305 s | 再次 limit，执行了 1.52 s，停止报告 width=33.3 mm，achieved=false |
| 12：move_gripper | 14.020 s | 原地抬升到约 60 mm 搬运高度 |
| 13：get_robot_state | 15.020 s | 高度 59.9 mm，宽度 32.2 mm，确认夹持状态 |
| 结束 | 28.750 s | done，halted=true，独立评分成功 |

第二次触发执行上限时，夹爪已经夹住积木，只是还没有抬到搬运高度，所以不能直接把 `limit` 当作抓取失败。上层重新观测并抬升后，确认已经抓住，可以继续搬运。

![恢复实验最终状态](records/recover-limit-seed-3/final.png)

[原始日志](records/recover-limit-seed-3/record.jsonl) · [可读日志](records/recover-limit-seed-3/record-readable.txt) · [独立评分](records/recover-limit-seed-3/grader.txt)

同一案例在单独输出目录中又运行了一次，两个回合均为 22 条工具调用记录（包含结束确认）、28.750 s 结束、评分成功。两个 record.jsonl 文件的 SHA-256 完全一致，最终状态文件也逐字节一致。[复跑记录](records/recheck-limit-seed-3/record.jsonl) · [复跑评分](records/recheck-limit-seed-3/grader.txt)

补充运行了中途取消案例：布局 3 下层启动 1 s 后取消，记录在 1.30 s 以 cancelled 结束，halted=true，评分失败。[取消日志](records/cancel-seed-3/record-readable.txt) 这表明发出停止请求和确认停稳是两个环节，评分失败也不代表取消机制失效。

## 五、复现说明及小组互验

已整理 [复现说明](REPRODUCE.md)，包含环境准备、复跑命令、关键日志和评分核对项，可直接分享给另一组。此次已自行完成恢复案例的第二次实际复跑；尚未收到另一组的复现说明或互验反馈，因此跨组交换与独立复跑仍待完成，不能把本次重复运行写成另一组验证。互验后可补充实际反馈。

所有实验的原始记录、运行输出和评分保存在 [records](records/)；分层图可单独查看 [PNG](layers.png)，原图源文件为 [layers.dot](layers.dot)。

## 六、学习总结

这一章与前面记忆机制的联系比较明显：如果环境一直在变化，仅仅记录坐标和判断是否过时还不够，需要让下层使用最新观测持续处理。恢复案例也说明，动作停下后应该先检查当前状态，再决定是重试还是接着做，不能只根据停止原因判断任务是否失败。

结合目前的无人小车大创项目，上层可以负责根据环境信息选择前进、转向或停止，具体速度控制、障碍物监测以及通讯超时处理应由下层负责。如果模型迟迟没有返回，小车不应该无限执行旧的前进指令。后续需要根据真实小车的通讯方式和控制周期设置合适的有效期，并测试失联、停止与恢复时的行为。

## 参考资料

- [Datawhale 机器人智能体开源仓库](https://github.com/datawhalechina/agentic-robotics)
- [第 6 章：分层系统](https://datawhalechina.github.io/agentic-robotics/theory/chapter-06.html)
- [实验 6：分层系统](https://datawhalechina.github.io/agentic-robotics/simulation/experiment-06.html)
- [实验 6 代码](https://github.com/datawhalechina/agentic-robotics/tree/main/experiments/06)
- [下层调度 lower.py](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/06/lower.py)
- [SO-101 下层实现](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/robots/so101/lower.py)
- [传送带评分器](https://github.com/datawhalechina/agentic-robotics/blob/main/experiments/grader/belt.py)

分层图为按本章知识和本次实验自行整理的示意图，课程代码及模型版权与许可见原仓库。
