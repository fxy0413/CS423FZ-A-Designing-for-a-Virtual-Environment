<p align="center">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" height="66" alt="Maynooth University"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.fzu.edu.cn/xxgk/xbxx.htm"><img src="./figures/fuzhou-university.png" height="66" alt="Fuzhou University"></a>
</p>

<h1 align="center">The Last Shift</h1>

<p align="center"><strong>A first-person escape room set in a Cold War bunker</strong></p>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>

<p align="center">
  CS423FZ · Designing for a Virtual Environment · <strong>MMWD1</strong> · 2026–27, Semester 1<br>
  Yichen He, Xingyou Fang, Xuanning Huang
</p>

## About the game

A Cold War bunker is about to be sealed, and you're the last person on duty. Follow the radio announcements, restore power, and finish the final inspection. Explore both floors and piece together clues to find the way out.

**[Gameplay demo](./TheLastShift%20Demo.mp4)** · MP4 · 3 min 40 sec

## Blender environment

The editable Blender scene brings together the main hall, control room, stairs, upper walkway, and duty rooms. It contains the original materials, lighting, cameras, and props.

**[Blender source file](./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend)** · [Project assets and render gallery](./FinalProject_Blender/)

![Collage of Blender renders showing rooms and props from the bunker](./figures/scene-renders-collage.png)

## Unreal Engine project

The playable version adds a flashlight, an inventory, room-specific puzzles, and two-handed VR interaction. Open the project in Unreal Engine 5.4 and load `MainMap`.

**[UE project file](./FinalProject_UE/TheLabMystery.uproject)** · [Project folder](./FinalProject_UE/)

### Desktop controls

| Input | Action |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Move |
| Mouse | Look around |
| <kbd>E</kbd> | Interact with the object you're looking at |
| <kbd>1</kbd> / <kbd>2</kbd> | Select an inventory slot |

### VR controls · Meta Quest Touch

| Input | Action |
| --- | --- |
| Left thumbstick | Move |
| Right thumbstick | Turn |
| Left or right trigger | Interact with the corresponding hand |
| Left or right grip | Drop the item held in the corresponding hand |
| <kbd>X</kbd> on the left / <kbd>A</kbd> on the right | Use the tool in the corresponding hand |
