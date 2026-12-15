# fernet-con-coca 0.0.1

Build local de VODKA (skuza-oss/vodka, GPL-3.0-or-later) para jugar con teclado y mouse.
Base: **VODKA v0.7.2** (`eeb86ae`). El primer commit es la 0.7.2 tal cual; los siguientes son nuestros cambios.

## Qué agrega sobre la 0.7.2

**Controles (bindings.ini)**
- LmbMelee / MeleeGrab: golpe con clic izquierdo, agarre con Mouse5, golpes durante el agarre.
- Ruedas: WheelTabs, WheelConfirm, WheelConsume, WheelNextTab, RadioWheelWS.
- Mapa: MapSwapAX, MenuMouse = map.
- Menús: MenuConfirm (Espacio = A), MenuBack (Ctrl = B), etiquetas de teclas corregidas.
- Minijuegos: WheelPressure (ganzúa, sierra, taladro), ScriptedTriggerRamp (gimnasio), SpamKey (Espacio en toques rápidos).
- Cerradura de puertas (control RT 0x07b8beaf) y sierra: el clic izquierdo pasa directo como gatillo.

**Imagen**
- `frame_warp`: off / on / aim / on+fg / aim+fg (Reflex 2, solo al apuntar opcional), visible en F10 y el launcher.
- `depth_of_field`: off / suave / media / on (suave y media limitan el desenfoque a 6 y 12 px).
- `upscaler_mode`: nuevo "extra quality" (88 %).
- `rain_fix` de VODKA 0.7.4 (solo la parte de clima; sin los cambios de barreras de GPU).

**Launcher**
- Muestra las opciones nuevas.
- No busca actualizaciones al abrir (el botón manual sigue).

## Compilar

- vodka.exe: `RUSTFLAGS='-C target-cpu=x86-64-v3' cargo build --release --locked -p larp --target x86_64-pc-windows-msvc`
- launcher: `pnpm --dir launcher install --frozen-lockfile && pnpm --dir launcher run build`, después `cargo build --release --locked` en `launcher/src-tauri`.

Instalar copiando `vodka.exe` y `vodka-launcher.exe` (renombrar `larp-launcher.exe`) en la carpeta de VODKA, con el juego y el launcher cerrados.
