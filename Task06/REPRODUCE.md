# Task06 复现说明（供小组互验）

## 1. 环境与任务

课程仓库：https://github.com/datawhalechina/agentic-robotics

实验 6：https://datawhalechina.github.io/agentic-robotics/simulation/experiment-06.html

本次读取课程 main 版本时的提交：`3024f3404e658961784ffc9e9c46e08edd81eab3`。建议使用相同版本复现。使用 Linux 或课程验证过的环境、Python 3.12、MuJoCo 3.8.1、NumPy 2.5.5、Pillow 12.3.0。SO-101 模型按官方实验准备说明获取；不需要在线大模型 API 密钥。

任务是传送带上的红色积木抓取并叠放到绿色积木上，选择布局 3，决策延迟 1 s，执行上限 1.5 s，其他参数保持默认。

## 2. 运行命令

已按照课程准备说明配置虚拟环境和机械臂模型的同学，可直接从课程仓库根目录执行：

```bash
cd experiments
source .venv/bin/activate
cd 06
python run.py 3 --task belt --latency 1 --limit 1.5 --out out/task06-peer-limit
python ../harness/record.py out/task06-peer-limit/record.jsonl
python ../grader/belt.py out/task06-peer-limit
```

如需验证旧指令过期的失败案例：

```bash
python run.py 3 --task belt --stall 30 --valid 1 --out out/task06-peer-expired
python ../harness/record.py out/task06-peer-expired/record.jsonl
python ../grader/belt.py out/task06-peer-expired
```

每组使用不同的输出目录，避免覆盖。具体环境安装、模型下载请参考[课程实验准备](https://datawhalechina.github.io/agentic-robotics/simulation/setup.html)。

## 3. 关键日志核对

恢复案例实际结果对应 [第一次运行](records/recover-limit-seed-3/record-readable.txt) 与 [第二次运行](records/recheck-limit-seed-3/record-readable.txt)。

| 核对项 | 本次第一次 | 本次第二次 | 对方复跑结果 |
| --- | --- | --- | --- |
| 调用 5 | limit / 1.52 s / 71.6 mm | 同左 | 待填写 |
| 调用 11 | limit / 1.52 s / 33.3 mm | 同左 | 待填写 |
| 调用 13 | 宽 32.2 mm / 高 59.9 mm | 同左 | 待填写 |
| 结束 | done / halted=true / 28.750 s | 同左 | 待填写 |
| 独立评分 | 成功 | 成功 | 待填写 |

两次本地仿真 record.jsonl SHA-256 均为 `a57b1a9bf7c2da4c2b22d0aa1ae661c310e06faa19b3a7be3c78992e15c7fb0e`。相同环境下可用 sha256sum 对照，不过不同机器的浮点细微差异可能导致哈希不同，互验主要核对动作顺序、停止原因、夹爪状态与独立评分，而不是硬性要求哈希一致。

失败案例参见 [expired 日志](records/stall-expired-seed-3/record-readable.txt)：首次 query 在 30.00 s 返回 expired，实际动作执行 1.00 s；之后 grasp 被门控拒绝，最终 give_up，评分失败。

## 4. 互验记录（待完成）

- 交换对象／小组：待填写
- 收到对方复现说明的链接：待填写
- 复跑的对方案例及命令：待填写
- 对方复跑结果、关键日志与独立评分：待填写
- 对比差异、原因及结论：待填写

当前只完成本次案例的独立重复运行与两份日志核对，未开展真实跨组交换或收到对方反馈。待取得另一组材料后按上述格式补充。
