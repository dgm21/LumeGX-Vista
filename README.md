<div align="center">

<img src="Vista-Banner.png" width="100%" alt="LumeGX Vista Community Launcher">

### An independent Windows launcher for LumeGX RDNA 1

<a href="https://github.com/dgm21/LumeGX-Vista/releases/download/v3.3.0/LumeGX-Vista-Community-3.3.0.zip"><img width="344" src="Download-Vista.png" alt="Download Vista 3.3.0 for Windows x64"></a>

Windows x64 &nbsp; · &nbsp; Community ZIP &nbsp; · &nbsp; Requires an existing port installation

[**English**](#english) &nbsp; / &nbsp; [**Español**](#español) &nbsp; / &nbsp; [**Português do Brasil**](#português-do-brasil)

[Release notes](https://github.com/dgm21/LumeGX-Vista/releases/tag/v3.3.0) &nbsp; · &nbsp; [All versions](https://github.com/dgm21/LumeGX-Vista/releases) &nbsp; · &nbsp; [Report an issue](https://github.com/dgm21/LumeGX-Vista/issues)

</div>

![Vista home screen](Home.png)

## English

### Vista 3.3.0 · Chimera Lighting

Open **Community → Lab → Install Chimera** to try [SLKops’ Chimera Lighting](https://github.com/SLKops/LumeGX-RDNA1/tree/b2a13e84f0653e7828e02a413cc22007d4329668) alongside SonicRaT. This optional build adds indirect lighting and changes water reflections on GPUs without ray tracing. The first install copies your official saves and controls once. Mods are opt-in. Chimera has its own cache and saves. To move progress back, close the game and review the transfer in the Lab. Vista backs up the official saves first. Raising the phone indoors can darken the background.

[Offline installation](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.3.0/Vista-Lab-Chimera-b2a13e8.zip) · Place the unopened ZIP beside Vista before choosing Install Chimera.

#### Independent SonicRaT updates

Already using the Lab? Go to **Community → Lab → Update SonicRaT**. Compare [2d0f590 → bdb4c1e](https://github.com/SonicRaT/LumeGX-RDNA1/compare/2d0f590...bdb4c1e) and confirm to switch engines. The new build simplifies shader calculations and skips unused vertex data. You can revert to the previous engine. Both builds share your trial saves, controls and mods, with a separate shader cache for each build.

Vista checks a signed catalog for compatible builds. New commits appear as news until a package is ready. To update offline from the base build, place the [bdb4c1e ZIP](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.2.0/Vista-Lab-SonicRaT-bdb4c1e.zip) beside Vista.

**First time in the Lab?**

- Open **Community → Lab** with **Ctrl+8** to try [SonicRaT’s rat-speed](https://github.com/SonicRaT/LumeGX-RDNA1/commit/2d0f5907cdf52a08c047a23086387227fb162093) in a separate folder. **Play** on Home still starts your official port.
- The [optional Lab ZIP](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.1.0/Vista-Lab-SonicRaT-2d0f590.zip) contains an experimental community build. Install it from the Lab or select the ZIP there. Vista checks its SHA-256. Third-party code runs with your Windows permissions. Only enable trusted local mods.
- Saves and controls are copied once. With the game closed, review changed slots before transferring progress to the official port. Restore brings back the entire last saves folder. Both actions first save a local backup under **Vista-Lab/Backups**.
- From 3.0.1–3.2.0, open **Tools → Check now** and select Vista. Updating the launcher leaves the experiment optional.

![Community Lab and manual save transfer](Lab-en.png)

### Setup

**An unofficial launcher for [LumeGX RDNA 1](https://github.com/gabztoo/LumeGX-RDNA1).** Choose a console profile, adjust image quality, set up controls and follow development from one window. Built for the LumeGX 1.0.8 Beta 3 folder layout. You need your own game copy and an existing port installation.

1. Download the **Community ZIP** above and extract it to a new folder. Close your launcher and game.
2. Copy only `LumeGX Vista.exe` next to `LumeGX Launcher.exe`. Keep the original launcher and `bin/larp.exe`.
3. Open Vista, choose your language in the top bar and check the folder under **Game**. Vista uses your existing settings.

**Upgrading from 3.0.0?** Copy the new executable once. Starting with 3.0.1, Vista can check this repository for its own releases. If you have a shortcut to an older copy, point it to the new EXE.

<details>
<summary><b>Explore settings and controls</b></summary>

| Section | What you can do |
| --- | --- |
| Display and Quality | Select resolution, upscaling, sharpening, frame generation and memory options supported by your installation. |
| Controls | Choose a controller or keyboard layout and configure button prompts. |
| Tools · Ctrl+6 | Compare versions, read notes, choose stable or beta releases, and restore the previous version from a local backup. |
| Community · Ctrl+7 | Browse public GitHub releases, commits, forks and user reports. Performance claims are attributed to their authors. |

| Image quality | Controls |
| --- | --- |
| ![Quality settings in Portuguese](Quality.png) | ![Controller and keyboard settings](Controls.png) |

</details>

## Español

### Vista 3.3.0 · Chimera Lighting

Abre **Comunidad → Laboratorio → Instalar Chimera** para probar [Chimera Lighting de SLKops](https://github.com/SLKops/LumeGX-RDNA1/tree/b2a13e84f0653e7828e02a413cc22007d4329668) junto a SonicRaT. Esta opción añade iluminación indirecta y cambia los reflejos del agua en tarjetas sin trazado de rayos. La instalación copia una vez tus partidas y controles del port oficial. Los mods son opcionales. Chimera usa su propia caché y sus propias partidas. Para transferir el progreso, cierra el juego y revisa los cambios en el Laboratorio. Vista guarda primero una copia del oficial. En interiores, el fondo puede oscurecerse al levantar el móvil.

[Instalación sin conexión](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.3.0/Vista-Lab-Chimera-b2a13e8.zip) · Pon el ZIP sin extraer junto a Vista antes de elegir Instalar Chimera.

#### Actualizaciones independientes de SonicRaT

Si ya usas el Laboratorio, abre **Comunidad → Laboratorio → Actualizar SonicRaT**. Compara [2d0f590 → bdb4c1e](https://github.com/SonicRaT/LumeGX-RDNA1/compare/2d0f590...bdb4c1e) y confirma el cambio. La nueva versión simplifica los cálculos de los shaders y evita cargar datos de vértices sin usar. Puedes volver al motor anterior. Ambos usan las mismas partidas de prueba, controles y mods, con cachés de shaders separadas.

Vista consulta un catálogo firmado. Los cambios de código aparecen como noticias hasta que haya un paquete compatible. Para actualizar desde la versión base sin conexión, coloca el [ZIP bdb4c1e](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.2.0/Vista-Lab-SonicRaT-bdb4c1e.zip) junto a Vista.

**¿Es tu primera vez en el Laboratorio?**

- Abre **Comunidad → Laboratorio** con **Ctrl+8** para probar las mejoras de [SonicRaT](https://github.com/SonicRaT/LumeGX-RDNA1/commit/2d0f5907cdf52a08c047a23086387227fb162093) en una carpeta independiente. **Jugar** desde Inicio sigue abriendo el port oficial.
- El [ZIP opcional](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.1.0/Vista-Lab-SonicRaT-2d0f590.zip) es una compilación experimental de la comunidad. Puedes instalarla desde el Laboratorio o elegir el ZIP allí. Vista verifica su SHA-256. El código de terceros se ejecuta con tus permisos de Windows. Activa solo mods de confianza.
- Se copian una vez las partidas y los controles. Con el juego cerrado, revisa las ranuras antes de transferir el progreso al oficial. Restaurar recupera toda la carpeta de la última copia. Ambas acciones guardan primero una copia local en **Vista-Lab/Backups**.
- Si tienes la 3.0.1 a la 3.2.0, abre **Herramientas → Buscar ahora** y elige Vista. Instalar el experimento es opcional.

![Laboratorio y transferencia manual de progreso](Lab-es.png)

### Instalación

**Lanzador independiente para LumeGX RDNA 1 en Windows x64.** Necesitas tu propia copia del juego y una instalación del port con la estructura de LumeGX 1.0.8 Beta 3.

1. Descarga el [ZIP de la comunidad](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.3.0/LumeGX-Vista-Community-3.3.0.zip), descomprímelo y cierra el juego y el lanzador.
2. Copia solo `LumeGX Vista.exe` junto a `LumeGX Launcher.exe`. Conserva el lanzador original y la carpeta `bin`.
3. Abre Vista, selecciona el idioma arriba y revisa la carpeta en **Juego**. Vista utiliza tus ajustes actuales.

En **Herramientas** (Ctrl+6) puedes elegir el canal estable o incluir betas del port. Cada instalación requiere confirmación. En **Comunidad** (Ctrl+7) puedes consultar cambios, forks e informes de otros usuarios. Desde la 3.0.0 hace falta copiar la 3.3.0 una vez para activar el canal propio de Vista.

<details>
<summary><b>Ver el centro de actualizaciones</b></summary>

![Centro de actualizaciones en español](Updates.png)

</details>

## Português do Brasil

### Vista 3.3.0 · Chimera Lighting

Abra **Comunidade → Laboratório → Instalar Chimera** para testar o [Chimera Lighting de SLKops](https://github.com/SLKops/LumeGX-RDNA1/tree/b2a13e84f0653e7828e02a413cc22007d4329668) ao lado do SonicRaT. Essa opção adiciona luz indireta e altera os reflexos da água em placas sem ray tracing. A instalação copia uma vez os saves e controles do port oficial. Os mods são opcionais. O Chimera usa cache e saves próprios. Para transferir o progresso, feche o jogo e confira as alterações no Laboratório. O Vista faz um backup do oficial antes. Em ambientes internos, o fundo pode escurecer ao levantar o celular.

[Instalação offline](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.3.0/Vista-Lab-Chimera-b2a13e8.zip) · Coloque o ZIP sem extrair ao lado do Vista antes de escolher Instalar Chimera.

#### Atualizações independentes do SonicRaT

Se você já usa o Laboratório, abra **Comunidade → Laboratório → Atualizar SonicRaT**. Compare [2d0f590 → bdb4c1e](https://github.com/SonicRaT/LumeGX-RDNA1/compare/2d0f590...bdb4c1e) e confirme a troca. A nova versão simplifica os cálculos de shaders e evita carregar dados de vértices sem uso. Você pode voltar ao motor anterior. As duas versões usam os mesmos saves de teste, controles e mods, com caches de shaders separados.

O Vista consulta um catálogo assinado. Alterações no código aparecem como notícias até que haja um pacote compatível. Para atualizar a versão base offline, coloque o [ZIP bdb4c1e](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.2.0/Vista-Lab-SonicRaT-bdb4c1e.zip) ao lado do Vista.

**Primeira vez no Laboratório?**

- Abra **Comunidade → Laboratório** com **Ctrl+8** para testar as melhorias de [SonicRaT](https://github.com/SonicRaT/LumeGX-RDNA1/commit/2d0f5907cdf52a08c047a23086387227fb162093) em uma pasta separada. **Jogar** pela tela inicial continua abrindo o port oficial.
- O [ZIP opcional](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.1.0/Vista-Lab-SonicRaT-2d0f590.zip) contém uma compilação experimental da comunidade. Instale pelo Laboratório ou selecione o ZIP ali. O Vista verifica o SHA-256. O código de terceiros é executado com suas permissões do Windows. Ative apenas mods confiáveis.
- Os saves e controles são copiados uma vez. Com o jogo fechado, confira os slots alterados antes de transferir o progresso para o oficial. Restaurar recupera a pasta inteira do último backup. Ambas as ações salvam primeiro uma cópia local em **Vista-Lab/Backups**.
- Nas versões 3.0.1 a 3.2.0, procure atualizações em **Ferramentas** e escolha Vista. A instalação do experimento é opcional.

![Laboratório e transferência manual do progresso](Lab-pt.png)

### Instalação

**Launcher independente para LumeGX RDNA 1 no Windows x64.** Você precisa da sua cópia do jogo e de uma instalação do port com a estrutura do LumeGX 1.0.8 Beta 3.

1. Baixe o [ZIP da comunidade](https://github.com/dgm21/LumeGX-Vista/releases/download/v3.3.0/LumeGX-Vista-Community-3.3.0.zip), extraia os arquivos e feche o jogo e o launcher.
2. Copie apenas `LumeGX Vista.exe` para a pasta onde fica `LumeGX Launcher.exe`. Mantenha o launcher original e a pasta `bin`.
3. Abra o Vista, escolha o idioma na barra superior e confira a pasta em **Jogo**. O Vista usa suas configurações atuais.

Em **Ferramentas** (Ctrl+6), escolha o canal estável ou inclua betas do port. Cada instalação pede confirmação. Em **Comunidade** (Ctrl+7), acompanhe mudanças, forks e relatos de outros jogadores. Se você usa a versão 3.0.0, copie a 3.3.0 uma vez para ativar o canal de atualizações do Vista.

## Updates and privacy

- The engine and the launcher have separate channels. Engine updates come from [gabztoo/LumeGX-RDNA1](https://github.com/gabztoo/LumeGX-RDNA1/releases). Vista updates come from [dgm21/LumeGX-Vista](https://github.com/dgm21/LumeGX-Vista/releases).
- With checks enabled in Tools, Vista checks at startup and hourly while open with the game closed. Dismissed badges are stored locally in LumeVista.seen. The updater checks the SHA-256 supplied with the download. It saves affected files under `Vista-backups` before replacement. Keep that folder for rollback.
- Community uses public GitHub data. Optional component downloads contact their providers. The translation link opens public release notes with Google Translate.
- Screenshots use demonstration data. Vista contains only the launcher, source and notices. The optional Lab ZIP includes the experimental engine, shaders, license, build notes and corresponding source. Neither download contains game data, personal settings, saves or mods. Remove personal identifiers before sharing logs.

## Source and credits

[Source code](Source.zip) · [Build guide](BUILD.md) · [GPL-3.0-or-later](LICENSE) · [Third-party notices](THIRD-PARTY.txt)

Derived from [gabztoo/LumeGX-RDNA1](https://github.com/gabztoo/LumeGX-RDNA1) v1.0.8-beta.2 and the [Clancy launcher](https://github.com/ka1qux/clancy-larp). Vista adds a redesigned interface, AI-assisted illustrations, localization, community activity, version checks and recovery. Distributed without warranty.

The optional Community Lab builds are based on [SonicRaT’s rat-speed branch](https://github.com/SonicRaT/LumeGX-RDNA1/commit/2d0f5907cdf52a08c047a23086387227fb162093) and [revision bdb4c1e](https://github.com/SonicRaT/LumeGX-RDNA1/commit/bdb4c1e8bd9f83b121325a6721d6c2f7ac799808). Each Lab ZIP includes its source, license and build instructions.

Intro and clipboard support adapted from [LumeGX PR #37 by devilchao0](https://github.com/gabztoo/LumeGX-RDNA1/pull/37).
