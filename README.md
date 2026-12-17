<p align="center">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" width="118" alt="Maynooth University"></a>
</p>

<h1 align="center">The Last Shift</h1>

<p align="center"><sub><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.pt-BR.md">Português (Brasil)</a></sub></p>

<p align="center">
  <a href="./TheLastShift%20Demo.mp4"><img src="./figures/bunker-hall.png" width="900" alt="The main hall of the bunker in The Last Shift"></a>
</p>

<p align="center">
  <strong><a href="./TheLastShift%20Demo.mp4">▶ Watch the demo</a></strong> <sub>3:40</sub> &nbsp;·&nbsp;
  <a href="#blender">Blender</a> &nbsp;·&nbsp; <a href="#unreal-engine">Unreal Engine</a>
</p>

## About the game

A Cold War bunker is about to be sealed, and you're the last person on duty. Follow the radio announcements, restore power, and finish the final inspection. Explore both floors and piece together clues to find the way out.

## Blender

The editable Blender scene brings together the main hall, control room, stairs, upper walkway, and duty rooms. It contains the original materials, lighting, cameras, and props.

**[Blender source file](./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend)** · [Project assets and render gallery](./FinalProject_Blender/)

![Collage of Blender renders showing rooms and props from the bunker](./figures/scene-renders-collage.png)

## Unreal Engine

The playable version adds a flashlight, an inventory, room-specific puzzles, and two-handed VR interaction. Open the project in Unreal Engine 5.4 and load `MainMap`.

**[UE project file](./FinalProject_UE/TheLabMystery.uproject)** · [Project folder](./FinalProject_UE/)

### Desktop controls

| Input | Action |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Move |
| Mouse | Look around |
| <kbd>E</kbd> | Interact with the object you're looking at |
| <kbd>F</kbd> | Activate the held tool |
| <kbd>G</kbd> | Drop the held item |
| <kbd>1</kbd> / <kbd>2</kbd> | Select an inventory slot |

### VR controls · Meta Quest Touch

| Input | Action |
| --- | --- |
| Left thumbstick | Move |
| Right thumbstick | Turn |
| Left or right trigger | Interact with the corresponding hand |
| Left or right grip | Drop the item held in the corresponding hand |
| <kbd>X</kbd> on the left / <kbd>A</kbd> on the right | Use the tool in the corresponding hand |

---

<p align="center"><strong>Team</strong><br>Yichen He · Xingyou Fang · Xuanning Huang</p>
