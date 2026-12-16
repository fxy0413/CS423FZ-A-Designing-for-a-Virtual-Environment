<p align="center">
  <a href="https://www.maynoothuniversity.ie/"><img src="./figures/maynooth-university.png" height="66" alt="Universidade de Maynooth"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.fzu.edu.cn/xxgk/xbxx.htm"><img src="./figures/fuzhou-university.png" height="66" alt="Universidade de Fuzhou"></a>
</p>

<h1 align="center">The Last Shift</h1>

<p align="center"><strong>Uma aventura de fuga em primeira pessoa em um bunker da Guerra Fria</strong></p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.zh-CN.md">简体中文</a> · <strong>Português (Brasil)</strong>
</p>

<p align="center">
  CS423FZ · Design de Ambientes Virtuais · <strong>MMWD1</strong> · 2026–27, primeiro semestre<br>
  Yichen He, Xingyou Fang, Xuanning Huang
</p>

## Sobre o jogo

Um bunker da Guerra Fria está prestes a ser lacrado, e você é a última pessoa de plantão. Siga os avisos do rádio, restabeleça a energia e conclua a inspeção final. Explore os dois andares e junte as pistas para encontrar a saída.

**[Vídeo de demonstração](./TheLastShift%20Demo.mp4)** · MP4 · 3 min 40 s

## Cenário no Blender

A cena editável reúne o salão principal, a sala de controle, as escadas, o corredor do andar superior e as salas de plantão. O arquivo preserva os materiais, as luzes, as câmeras e os objetos de cena originais.

**[Arquivo-fonte do Blender](./FinalProject_Blender/Blender/ColdWar_EscapeRoom.blend)** · [Recursos do projeto e galeria de imagens](./FinalProject_Blender/)

![Montagem de imagens do Blender com ambientes e objetos do bunker](./figures/scene-renders-collage.png)

## Projeto no Unreal Engine

A versão jogável inclui uma lanterna, um inventário, enigmas em diferentes salas e interação em realidade virtual com as duas mãos. Abra o projeto no Unreal Engine 5.4 e carregue o mapa `MainMap`.

**[Arquivo do projeto no UE](./FinalProject_UE/TheLabMystery.uproject)** · [Pasta do projeto](./FinalProject_UE/)

### Controles no computador

| Controle | Ação |
| --- | --- |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Mover-se |
| Mouse | Olhar ao redor |
| <kbd>E</kbd> | Interagir com o objeto na mira |
| <kbd>1</kbd> / <kbd>2</kbd> | Selecionar um espaço do inventário |

### Controles em VR · Meta Quest Touch

| Controle | Ação |
| --- | --- |
| Analógico esquerdo | Mover-se |
| Analógico direito | Virar |
| Gatilho esquerdo ou direito | Interagir com a mão correspondente |
| Botão de empunhadura esquerdo ou direito | Soltar o item da mão correspondente |
| <kbd>X</kbd> no controle esquerdo / <kbd>A</kbd> no direito | Usar a ferramenta na mão correspondente |
