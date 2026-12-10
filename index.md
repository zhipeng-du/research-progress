---
layout: fr3-report
title: FR3 桌面重物拖动研究汇报
---

<header class="report-hero" id="top">
  <div>
    <p class="hero-meta">组会研究汇报 · 2026 年 12 月 10 日更新</p>
    <h1><span>FR3 桌面</span><span>重物拖动</span></h1>
    <p class="hero-subtitle">用一台七关节机械臂和一只双指夹爪，把桌上的方块从起点拖到目标。汇报从仿真搭建和绕障讲起，逐步介绍重物通行、动态避让和真机准备。</p>
  </div>
  <figure class="hero-scene">
    <img src="assets/fr3-report/source/fr3-tabletop-scene.png" width="1280" height="720" alt="MuJoCo 中的 FR3 机械臂、木桌、多种桌面障碍及待拖动的长方体">
    <figcaption>MuJoCo 仿真场景。FR3 安装在木桌侧面，夹持物体在桌面上完成拖动。</figcaption>
  </figure>
</header>

<div class="headline-results" aria-label="任务尺度">
  <div><strong>0.1 kg</strong><span>用轻载建立绕障基线</span></div>
  <div><strong>3 kg</strong><span>用重物检验稳定拖动</span></div>
  <div><strong>90 mm</strong><span>门前转向后通过窄门</span></div>
</div>

<nav class="report-nav" aria-label="汇报目录">
  <a href="#question">认识任务</a>
  <a href="#system">汇报路线</a>
  <a href="#baseline">基础绕行</a>
  <a href="#configuration">关节规划</a>
  <a href="#static">重物过门</a>
  <a href="#dynamic">移动避障</a>
  <a href="#boundaries">能力边界</a>
  <a href="#papers">方法与论文</a>
  <a href="#roadmap">目前进度</a>
  <a href="#evidence">实验来源</a>
</nav>

<h2 id="question">先认识任务</h2>

**FR3** 是 Franka Research 3，一台有七个关节的机械臂。它末端装着一只像两根手指一样开合的夹爪。任务是从两侧夹住长方体，由桌面承担主要重量，沿桌面把它拖到目标位置。整段运动维持同一次抓取，中途可以改变长方体的朝向。下文把这个长方体简称为方块。

**MuJoCo** 是这项研究使用的物理仿真器。它根据关节运动计算物体和桌面间的接触与摩擦，可以看到方块是否跟着夹爪走、有没有撞到障碍。封面就是仿真中的实验台。这里首先验证仿真里能做到什么，再把相关能力分项带到实物台架。

<h2 id="system">汇报路线</h2>

先让轻载方块绕过静止障碍，再逐步增加关节运动、重物受力和移动障碍的约束。这样可以区分问题出在路线选择、手臂动作，还是夹持与接触。

<div class="study-route" aria-label="项目研究路线">
  <a href="#baseline"><strong>01 · 基础绕行</strong><span>轻载方块能否绕过桌面上的障碍？</span></a>
  <a href="#configuration"><strong>02 · 关节规划</strong><span>夹爪沿路线前进时，手臂和肘部怎样配合？</span></a>
  <a href="#static"><strong>03 · 重物过门</strong><span>怎样夹稳 3 kg 方块并转向通过窄门？</span></a>
  <a href="#dynamic"><strong>04 · 移动避障</strong><span>有障碍物突然横穿时，什么时候该停、什么时候该退？</span></a>
</div>

<p class="video-links"><strong>仿真视频</strong> <a href="#video-light">轻载十障碍</a> <a href="#video-light-complex">四障碍复杂布局</a> <a href="#video-heavy">3 kg 重物过窄门</a> <a href="#video-retreat">横穿时退让</a> <a href="#video-dwell">堵路时等待</a></p>

<h2 id="baseline">第一步 · 让轻载方块学会绕行</h2>

先把问题限制为 **0.1 kg 方块、障碍物静止、方块朝向固定**。方块在桌面上只做平移，路线可以从桌面俯视图上理解。项目从空桌扩展到多障碍场景，默认演示用杯子、键盘等十个物体排成交错通道。规划器要找到一条能经过通道、并给夹持物体和机械臂留下空间的路线。

这里的 **RRT\*** 和 **BIT\*** 都是从许多候选位置里找路线的方法。RRT* 逐步向空间中长出一棵路线树，BIT* 分批取样，优先检查更有希望的连接。项目保留两种算法作对照，并用相同的几何检查验证候选路线。 [看两种方法的论文对照](#paper-sampling)

默认十障碍轻载演示中，方块绕行约 **0.935 m**，到目标时相差 **2.112 mm**，没有非预期碰撞。旧版四个固定布局做过八对规划计时，BIT* 的首条可行路径耗时中位数为 **3.276 s**，RRT* 为 **5.213 s**。要求两者达到相同路径长度时，部分布局的快慢顺序会改变。

<figure class="report-figure report-video" id="video-light">
  <video controls playsinline preload="none" poster="assets/fr3-report/demos/static-ten-obstacles-cover.jpg" width="640" height="480" aria-label="静态十障碍走廊的轻载拖动回放">
    <source src="assets/fr3-report/demos/static-ten-obstacles.mp4" type="video/mp4">
    <a href="assets/fr3-report/demos/static-ten-obstacles.mp4">下载静态十障碍回放 MP4</a>
  </video>
  <figcaption><strong>视频 1 · 静态十障碍走廊。</strong> 由服务器保存的原始 MuJoCo 录像转换为 MP4。蓝色长方体保持原朝向，依次绕过交错摆放的杯子、键盘等物体，最后停到目标处。载荷为 0.1 kg，整段仿真约 48.8 s，视频以 2 倍速播放。</figcaption>
</figure>

<details>
  <summary>查看十障碍走廊的俯视路线</summary>
  <figure class="report-figure">
    <a href="assets/fr3-report/source/static-ten-obstacles-map.png"><img src="assets/fr3-report/source/static-ten-obstacles-map.png" loading="lazy" alt="十个静止障碍的桌面布局以及实际复跑使用的 BIT* 绕行路线"></a>
    <figcaption>服务器的原始俯视路线图与视频 1 来自同一次仿真。十个障碍中有九个距物体扫过的区域不到 8 cm。</figcaption>
  </figure>
</details>

<figure class="report-figure report-video" id="video-light-complex">
  <video controls playsinline preload="none" poster="assets/fr3-report/demos/light-complex-benchmark-cover.jpg" width="640" height="480" aria-label="FR3 机械臂在四个静止障碍的桌面上绕开挡路的物体，把蓝色方块拖到目标">
    <source src="assets/fr3-report/demos/light-complex-benchmark.mp4" type="video/mp4">
    <a href="assets/fr3-report/demos/light-complex-benchmark.mp4">下载四障碍复杂布局回放 MP4</a>
  </video>
  <figcaption><strong>补充视频 · 四障碍复杂布局。</strong> 桌面上放有钟、玩具椅、手机和键盘。起点与终点之间的直线路径通不过碰撞检查，因此用 RRT* 为 0.1 kg 方块规划约 <strong>0.594 m</strong> 的绕行路线。按归档布局和原参数在 MuJoCo 中复跑，终点误差约 <strong>1.44 mm</strong>，没有非预期碰撞。归档用随机种子 23 选定此布局，视频约 2 倍速。</figcaption>
</figure>

> **这一阶段得到什么。** 在轻载、固定朝向的条件下，建成了从场景配置、路线搜索到物理执行和结果记录的基础平台。接下来要检查，在夹爪沿这条路运动时，机械臂的其他关节能否一路跟上。

<h2 id="configuration">第二步 · 从夹爪路线推算整只手臂怎样走</h2>

同一个夹爪位置和朝向可以由多种关节角组合实现。例如，夹爪都对准桌上的同一点，肘部可以从不同方向绕过去。**构型**就是这一刻各关节角度的组合。已知夹爪目标、反过来求出各关节的角度，这一步叫**逆运动学**，常写作 **IK**。

<figure class="report-figure">
  <a href="assets/fr3-report/source/ik-elbow-choices.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/fr3-report/source/ik-elbow-choices-mobile.png" width="788" height="1267">
      <img src="assets/fr3-report/source/ik-elbow-choices.png" width="1560" height="663" loading="lazy" alt="同一视角下的两张 FR3 仿真图。两种构型都用朝下的夹爪夹住桌面上同一个蓝色长方体，橙色的肘部分别向右和向左展开。">
    </picture>
  </a>
  <figcaption><strong>图 1 · 同一夹爪目标，两种 FR3 构型。</strong> 用项目的七关节模型求出两组逆解，再从同一视角渲染。朝下的夹爪对准同一个蓝色长方体，两组解的夹爪中心相差不到 0.1 mm，朝向相差约 0.006°，橙色肘部的位置却相隔约 64 cm。沿路线选姿态时，需要给整条手臂留出空间。</figcaption>
</figure>

项目把夹爪要经过的地点排成一列，在每个地点准备若干可用的关节姿态，再检查相邻地点的姿态能否连起来。逐点贪心只按当前一步挑选。全路径选择会把后面的衔接一起算进去，以免前面选出的姿态进入死路。这里的**动态规划**是连接各步候选的计算方法，场景里的障碍物仍是静止的。 [看 IKLink 的候选图](#paper-iklink)

### 同一路线，怎样公平比较三种逆解策略？

五组实验复用相同的 BIT* 路线、障碍布局、起始关节角、**9 mm** 路点间距和 **3 kg** 方块。单解法用上一个路点的关节角作为下一次求解的起点。逐点贪心和全路径选择使用同一批候选，因此能直接比较局部选择与整条路径选择的差别。

项目参考 IKLink 的候选采样、相邻路点传播和动态规划。在这批 FR3 对照中，397 个路点各生成 **200 个原始候选**，随后检查关节范围、碰撞和路点之间的插值。IKLink 论文处理需要暂停跟踪并重新选择姿态的段落。本任务要求夹住方块一路拖动，实际执行只保留可以连续连通的关节序列。 [Wang、Sifferman 与 Gleicher，ICRA 2024](https://graphics.cs.wisc.edu/Papers/2024/WSG24/ICRA24_1139_FI.pdf)

| 五个复杂布局使用同一批夹爪路线 | 几何检查通过 | 原接触设置下的物理回放通过 |
| --- | ---: | ---: |
| 每个地点只求一个关节解 | 4/5 | 0/4 |
| 每步从多个候选里就近挑选 | 4/5 | 0/4 |
| 把整条路线的姿态一起选择 | **5/5** | **0/5** |

<figure class="report-figure">
  <a href="assets/fr3-report/source/iklink-server-comparison.png"><img src="assets/fr3-report/source/iklink-server-comparison.png" width="1800" height="1050" loading="lazy" alt="服务器原始 IKLink 对照图，按五个场景展示三种方法的几何与物理回放结果、关节总位移及用时"></a>
  <figcaption><strong>服务器原始对照图。</strong> 左上看哪种方法能把关节姿态连成一条路线，右上看物体拖动回放。七障碍密集场景只有全路径选择通过几何检查。右下用对数刻度展示构型计算用时，便于同时看出单解的低成本和多候选搜索的开销。</figcaption>
</figure>

几个具体结果能说明全路径选择带来的收益和代价。在七障碍难例中，用同一批新候选，逐点贪心走到 **58/65** 个路点，全路径选择连通了 **65/65** 个路点。把候选预算降到每点 21 个时，全路径方法在该例只到 **50/65**。在新版和旧版都通过几何检查的四个布局里，候选生成、筛选、搜索与复核的合计用时中位数约为旧版的 **4.67 倍**。

### 关节轨迹可行，为什么物体还是会碰？

**物理回放**让夹爪沿既定关节轨迹试拖，由仿真器计算接触和摩擦。全路径方法通过几何检查的五组回放中，原接触设置下有四组的方块撞到障碍，另一个七障碍场景走完但离目标 **29.95 mm**。双指仍在接触方块，方块却在夹爪中相对移动了 **21.50–29.64 mm**。这个量叫**夹持滑移**，当时狭窄处的名义间距约 **12 mm**，滑移足以耗尽余量。

| 固定同五条全路径关节轨迹 | 通过历史回放标准 | 最大平面滑移范围 |
| --- | ---: | ---: |
| 原接触设置 | 0/5 | 21.50–29.64 mm |
| 只调整仿真中的切向接触约束 | 5/5 | 4.57–4.80 mm |
| 再调整桌面接触响应参数 | 5/5 | 4.54–4.83 mm |

这三组对照采用同一关节轨迹和控制器，检验仿真接触参数的影响。第二组把切向接触约束参数从 1 调到 10。当时的回放要求桌面接触覆盖率至少 **90%**。给其中一例补上逐步受力记录后，位置控制的最低竖直夹爪力为 **−16.83 N**，桌面支撑最低为 **0 N**。这两项诊断引出了下一阶段的连续贴桌和竖直力控制。 [MuJoCo 接触参数说明](https://mujoco.readthedocs.io/en/3.3.7/XMLreference.html#option-impratio)

<figure class="report-figure">
  <a href="assets/fr3-report/source/fr3-system-architecture.png"><img src="assets/fr3-report/source/fr3-system-architecture.png" width="2000" height="672" loading="lazy" alt="从规划方块路线、选择连续关节姿态和安排各段速度，到拖动时反馈纠偏并检查结果"></a>
  <figcaption><strong>图 2 · 从桌面路线到实际执行。</strong> 左边先确定方块的位置和朝向，中间选取连续的关节姿态。时序分配为每段安排速度和时刻，右边再用位置与受力的测量结果调整动作。</figcaption>
</figure>

<h2 id="static">第三步 · 重物怎样拖稳，怎样转向过门</h2>

### 先做 3 kg 直线拖动，观察桌面和夹爪怎样分担力

把质量增至 **3 kg** 后，先在空桌上直拖 **5 cm**。桌面对方块向上的托力叫**承托力**。夹爪一边横向拖动，一边施加少量向上的力，可以减轻桌面的负担和滑动摩擦。夹爪向下压会让摩擦增大，向上拉得太多又可能使方块离桌。

| 3 kg 直拖 5 cm 的首轮对照 | 向下施力采样占比 | 最小桌面承托力 | 终点误差 | 当轮验收 |
| --- | ---: | ---: | ---: | ---: |
| 固定夹爪高度，默认接触设置 | 55.9% | 5.07 N | 3.35 mm | 未通过 |
| 设定向上拉力为 3 N，默认接触设置 | 15.4% | 0 N | 5.12 mm | 未通过 |
| 设定向上拉力为 5 N，默认接触设置 | 23.1% | 4.80 N | 5.13 mm | 未通过 |
| 3 N 力反馈，调整接触响应、反馈设置和运动用时 | **0%** | **25.68 N** | **4.54 mm** | 通过 |

<details>
  <summary>查看首次重物力控的下压与承托对比图</summary>
  <figure class="report-figure">
    <a href="assets/fr3-report/source/static-force-pilot-comparison.png"><img src="assets/fr3-report/source/static-force-pilot-comparison.png" loading="lazy" alt="3 千克直拖试验四组设置的下压占比和最小桌面承托力对比"></a>
    <figcaption>同一组中，下压占比与最小桌面承托力描述不同的受力问题。只看最低承托或只看终点误差，都可能漏掉异常。</figcaption>
  </figure>
</details>

最后一组的最大三维滑移为 **3.38 mm**。这组同时改变了几个设置，因此支持的结论是已有一套能通过短直线仿真的组合。恢复原接触参数后，竖直下压重新出现，滑移约 **7.25 mm**，说明随后需要继续测接触模型和运动节奏的影响。

### 让方块在门前转身，再从一条路线推广到多种门向

<figure class="report-figure">
  <a href="assets/fr3-report/source/fr3-90mm-gate.png"><img src="assets/fr3-report/source/fr3-90mm-gate.png" width="1280" height="720" loading="lazy" alt="90 mm 窄门对照，左侧为固定朝向，右侧为过门前主动转向"></a>
  <figcaption><strong>图 3 · 为什么必须转向。</strong> 长方体长 120 mm、短边 60 mm。长边横对 90 mm 窄门时过不去。转正后要把夹爪也算进去，整套夹持组件约宽 84 mm，理想居中时离两侧门壁各约 3 mm。</figcaption>
</figure>

早期先按**绕行 → 门前转向 → 通过 → 门后转回**分段设计了一条路线，确认 3 kg 重物在十障碍场景里能通过窄门。随后在同一场景里让规划器自行选路。**净距**是指定部件离障碍物最近时的间隔，下表区分夹爪侧向间距与方块到门壁的距离。

| 同一十障碍窄门场景 | 完成用时 | 禁止接触 | 过门余量 |
| --- | ---: | ---: | --- |
| 手工分段路线 | 112.19 s | 0 | 夹爪最小侧向间距 **3.54 mm**，最大三维滑移 **4.71 mm** |
| 自动选出的早期路线 | 55.04 s | 0 | 方块到物理门壁最小盒间距 **0.135 mm**，低于拟定的 **1 mm** 方块净距目标 |

<figure class="report-figure report-video" id="video-heavy">
  <video controls playsinline preload="none" poster="assets/fr3-report/demos/server-heavy-ten-obstacles-cover.jpg" width="960" height="540" aria-label="3 kg 重物绕过十障碍并转向通过 90 毫米窄门的服务器原始姿态回放">
    <source src="assets/fr3-report/demos/server-heavy-ten-obstacles.mp4" type="video/mp4">
    <a href="assets/fr3-report/demos/server-heavy-ten-obstacles.mp4">下载重物窄门回放 MP4</a>
  </video>
  <figcaption><strong>视频 2 · 3 kg 重物通过复杂十障碍窄门。</strong> 用服务器记录的机械臂关节及方块位姿逐帧渲染，4 倍速。观察门前方块由 0° 转到约 90°，通过门后再转回。对应上表的手工分段路线。场景含八个原有桌面障碍和两块门壁。</figcaption>
</figure>

<details>
  <summary>查看同一次重物过门的服务器原始测量曲线</summary>
  <figure class="report-figure">
    <a href="assets/fr3-report/source/server-staged-gate-traces.png"><img src="assets/fr3-report/source/server-staged-gate-traces.png" loading="lazy" alt="同一次服务器原始分段过门的物体偏航、夹爪竖直力与桌面承托时间曲线"></a>
    <figcaption>阴影是夹持组件与门区纵向范围重叠的时段，约 <strong>51–65 s</strong>。夹爪竖直力低于 0 表示下压。视频展示了路径能走通，这组同步受力数据用来解释后来为什么还要加入竖直力反馈与承托保护。曲线为绘图降采样，性能统计仍按原始采样计算。</figcaption>
  </figure>
</details>

<figure class="report-figure">
  <a href="assets/fr3-report/source/early-gate-replay.png"><img src="assets/fr3-report/source/early-gate-replay.png" width="3200" height="2000" loading="lazy" alt="早期直门受力对照的 Rerun 诊断界面，含机械臂画面和同步的力、滑移与间距曲线"></a>
  <figcaption><strong>图 4 · 怎样从回放发现问题。</strong> 这是早期直门受力对照的诊断界面。左边看机械臂和物体怎么动，右边在同一时间轴上对照夹持滑移、接触力和门壁间距。上段十障碍分段路线的数据来自另一条回放。</figcaption>
</figure>

为了让系统自己决定何时转身，规划状态由桌面坐标 `(x, y)` 扩展到 `(x, y, ψ)`。其中 `ψ` 是方块绕桌面法线旋转的角度，也叫**偏航角**。论文里用 **SE(2)** 指这样的平面位置与朝向。自动规划同时搜索前进位置和转向，并检查物块与夹爪整个轮廓能否通过。

<figure class="report-figure">
  <a href="assets/fr3-report/source/se2-yaw-paths.png"><img src="assets/fr3-report/source/se2-yaw-paths.png" width="2167" height="1050" loading="lazy" alt="直门、60 度斜门和对角门的物体参考路径及偏航曲线"></a>
  <figcaption><strong>图 5 · 不同门向需要不同的转弯动作。</strong> 看方块中心怎么绕行，再对照角度曲线确认在哪一段开始转身、转了多少。路线确定后，再用前一阶段的连续逆解生成手臂动作。</figcaption>
</figure>

### 从能走通改进到滑移、受力和定位都合格

在同一条平滑路线上，我们保留起点扰动，分别测试分段停顿和连续行进。连续行进节省约 **23 s**，十个配对工况的最大滑移却都增加。后续按入门、门内、出门分段限制速度，并加入**力位反馈**。水平方向按物体的估计位置纠偏，竖直方向以 **+5 N** 上提力为目标调节。桌面承托过低时，逐步减小上提力。

| 重物静态阶段 | 主要改动 | 支撑结果 |
| --- | --- | --- |
| 建立经典窄门控制基线 | 入门和出门采用分段速度，加入物体位置反馈及桌面承托保护 | 经典窄门回归 **61/61**。当时最大滑移 **4.761 mm**、最长连续下压 **7.0 ms** |
| 测试参数变化的影响 | 固定控制器，改变桌面和指垫接触、重量、净距及观测误差 | 单因素 **41/53**，组合扰动 **24/40**。组合试验全部到达且无禁止接触，超限集中在滑移与下压占比 |
| 首次在新布局上自动选路 | 自动选平面位置和朝向，再求连续关节姿态 | 首批新布局通过 **9/50**，暴露了夹爪宽度建模、关节摩擦和时序衔接问题 |
| 校正夹爪宽度并改进控制 | 校正手指收拢时的宽度，补偿关节干摩擦并改善分段 | 首批布局复测由 **9/50 到 36/50**。第二批布局首次测试也通过 **36/50** |
| 减少停靠前后的短时下压 | 按摩擦对竖直力的影响调节补偿，加快停靠时竖直力恢复 | 同一个旧难例的最长下压由 **91 ms** 缩至 **5–6 ms**。经典窄门复测中仍有一组下压持续 **11 ms**，超过该批次的 **10 ms** 上限 |

**静态拖动定型方案**让转向起步时的位置纠偏逐渐生效，按摩擦对夹爪竖直力的影响调节补偿，并在停稳后关闭运动摩擦补偿。选定参数后固定整套配置，再抽取一批新布局独立验证。

<figure class="report-figure">
  <a href="assets/fr3-report/source/fix6-gate-control.png"><img src="assets/fr3-report/source/fix6-gate-control.png" width="2192" height="864" loading="lazy" alt="经典窄门的 11 毫秒下压窗口中四组参数的竖直力对比，以及已知难例在四种控制设置下最长连续下压的变化"></a>
  <figcaption><strong>图 6 · 力控调整怎样影响下压。</strong> 左图看经典窄门同一 11 ms 窗口内的竖直力，负值表示向下压。右图看另一个已知难例在几次控制调整后，最长连续下压怎样缩短。</figcaption>
</figure>

### 复查已知场景，再测试没用来调参的新布局

**回归**是重新跑已知场景，确认修改没有破坏原有能力。**盲测**是先固定版本，再去测试一批新布局。一次通过要同时满足到达目标、无碰撞、误差可接受且夹持与承托稳定等条件。下表的细步长复核把仿真计算间隔从每步 1 ms 缩短为 0.5 ms，检查判定是否受模拟时间分辨率影响。

| 验证批次 | 通过情况 | 应如何解读 |
| --- | ---: | --- |
| 经典 90 mm 窄门严格回归 | **61/61** | 无禁止接触，最大三维滑移 **4.678 mm**，最长连续下压 **10.0 ms**，达到该回归的严格上限 |
| 第二批布局的复测 | **36/50 → 50/50** | 这批布局已用于诊断，复测用来看修改是否解决了已知问题 |
| 定型后独立抽取的新布局 | **46/50（92.0%）** | 按 50 组样本估计，95% Wilson 置信区间为 **81.16%–96.85%**，区间下界达到预设的 80% 门槛 |
| 代表工况细步长复核 | **6/6** | 仿真步长由 1 ms 减为 0.5 ms，通过与失败判定一致 |

<figure class="report-figure">
  <a href="assets/fr3-report/source/fix6-v3-breakdown.png"><img src="assets/fr3-report/source/fix6-v3-breakdown.png" width="2016" height="824" loading="lazy" alt="独立新布局的通过情况，斜门 18/18，无门蛇形 12/12，交错窄门 16/20。物体路线、连续关节姿态、运动时序、完整拖动通过数依次为 50、48、48、46"></a>
  <figcaption><strong>图 7 · 新布局盲测通过情况与失效阶段。</strong> 50 组均找到物体路径，48 组得到连续逆解并完成时序规划，最终 46 组通过闭环验收。另 4 组都出现在交错窄门。</figcaption>
</figure>

| 交错窄门未通过工况 | 发生阶段 | 诊断信息 |
| --- | --- | --- |
| 2 组关节姿态接不上 | 连续逆解 | 规划出了方块路线，但找不到能沿整条路线连续衔接的关节姿态，因此未进入拖动试验 |
| 2 组在起步时触发保护 | 起步转向 | 约 4.51 s 时，系统根据预测间距中止了执行。当时两组的方块净距分别约 **53.2 mm、39.4 mm**，均未到门口 |

> **静态结论。** 静态拖动定型方案通过了经典窄门复测，并达到独立新布局的预设验收门槛。剩余失败集中在交错窄门，后续优先检查关节姿态能否接起来，以及起步保护在什么条件下触发。

<h2 id="dynamic">第四步 · 路上出现移动障碍怎么办</h2>

想象方块正被拖向窄门，此时另一个物体从侧面横穿。只要提前慢一点，方块就可以等它过去再进入门口。若障碍物启动较晚、正要经过方块的现有位置，机械臂可能需要先把方块沿刚走过的路拉回一小段。

**沿原路线在线调速**指机械臂在拖动过程中，根据移动障碍的位置重新决定**什么时候经过路线上的哪一点**。它可以低速通过、先停下来等待，或沿原路退回一小段。拖动继续使用静态阶段的路线和力位反馈。 [看路径—速度分解](#paper-path-velocity) · [看后备轨迹验证](#paper-gatekeeper)

图中用 **α** 表示相对原定速度的倍数。**α = 1** 按原速度前进，**α = 0.3** 以原速度的三成前进，**α = 0** 停住，**α < 0** 沿原路线退回。“有界退让”指退回动作受速度和可行范围限制。

### 如何决定继续、停靠或退让

1. **确定静态路线。** 使用静态阶段已验证的方块位置、朝向、连续关节轨迹和分段时序。把沿该轨迹的位置记作 `s`，把未来时刻记作 `t`。拖动时仍按静态定型方案做位置纠偏、竖直力反馈和桌面承托保护。
2. **预测障碍会占据哪些位置。** 使用已经到达的最近观测作恒速预测，每往未来多预测一段，就按运动方向扩大障碍占用范围。对物块、夹爪和连杆分别计算预测间距。规划参数中，夹持组件和臂体的动态障碍裕度分别为 **8 mm**、**15 mm**。仿真结束后按实际状态另行测量最小距离。
3. **在路径与时间网格上选择速度。** 每 **200 ms** 更新一次，在 **8 s** 的预测窗口找可行的前进、低速、等待或回退序列。网格节点同时考虑位置、时刻和速度倍率，边上约束倍率变化。代价兼顾前进进度、间距、速度变化、停起和回退成本。
4. **检查能停在哪儿，再执行下一段。** 用额外的 **2.4 s** 检查制动时及停靠后的预测间距。若原地等会遇到碰撞，可以沿已通过的路线退回一小段，再重新计划。感知延迟和障碍突然变速都可能压缩实际余量。

<figure class="report-figure concept-figure">
  <a href="assets/fr3-report/source/path-time-explainer.png"><img src="assets/fr3-report/source/path-time-explainer.png" loading="lazy" alt="路径与时间的示意图。原速轨迹穿过障碍占用区，调整后可以先退让、停靠，再恢复前进。"></a>
  <figcaption>为什么提前减速或退让有效。时间向右，沿参考路线前进时曲线向上。阴影是障碍占用的路段和时刻，水平段表示停靠，下降段表示沿原路线退回。示意图用于读懂方法，逐次仿真曲线见图 8。</figcaption>
</figure>

### 每类场景检验什么？

| 场景 | 机械臂要应对的变化 | 主要观察 |
| --- | --- | --- |
| 横穿路线 | 障碍提前横穿，或在方块接近门前、门后时才启动 | 提前发现时能否低速通过，启动太晚时能否退到安全位置 |
| 短暂堵路 | 障碍移入门口或出口，短暂停留后再离开 | 能否在原地等到障碍离开，再平稳恢复 |
| 突然加速或折返 | 障碍加速穿越或转向二次横穿，偏离恒速预测 | 预测偏差如何影响净距、停车次数和退让 |

主对照的 10 组动态工况来自这三类。原通道持续堵塞时的换路，以及高位障碍靠近肘部时的整臂避让，列在下一步计划中。

### 同一批动态工况的四组对照

四种策略从“照原计划拖动”到“预测后还可以退回”，逐项增加避让手段。这样的对照也称**消融**，用来判断哪些动作能力起作用。每种策略都运行同一批 **10 组移动障碍工况和 1 组静态对照**。下表只统计移动障碍工况，主仿真步长为 **1 ms**，障碍物观测延迟设为 **0 ms**。

| 策略 | 通过组数 | 碰撞组数 | 夹持组件最小动态净距 |
| --- | ---: | ---: | ---: |
| 按原计划拖动 | 0/10 | 10 | −0.136 mm |
| 检测到障碍后停车 | 0/10 | 10 | −0.120 mm |
| 提前规划，只前进或等待 | 5/10 | 4 | −0.131 mm |
| **在线调速，可停靠或退让** | **10/10** | **0** | **+4.603 mm** |

四组静态对照均通过。完整策略在动态主对照中的最大三维夹持滑移为 **3.447 mm**，与静态对照在所报告的精度下相同。三组细步长复核均保持通过。通过要求包含到达终点、碰撞检查及原有几何、接触和力控验收项。

<figure class="report-figure">
  <a href="assets/fr3-report/source/d2-ablation-traces.png"><img src="assets/fr3-report/source/d2-ablation-traces.png" width="2125" height="1393" loading="lazy" alt="四种避让策略的原始对照曲线，展示横穿时低速通过、晚启动横穿时退让，以及短暂堵路和折返时的方块运动"></a>
  <figcaption><strong>图 8 · 四个代表工况。</strong> 灰线按原计划拖动，红线检测到障碍后停车，橙线提前规划前进或等待，蓝线在线调速，可停靠或退让。上排展示后三种的速度倍率，负值表示往回拖。下排画方块位置，水平段表示停下来等待。</figcaption>
</figure>

- **提前发现横穿障碍。** 只前进或等待的策略中途停顿一次，用时 **46.92 s**。可退让的调速策略连续低速前行 **4.645 s**，没有停顿或退让，用时 **46.39 s**。
- **障碍在方块接近出口时才横穿。** 此时原地停车会留在障碍即将扫过的范围内。可退让的调速策略沿原路退回 **3.273 s**，恢复前行后用 **48.64 s** 完成。五组晚启动横穿或短暂堵路的工况里，只前进或等待的策略有四组碰撞、一组被保护中止。可退让的调速策略五组全过。

<figure class="report-figure report-video" id="video-retreat">
  <video controls playsinline preload="none" poster="assets/fr3-report/demos/d2-late-crossing-cover.jpg" width="964" height="460" aria-label="晚启动横穿障碍，按原计划拖动发生碰撞与在线调速主动退让的并排回放">
    <source src="assets/fr3-report/demos/d2-late-crossing.mp4" type="video/mp4">
    <a href="assets/fr3-report/demos/d2-late-crossing.mp4">下载晚启动横穿回放 MP4</a>
  </video>
  <figcaption><strong>视频 3 · 晚启动横穿。</strong> 左侧按原计划拖动，碰撞时定格。右侧在线调速，速度倍率先变为负值，障碍离开后恢复为正。由 MuJoCo 复跑片段转换为 MP4，2 倍速。</figcaption>
</figure>

<figure class="report-figure report-video" id="video-dwell">
  <video controls playsinline preload="none" poster="assets/fr3-report/demos/d2-dwell-cover.jpg" width="1124" height="520" aria-label="移动障碍在门后短暂停留，按原计划拖动与等待后再拖动的并排回放">
    <source src="assets/fr3-report/demos/d2-dwell.mp4" type="video/mp4">
    <a href="assets/fr3-report/demos/d2-dwell.mp4">下载门后短暂堵路回放 MP4</a>
  </video>
  <figcaption><strong>视频 4 · 障碍在门后短暂停留。</strong> 右侧先停在与障碍保持间距的位置，等障碍离开后再拖动。片段来自该工况的 MuJoCo 复跑，2 倍速。</figcaption>
</figure>

<h2 id="boundaries">时延、扰动与能力边界</h2>

上面的对照默认系统立即得到障碍物的观测。实际相机出图、跟踪和通信都要时间。这里先用可控的仿真延迟和偏差，检查结果在什么条件下改变。下表中的**观测延迟**是系统看到障碍信息时，它已经过了多久。**规划耗时**是收到信息后，计算下一次动作所花的时间。

<figure class="report-figure">
  <a href="assets/fr3-report/source/d2-robustness.png"><img src="assets/fr3-report/source/d2-robustness.png" width="2176" height="824" loading="lazy" alt="不同观测延迟下的在线调速通过率和最小净距，以及力与位置测量误差下六个代表工况的最小净距"></a>
  <figcaption><strong>图 9 · 延迟扫描和联合扰动。</strong> 左图对照通过率与最小净距。右图显示不同测试组合的碰撞余量，综合验收还包括终点误差和接触指标。</figcaption>
</figure>

| 补充实验 | 观测结果 | 对下一步的影响 |
| --- | --- | --- |
| 障碍物观测延迟 | **0 和 50 ms 各 6/6，无碰撞**。**100 和 150 ms 各 5/6**，两档都在同一个门后晚启动横穿工况中碰撞，最小净距约 **−0.130 mm** | 先复现晚启动高速横穿，检查观测更新和重规划超时时的停车与退让余量 |
| 已知未来轨迹与只用当前观测预测 | 两者均 **6/6**、无碰撞。改用只基于当前观测的恒速预测后，最小净距由 **11.080 降至 4.603 mm**，平均完成时间由 **48.50 增至 48.83 s** | 预测误差主要压缩了净距，并使部分工况需要停靠或退让 |
| 随机种子、力偏置与跟踪偏差 | **24 次均无碰撞，12/24 完整通过**。另 12 次的唯一超限项为终点误差，实测约 **2.108–2.203 mm** | 多种扰动联合注入，后续应分开测量力估计偏差和物体跟踪偏差 |
| 规划耗时 | 计划每 **200 ms** 重算一次。在各工况的规划耗时中，第 95 百分位最高约 **164.46 ms**，单次最长约 **214.05 ms** | 台架上需要验证重规划超时如何处理，并记录实际感知到控制的端到端延迟 |

### 速度要变多快，才能避让同时减少下压？

机械臂快速加减速时，某些关节姿态下夹爪容易产生额外的向下力，因此速度不能随意跳变。**调速限幅**规定速度倍率每秒最多能变多少。固定方案全程用 **2.2 s⁻¹**。自适应方案在 **1.6–3.0 s⁻¹** 范围内改变上限，容易把水平运动传到竖直受力的路段减慢变化，受影响小的路段允许更快调速。

<figure class="report-figure">
  <a href="assets/fr3-report/source/d2-adaptive-slew.png"><img src="assets/fr3-report/source/d2-adaptive-slew.png" width="1700" height="951" loading="lazy" alt="路径各阶段的竖直方向耦合灵敏度与固定、自适应速度倍率变化上限"></a>
  <figcaption><strong>图 10 · 各路段速度变化限制。</strong> 上图表示不同路段的加减速对竖直力影响有多大，下图对照按路段调整的限制和固定限制。过门和离开门区时，允许更快地改变速度倍率。</figcaption>
</figure>

零延迟的 **10 组配对试验**中，两个版本均通过且无碰撞。自适应版本将最小净距从 **4.603 提升至 5.338 mm**，最大下压占比由 **0.1240% 降至 0.1019%**。两种策略在 **100 和 150 ms** 两档各仍有一组碰撞。当前收益主要体现在低延迟条件下的净距与下压指标。

<h2 id="papers">方法与参考论文</h2>

<nav class="paper-nav" aria-label="论文导读">
  <a href="#paper-sampling">RRT* 与 BIT*</a>
  <a href="#paper-iklink">IKLink</a>
  <a href="#paper-path-velocity">路径—速度分解</a>
  <a href="#paper-gatekeeper">gatekeeper</a>
</nav>

<article class="paper-slide" id="paper-sampling" aria-labelledby="paper-sampling-title">
  <header>
    <h3 id="paper-sampling-title">RRT* 与 BIT* 怎样找到绕障路线</h3>
  </header>
  <div class="paper-slide-body">
    <figure class="paper-visual">
      <a href="assets/fr3-report/source/paper-sampling.png"><img src="assets/fr3-report/source/paper-sampling.png" width="1650" height="930" loading="lazy" alt="同一个起点、目标和障碍下，左图的 RRT* 加入新节点并替换旧连接，右图的 BIT* 在一批候选边里优先检查估计代价较小的边。"></a>
      <figcaption>在同一个绕障问题中，左图的蓝色路线利用一个新样本缩短了已有路径。右图的绿色箭头表示在这批样本中优先检查的连接。</figcaption>
    </figure>
    <div class="paper-notes">
      <section>
        <h4>论文方法</h4>
        <p><strong>RRT*</strong> 逐个加入新样本，在附近寻找总代价较小的可行连接。如果附近旧节点经新节点到达更省，就替换旧连接。</p>
        <p><strong>BIT*</strong> 将一批样本组成候选连接图。它用到达该边和继续到终点的代价估计安排检查次序，优先验证有希望改善当前路线的边。</p>
      </section>
      <section>
        <h4>与本项目的关系</h4>
        <p>轻载试验使用相同布局和碰撞检查比较两者。旧布局的 8 组配对里，BIT* 首条经验证路径的耗时降幅中位数为 <strong>33.68%</strong>，路径长度增幅中位数为 <strong>5.35%</strong>。重物过门时，BIT* 同时搜索方块的位置和朝向，决定在哪里转身。</p>
        <p class="paper-experiment"><a href="#baseline">看轻载绕障对照</a> · <a href="#static">看重物转向过门</a></p>
      </section>
    </div>
  </div>
  <footer class="paper-sources">
    <p>Karaman 与 Frazzoli · IJRR 2011 · <a href="https://arxiv.org/abs/1105.1186">Sampling-based Algorithms for Optimal Motion Planning</a></p>
    <p>Gammell、Srinivasa 与 Barfoot · ICRA 2015 · <a href="https://arxiv.org/abs/1405.5848">Batch Informed Trees (BIT*): Sampling-based Optimal Planning via the Heuristically Guided Search of Implicit Random Geometric Graphs</a></p>
  </footer>
</article>

<article class="paper-slide" id="paper-iklink" aria-labelledby="paper-iklink-title">
  <header>
    <h3 id="paper-iklink-title">IKLink 用候选逆解图连接整条关节轨迹</h3>
    <p>IKLink: End-Effector Trajectory Tracking with Minimal Reconfigurations</p>
  </header>
  <div class="paper-slide-body">
    <figure class="paper-visual">
      <a href="assets/fr3-report/source/paper-iklink.png"><img src="assets/fr3-report/source/paper-iklink.png" width="1650" height="930" loading="lazy" alt="上方是固定的四个夹爪路点，下方每列是该点的关节姿态候选。绿色路径连续连到最后一列，灰色上支在第三列后遇到断点。"></a>
      <figcaption>上排是夹爪要经过的路点，下排每列是同一个路点可用的关节姿态。此例中，上方分支走到第三列后接不上，绿色分支能一路连到终点。</figcaption>
    </figure>
    <div class="paper-notes">
      <section>
        <h4>论文方法</h4>
        <p>用上一点的解作为起点求下一点的逆解，合并相近的关节姿态，再用随机初值补出不同候选。动态规划在这张分层图里选择整条关节轨迹，优先减少<strong>重构</strong>次数。一次重构就是临时离开参考轨迹，换一组关节姿态后再回来继续跟踪。</p>
      </section>
      <section>
        <h4>与本项目的关系</h4>
        <p>FR3 借用候选生成和全路径搜索，对相邻逆解之间的运动检查关节速度、夹爪偏差和碰撞。实际拖动全程保持同一次抓取，因此选出的关节序列必须连续。五个复杂场景中，全路径方法的几何检查通过 <strong>5/5</strong>，随后另做接触回放检查方块滑移。</p>
        <p class="paper-experiment"><a href="#configuration">看单解、贪心与全路径对照</a></p>
      </section>
    </div>
  </div>
  <footer class="paper-sources">
    <p>Wang、Sifferman 与 Gleicher · ICRA 2024 · <a href="https://graphics.cs.wisc.edu/Papers/2024/WSG24/ICRA24_1139_FI.pdf">IKLink 原文</a></p>
  </footer>
</article>

<article class="paper-slide" id="paper-path-velocity" aria-labelledby="paper-path-velocity-title">
  <header>
    <h3 id="paper-path-velocity-title">路径—速度分解先定路线，再定通过时刻</h3>
    <p>Toward Efficient Trajectory Planning: The Path-Velocity Decomposition</p>
  </header>
  <div class="paper-slide-body">
    <figure class="paper-visual">
      <a href="assets/fr3-report/source/paper-path-velocity.png"><img src="assets/fr3-report/source/paper-path-velocity.png" width="1650" height="930" loading="lazy" alt="左图是绕过静止障碍的同一条路线，右图横轴是时间、纵轴是路径进度。原速虚线穿过橙色占用区，调整后先等待，再从占用区右侧经过。"></a>
      <figcaption>橙色区域同时表示某一段路和障碍占据它的那段时间。绿色曲线的水平段表示停在原处，等横穿障碍离开后再前进。</figcaption>
    </figure>
    <div class="paper-notes">
      <section>
        <h4>论文方法</h4>
        <p>先绕开静止障碍，得到一条几何路线，再决定沿着路线前进的速度。给定路线后，移动障碍的影响可以画成<strong>路段与时刻的组合</strong>。速度规划让机器人在障碍经过之前或之后通过该路段。</p>
      </section>
      <section>
        <h4>与本项目的关系</h4>
        <p>在线调速复用静态阶段得到的方块位置、朝向和关节序列。每 <strong>200 ms</strong> 按最新可用的障碍观测重新计算速度，可以提前低速通过、等待，或沿已走过的路线退回一小段。</p>
        <p class="paper-experiment"><a href="#dynamic">看沿原路线在线调速的实验</a></p>
      </section>
    </div>
  </div>
  <footer class="paper-sources">
    <p>Kant 与 Zucker · IJRR 1986 · <a href="https://journals.sagepub.com/doi/10.1177/027836498600500304">路径—速度分解原文</a></p>
  </footer>
</article>

<article class="paper-slide" id="paper-gatekeeper" aria-labelledby="paper-gatekeeper-title">
  <header>
    <h3 id="paper-gatekeeper-title">gatekeeper 让候选计划先通过后备轨迹验证</h3>
    <p>gatekeeper: Online Safety Verification and Control for Nonlinear Systems in Dynamic Environments</p>
  </header>
  <div class="paper-slide-body">
    <figure class="paper-visual">
      <a href="assets/fr3-report/source/paper-gatekeeper.png"><img src="assets/fr3-report/source/paper-gatekeeper.png" width="1650" height="930" loading="lazy" alt="论文的 gatekeeper 流程。把跟踪段与后备段拼起来，检查窗口内约束和末端的后备安全集合。通过就提交新轨迹，否则保留先前已验证的轨迹。"></a>
      <figcaption>论文要求候选轨迹既能安全走完整个验证窗口，也能到达后备控制可以继续维持安全的状态。</figcaption>
    </figure>
    <div class="paper-notes">
      <section>
        <h4>论文方法</h4>
        <p>把拟执行的参考轨迹跟踪段和后备控制拼起来，用系统模型向前推演。通过检查才提交。若无法找到合格的候选，就继续执行上一条已验证的轨迹。</p>
      </section>
      <section>
        <h4>与本项目的关系</h4>
        <p>项目的在线调速借用「先确认能停，再执行」的思路。在 <strong>8 s</strong> 主规划窗口末端接一段 <strong>2.4 s</strong> 的检查窗口，核对减速过程中和停车后的预测净距。原地无法保持时，可尝试沿参考路线退让。结论适用于这一有限预测窗口和仿真工况。</p>
        <p class="paper-experiment"><a href="#video-dwell">看停靠后恢复</a> · <a href="#video-retreat">看沿原路退让</a></p>
      </section>
    </div>
  </div>
  <footer class="paper-sources">
    <p>Agrawal、Chen 与 Panagou · IEEE T-RO 2024 · <a href="https://arxiv.org/abs/2211.14361">gatekeeper 原文</a></p>
  </footer>
</article>

<h2 id="roadmap">目前进度与下一步</h2>

| 研究环节 | 已做到哪里 |
| --- | --- |
| 基础仿真与绕行 | 轻载方块完成十障碍绕行，留下可复现的场景、路线和执行记录 |
| 关节运动 | 建立沿全路线选择连续关节姿态的方法，定位了几何通过后方块仍可能在夹爪内滑动的问题 |
| 重物与静止窄门 | 在 3 kg 重物上完成自动转向、位置纠偏和竖直力反馈。固定版本通过 **61/61** 组经典回归，新布局通过 **46/50** |
| 移动障碍 | 沿既定路线的完整避让策略通过 **10/10** 组主对照，已测出晚启动横穿在较高观测延迟下的失败 |
| 台架准备 | 完成仿真轨迹导出、配置校验、模拟监控和 **12 类离线故障注入** |

### 接下来要补齐的能力

| 工作 | 下一步要回答的问题 | 计划验收 |
| --- | --- | --- |
| 交错窄门修复 | 逆解候选为何断开，起步净距预测为何触发中止？ | 先复现四组诊断样例，再冻结配置并抽取新布局独立复测 |
| 通道持续堵塞时换路 | 原通道持续封堵时，能否从已验证的候选路线中切换并继续拖动？ | 比较仅等待和在线换路，记录完成率、切换耗时、滑移和支撑。候选调度可参考带动力学约束的安全时间区间规划。 [SIPP 论文](https://arxiv.org/abs/2302.00776) |
| 调整肘部姿态避障 | 当肘部或前臂受阻时，能否调整关节姿态，同时让夹爪沿原路线拖动？ | 设置接近肘部或前臂的高位障碍，检查整臂净距、夹爪轨迹和竖直力 |
| 真机静态台架 | 实际桌面摩擦、力估计、承托观测和停车响应是否满足假设？ | 先做负载预算、夹爪与相机标定，再从空桌轻载、宽通道过渡到窄门 |

本页的拖动、过门、滑移和碰撞结果均来自仿真。实物台架计划从空桌轻载开始，逐步检查力估计、桌面支撑监测和停车响应。

### 本次组会希望确定

1. 下一阶段的仿真资源优先用于交错窄门修复，还是主通道封堵时的在线换路？
2. 晚启动横穿工况的后续验收，是否将观测延迟、单次规划超时和最小净距作为独立指标？
3. 真机第一轮轻载试验中，承托检测、夹持滑移和停车响应分别采用什么通过门槛？

<h2 id="evidence">实验与图表来源</h2>

<details>
  <summary>早期轻载、连续关节规划与重物诊断</summary>
  <p>视频 1 及对应俯视图来自服务器的轻载基线归档。四障碍补充视频用归档布局复跑，并与服务器原始指标核对路线长度和终点误差。图 1 来自项目的 FR3 仿真模型，两组关节角由项目的逆运动学求解器计算。IKLink 的对照图来自服务器的五布局实验。视频 2 与同步测量图使用同一服务器分段过门记录，含 56,096 个仿真采样。图 4 是早期直门受力试验的同步回放。</p>
</details>

<details>
  <summary>静态拖动定型方案与新布局盲测</summary>
  <p>静态统计来自对服务器实验归档的复核，包括经典窄门回归、新布局盲测、失败诊断和细步长复测。静态拖动定型方案通过了 121 项程序单元测试。服务器和本地分别对约 1.24 亿个关节采样重新评分，核对摩擦补偿等控制约束。图 6 和图 7 展示下压诊断与盲测结果。</p>
</details>

<details>
  <summary>移动障碍下的调速对照、观测误差与速度限制试验</summary>
  <p>图 8 至图 10 和表中数据来自四组策略对照、观测延迟与联合扰动测试，以及固定和自适应限幅的配对试验。扰动试验的失败原因按每次仿真的评分记录统计。视频 3 和视频 4 是对应场景的 MuJoCo 复跑片段。</p>
</details>

<p class="back-top"><a href="#top">返回汇报首页 ↑</a></p>
