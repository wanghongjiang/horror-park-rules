# 雾林公园：二十条守则 | Mistwood Park: Twenty Rules

> 一款基于 Three.js 构建的第一人称 3D 规则怪谈心理恐怖生存游戏，内置程序化纹理、Web Audio API 实时音效、移动端多点触控与自动通关示范模式。  
> A first-person 3D rule-based psychological horror survival game built with Three.js, featuring procedural textures, real-time Web Audio synthesis, mobile multi-touch controls, and an auto-play Demo Mode.

---

## 1. 游戏目标 | Objective

**中文：**  
你被困在午夜的雾林公园中。你需要在保持理智（Sanity）的前提下探索 **10 大地标**，收集发光线索以解锁全部 **20 条夜间守则** 并自行甄别真伪；同时集齐 **3 件关键信物**，触发全园断电终局，识破真假北门并成功逃离。

**English:**  
Trapped inside Mistwood Park at midnight, you must explore **10 landmarks** while preserving your Sanity. Collect glowing clues to unlock all **20 Night Rules** and deduce which ones are trustworthy or forged. Gather **3 key tokens** to trigger the park-wide blackout finale, identify the true North Gate, and escape.

### 关键信物 | Key Tokens
| 中文名称 | English Name | 作用 / Purpose |
| :--- | :--- | :--- |
| 铜制游园徽章 | Brass Park Badge | 激活北门逃生协议的信物之一 / One of the tokens needed to unlock the exit finale |
| 褪色值班钥匙 | Faded Duty Key | 激活北门逃生协议的信物之一 / One of the tokens needed to unlock the exit finale |
| 干枯白蔷薇 | Dried White Rose | 激活北门逃生协议的信物之一 / One of the tokens needed to unlock the exit finale |

---

## 2. 操作说明 | Controls

### 桌面端 | Desktop
- **W / A / S / D 或方向键 / Arrow Keys**：移动 | Move
- **鼠标移动 / Mouse Move**：转动视角 | Look around
- **Shift**：冲刺（注意静默区）| Sprint (avoid in quiet zones)
- **C / Ctrl**：蹲下潜行 | Crouch
- **F**：开关手电筒 | Toggle Flashlight
- **B**：闭眼（长按或切换，用于应对红灯凝视）| Close Eyes
- **E**：调查线索 / 拾取信物 | Interact / Inspect
- **R / Tab**：打开《公园守则手册》| Open Rulebook

### 移动端 | Mobile (Multi-Touch)
- **左下角虚拟摇杆 / Left Virtual Joystick**：移动（支持独立多点触控）| Move (independent pointer tracking)
- **右侧空白区域划屏 / Right Screen Swipe**：转动视角 | Look around
- **右侧战术按键 / Right Action Buttons**：调查、手电、闭眼、蹲下、冲刺、守则手册 | Interact, Flashlight, Eyes, Crouch, Sprint, Rulebook
- **提示**：顶部 HUD 支持手动切换触控按键显隐。| Tip: You can toggle touch controls visibility from the top HUD.

---

## 3. 规则手册与推理系统 | Rulebook & Deduction

**中文：**  
- 20 条守则统一采用《夜间管护与游览守则》格式，**不设剧透式字迹提示**，需要结合各地标线索进行交叉推理。
- 在守则手册中，你可以按状态筛选规则，并为每条守则手动切换标记：`[待验证]`、`[可信]`、`[陷阱/伪造]`。

**English:**  
- All 20 rules are written in a uniform official park notice format with **no visual spoilers**. You must cross-reference clues across landmarks to verify them.
- Inside the Rulebook, you can filter entries and manually tag each rule as `[Pending]`, `[Trusted]`, or `[Forged]`.

---

## 4. 十大公园地标 | 10 Park Landmarks

1. **南门 / South Gate** — 初始出生点与基础告示牌 | Starting point and initial notice board
2. **中央枯萎广场 / Withered Central Plaza** — 连接各区域的主枢纽 | Main hub connecting all paths
3. **沉雾人工湖与断桥 / Misty Lake & Broken Bridge** — 注意湖面俯仰角倒影判定 | Watch your camera pitch to avoid gazing at reflections
4. **废弃八角凉亭 / Abandoned Octagonal Gazebo** — 异常广播时的安全避难所 | Safe shelter during anomalous broadcasts
5. **荒废游乐场 / Derelict Playground** — 秋千静默区，禁止冲刺 | Quiet zone near the swings; do not sprint
6. **老旧公厕 / Old Restroom** — 镜面直射与 10 秒停留敲门惩罚 | Avoid shining light at mirrors or lingering over 10 seconds
7. **保安亭 / Security Booth** — 巡逻线索与蓝灯/绿灯记录 | Patrol logs and lantern clues
8. **迷雾雕塑园 / Foggy Sculpture Garden** — 需背对逼近，直视超过 3 秒会扣理智 | Keep your back turned when moving past; staring >3s drains Sanity
9. **废弃花房 / Abandoned Greenhouse** — 噬光黑雾与黑花丛危险区 | Light-absorbing dark fog and hazardous black flowerbeds
10. **北门逃生出口 / North Gate Exit** — 终局真蓝门与假红门博弈 | Final escape featuring a real blue gate vs. fake red gate

---

## 5. 特殊事件与应对 | Special Events & Countermeasures

| 特殊事件 / Event | 应对方式（中） | Countermeasure (EN) |
| :--- | :--- | :--- |
| **红灯凝视 / Red Light Gaze** | 立即**关闭手电筒并闭眼**，直至红光消退 | **Turn off flashlight and close eyes** immediately until the red light fades |
| **午夜异常广播 / Midnight Broadcast** | 迅速前往**废弃八角凉亭**躲避 | Head quickly to the **Abandoned Octagonal Gazebo** for shelter |
| **巡逻实体 / Patrol Entities** | 区分**蓝灯友善值班员**与**绿灯异常保安**；遇绿灯需关灯蹲伏绕行 | Distinguish the **Blue-lantern Guard (safe)** from the **Green-lantern Anomaly (hostile)**; turn off light and crouch past green |
| **全园断电终局 / Blackout Finale** | 集齐 3 件信物后触发；识破**假红门**，冲向**真蓝灯北门** | Triggered after collecting all 3 tokens; ignore the **fake red gate** and run through the **true blue-lit North Gate** |

---

## 6. 示范模式（自动通关）| Demo Mode (Auto-Play)

**中文：**  
- 可在**开始界面**点击【示范模式（自动通关）】，或在游戏中点击顶栏【示范: 关/开】随时启动。
- AI 会基于路点图自动寻路、收集信物与线索、自动阅读并标记规则真伪，并严格执行所有怪谈规避动作。
- 支持 **`1x / 2x` 倍速观看**，也可随时点击【立即接管】切换回手动操作。

**English:**  
- Launch from the **Title Screen** or toggle **Demo Mode** anytime via the top HUD button.
- The built-in AI uses waypoint pathfinding to collect all tokens and clues, auto-tags rules, and follows every survival rule automatically.
- Supports **`1x / 2x` playback speed** and instant manual takeover at any moment.

---

## 7. 多结局 | Multiple Endings

- **仓皇逃离 / Narrow Escape**：成功从真北门逃出，但仍有部分真相未被揭开。| Escaped through the true North Gate with some secrets still unsolved.
- **破雾窥真 / Truth Beyond the Mist**：集齐信物、完成关键规则甄别并成功逃生。| Uncovered the truth behind the rules and escaped safely.
- **迷失公园 / Lost in the Park**：理智耗尽或误入假门，永远留在雾林之中。| Sanity depleted or entered the false gate, trapped in the fog forever.