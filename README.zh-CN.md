<p align="center">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" height="66" alt="梅努斯大学"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.fzu.edu.cn/xxgk/xbxx.htm"><img src="./figures/fuzhou-university.png" height="66" alt="福州大学"></a>
</p>

<h1 align="center">The Last Shift · 最后一班岗</h1>

<p align="center"><strong>以冷战地堡为背景的第一人称密室逃脱游戏</strong></p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>

<p align="center">
  CS423FZ · 虚拟环境设计 · <strong>MMWD1</strong> · 2026–27 学年第一学期<br>
  Yichen He, Xingyou Fang, Xuanning Huang
</p>

## 项目简介

一座冷战地堡即将封存，你是最后一名值班人员。跟随广播指引恢复供电，完成最后一次巡检。探索上下两层，串联线索，找到离开地堡的路线。

**[游戏演示视频](./TheLastShift%20Demo.mp4)** · MP4 · 3 分 40 秒

## Blender 场景

可编辑场景包含大厅、控制室、楼梯、二楼走廊和值班室，保留了原始材质、灯光、相机和道具。

**[Blender 源文件](./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend)** · [项目素材与渲染图](./FinalProject_Blender/)

![地堡各房间与道具的 Blender 渲染拼图](./figures/scene-renders-collage.png)

## Unreal Engine 工程

可玩版本加入了手电筒、物品栏、房间谜题和 VR 双手交互。使用 Unreal Engine 5.4 打开工程并加载 `MainMap`。

**[UE 工程文件](./FinalProject_UE/TheLabMystery.uproject)** · [工程目录](./FinalProject_UE/)

### 键鼠操作

| 按键 | 操作 |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | 移动 |
| 鼠标 | 转动视角 |
| <kbd>E</kbd> | 与准星指向的物体交互 |
| <kbd>1</kbd> / <kbd>2</kbd> | 切换物品栏槽位 |

### VR 操作 · Meta Quest Touch

| 按键 | 操作 |
| --- | --- |
| 左摇杆 | 移动 |
| 右摇杆 | 转向 |
| 左或右扳机 | 用对应的手交互 |
| 左或右握把键 | 放下对应手持有的物品 |
| 左手 <kbd>X</kbd> / 右手 <kbd>A</kbd> | 使用对应手持有的工具 |
