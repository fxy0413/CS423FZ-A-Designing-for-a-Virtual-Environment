<a href="https://www.maynoothuniversity.ie/"><img align="right" src="./figures/maynooth-university.png" width="104" alt="Universidade de Maynooth"></a>

# The Last Shift

<sub><a href="./README.md">EN</a> &nbsp;/&nbsp; <a href="./README.zh-CN.md">简中</a> &nbsp;/&nbsp; <strong>PT-BR</strong></sub>

## Demonstração

[MP4 original](./TheLastShift%20Demo.mp4)

https://github.com/user-attachments/assets/dda2970c-43cb-4e46-8faa-94ead1f8253f

> Um bunker da Guerra Fria está prestes a ser lacrado, e você é a última pessoa de plantão. Siga os avisos do rádio, restabeleça a energia e junte as pistas para encontrar a saída.

## Arquivos do projeto

<pre>.
├── <a href="./FinalProject_Blender/">FinalProject_Blender/</a>
│   ├── <a href="./FinalProject_Blender/Assets/">Assets/</a>
│   ├── <a href="./FinalProject_Blender/Blender/">Blender/</a>
│   │   └── <a href="./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend">ColdWar_EscapeRoom.blend</a>
│   └── <a href="./FinalProject_Blender/Scene_Renders/">Scene_Renders/</a>
├── <a href="./FinalProject_UE/">FinalProject_UE/</a>
│   ├── <a href="./FinalProject_UE/Config/">Config/</a>
│   ├── <a href="./FinalProject_UE/Content/">Content/</a>
│   └── <a href="./FinalProject_UE/TheLabMystery.uproject">TheLabMystery.uproject</a>
├── <a href="./figures/">figures/</a>
└── <a href="./TheLastShift%20Demo.mp4">TheLastShift Demo.mp4</a></pre>

## Blender

A cena editável no Blender reúne os ambientes, os objetos de cena, os materiais, as luzes e as câmeras do bunker.

![Montagem de imagens do Blender com ambientes e objetos do bunker](./figures/scene-renders-collage.png)

## Unreal Engine

Abra o `.uproject` no Unreal Engine 5.4 e carregue `MainMap`. O jogo oferece controles por teclado e mouse ou interação em VR com as duas mãos.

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

---

**Criação** · Yichen He, Xingyou Fang, Xuanning Huang
