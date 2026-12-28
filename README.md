# SegaSonic The Hedgehog U (Wii U port, beta)

**[English](#english) · [Español](#español)**

## English

An unofficial Wii U version of *SegaSonic The Hedgehog*, SEGA's 1993 arcade game. It runs natively, without an
emulator, and is based on version 1.5.0 of [segasonic-port](https://github.com/cheviman/segasonic-port), the PC port
by Sebastian Toyos (cheviman).

> **This is a beta.** Expect bugs, and please [report them](#reporting-a-bug).
>
> **You need your own copy of the game.** The ROM and the game's data are not included, and requests for them will not
> be answered.

### What is in this beta

**START GAME** plays the opening and the first level, **Volcanic Vault**. After its results you go back to the title
screen. BETA VERSION blinks at the top of the screen.

- 16:9 picture on the TV, with the same picture on the GamePad, so you can play with the TV off.
- The GamePad's touch screen works as the arcade's trackball. You can also hold ZL or ZR and tilt the GamePad.
- Up to three players on one console.

### Coming in the full version

TIME ATTACK, MULTIPLAYER, MODE and OPTIONS are on the menu, but they are locked in this beta. The full version is
planned to have:

- All the levels.
- New modes: **MIRROR**, **GHOST** (race your best run), **NO FALLS** (one life bar, no continues), **DARK** and
  **VERSUS** (most rings wins each stage).
- TIME ATTACK and STAGE SELECT, from the PC port.
- 15 achievements. Earning them all unlocks **GALLERY**, with the game's sprites, music and voices.
- OPTIONS, to change the buttons, the picture and the difficulty.

### What you need

- A Wii U with [Aroma](https://aroma.foryour.cafe/).
- Your own ROM set: MAME's `sonic.zip`, *SegaSonic The Hedgehog*, **Japan, rev. C**. Other versions do not work.
- About 20 MB free on the SD card.

### Installing

1. Download `SegaSonic-Beta.wuhb` from this repository's [Releases](../../releases) and copy it to `wiiu/apps/` on the
   Wii U's SD card.
2. In `wiiu/apps/`, create a folder called `SegaSonic` if it is not there, and put your `sonic.zip` in it. Do not unzip
   it.

   ```
   SD card
   └── wiiu
       └── apps
           ├── SegaSonic-Beta.wuhb
           └── SegaSonic
               └── sonic.zip
   ```

3. Start the Wii U with Aroma and open SegaSonic Beta from the Wii U Menu.
4. The first time, the game prepares its graphics and shows a progress bar. Do not turn off the console. When it
   finishes, the game starts.

This creates `segasonic.assets` in the same folder, and later starts use that file. The game never changes or deletes
your `sonic.zip`; once `segasonic.assets` is there, you can remove it from the card.

**Do not share** `sonic.zip` or `segasonic.assets`, or attach them to a bug report.

#### If a message appears instead of the game

| Message | What to do |
|---|---|
| The graphics were not found, or cannot be read | Check that your file is at `wiiu/apps/SegaSonic/sonic.zip`. |
| This sonic.zip cannot be used | It is another version, or files are missing. It must be MAME's set, Japan, rev. C. |
| The graphics could not be saved | Unlock the SD card or free 20 MB, and open the game again. |

Press HOME to leave the message.

#### Preparing the file on a computer instead

If you already use the [PC port](https://github.com/cheviman/segasonic-port/releases) (1.5.0), you can copy its
`segasonic.assets` to `wiiu/apps/SegaSonic/` in place of `sonic.zip`. The PC port creates it the first time it opens:

- Windows: beside the game
- Linux: `~/.local/share/SegaSonic`
- macOS: `~/Library/Application Support/SegaSonic`

#### Updating

To update, replace `SegaSonic-Beta.wuhb`. What the game saves is in the `SegaSonic` folder and stays there.

#### Playing in Cemu

The game is made for the Wii U, but it also opens in [Cemu](https://cemu.info), the Wii U emulator for PC. It has been
tried with version 2.6. You still need your own `sonic.zip`.

1. In Cemu, choose **File > Open Cemu folder**. Inside it, open the `sdcard` folder, or create it if it is not there.
   Cemu uses it as the console's SD card.
2. Put your file at `sdcard/wiiu/apps/SegaSonic/sonic.zip`, creating the folders that are missing.
3. Choose **File > Load** and open `SegaSonic-Beta.wuhb`. It can be in any folder.
4. Set up your controller in **Options > Input settings**, as a Wii U GamePad.

The first start prepares the graphics, as on the console. The settings and `segasonic.log` are also in
`sdcard/wiiu/apps/SegaSonic/`. On a slow PC, the game can run below full speed and the music can slow down.

### Controls

| Action | GamePad, Pro Controller | Wii Remote on its side |
|---|---|---|
| Move | Left stick or D-pad | D-pad |
| Jump, accept | A | 2 |
| Back (menus) | B | 1 |
| Start, pause | + | + |

- **GamePad only:** slide a finger on the touch screen, or hold ZL or ZR and tilt.
- A Wii Remote also works with a Nunchuk or a Classic Controller.
- Turn on your controllers before opening the game. They become players 1 to 3 in order, and the GamePad takes the next
  free place. With no other controller, the GamePad is player 1.
- The buttons cannot be changed in this beta.
- Leave the game with the HOME button.

### Known issues

- Demanding scenes can drop frames.
- If you leave the title screen alone, the automatic demos show other levels. They cannot be played in this beta.
- Some objects can appear suddenly near the sides of the 16:9 picture.
- Not every recent change has been tested in depth on a real console yet.

### Reporting a bug

1. Open the game once, so that it creates its settings file.
2. On the SD card, open `wiiu/apps/SegaSonic/segasonic.ini` and add this line:

   ```
   Log = true
   ```

3. Repeat what caused the bug, then close the game.
4. Open an [issue](../../issues). Say what happened, at what point in the game, with which controllers, and whether you
   play on a Wii U or in Cemu. Attach `segasonic.log`, from that same folder.

Please report Wii U problems here, not to the PC port's author.

### Credits

- Original game: SEGA, 1993.
- Decompilation and PC port: Sebastian Toyos ([cheviman](https://github.com/cheviman)).
- Wii U version, and the first-start music: [ibloxing-ui](https://github.com/ibloxing-ui).
- First-start background: edited by ibloxing-ui from the emblem on the arcade's title screen, by SEGA.
- Button pictures: [Kenney](https://kenney.nl).
- First-start fonts: Lilita One, by Juan Montoreano, and [Nunito](https://github.com/googlefonts/nunito), by The Nunito
  Project Authors.
- Built with [devkitPro](https://devkitpro.org), [wut](https://github.com/devkitPro/wut) and
  [SDL](https://www.libsdl.org). Emulation reference: [MAME](https://www.mamedev.org) and
  [ymfm](https://github.com/aaronsgiles/ymfm).

### Legal

This is a free fan project. It is not affiliated with or endorsed by SEGA, Nintendo or the author of the PC port. SEGA
and *SegaSonic The Hedgehog* are trademarks of SEGA. Wii U is a trademark of Nintendo.

The port's code is under the BSD 3-Clause License, in [LICENSE](LICENSE). That license does not cover the original game,
its characters or its logos. The licenses of the other software it uses are in
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

---

## Español

Versión no oficial para Wii U de *SegaSonic The Hedgehog*, el arcade de SEGA de 1993. Funciona de forma nativa, sin
emulador, y está basada en la versión 1.5.0 de [segasonic-port](https://github.com/cheviman/segasonic-port), el port de
PC de Sebastian Toyos (cheviman).

> **Esto es una beta.** Puede tener fallos; si encuentras alguno, [avísanos](#avisar-de-un-fallo).
>
> **Necesitas tu propia copia del juego.** La ROM y los datos del juego no están incluidos, y no se responderá a quien
> los pida.

### Qué trae esta beta

**START GAME** juega la apertura y el primer nivel, **Volcanic Vault**. Después de los resultados vuelves a la pantalla
de título. BETA VERSION parpadea en la parte de arriba de la pantalla.

- Imagen 16:9 en la TV y la misma imagen en el GamePad, así que puedes jugar con la TV apagada.
- La pantalla táctil del GamePad funciona como el trackball del arcade. También puedes mantener ZL o ZR e inclinar el
  GamePad.
- Hasta tres jugadores en una consola.

### Qué llegará en la versión completa

TIME ATTACK, MULTIPLAYER, MODE y OPTIONS salen en el menú, pero en esta beta están bloqueados. Para la versión completa
están previstos:

- Todos los niveles.
- Modos nuevos: **MIRROR** (espejo), **GHOST** (compite contra tu mejor recorrido), **NO FALLS** (una sola barra de
  vida, sin continuar), **DARK** (a oscuras) y **VERSUS** (cada fase la gana quien junta más anillos).
- TIME ATTACK y STAGE SELECT, del port de PC.
- 15 logros. Al conseguirlos todos se abre **GALLERY**, con los sprites, la música y las voces del juego.
- OPTIONS, para cambiar los botones, la imagen y la dificultad.

### Qué necesitas

- Una Wii U con [Aroma](https://aroma.foryour.cafe/).
- Tu propia ROM: el `sonic.zip` de MAME, *SegaSonic The Hedgehog*, **Japón, rev. C**. Otras versiones no sirven.
- Unos 20 MB libres en la SD.

### Cómo instalarlo

1. Descarga `SegaSonic-Beta.wuhb` desde [Releases](../../releases), en este repositorio, y cópialo en `wiiu/apps/`, en la
   SD de la Wii U.
2. Dentro de `wiiu/apps/`, crea una carpeta llamada `SegaSonic`, si no existe, y pon ahí tu `sonic.zip`. No lo
   descomprimas.

   ```
   Tarjeta SD
   └── wiiu
       └── apps
           ├── SegaSonic-Beta.wuhb
           └── SegaSonic
               └── sonic.zip
   ```

3. Enciende la Wii U con Aroma y abre SegaSonic Beta desde el menú de Wii U.
4. La primera vez, el juego prepara los gráficos y muestra una barra de progreso. No apagues la consola. Al terminar,
   empieza el juego.

Así se crea `segasonic.assets` en la misma carpeta, y las siguientes veces el juego usa ese archivo. El juego nunca
cambia ni borra tu `sonic.zip`; cuando ya exista `segasonic.assets`, puedes quitarlo de la SD.

**No compartas** `sonic.zip` ni `segasonic.assets`, ni los adjuntes al avisar de un fallo.

#### Si sale un mensaje en lugar del juego

| Mensaje | Qué hacer |
|---|---|
| No se encontraron los gráficos, o no se pueden leer | Revisa que tu archivo esté en `wiiu/apps/SegaSonic/sonic.zip`. |
| Este sonic.zip no sirve | Es otra versión o le faltan archivos. Debe ser el de MAME, Japón, rev. C. |
| No se pudieron guardar los gráficos | Desbloquea la SD o libera 20 MB, y abre el juego de nuevo. |

Para salir del mensaje, pulsa HOME.

#### Preparar el archivo en un PC

Si ya usas el [port de PC](https://github.com/cheviman/segasonic-port/releases) (1.5.0), puedes copiar su
`segasonic.assets` en `wiiu/apps/SegaSonic/` en lugar del `sonic.zip`. El port de PC lo crea la primera vez que se abre:

- Windows: junto al juego
- Linux: `~/.local/share/SegaSonic`
- macOS: `~/Library/Application Support/SegaSonic`

#### Actualizar

Para actualizar, reemplaza `SegaSonic-Beta.wuhb`. Lo que guarda el juego está en la carpeta `SegaSonic` y se
conserva.

#### Jugar en Cemu

El juego está hecho para la Wii U, pero también se abre en [Cemu](https://cemu.info), el emulador de Wii U para PC. Se
ha probado con la versión 2.6. También necesitas tu propio `sonic.zip`.

1. En Cemu, elige **File > Open Cemu folder** (abrir la carpeta de Cemu). Dentro, abre la carpeta `sdcard`, o créala si
   no está. Cemu la usa como la tarjeta SD de la consola.
2. Pon tu archivo en `sdcard/wiiu/apps/SegaSonic/sonic.zip`, creando las carpetas que falten.
3. Elige **File > Load** (cargar) y abre `SegaSonic-Beta.wuhb`. Puede estar en cualquier carpeta.
4. Configura tu mando en **Options > Input settings** (ajustes de entrada), como Wii U GamePad.

La primera vez se preparan los gráficos, igual que en la consola. Los ajustes y `segasonic.log` también quedan en
`sdcard/wiiu/apps/SegaSonic/`. En un PC lento, el juego puede ir por debajo de su velocidad y la música puede ralentizarse.

### Controles

| Acción | GamePad, Pro Controller | Wii Remote de lado |
|---|---|---|
| Moverse | Stick izquierdo o cruceta | Cruceta |
| Saltar, aceptar | A | 2 |
| Volver (menús) | B | 1 |
| Empezar, pausar | + | + |

- **Solo en el GamePad:** desliza un dedo por la pantalla táctil, o mantén ZL o ZR e inclínalo.
- El Wii Remote también funciona con Nunchuk o Classic Controller.
- Enciende los mandos antes de abrir el juego. Serán los jugadores 1 a 3 en su orden, y el GamePad ocupa el siguiente
  lugar libre. Si no hay otro mando, el GamePad es el jugador 1.
- En esta beta no se pueden cambiar los botones.
- Para salir del juego, usa el botón HOME.

### Fallos conocidos

- En las escenas más pesadas puede bajar el rendimiento.
- Si dejas quieta la pantalla de título, las demos automáticas muestran otros niveles. En esta beta no se pueden jugar.
- Algunos objetos pueden aparecer de golpe cerca de los lados de la imagen 16:9.
- No todos los cambios recientes se han probado a fondo todavía en una consola real.

### Avisar de un fallo

1. Abre el juego una vez, para que cree su archivo de ajustes.
2. En la SD, abre `wiiu/apps/SegaSonic/segasonic.ini` y añade esta línea:

   ```
   Log = true
   ```

3. Repite lo que causó el fallo y cierra el juego.
4. Abre un [issue](../../issues). Cuenta qué pasó, en qué parte del juego, con qué mandos y si juegas en una Wii U o en
   Cemu. Adjunta `segasonic.log`, que está en esa misma carpeta.

Avisa aquí de los problemas de la versión de Wii U, no al autor del port de PC.

### Créditos

- Juego original: SEGA, 1993.
- Decompilación y port de PC: Sebastian Toyos ([cheviman](https://github.com/cheviman)).
- Versión de Wii U y música del primer arranque: [ibloxing-ui](https://github.com/ibloxing-ui).
- Fondo del primer arranque: edición de ibloxing-ui sobre el emblema de la pantalla de título del arcade, de SEGA.
- Dibujos de los botones: [Kenney](https://kenney.nl).
- Letras del primer arranque: Lilita One, de Juan Montoreano, y [Nunito](https://github.com/googlefonts/nunito), de The
  Nunito Project Authors.
- Hecho con [devkitPro](https://devkitpro.org), [wut](https://github.com/devkitPro/wut) y
  [SDL](https://www.libsdl.org). Referencia de emulación: [MAME](https://www.mamedev.org) y
  [ymfm](https://github.com/aaronsgiles/ymfm).

### Aviso legal

Este es un proyecto gratuito hecho por fans. No está afiliado a SEGA, a Nintendo ni al autor del port de PC, ni cuenta
con su respaldo. SEGA y *SegaSonic The Hedgehog* son marcas de SEGA. Wii U es una marca de Nintendo.

El código del port usa la licencia BSD de 3 cláusulas, en [LICENSE](LICENSE). Esa licencia no cubre el juego original,
sus personajes ni sus logos. Las licencias del resto del software que utiliza están en
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
