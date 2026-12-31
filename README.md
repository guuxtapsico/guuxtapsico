<img src="./assets/gx/noite.svg" width="100%" alt="guuxtapsico · Cidade em pixel art com lua branca e um gato no telhado">

## Sobre mim

Meu nome é **Gustavo**, mais conhecido como **Gustavo Psico**. Sempre gostei de jogar, e foi daí que veio minha vontade de aprender a programar. Já faz um bom tempo que crio mods gráficos pro **GTA V**. Entre um teste e outro, fui criando as ferramentas que me faziam falta, como um painel pra acompanhar o desempenho do PC sem sair do jogo e um app pra encontrar e remover mods. Foi assim que peguei gosto por automatizar tarefas do dia a dia. O GTA continua sendo minha base, mas quero ir além dele. Aqui no GitHub, compartilho tanto os projetos que nasceram do meu trabalho com o jogo quanto as ferramentas que faço pra facilitar minha rotina.

<p align="center">
  <a href="#gx-graphics"><img src="./assets/gx/gx.svg" height="42" alt="GX Graphics"></a>
  <a href="#apps-para-windows"><img src="./assets/gx/apps.svg" height="42" alt="Apps para Windows"></a>
  <a href="#stack"><img src="./assets/gx/stack.svg" height="42" alt="Stack"></a>
  <a href="https://x.com/guuxtapsico"><img src="./assets/gx/contato.svg" height="42" alt="Contato no X"></a>
  <a href="./README.en.md"><img src="./assets/gx/en.svg" height="42" alt="Read in English"></a>
</p>

<a name="gx-graphics"></a>
<h1 align="center"><img src="./assets/gx/coroa.svg" width="100%" alt=""><br>Meu maior projeto</h1>

<img src="./assets/gx/avenida.svg" width="100%" alt="GX Graphics · Carro na avenida ao pôr do sol">

O **GX Graphics** é um mod gráfico pra **GTA V e FiveM** que desenvolvo em C++ e HLSL.

Criei um addon pro **ReShade** que integra meus shaders à renderização do jogo via **Direct3D 11**. Com ele, consigo substituir efeitos do GTA e criar outros do zero.

### O que desenvolvi no GX Graphics

#### Céu e água

- **Nuvens volumétricas** — Programei como a luz atravessa as nuvens e como elas cobrem o céu conforme o clima e a hora do dia.
- **Aurora boreal** — Criei um efeito de luz no céu noturno com cor e intensidade variáveis.
- **Água** — Escrevi shaders que calculam a cor da água pela profundidade e os reflexos pela inclinação das ondas.

#### Luz, sombra e reflexos

- **Oclusão de ambiente (SSAO + SSIL)** — Integrei sombras de contato e iluminação indireta pra dar profundidade aos cantos e às áreas onde os objetos se encontram.
- **Iluminação global (SSGI)** — Usei a luz e as cores visíveis na tela pra simular como a luz rebate de uma superfície na outra.
- **Reflexos (SSR)** — Usei a profundidade da cena pra traçar reflexos em tempo real nas poças e em outras superfícies molhadas.
- **Convolution Bloom** — Implementei uma convolução por FFT pra simular como uma lente espalha o brilho de faróis e postes.
- **Iluminação urbana** — Separei a iluminação dos postes do restante da cena pra controlar a cor e a intensidade da luz nas ruas.

#### Personagens e fotografia

- **Personagens** — Adaptei os shaders de pele e rosto pra ajustar o brilho, o contraste, a saturação e o bronzeado do personagem.
- **Modo foto** — Montei um estúdio virtual dentro do jogo com até cinco luzes posicionáveis ao redor do personagem.

<a name="apps-para-windows"></a>
<h2 align="center"><img src="./assets/gx/janelas.svg" width="100%" alt=""><br>Apps para Windows</h2>

[<img src="./assets/gx/pulso.svg" width="100%" alt="Pulso">](https://github.com/guuxtapsico/Pulso)

O **Pulso** mostra FPS, tempo de quadro e temperaturas da CPU e da GPU por cima do jogo. Aperte **F8** pra mostrar ou esconder o painel.

**[Baixar Pulso](https://github.com/guuxtapsico/Pulso/releases/latest)** · [Código](https://github.com/guuxtapsico/Pulso) · `C#`

<details>
<summary>Ver o painel do Pulso</summary>

![Leituras de CPU, GPU e memória sobre o jogo](https://raw.githubusercontent.com/guuxtapsico/Pulso/46f13a5dffd4a98e40fa512b27c23675bdf2f32e/docs/overlay.png)

</details>

<img src="./assets/gx/intervalo.svg" width="100%" alt="">

[<img src="./assets/gx/driverload.svg" width="100%" alt="DriverLoad">](https://github.com/guuxtapsico/DriverLoad)

O **DriverLoad** verifica os drivers do PC e mostra o que dá pra atualizar pelo Windows Update. Você escolhe o que instalar.

**[Baixar DriverLoad](https://github.com/guuxtapsico/DriverLoad/releases/latest)** · [Código](https://github.com/guuxtapsico/DriverLoad) · `C#`

<details>
<summary>Ver o DriverLoad com dados de demonstração</summary>

![DriverLoad com um driver ausente e uma atualização disponível](https://raw.githubusercontent.com/guuxtapsico/DriverLoad/10ad232c75b6f6302c25587af9fa2b485eb673d7/docs/driverload.png)

</details>

<img src="./assets/gx/intervalo.svg" width="100%" alt="">

[<img src="./assets/gx/limpeza.svg" width="100%" alt="GX Limpeza">](https://github.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5)

O **GX Limpeza** encontra mods, scripts e efeitos gráficos no FiveM e no GTA V. Você confere a lista e escolhe o que apagar de vez.

**[Baixar GX Limpeza](https://github.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5/releases/latest)** · [Código](https://github.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5) · `C#`

<details>
<summary>Ver a seleção de arquivos no GX Limpeza</summary>

![Arquivos de exemplo do FiveM e do GTA V selecionados para revisão](https://raw.githubusercontent.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5/5b5f8b7f729feaa224809064a43c0785ffda7d98/docs/preview.png)

</details>

<img src="./assets/gx/intervalo.svg" width="100%" alt="">

[<img src="./assets/gx/converter.svg" width="100%" alt="Link Converter">](https://github.com/guuxtapsico/link-converter)

No **Link Converter**, você cola o link no terminal e escolhe entre vídeo em MP4 e áudio em MP3. O arquivo vai direto pra pasta Downloads.

**[Baixar Link Converter](https://github.com/guuxtapsico/link-converter/releases/latest)** · [Código](https://github.com/guuxtapsico/link-converter) · `Python`

<details>
<summary>Ver os menus do Link Converter</summary>

![Seleção de formato e progresso do download no terminal](https://raw.githubusercontent.com/guuxtapsico/link-converter/354fab2e870761b8b46e055b9fa78fc86a6cac51/docs/menus.png)

</details>

<a name="stack"></a>
<h2 align="center"><img src="./assets/gx/camadas.svg" width="100%" alt=""><br>Stack</h2>

<p align="center">
  <img src="./assets/gx/stack-gx.svg" width="408" alt="GX Graphics · HLSL, C++, ReShade, Direct3D 11, DXGI, Dear ImGui">
  <img src="./assets/gx/stack-mods-pt.svg" width="408" alt="Mods e 3D · FiveM, Lua, Blender, bpy, GLSL, WebGL 2, VFX, GFX">
  <img src="./assets/gx/stack-windows.svg" width="408" alt="Windows · C#, .NET, WPF, Rust, Win32, Direct2D, DirectWrite">
  <img src="./assets/gx/stack-web.svg" width="408" alt="Web · TypeScript, React, Next.js, Canvas, JavaScript, HTML, CSS, Tailwind CSS">
  <img src="./assets/gx/stack-dados-pt.svg" width="408" alt="Dados · PostgreSQL, SQLite, Redis, SQL, Drizzle ORM, Prisma">
  <img src="./assets/gx/stack-tools-pt.svg" width="408" alt="Automação · Python, Node.js, discord.js, PowerShell, FFmpeg, Git, CMake">
</p>

<details>
<summary>Ver tecnologias em texto</summary>

- **GX Graphics** · `HLSL` `C++` `ReShade` `Direct3D 11` `DXGI` `Dear ImGui`
- **Mods e 3D** · `FiveM` `Lua` `Blender` `bpy` `GLSL` `WebGL 2` `VFX` `GFX`
- **Windows** · `C#` `.NET` `WPF` `Rust` `Win32` `Direct2D` `DirectWrite`
- **Web** · `TypeScript` `React` `Next.js` `Canvas` `JavaScript` `HTML` `CSS` `Tailwind CSS`
- **Dados** · `PostgreSQL` `SQLite` `Redis` `SQL` `Drizzle ORM` `Prisma`
- **Automação** · `Python` `Node.js` `discord.js` `PowerShell` `FFmpeg` `Git` `CMake`

</details>

<img src="./assets/gx/ponte.svg" width="100%" alt="">

<p align="center"><a href="https://x.com/guuxtapsico">@guuxtapsico no X</a> &nbsp; · &nbsp; <a href="https://github.com/guuxtapsico?tab=repositories">Repositórios</a> &nbsp; · &nbsp; <a href="./README.en.md">English</a></p>
