---
title: "让一台桌面机械臂冲咖啡：Gemini 机器人黑客松复盘"
date: 2026-11-30T19:42:00+08:00
slug: hebbian-robotics-hackathon
---

> Hebbian x Gemini Robotics & Physical AI Hackathon，新加坡，2026-11-29。我们没拿奖，但留下了 67 个 commit、上百次真机运行日志，以及一堆"原来如此"。这篇文章把它们整理出来。我们的仓库是私有的，所以第 8 节把最关键的 7 段代码简化后贴了出来，只依赖公开的库：google-genai、numpy、opencv，以及 hebbian-rua 命令行。

## 1. 开场：我们做了什么

目标是让一台 SO-101（5 自由度的开源桌面机械臂）"冲一杯咖啡"，分两段：

1. **挂耳包入杯**：从白色架子上夹起挂耳咖啡包，放进粉色盘子上的透明杯；
2. **倒杯**：捏住黑色杯子的把手，搬到透明杯上方，把腕关节 wrist_roll 向左转 120°"倒"进去，再放回原位。

Gemini 负责感知，也就是"脑子"：从俯视摄像头的画面里指出每个物体在哪；同时还要把订单翻译成任务计划。

一天下来的结果（只说实话）：

- **截止前（17:00）交付的版本**：用**人手示教的位姿**跑通了全流程。最终视频是 B5（挂耳包入杯）+ A16（倒杯 120°，实测 +119.6°，放回），时长 1:46。
- **截止后（17:37–19:04）我们继续做"Gemini 修正版"**：Gemini 实时检测物体，再对示教位姿做相对修正。B15 + A26 这一组里，架子挪近约 12 cm、还转了约 -73°，透明杯也挪了 (+54, +48) mm，整条链一次跑通，中间没有重试。
- **没做到的**：纯视觉、零示教的绝对定位抓取。倒杯时杯里放的是糖，A26 撒到了杯外 5–6 cm，黑杯放回时还倾倒了。

文章结构：技术栈 → 架构 → 8 个技术点（问题 / 尝试 / 数据 / 结论）→ 结果表 → 经验 → 下一步 → 关键代码。

![B15：架子被转动后，用覆盖后的 jaw yaw/tilt 夹住挂耳包（腕部相机）](/posts/2026-hebbian-hackathon/b15_wrist_closed.jpg)

## 2. 技术栈与实际调用的 API

| 组件 | 实际用法 | 关键数字 |
|---|---|---|
| Hebbian RUA（`hebbian-rua` 0.1.11） | `rua serve` 起 station；所有动作都走 CLI：`state`、`preview-pose`、`move-pose`、`move-joints`、`gripper`、`camera snapshot`；另有 `enable`/`disable`（示教时让手臂松力）、`lease status`、`stop` | CLI 用 mm/度（`--position-mm`、`--jaw-yaw-degrees`），Python SDK（`StationClient`、`lease.arm()`）用米/弧度 |
| Gemini（`google-genai`） | 一次调用定位所有物体，另做订单→任务计划 | `gemini-3.8-flash`，thinking 关闭，3–5 s，像素误差 1–6 px |
| LiveKit | station 发布 `wrist` 视频轨，队友的手机发布 `overview` 俯视轨（都是 1280x720）；液位读数走 data packet | 只订阅的 token：`can_subscribe=True, can_publish=False` |
| MuJoCo | 赛前搭的仿真吧台场景；赛后用来回放真机日志，对比仿真与真机 | 真机比仿真平均偏 7–9 mm |
| cloudflared + HUD | 点单页面经 quick tunnel 暴露成公网 URL，并生成二维码；HUD 显示相机画面、STOP 按钮和液位 | 每次重启 URL 都会变，二维码要现生成 |

**RUA 的使用约定**：同一时刻只有一个客户端能持有运动租约（lease）。Viewer 的手动模式要先释放，脚本才能接管；`stop` 不需要租约。每个动作先 `preview-pose`（只算 IK，不动），再 `move-pose`，并且带上 `--expected-revision`。真机日志里一行典型的命令：

```text
$ hebbian-rua move-pose arm --position-mm 322.9,-134.8,118.1 --approach 0.8859,-0.4205,-0.1961 \
    --jaw-yaw-degrees 111.90 --speed-degrees-per-second 4 --expected-revision arm=0
  -> putback0 completed measured [323.1, -133.5, 115.9]
```

注意最后一列：指令 z 是 118.1，编码器实测 115.9。这种"下垂"贯穿了整天。`CommandResult` 里我们只关心三件事：`completed`、`stopped_short`、`was_limited`。移动时出现 `stopped_short` 就中止；夹爪闭合时则反过来，`stopped_short` 正是**成功信号**，说明夹爪碰到了东西（代码 D、E）。

**Gemini 的使用方式**：一次调用、一个 prompt，返回所有物体的 `[y, x]` 点，坐标归一化到 0–1000；强制输出 JSON，thinking 预算设为 0，超时在客户端执行，失败重试一次（代码 A）。选型数据：`gemini-3.8-flash` 基准 2.7 s，线上 3.2–5.4 s；同条件下 `gemini-4-neon` 开默认 thinking 要 14–23 s，一次没设超时的调用等了 77 s；更小的模型（3.5-flash 系列）会"幻觉"出场景里没有的物体。

## 3. 架构

```mermaid
flowchart LR
  OV[俯视手机相机<br/>LiveKit] --> G[Gemini 3.8 flash<br/>点检测 y,x 0-1000]
  WR[腕部相机<br/>LiveKit] --> GATE
  G --> T[坐标变换<br/>PnP 相机模型 + 已知高度平面]
  T --> REL[相对修正<br/>delta = 现在 - 参考帧<br/>+ 物体 bias + 人工修正<br/>粉盘质心交叉校验]
  TP[人手示教位姿] --> PLAN
  REL -->|cap 20/30/60 mm| PLAN[挂耳包 / 倒杯流程]
  PLAN --> PV[preview-pose]
  PV --> MV[move-pose / gripper<br/>hebbian-rua CLI]
  MV --> GATE{安全闸门}
  GATE -->|stopped_short + opening| MV
  GATE -->|abort / 保持夹紧| STOP[原地停, 等人]
  MV --> ARM[SO-101]
```

安全闸门汇总：

- 闭合必须 `stopped_short`，且开度落在物体对应的区间：杯 ≥0.018；挂耳包 ≥0.013，低于 0.020 判为"夹错东西"；
- 搬运中开度下降 >0.008 判为打滑；
- OPEN_GUARD：夹着杯子时，只允许在放回点 15 mm 内打开夹爪；
- Gemini 修正超过上限，或两次调用结果不一致，直接**中止**，不回退到旧位置。

## 4. 关键技术点

### 4.1 示教 vs 纯视觉：相机一动，标定全废

上午我们走的是纯视觉路线：用 HSV 颜色贴纸 + 单应性矩阵（7 点网格标定，误差 ≤1.5 mm）+ 视差模型。14:15 左右，俯视手机被挪动了，所有单应性随之失效。离截止不到 3 小时，我们写了一个示教脚本：`disable` 让手臂松力，队友手扶着把夹爪摆到理想位置，脚本只读记录关节角和编码器位姿。15:36–16:01 一共录了 4 个关键位姿，例如 `bag_grasp (317.5, 139.2, 44.7)`、`cup_on_plate (251.4, -14.8, 198.8)`。

结论：**比赛现场，人手示教是最快、最可靠的 ground truth**。之后的视觉工作，都改成在示教位姿上"做修正"。

### 4.2 Gemini 坐标：从 50 mm 误差到可用

这一节是整个项目最有价值的部分，按时间顺序：

1. **2D 单应性（相机移动后）**：Gemini 指出的把手位置换算到机器人坐标，比实际示教的抓取点偏 25 mm（A10）、36 mm（A11），最大约 50 mm。从俯视图看，偏差有固定方向：约 15 mm 偏向底座，20–30 mm 偏左。
2. **3D PnP 相机模型**（代码 B）：拿录像里 26 帧"Gemini 找到的夹爪尖像素 ↔ 编码器实测位姿"做 RANSAC PnP。焦距固定在 1000 px，16/26 个内点，重投影误差 15.7 px，换算到桌面约 15–24 mm。好处是有了高度，可以按物体所在高度求射线与平面的交点，从而处理视差。

   ![仅用 Gemini 点反解出的相机位姿（3D 视图）](/posts/2026-hebbian-hackathon/world3d_pnp.png)

3. **按物体拟合 bias**（留一场景交叉验证）：杯口（`cup_opening`）的常量偏置为 (+20.1, -4.0) mm，LOO 误差 6.0 mm；把手和挂耳包的样本只有 2–3 个，置信度低。
4. **人工修正**：B11 时队友看出 Gemini 的挂耳包目标沿接近方向"远了约 1 cm"。我们把 `user_adjust (-9.1, -4.2)` 写进 bias 配置，最终位移为 (-16.5, -0.5)，B11 成功入杯。
5. **相对参考系**（代码 C）：这是最终方案。透明杯在"已验证场景"里存一张参考帧，Gemini 点位为 (545.3, 384.1) px；之后每次只算"现在 − 参考"的世界坐标差。同一相机、同一 prompt、同一高度下，常量偏置会相消。差值小于 4 mm 视为"没动"（这就是我们的视觉死区）。同时用粉盘 HSV 质心的位移交叉校验，两者相差 >10 mm 时以粉盘为准。例如 18:08 那次挪杯：Gemini 测得 (+34.6, +7.4)，粉盘测得 (+38.5, +5.1)。

![左：参考帧，右：杯子移动后；红 × / 蓝 + 为两种检测，下方为叠加](/posts/2026-hebbian-hackathon/clear_cup_relative.jpg)

几次真机修正的实测值：

| 运行 | 对象 | Gemini 修正 | 结果 |
|---|---|---|---|
| B11 | 挂耳包 | 原始 (-7.35, +3.75) + 人工 (-9.1, -4.2) → (-16.5, -0.5) | BAG_DROPPED，闭合开度 0.0862 |
| B12 | 挂耳包 | (-17.0, +1.7)，模长 17.1 mm | BAG_DROPPED，0.0769 |
| A23 | 黑杯把手 | 模长 6.7 mm → right -6.6, deeper -0.5 | 倒 119.5°，放回 |
| B15 | 挂耳包 + 透明杯 | 包 (-117.9, -29.6)，杯 (52.7, 49.6) | BAG_DROPPED，0.0527 |
| A26 | 把手 + 透明杯 | 把手 5.4 mm，杯 (54.0, 48.4) | 倒 119.5°，"返回成功"（见 4.8） |

结论：**Gemini 擅长"认出是哪个"，不擅长"给出毫米级绝对坐标"。只要做相对测量，同源的系统误差就会自己相消。**

### 4.3 相对视觉伺服：试了，没成

我们的视觉伺服模块设计成闭环，只看"目标与夹爪的相对位移"：每步 10 mm，总共最多 30 mm，容差 3 mm。合成数据上 11 个单测全过，真机 dry-run 却是这样：

```text
it0 ax75: move  err [-22.33, 83.97] |e| 86.88 ... gemini 22.58s
it0 ax75: reject gripper point 69 mm from the encoder (> 25.0): Gemini mislocated the tip ... gemini 19.97s
it0 ax75: reject gripper not detected ... gemini 26.5s
```

失败原因有三：手臂下探时挡住目标，只能用无遮挡时的"stale"缓存帧；Gemini 把夹爪尖定位错了 69 mm；每轮迭代 12–26 s。结论：**低成本俯视相机加慢速 VLM，撑不起闭环伺服**，它更适合在抓取前做一次"开环修正"。

### 4.4 抓没抓住：闸门要检查对的东西

- **A9**：闭合返回 `kind reached`、开度 0.0114，也就是夹空了，脚本却照样抬起并转了 30°，靠人喊停。之后改成严格闸门（代码 E）：必须 `stopped_short` 且开度 ≥0.018（挂耳包 ≥0.013）。
- **A21**：闭合 `stopped_short 0.0392`，腕部相机测到的抬升位移只有 1.4 px，看起来"抓住了"，实际抓低了 4 mm，杯子根本没被抬起来。由此加了"可疑抓取"闸门：开度 >0.035 时不倒，送回去放下。
- **A22**：腕部相机的绿色把手检测在抬升后跳了 343 px，大概率跳到了盒子上的绿线。闸门因此误判，想原地松手，被 OPEN_GUARD 拒绝：`REFUSED gripper open 0.5 ... not at the put-back spot`。杯子一直夹着，没掉。之后绿色检测降为只记日志，由 Gemini 来判断。
- **OPEN_GUARD 是队友定的硬规则**：一旦夹住杯子，只有回到放回点（xy 15 mm 内、z 低于抓取高度 +10 mm）才允许张开。

![G2 抓握测试：俯视相机看到的抓前 / 闭合 / 抬起](/posts/2026-hebbian-hackathon/g2_grip_compare.jpg)

### 4.5 动作平滑：少即是多

每一步都要启动一次 CLI 进程，再加 preview、state，路点一多动作就一顿一顿的。实测动作数：挂耳包从 B5 的 24 次降到 B11 的 12 次（B15 为 13 次）；倒杯从 A16 的 42 次降到 A26 的 22 次。第一版平滑太激进（杯子一度只剩 17 步），结果 A21 抓低了。最终原则是：**转运、搬运、倒都用一次连续大动作；只在接触附近保留 2–5 mm 的细步**（先一步到距离目标约 20 mm 处，再 ≤3 个细步）。

### 4.6 真机 vs 仿真

我们写了一个回放脚本：解析真机日志，把同样的指令在 MuJoCo 里重放。自写 IK 与 station 的 `preview-pose` 对比，关节差中位数 0.15°：

| 运行 | 平均偏差 | 最大 | 真机 z 下垂（均值） | 最差阶段 |
|---|---|---|---|---|
| A18 | 7.84 mm | 16.32 | -7.6 mm | approach |
| A21 | 7.07 mm | 15.07 | -7.87 mm | grasp（-12.1） |
| B10 | 9.25 mm | 14.92 | -10.33 mm | transfer |
| B11 | 7.21 mm | 14.68 | -8.23 mm | carry |

![A18：指令 / 仿真 / 真机 xyz 对比，z 图橙色区为下垂 >4 mm](/posts/2026-hebbian-hackathon/a18_sim_vs_real.png)

真机耗时是仿真的 1.23–1.43 倍。误差从哪来？除了重力下垂，station 的运动 profile 认为每个关节进入 0.05 rad（约 2.9°）以内、并保持 0.15 s 就算"到位"。在约 30 cm 的力臂上，这个容差在工具端最多能折成十几毫米，所以"completed"不等于"到了指令位置"。

我们的对策是：每次动作后读编码器实测位姿，再带误差重新下指令；加 sag 前馈（挂耳包 14 mm）；z 永远以向下的动作收尾，靠近物体时不往下压。另外有些指令根本到不了：B6/B7 在下探时 `StoppedShort`，停在离目标 19.8/20.7 mm 处；A13 最后一步放回被 IK 拒绝（"jaw_yaw_degrees 112 is not reachable"），脚本保持夹紧并中止，没有盲目松手。

### 4.7 可达性：固定姿态 ≠ 真实工作空间

- 挂耳包远点 (346.7, 163.5) 用 tilt 25.7°、yaw 129.5° 的固定接近姿态时，`preview-pose` 全部失败（误差 28–32 mm）；**tilt 改成 30° 就够得着**。限制来自我们写死的姿态，不是手臂本身。
- 架子被转了约 -73° 后，jaw yaw 要从 129.5° 改成 56.5°，tilt 改成 20°（B15）。这个角度目前还是从俯视图上手量的。
- 5 自由度意味着接近方向必须沿底座转轴径向。目标一平移，就得重新瞄准方向；这也是 A26 倒偏的根源（见 4.8 和代码 G）。

### 4.8 真机失败模式与修复

- **B14：抓到了透明杯沿。** Gemini 给出的挂耳包位移 88.2 mm，超过 30 mm 上限，被 SKIP。脚本于是**静默回退**到旧的固定位移 (-16.5, -0.5)，可架子早就挪走了。闭合开度 0.0157（正常抓包是 0.077–0.086），但当时闸门只检查 ≥0.013，于是继续"投放"，运行结果仍记成 `BAG_DROPPED`。修复：永远不回退到旧位置；只有 60 s 内的预检结果才能作为后备；开度 <0.020 判为夹错物体；检测前先把手臂停回 home，避免遮挡。

![B14：Gemini 的挂耳包点（红）与旧位置（蓝）。右上角人物已打码](/posts/2026-hebbian-hackathon/b14_detections.jpg)
![B14 腕部相机：夹住的其实是透明杯沿](/posts/2026-hebbian-hackathon/b14_wrist_wrong_object.jpg)

- **A26：糖倒短了 5–6 cm，黑杯放回时倾倒。** 脚本同样报告 `POURED_AND_RETURNED`。原因是：把验证过的倒杯位姿平移过去、再径向重新瞄准，相当于让手里的杯子绕工具点转了约 10°，杯口因此偏了约 10 mm。修复：让透明杯在夹爪坐标系里保持固定（代码 G），并按实测落点加补偿（前 +40、左 +20 mm）；前 30° 慢转，6°/s（代码 F）；放回后沿接近方向后撤 +5 mm，拍腕部快照；再用俯视相机检查杯子是否立着。

![A26：倒前 / 倒后，糖落在透明杯右侧外面](/posts/2026-hebbian-hackathon/a26_sugar_short.jpg)

## 5. 结果表

| 运行 | 时间 | 方式 | 脚本结果 | 实际 / 关键数字 |
|---|---|---|---|---|
| B1 | 15:57 | 示教 | 入杯（人确认松手） | 闭合 0.0712 |
| A9 | 16:10 | 示教 | ABORT | 夹空 0.0114 仍开始倒，人工叫停 |
| A10 | 16:13 | 示教 | POURED_AND_RETURNED | 0.0356，roll +119.6° |
| A13 | — | 示教 | ABORT | 放回最后一步 IK 不可达，保持夹紧 |
| B5 + A16 | 16:32–16:41 | 示教 | 成功 | **提交视频**；A16 0.0249，roll 29.7/59.7/89.5/119.6° |
| B11 | 17:37 | Gemini 绝对 + 人工修正 | BAG_DROPPED | 0.0862，12 个动作 |
| A21 | 17:40 | 示教（平滑过度） | 可疑抓取，未倒 | 抓低 4 mm |
| A22 | 17:57 | 示教 | ABORT（OPEN_GUARD 拒绝） | 绿色检测跳 343 px |
| B12 + A23 | 17:55–18:01 | Gemini | 成功 | 修正 17.1 / 6.7 mm |
| B13 + A24b | ~18:22 | Gemini 全链 | 成功 | B13 Gemini 超时，用了预检后备 |
| B14 | 18:28 | Gemini（回退） | BAG_DROPPED | **实际夹到杯沿**，0.0157 |
| B15 + A26 | 18:46–18:49 | Gemini，道具已移动/旋转 | 成功 | 架子 -73°；A26 糖撒出 5–6 cm，杯倒 |

## 6. 经验

1. **测相对，别测绝对。** 同一相机、同一 prompt、同一高度下的差值，会把 Gemini 约 20 mm 的系统偏差消掉。
2. **永远不要静默回退到过期位姿。** B14 就是死在一个"合理的默认值"上。检测失败就中止，并告诉人原因。
3. **人的修正就是标注数据。** "偏左 1 cm"这样的话写进 `user_adjust`、记进自标定日志，下一次就自动生效了。
4. **闸门要检查对的东西。** "夹爪停住了"不等于"夹住了目标"，"绿色像素动了"也不等于"杯子被抬起了"。B14 和 A26 的脚本都报告成功，物理世界却失败了。
5. **相信编码器，不要相信指令。** 平均下垂 8–10 mm，每一步都"指令 → 读实测 → 再指令"。
6. **VLM 适合做一次开环修正，不适合做闭环伺服。** 3–5 s 的延迟加上遮挡，伺服就失效了。
7. **thinking 预算和超时是第一项配置。** 同一个任务可以是 3 s，也可以是 77 s。
8. **动作平滑与精度要分区处理。** 远处大步走，接触处细步走。
9. **先确认是谁限制了可达性。** 先用 `preview-pose` 扫一遍，很多时候是你写死的姿态，而不是手臂本身。
10. **最危险的动作要有硬规则。** OPEN_GUARD 在 A22 救了一个杯子。

## 7. 下一步

- 从俯视图自动测量架子的旋转角，不再手量 yaw；
- 投放后用 Gemini 检查"包在杯里吗"，放回后检查"杯子立着吗"，把物理结果写进运行结果；
- 用积累的人工修正样本重拟合 bias 和相机模型，让焦距也参与拟合；
- 把侧面相机的液位估计接进倒杯闭环（现在只在 HUD 上显示）；
- 用 `StationClient` 常驻连接替代每一步起一个 CLI 进程，进一步改善卡顿。

## 8. 关键代码摘录

以下代码从我们的内部仓库简化而来：去掉了日志、dry-run 和参数解析，保留核心逻辑。依赖只有 `google-genai`、`numpy`、`opencv-python` 和 `hebbian-rua` 命令行。坐标单位：位置用 mm，角度用度，机器人基座坐标系 +X 向前、+Y 向左、+Z 向上。API key 从环境变量 `GEMINI_API_KEY` 读取。CLI 的 JSON 字段名以我们用的 0.1.11 版本为准。

### A. Gemini 点检测：一次调用、JSON 输出、客户端超时

一次调用返回所有物体的像素点。线上实测 3.0–12.6 s（大多 3–6 s），1–6 px；一次调用超时后重试即可，B13 时还靠预检结果兜了底。

```python
import json, os, time
from concurrent.futures import ThreadPoolExecutor
import cv2
from google import genai
from google.genai import types

client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
POOL = ThreadPoolExecutor(max_workers=2)

def locate(frame_bgr, objects: dict, model="gemini-3.8-flash", max_width=640, timeout_s=6.0, retries=1):
    """objects: {label: 描述}。返回 {label: (u, v, conf)}，单位是原图像素；失败返回 {}。"""
    h, w = frame_bgr.shape[:2]
    s = min(1.0, max_width / w)                       # 等比缩小后上传，省带宽和延迟
    small = cv2.resize(frame_bgr, (int(w * s), int(h * s)))
    jpg = cv2.imencode(".jpg", small, [cv2.IMWRITE_JPEG_QUALITY, 85])[1].tobytes()
    lines = "\n".join(f'- "{k}": {v}' for k, v in objects.items())
    prompt = ("Locate these objects in the image (top-down-ish table view with a robot arm):\n" + lines + "\n"
              'Answer ONLY with a JSON list: [{"label": "<label>", "point": [y, x], "confidence": <0..1>}], '
              "one entry per label, y and x normalised to 0-1000. Omit a label if it is not visible.")
    cfg = types.GenerateContentConfig(
        temperature=0.2,
        response_mime_type="application/json",
        thinking_config=types.ThinkingConfig(thinking_budget=0),          # 关掉 thinking：14-23 s -> 3-5 s
        http_options=types.HttpOptions(timeout=int(max(10.0, timeout_s + 5) * 1000)),  # API 不接受 <10 s
    )
    contents = [types.Part.from_bytes(data=jpg, mime_type="image/jpeg"), prompt]
    for _ in range(retries + 1):
        t0 = time.time()
        try:  # 真正的超时在客户端：超时后那个请求在后台自己结束
            r = POOL.submit(client.models.generate_content, model=model,
                            contents=contents, config=cfg).result(timeout=timeout_s)
            out = {}
            for d in json.loads(r.text or "[]"):
                y, x = d["point"]
                if d["label"] in objects and d["label"] not in out and 0 <= y <= 1000 and 0 <= x <= 1000:
                    out[d["label"]] = (x / 1000 * w, y / 1000 * h, float(d.get("confidence", 1.0)))
            if out:
                print(f"gemini {time.time() - t0:.1f}s")
                return out
        except Exception as e:  # 超时 / HTTP 错误 / JSON 坏掉：重试一次
            print("gemini failed:", type(e).__name__, e)
    return {}

# 用法：pts = locate(frame, {"cup_opening": "opening of the clear plastic cup on the pink plate",
#                             "pink_plate": "centre of the pink plate"})
```

### B. 像素 → 世界：PnP 相机模型 + 已知高度平面

用"夹爪尖像素 ↔ 编码器实测位姿"做 PnP，再让像素射线与物体所在高度的水平面求交。我们的数据：26 个点、16 个内点，焦距固定 1000 px，重投影 15.7 px，桌面误差 15–24 mm（所以后面要做相对测量）。

```python
import numpy as np
import cv2

def fit_camera(world_mm, pixels, image_size=(1280, 720), f=1000.0):
    """world_mm: Nx3 编码器实测的夹爪尖位置；pixels: Nx2 Gemini 在同一时刻给出的夹爪尖像素。"""
    W = np.asarray(world_mm, np.float64); P = np.asarray(pixels, np.float64)
    K = np.array([[f, 0, image_size[0] / 2], [0, f, image_size[1] / 2], [0, 0, 1]], np.float64)
    ok, rvec, tvec, inl = cv2.solvePnPRansac(W, P, K, None, flags=cv2.SOLVEPNP_SQPNP,
                                             reprojectionError=20.0, iterationsCount=500)
    if not ok:
        raise RuntimeError("PnP failed")
    idx = inl[:, 0]
    rvec, tvec = cv2.solvePnPRefineLM(W[idx], P[idx], K, None, rvec, tvec)
    R = cv2.Rodrigues(rvec)[0]
    err = np.linalg.norm(cv2.projectPoints(W[idx], rvec, tvec, K, None)[0].reshape(-1, 2) - P[idx], axis=1)
    print(f"inliers {len(idx)}/{len(W)}, reproj rms {np.sqrt((err ** 2).mean()):.1f}px, "
          f"camera at {(-R.T @ tvec).ravel().round(1)} mm")
    return K, R, tvec.ravel()

def pixel_to_world(u, v, K, R, t, z_plane):
    """像素射线与水平面 z = z_plane（mm）的交点。高度不同的物体要用各自的 z：这就是视差修正。"""
    cam = -R.T @ t                                    # 相机光心（基座坐标系）
    d = R.T @ (np.linalg.inv(K) @ np.array([u, v, 1.0]))
    if abs(d[2]) < 1e-9:
        raise ValueError("ray parallel to plane")
    return cam + (z_plane - cam[2]) / d[2] * d

# 我们用的高度平面：挂耳包 z50，把手 z110，杯口 z80，粉盘 z20
```

### C. 相对位移：参考帧、粉盘交叉校验、上限与中止

这是最终能用的方法。透明杯：两次 Gemini 调用的散布须 ≤15 px，|delta| <4 mm 视为没动，与粉盘差 >10 mm 时以粉盘为准，>60 mm 中止。挂耳包：绝不回退到旧位置，只接受 60 s 内的预检结果。

```python
import math, time
import numpy as np

class Abort(RuntimeError):
    pass

def clear_cup_shift(calls_px, ref_px, plate_now_px, plate_ref_px, to_world,
                    center_xy, proven_center_xy, spread_max_px=15, inplace_mm=4.0,
                    plate_tol_mm=10.0, cap_mm=60.0):
    """calls_px: 同一帧上两次 Gemini 杯口点；to_world(px, z) -> (x, y)。返回要叠加到示教位姿上的 (dx, dy)。"""
    w = lambda px, z: np.asarray(to_world(px, z)[:2], float)
    plate = None
    if plate_now_px is not None and plate_ref_px is not None:
        plate = w(plate_now_px, 20) - w(plate_ref_px, 20)          # 粉盘 HSV 质心的位移
    if not calls_px:
        raise Abort("clear cup not located: not picking")
    spread = max(math.dist(a, b) for a in calls_px for b in calls_px)
    if spread > spread_max_px:                                     # 两次调用不一致
        if plate is None:
            raise Abort(f"Gemini calls disagree ({spread:.0f}px)")
        delta = plate                                              # 退到粉盘，而不是旧位置
    else:
        px = np.mean(calls_px, axis=0)
        delta = w(px, 80) - w(ref_px, 80)                          # 同相机/prompt/高度：常量偏差相消
        if plate is not None and np.linalg.norm(delta - plate) > plate_tol_mm:
            delta = plate                                          # 粉盘更可信（比如 Gemini 指到了量杯）
    if np.linalg.norm(delta) < inplace_mm:
        delta = np.zeros(2)                                        # 死区：没动
    if np.linalg.norm(delta) > cap_mm:
        raise Abort(f"clear cup moved {np.linalg.norm(delta):.0f} mm > {cap_mm}: reset props")
    return np.asarray(center_xy) - np.asarray(proven_center_xy) + delta

def bag_shift(gemini_shift, preflight, cap_mm=30.0, max_age_s=60.0):
    """B14 的教训：检测失败时绝不回退到旧的固定位置。"""
    if gemini_shift is not None and math.hypot(*gemini_shift) <= cap_mm:
        return gemini_shift
    if preflight and time.time() - preflight["t"] < max_age_s:     # 同一轮、手臂停好时测的
        return preflight["shift"]
    raise Abort("Gemini failed / beyond cap and no fresh pre-flight: not picking at the old spot")
```

### D. 最小 hebbian-rua 封装：预览 → 移动 → 检查 CommandResult

所有动作都是 `subprocess` 调 CLI，输出 JSON。这样简单，但每步都要起一个进程，这正是卡顿的来源之一（4.5）。

```python
import json, subprocess

def rua(*args, timeout=120):
    p = subprocess.run(["hebbian-rua", *args], capture_output=True, text=True, timeout=timeout)
    try:
        d = json.loads((p.stdout or p.stderr or "{}").strip())
    except json.JSONDecodeError:
        d = {"error": (p.stdout + p.stderr)[:400]}
    d["_exit"] = p.returncode
    return d

def fmt(v, nd=1):
    return ",".join(f"{x:.{nd}f}" for x in v)

def state():
    return rua("state")["arms"][0]          # tool.position_mm、measured_joints_degrees、gripper_opening

def move_pose(pos_mm, approach, yaw_deg, speed_dps, rev="arm=0"):
    pose = ["--position-mm", fmt(pos_mm), "--approach", fmt(approach, 4), "--jaw-yaw-degrees", f"{yaw_deg:.2f}"]
    pv = rua("preview-pose", "arm", *pose)                         # 只算 IK，不动
    if pv["_exit"] != 0:
        raise Abort(f"preview failed: {pv.get('error', pv)}")
    d = rua("move-pose", "arm", *pose, "--speed-degrees-per-second", f"{speed_dps:g}", "--expected-revision", rev)
    c = d.get("completion") or {}
    got = (d.get("achieved") or {}).get("position_mm")
    if c.get("was_limited"):
        print("was_limited:", c)                                   # 只记录
    if c.get("outcome") != "completed" or got is None:
        raise Abort(f"move-pose not completed: {d.get('error') or c}")
    if c.get("stopped_short"):
        raise Abort(f"unexpected stopped_short: {c}")              # 移动中撞到东西 -> 停
    print(f"cmd {fmt(pos_mm)} -> measured {fmt(got)}")             # 例：z 118.1 -> 115.9
    return got

def move_joints(joints_deg, speed_dps, rev="arm=0"):
    d = rua("move-joints", "arm", "--joints-degrees", fmt(joints_deg, 2),
            "--speed-degrees-per-second", f"{speed_dps:g}", "--expected-revision", rev)
    if (d.get("completion") or {}).get("outcome") != "completed":
        raise Abort(f"move-joints not completed: {d}")

def stop():
    rua("stop", "arm")                                             # 不需要租约
```

### E. 抓取闸门 + OPEN_GUARD

闭合时 `stopped_short` 是成功信号，再用开度区分"夹住了、夹空了、夹错了"。我们的实测值：空夹 0.0114，杯把手 0.021–0.044，挂耳包 0.053–0.086，B14 夹到杯沿是 0.0157。

```python
import math

CUP_MIN, BAG_MIN, BAG_WRONG_BELOW, SLIP_DROP = 0.018, 0.013, 0.020, 0.008

def close_and_check(obj):
    d = rua("gripper", "arm", "0", "--expected-revision", "arm=0")
    kind = (d.get("completion") or d).get("kind")                 # "stopped_short" = 夹爪被物体挡住
    o = state()["gripper_opening"]
    if kind != "stopped_short":
        rua("gripper", "arm", "0.5", "--expected-revision", "arm=0")
        raise Abort(f"empty close ({kind}, opening {o:.4f}): opened, back out")   # A9 本该在这里停
    if obj == "cup" and o < CUP_MIN:
        raise Abort(f"weak grip {o:.4f} < {CUP_MIN}")
    if obj == "bag" and o < BAG_WRONG_BELOW:
        raise Abort(f"wrong object? {o:.4f} < {BAG_WRONG_BELOW} (bag 0.077-0.086)")  # B14
    return o

def slipped(o_close, o_now):
    return o_close - o_now > SLIP_DROP or o_now < CUP_MIN

class OpenGuard:
    """硬规则：夹着杯子时，只在放回点附近允许张开夹爪。"""
    def __init__(self):
        self.held, self.xy, self.zmax = False, None, None

    def on_grasp(self, measured_xyz):
        self.held, self.xy, self.zmax = True, measured_xyz[:2], measured_xyz[2] + 10.0

    def gripper(self, opening):
        if opening > 0.05 and self.held:
            p = state()["tool"]["position_mm"]
            if not (math.dist(p[:2], self.xy) <= 15.0 and p[2] < self.zmax):
                raise Abort(f"REFUSED gripper open {opening} at {p}: not at the put-back spot")  # A22
        rua("gripper", "arm", f"{opening:g}", "--expected-revision", "arm=0")
        if opening > 0.05:
            self.held = False
```

### F. 倒：先慢转 30°，再转到 120°，边转边查打滑

倒杯只转 wrist_roll（第 5 个关节，+ 为向左）。A16 的实测转角为 29.7/59.7/89.5/119.6°；A26 之后改成前 30° 以 6°/s 慢转。

```python
import math

def pour(J0, ccw=120.0, slow_first=30.0, slow_dps=6.0, dps=12.0, min_open=0.018, max_drop=0.012):
    """J0：倒杯位姿下的 5 个关节角（度）。转到 ccw，停一下，再原路转回。"""
    o_ref = state()["gripper_opening"]
    targets = [math.copysign(slow_first, ccw), ccw] if abs(ccw) > slow_first else [ccw]
    done = 0
    for k, dk in enumerate(targets):
        J = list(J0); J[4] = J0[4] + dk
        move_joints(J, slow_dps if k == 0 and len(targets) > 1 else dps)
        st = state(); o = st["gripper_opening"]
        print(f"roll target {dk:+.0f}, measured {st['measured_joints_degrees'][4] - J0[4]:+.1f}, opening {o:.4f}")
        done = k + 1
        if o < min_open or o_ref - o > max_drop:                   # 绝对阈值（相对阈值太严）
            print("slip during the pour -> rotating back")
            break
    for kk in range(done - 2, -2, -1):                             # 原路转回到 0
        J = list(J0); J[4] = J0[4] + (targets[kk] if kk >= 0 else 0.0)
        move_joints(J, dps)
```

### G. 倒杯目标：让透明杯在夹爪坐标系里保持不动

5 自由度臂的接近方向必须沿底座转轴径向，底座转轴在 (38.8, 0) mm。透明杯挪了以后，不能简单平移倒杯位姿：要解一个小的不动点问题，让透明杯相对夹爪"前 f、左 l"保持不变。A26 之后还叠加了实测补偿（前 +40、左 +20 mm）。

```python
import math

PAN = (38.8, 0.0)   # 底座转轴（mm）

def radial_frame(p, pan=PAN):
    ux, uy = p[0] - pan[0], p[1] - pan[1]; n = math.hypot(ux, uy)
    ux, uy = ux / n, uy / n
    return (ux, uy), (-uy, ux)          # 前（离开转轴）、左

def follow_target(p0, c0, c1, iters=8):
    """p0：验证过的倒杯位姿；c0/c1：透明杯旧/新中心。返回新的倒杯位姿。"""
    (ux, uy), (lx, ly) = radial_frame(p0)
    dx, dy = c0[0] - p0[0], c0[1] - p0[1]
    f, l = dx * ux + dy * uy, dx * lx + dy * ly       # 透明杯在夹爪系里的位置
    p = [p0[0] + c1[0] - c0[0], p0[1] + c1[1] - c0[1]]
    for _ in range(iters):                            # p = c1 - f*u(p) - l*left(p)
        (ux, uy), (lx, ly) = radial_frame(p)
        p = [c1[0] - f * ux - l * lx, c1[1] - f * uy - l * ly]
    return p + list(p0[2:])

def pour_adjust(p, fwd, left):
    (ux, uy), (lx, ly) = radial_frame(p)
    return [p[0] + fwd * ux + left * lx, p[1] + fwd * uy + left * ly] + list(p[2:])

# A26：杯子移动 (54.0, 48.4) mm -> pour = pour_adjust(follow_target(p0, c0, c1), 40, 20)
```
