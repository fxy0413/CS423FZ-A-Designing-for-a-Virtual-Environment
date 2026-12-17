<p align="right">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" width="104" alt="梅努斯大学"></a>
</p>

<p align="center">
  <img src="./figures/readme-title.svg" width="510" alt="Escape Room: The Last Shift">
</p>

<div>
  <img src="./figures/header-divider.svg" width="100%" height="16" alt="">
</div>

<p align="center">Yichen He, Xingyou Fang, Xuanning Huang</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a> &nbsp;·&nbsp; <strong>简体中文</strong> &nbsp;·&nbsp; <a href="./README.pt-BR.md"><strong>Português (Brasil)</strong></a>
</p>

## Demo 视频

> 一座冷战地堡即将封存，你是最后一名值班人员。跟随广播恢复供电，完成巡检，沿着线索找到出口。

https://github.com/user-attachments/assets/dda2970c-43cb-4e46-8faa-94ead1f8253f

## Blender

<pre><a href="./FinalProject_Blender/">FinalProject_Blender/</a>
├── <a href="./FinalProject_Blender/Blender/">Blender/</a>
│   └── <a href="./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend">ColdWar_EscapeRoom.blend</a>
└── <a href="./FinalProject_Blender/Assets/">Assets/</a></pre>

- `ColdWar_EscapeRoom.blend` · 可编辑的地堡主场景，包含空间布局、道具、材质、灯光和相机。
- `Assets/` · 原始模型、贴图与第三方素材署名。

![地堡各房间与道具的 Blender 渲染拼图](./figures/scene-renders-collage.png)

## Unreal Engine

<pre><a href="./FinalProject_UE/">FinalProject_UE/</a>
├── <a href="./FinalProject_UE/TheLabMystery.uproject">TheLabMystery.uproject</a>
├── <a href="./FinalProject_UE/Config/">Config/</a>
└── <a href="./FinalProject_UE/Content/">Content/</a></pre>

- `TheLabMystery.uproject` · UE 工程入口，用 Unreal Engine 5.4 打开后加载 `MainMap`。
- `Config/` · 渲染、输入等工程默认配置。
- `Content/` · 地图、场景资产、音频，以及谜题和 PC／VR 交互蓝图。

### 键鼠操作

| 按键 | 操作 |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | 移动 |
| 鼠标 | 转动视角 |
| <kbd>E</kbd> | 与准星指向的物体交互 |
| <kbd>F</kbd> | 使用当前手持工具 |
| <kbd>G</kbd> | 放下当前手持物品 |
| <kbd>1</kbd> / <kbd>2</kbd> | 切换物品栏槽位 |

### VR 操作 · Meta Quest Touch

| 按键 | 操作 |
| --- | --- |
| 左摇杆 | 移动 |
| 右摇杆 | 转向 |
| 左或右扳机 | 用对应的手交互 |
| 左或右握把键 | 放下对应手持有的物品 |
| 左手 <kbd>X</kbd> / 右手 <kbd>A</kbd> | 使用对应手持有的工具 |
