<a href="https://www.maynoothuniversity.ie/"><img align="right" src="./figures/maynooth-university.png" width="104" alt="梅努斯大学"></a>

# The Last Shift

<p>
  Yichen He &nbsp;·&nbsp; Xingyou Fang &nbsp;·&nbsp; Xuanning Huang<br>
  <sub><a href="./README.md">EN</a> &nbsp;/&nbsp; <strong>简中</strong> &nbsp;/&nbsp; <a href="./README.pt-BR.md">PT-BR</a></sub>
</p>

## Demo 视频

> 一座冷战地堡即将封存，你是最后一名值班人员。跟随广播恢复供电，完成巡检，沿着线索找到出口。

https://github.com/user-attachments/assets/dda2970c-43cb-4e46-8faa-94ead1f8253f

## Blender

可编辑的 Blender 主场景包含地堡布局、道具、材质、灯光和相机。

<pre><a href="./FinalProject_Blender/">FinalProject_Blender/</a>
├── <a href="./FinalProject_Blender/Blender/">Blender/</a>
│   └── <a href="./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend">ColdWar_EscapeRoom.blend</a>
├── <a href="./FinalProject_Blender/Assets/">Assets/</a>
└── <a href="./FinalProject_Blender/Scene_Renders/">Scene_Renders/</a></pre>

![地堡各房间与道具的 Blender 渲染拼图](./figures/scene-renders-collage.png)

## Unreal Engine

用 Unreal Engine 5.4 打开 `.uproject` 并加载 `MainMap`，支持键鼠和 VR 双手交互。

<pre><a href="./FinalProject_UE/">FinalProject_UE/</a>
├── <a href="./FinalProject_UE/TheLabMystery.uproject">TheLabMystery.uproject</a>
├── <a href="./FinalProject_UE/Config/">Config/</a>
└── <a href="./FinalProject_UE/Content/">Content/</a></pre>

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
