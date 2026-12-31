<img src="./assets/gx/noite.svg" width="100%" alt="guuxtapsico · Pixel art skyline with a white moon and a cat on a rooftop">

## About me

My name is **Gustavo**, better known as **Gustavo Psico**. My love of gaming is what got me into programming. I’ve been making graphics mods for **GTA V** for quite a while now. As I tested my mods, I started building tools I wished I had, like an overlay to monitor PC performance without leaving the game and an app to find and remove mods. That’s how I got hooked on automating everyday tasks. GTA is still where a lot of my ideas come from, but I want to explore other areas too. Here on GitHub, I share both my modding projects and the tools I build to make my daily routine a little easier.

<p align="center">
  <a href="#gx-graphics"><img src="./assets/gx/gx.svg" height="42" alt="GX Graphics"></a>
  <a href="#windows-apps"><img src="./assets/gx/apps.svg" height="42" alt="Windows apps"></a>
  <a href="#stack"><img src="./assets/gx/stack.svg" height="42" alt="Stack"></a>
  <a href="https://x.com/guuxtapsico"><img src="./assets/gx/contact.svg" height="42" alt="Contact me on X"></a>
  <a href="./README.md"><img src="./assets/gx/pt.svg" height="42" alt="Ler em português"></a>
</p>

<a name="gx-graphics"></a>
<h1 align="center"><img src="./assets/gx/coroa.svg" width="100%" alt=""><br>My biggest project</h1>

<img src="./assets/gx/avenida.svg" width="100%" alt="GX Graphics · A sunset drive through the city">

**GX Graphics** is a graphics mod I’m building for **GTA V and FiveM** with C++ and HLSL.

I built a **ReShade** add-on that integrates my shaders into the game’s **Direct3D 11** rendering pipeline. It lets me replace existing effects and create new ones from scratch.

### What I built for GX Graphics

#### Sky and water

- **Volumetric clouds** — I modeled how light travels through clouds and how cloud cover changes with the weather and time of day.
- **Northern lights** — I created an aurora effect for the night sky with adjustable color and intensity.
- **Water** — I wrote shaders that use depth to determine water color and the slope of each wave to calculate reflections.

#### Light, shadows and reflections

- **Ambient occlusion (SSAO + SSIL)** — I integrated contact shading and indirect lighting to add depth to corners and places where objects meet.
- **Global illumination (SSGI)** — I used light and color from the visible scene to simulate light bouncing between surfaces.
- **Reflections (SSR)** — I used scene depth to trace real-time reflections in puddles and on other wet surfaces.
- **Convolution Bloom** — I implemented FFT-based convolution to simulate how a lens spreads the glow of headlights and streetlights.
- **Street lighting** — I isolated streetlights so I could change their color and intensity independently of the rest of the scene.

#### Characters and photography

- **Characters** — I modified skin and face shaders to control brightness, contrast, saturation and skin tone.
- **Photo mode** — I built an in-game studio lighting system with up to five lights that can be positioned around the character.

<a name="windows-apps"></a>
<h2 align="center"><img src="./assets/gx/janelas.svg" width="100%" alt=""><br>Windows apps</h2>

[<img src="./assets/gx/pulso.svg" width="100%" alt="Pulso">](https://github.com/guuxtapsico/Pulso)

**Pulso** shows FPS, frame time, and CPU and GPU temperatures while you play. Press **F8** to show or hide the overlay.

**[Download Pulso](https://github.com/guuxtapsico/Pulso/releases/latest)** · [Source](https://github.com/guuxtapsico/Pulso) · `C#`

<details>
<summary>Preview the Pulso overlay</summary>

![CPU, GPU and memory readings in the overlay](https://raw.githubusercontent.com/guuxtapsico/Pulso/46f13a5dffd4a98e40fa512b27c23675bdf2f32e/docs/overlay.png)

</details>

<img src="./assets/gx/intervalo.svg" width="100%" alt="">

[<img src="./assets/gx/driverload.svg" width="100%" alt="DriverLoad">](https://github.com/guuxtapsico/DriverLoad)

**DriverLoad** checks your installed drivers and finds updates through Windows Update. You choose what to install.

**[Download DriverLoad](https://github.com/guuxtapsico/DriverLoad/releases/latest)** · [Source](https://github.com/guuxtapsico/DriverLoad) · `C#`

<details>
<summary>Preview DriverLoad with sample data</summary>

![DriverLoad showing a missing driver and an available update](https://raw.githubusercontent.com/guuxtapsico/DriverLoad/10ad232c75b6f6302c25587af9fa2b485eb673d7/docs/driverload.png)

</details>

<img src="./assets/gx/intervalo.svg" width="100%" alt="">

[<img src="./assets/gx/limpeza.svg" width="100%" alt="GX Limpeza">](https://github.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5)

**GX Limpeza** finds mods, scripts and graphics effects in FiveM and GTA V. Review the list and choose what to remove before confirming permanent deletion.

**[Download GX Limpeza](https://github.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5/releases/latest)** · [Source](https://github.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5) · `C#`

<details>
<summary>Preview file selection in GX Limpeza</summary>

![Sample files from FiveM and GTA V selected for review](https://raw.githubusercontent.com/guuxtapsico/Limpeza-de-mods-para-FiveM-Gta5/5b5f8b7f729feaa224809064a43c0785ffda7d98/docs/preview.png)

</details>

<img src="./assets/gx/intervalo.svg" width="100%" alt="">

[<img src="./assets/gx/converter.svg" width="100%" alt="Link Converter">](https://github.com/guuxtapsico/link-converter)

In **Link Converter**, paste a link in the terminal and choose MP4 video or MP3 audio. The file goes straight to your Windows Downloads folder.

**[Download Link Converter](https://github.com/guuxtapsico/link-converter/releases/latest)** · [Source](https://github.com/guuxtapsico/link-converter) · `Python`

<details>
<summary>Preview the Link Converter menus</summary>

![Format selection and download progress in the terminal](https://raw.githubusercontent.com/guuxtapsico/link-converter/354fab2e870761b8b46e055b9fa78fc86a6cac51/docs/menus.png)

</details>

<a name="stack"></a>
<h2 align="center"><img src="./assets/gx/camadas.svg" width="100%" alt=""><br>Stack</h2>

<p align="center">
  <img src="./assets/gx/stack-gx.svg" width="408" alt="GX Graphics · HLSL, C++, ReShade, Direct3D 11, DXGI, Dear ImGui">
  <img src="./assets/gx/stack-mods-en.svg" width="408" alt="Mods and 3D · FiveM, Lua, Blender, bpy, GLSL, WebGL 2, VFX, GFX">
  <img src="./assets/gx/stack-windows.svg" width="408" alt="Windows · C#, .NET, WPF, Rust, Win32, Direct2D, DirectWrite">
  <img src="./assets/gx/stack-web.svg" width="408" alt="Web · TypeScript, React, Next.js, Canvas, JavaScript, HTML, CSS, Tailwind CSS">
  <img src="./assets/gx/stack-dados-en.svg" width="408" alt="Data · PostgreSQL, SQLite, Redis, SQL, Drizzle ORM, Prisma">
  <img src="./assets/gx/stack-tools-en.svg" width="408" alt="Automation · Python, Node.js, discord.js, PowerShell, FFmpeg, Git, CMake">
</p>

<details>
<summary>View technologies as text</summary>

- **GX Graphics** · `HLSL` `C++` `ReShade` `Direct3D 11` `DXGI` `Dear ImGui`
- **Mods and 3D** · `FiveM` `Lua` `Blender` `bpy` `GLSL` `WebGL 2` `VFX` `GFX`
- **Windows** · `C#` `.NET` `WPF` `Rust` `Win32` `Direct2D` `DirectWrite`
- **Web** · `TypeScript` `React` `Next.js` `Canvas` `JavaScript` `HTML` `CSS` `Tailwind CSS`
- **Data** · `PostgreSQL` `SQLite` `Redis` `SQL` `Drizzle ORM` `Prisma`
- **Automation** · `Python` `Node.js` `discord.js` `PowerShell` `FFmpeg` `Git` `CMake`

</details>

<img src="./assets/gx/ponte.svg" width="100%" alt="">

<p align="center"><a href="https://x.com/guuxtapsico">@guuxtapsico on X</a> &nbsp; · &nbsp; <a href="https://github.com/guuxtapsico?tab=repositories">Repositories</a> &nbsp; · &nbsp; <a href="./README.md">Português</a></p>
