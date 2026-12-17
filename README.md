<a href="https://www.maynoothuniversity.ie/"><img align="right" src="./figures/maynooth-university.png" width="104" alt="Maynooth University"></a>

# The Last Shift

<p>
  Yichen He &nbsp;·&nbsp; Xingyou Fang &nbsp;·&nbsp; Xuanning Huang<br>
  <sub><strong>EN</strong> &nbsp;/&nbsp; <a href="./README.zh-CN.md">简中</a> &nbsp;/&nbsp; <a href="./README.pt-BR.md">PT-BR</a></sub>
</p>

## Demo

> A Cold War bunker is about to be sealed. You’re the last person on duty. Follow the radio announcements, restore power, and piece together the clues to find the exit.

https://github.com/user-attachments/assets/dda2970c-43cb-4e46-8faa-94ead1f8253f

## Blender

The editable Blender scene includes the bunker layout, props, materials, lighting, and cameras.

<pre><a href="./FinalProject_Blender/">FinalProject_Blender/</a>
├── <a href="./FinalProject_Blender/Blender/">Blender/</a>
│   └── <a href="./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend">ColdWar_EscapeRoom.blend</a>
├── <a href="./FinalProject_Blender/Assets/">Assets/</a>
└── <a href="./FinalProject_Blender/Scene_Renders/">Scene_Renders/</a></pre>

![Collage of Blender renders showing rooms and props from the bunker](./figures/scene-renders-collage.png)

## Unreal Engine

Open the `.uproject` in Unreal Engine 5.4 and load `MainMap`. The game supports keyboard and mouse or two-handed VR interaction.

<pre><a href="./FinalProject_UE/">FinalProject_UE/</a>
├── <a href="./FinalProject_UE/TheLabMystery.uproject">TheLabMystery.uproject</a>
├── <a href="./FinalProject_UE/Config/">Config/</a>
└── <a href="./FinalProject_UE/Content/">Content/</a></pre>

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
