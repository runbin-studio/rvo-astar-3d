# A* + RVO2-3D 避障寻路 Demo (rvo-astar-3d)

四个角落的彩色球体随机生成角色，每个角色随机选择一个对角球体作为目标。

- **A\*** 在红色障碍物周围规划网格路径
- **RVO2-3D (ORCA)** 处理角色之间以及角色与障碍物之间的局部避让，基于[官方 RVO2-3D C++ 库](https://gamma.cs.unc.edu/RVO2/)的精确 JS 移植
- 点击拖拽障碍物即可移动，路径实时重新计算

## 运行

直接用浏览器打开 `examples/animated/SpawnAndArriveAStar.html`，或用任意 HTTP 服务器托管项目根目录。

## 来源

本项目基于 [erosmarcon/three-steer](https://github.com/erosmarcon/three-steer) 改造而来，在原有 ThreeSteer.js 框架的基础上集成了 A\* 寻路与 RVO2-3D 避障。感谢原作者的优秀工作。

## 文件结构

```
rvo-astar-3d/
├── libs/                         three.min.js, dat.gui.min.js, stats.min.js
├── js/
│   ├── ThreeSteer.js             Entity/SteeringEntity 封装（继承自 THREE.Group）
│   └── threejs/
│       ├── controls/OrbitControls.js
│       └── sea3d/                SEA3D 模型加载器 + LZMA 解码器
├── examples/
│   ├── css/                      gui.css, main.css
│   └── animated/
│       ├── SpawnAndArriveAStar.html   ← 演示页面
│       └── models/               3 个角色模型 + 4 个动画片段 (.tjs.sea)
└── README.md
```

## 工作原理

**RVO2-3D 模拟** 以 60 Hz 运行（`timeStep = 1/60`）。每步：

1. 为每个 agent 计算指向下一个 A\* 路点的期望速度
2. `doStep()` — ORCA 线性规划将所有碰撞约束解析为新的速度
3. Agent 位置 += 速度 × timeStep
4. 3D 实体位置直接同步（无需插值）

**A\* 寻路** 在 10000×10000 的世界中使用 100×100 的均匀网格。静态障碍物（红色方块）按 agent 半径膨胀后标记为不可通行。路径通过视线射线步进进行简化。

**GUI**（dat.GUI）可调节：最大速度、到达阈值、生成间隔、agent 半径、RVO 参数（感知距离、最大邻居数、时间范围）、障碍物数量和大小，以及调试可视化开关。