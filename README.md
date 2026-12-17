<p align="right">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" width="104" alt="Maynooth University"></a>
</p>

<p align="center">
  <img src="./figures/readme-title.svg" width="510" alt="Escape Room: The Last Shift">
</p>

<div>
  <img src="./figures/header-divider.svg" width="100%" height="16" alt="">
</div>

<p align="center">Yichen He, Xingyou Fang, Xuanning Huang</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.zh-CN.md"><strong>简体中文</strong></a> &nbsp;·&nbsp; <a href="./README.pt-BR.md"><strong>Português (Brasil)</strong></a>
</p>

## Demo

> A Cold War bunker is about to be sealed. You’re the last person on duty. Follow the radio announcements, restore power, and piece together the clues to find the exit.

https://github.com/user-attachments/assets/dda2970c-43cb-4e46-8faa-94ead1f8253f

## Blender

<pre><a href="./FinalProject_Blender/">FinalProject_Blender/</a>
├── <a href="./FinalProject_Blender/Blender/">Blender/</a>
│   └── <a href="./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend">ColdWar_EscapeRoom.blend</a>
└── <a href="./FinalProject_Blender/Assets/">Assets/</a></pre>

- `ColdWar_EscapeRoom.blend` · Editable bunker scene with the layout, props, materials, lighting, and cameras.
- `Assets/` · Source models, textures, and third-party asset credits.

![Collage of Blender renders showing rooms and props from the bunker](./figures/scene-renders-collage.png)

## Unreal Engine

<pre><a href="./FinalProject_UE/">FinalProject_UE/</a>
├── <a href="./FinalProject_UE/TheLabMystery.uproject">TheLabMystery.uproject</a>
├── <a href="./FinalProject_UE/Config/">Config/</a>
└── <a href="./FinalProject_UE/Content/">Content/</a></pre>

- `TheLabMystery.uproject` · Open in Unreal Engine 5.4, then load `MainMap`.
- `Config/` · Project defaults, including rendering and input settings.
- `Content/` · Maps, scene assets, audio, and Blueprints for puzzles and PC/VR interaction.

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
