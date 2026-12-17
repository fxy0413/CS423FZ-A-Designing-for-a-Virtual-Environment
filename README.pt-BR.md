<p align="right">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" width="104" alt="Universidade de Maynooth"></a>
</p>

<p align="center">
  <img src="./figures/readme-title.svg" width="510" alt="Escape Room: The Last Shift">
</p>

<div>
  <img src="./figures/header-divider.svg" width="100%" height="16" alt="">
</div>

<p align="center">Yichen He, Xingyou Fang, Xuanning Huang</p>

<p align="center">
  <a href="./README.md"><strong>English</strong></a> &nbsp;·&nbsp; <a href="./README.zh-CN.md"><strong>简体中文</strong></a> &nbsp;·&nbsp; <strong>Português (Brasil)</strong>
</p>

## Demonstração

> Um bunker da Guerra Fria está prestes a ser lacrado, e você é a última pessoa de plantão. Siga os avisos do rádio, restabeleça a energia e junte as pistas para encontrar a saída.

https://github.com/user-attachments/assets/dda2970c-43cb-4e46-8faa-94ead1f8253f

## Blender

<pre><a href="./FinalProject_Blender/">FinalProject_Blender/</a>
├── <a href="./FinalProject_Blender/Blender/">Blender/</a>
│   └── <a href="./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend">ColdWar_EscapeRoom.blend</a>
└── <a href="./FinalProject_Blender/Assets/">Assets/</a></pre>

- `ColdWar_EscapeRoom.blend` · Cena editável do bunker com ambientes, objetos, materiais, luzes e câmeras.
- `Assets/` · Modelos, texturas e créditos dos recursos de terceiros.

![Montagem de imagens do Blender com ambientes e objetos do bunker](./figures/scene-renders-collage.png)

## Unreal Engine

<pre><a href="./FinalProject_UE/">FinalProject_UE/</a>
├── <a href="./FinalProject_UE/TheLabMystery.uproject">TheLabMystery.uproject</a>
├── <a href="./FinalProject_UE/Config/">Config/</a>
└── <a href="./FinalProject_UE/Content/">Content/</a></pre>

- `TheLabMystery.uproject` · Abra o projeto no Unreal Engine 5.4 e carregue `MainMap`.
- `Config/` · Configurações do projeto, incluindo renderização e controles.
- `Content/` · Mapas, recursos do cenário, áudio e Blueprints dos enigmas e das interações no PC e em VR.

### Controles no computador

| Controle | Ação |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Mover-se |
| Mouse | Olhar ao redor |
| <kbd>E</kbd> | Interagir com o objeto na mira |
| <kbd>F</kbd> | Ativar a ferramenta que está na mão |
| <kbd>G</kbd> | Soltar o item que está na mão |
| <kbd>1</kbd> / <kbd>2</kbd> | Selecionar um espaço do inventário |

### Controles em VR · Meta Quest Touch

| Controle | Ação |
| --- | --- |
| Analógico esquerdo | Mover-se |
| Analógico direito | Virar |
| Gatilho esquerdo ou direito | Interagir com a mão correspondente |
| Botão de empunhadura esquerdo ou direito | Soltar o item da mão correspondente |
| <kbd>X</kbd> no controle esquerdo / <kbd>A</kbd> no direito | Usar a ferramenta na mão correspondente |
