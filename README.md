# Port Launcher

Un solo lugar para instalar y abrir los ports de moportor6, en **Android** y en **Windows**, sin internet una vez instalados.

| Juego | Android | Windows |
|---|---|---|
| PokéIsaac | ✅ | ✅ |
| PokéDive | ✅ | ✅ |
| DB Survivors | ✅ | ✅ |
| PokéSurvivor | ✅ | ✅ |
| One Piece Survivor | ✅ | ✅ |
| PokéBonk Lite | ✅ | ✅ |
| Pokémon Overlord | ✅ | ✅ |
| WizardsAndGuns Survivor | ✅ | — |
| MagicCraft Survivors | ✅ | ✅ |
| Animon Survivor | ✅ | ✅ |
| Warcraft Survivor | ✅ | ✅ |
| Ragnarok Survivor | ✅ | ✅ |
| Brechas Survivor | ✅ | ✅ |
| D2 Resurrected Survivor | ✅ | ✅ |
| Sacred Survivor | ✅ | ✅ |
| L2 Survivors High Five | ✅ | ✅ |
| Pokédex Idle | ✅ | — |

## Cómo funciona

- **El catálogo** es `catalogo.json`. El launcher lo lee de este repo cada vez que se abre (y guarda una copia para
  cuando no hay internet), así que para añadir un juego nuevo basta con editarlo: no hace falta otra versión del launcher.
- De cada juego mira la **última versión publicada** en su repo (Releases de GitHub). Los que publican en una rama
  en vez de Releases (WizardsAndGuns, MagicCraft, Animon) llevan `rama` en el catálogo: la versión sale del manifiesto
  de su actualizador y la APK base de la rama; el launcher la instala y el juego se pone al día solo.
- **Android:** baja la APK directamente al instalador de Android (sin ocupar espacio extra) y la instala; Android pide
  confirmar cada instalación y, la primera vez, permitir que el launcher instale apps. Después cada port se actualiza
  solo con su propio actualizador.
- **Windows:**
  - Juegos web (PokéIsaac, PokéDive, DB Survivors, PokéSurvivor, One Piece Survivor): la primera vez baja la APK, que ya trae el juego
    completo, y saca de ella la carpeta del juego. En las siguientes versiones baja **solo los archivos que cambiaron**
    (con su huella SHA-256). Cada juego se abre en su ventana, con sus partidas aparte; F11 = pantalla completa.
  - Warcraft, Ragnarok y Brechas también son web; si un archivo viene en un `paquete-NN.zip` de la versión, lo saca de ahí.
  - PokéBonk, Pokémon Overlord, MagicCraft y Animon: baja su ZIP de Windows, lo descomprime y abre el `.exe`
    (MagicCraft baja además su `.pck`). PokéBonk, MagicCraft y Animon se actualizan solos; Overlord, desde el launcher.
  - D2, Sacred y L2: baja su `.exe` portátil y lo abre; se actualiza desde el launcher.
  - Al desinstalar un juego web se borran sus archivos, pero no sus partidas.
- Nada abre páginas de fuera: ni el launcher ni los juegos.
- **Actualizaciones de los juegos:** cada tarjeta dice qué versión tienes y cuál es la nueva; «Novedades» enseña las
  notas de todas las versiones que te faltan (las de GitHub) y desde ahí se actualiza. Arriba, «Actualizar N juegos»
  los pone todos al día de una vez. En Android, abrir el juego también vale: su actualizador baja solo lo que cambió.
- **Actualizaciones automáticas, como la Play Store** (⚙ Ajustes, activadas de serie): al abrir el launcher pone al
  día los juegos con versión nueva, sin preguntar. En Android, además, lo revisa cada ~6 h en segundo plano (con wifi si
  está marcado «Solo con wifi») y avisa con una notificación. En Android 12+ los juegos que instaló el launcher se
  actualizan sin pedir confirmación; los instalados de otra forma la piden una sola vez. Después enseña una ventana
  con todo lo que cambió en cada juego actualizado (también si fue en segundo plano). El launcher también se actualiza solo.
- **Benchmark (⚡):** unos 30 s de pruebas en el mismo motor que usan los juegos: pantalla (Hz reales), 2D (sprites
  como un survivor), 3D (WebGL, como PokéBonk) y procesador (enemigos con colisiones). Enseña la ficha del teléfono
  (modelo, procesador, GPU, RAM, pantalla, Android, espacio libre), una puntuación (1000 ≈ gama media), los FPS
  estimados de cada juego y los ajustes recomendados con los nombres de su menú. Guarda las últimas 10 pruebas.
  La carga de cada juego está en `catalogo.json` → `bench` (`d2` sprites, `d3` objetos 3D, `cpu` entidades,
  `max` tope de FPS, `ajustes` por nivel `alto`/`medio`/`bajo`), así que se puede afinar sin sacar otra versión.
- **Juegos web en Windows:** la pantalla completa del juego es la de la ventana: Escape abre el menú del juego sin
  salir de pantalla completa (se sale con F11 o con el botón del juego). El launcher usa la tarjeta gráfica potente
  en portátiles con dos GPU y fuerza la aceleración aunque el driver esté en la lista negra de Chromium.
- **Windows:** «Acceso directo» crea en el escritorio un icono que abre ese juego sin pasar por la lista.
- **El launcher se actualiza a sí mismo:** avisa al abrirlo y abajo está «Buscar actualización del launcher», con su
  versión, la nueva y sus novedades.
- Icono: una Poké Ball (los ports de Pokémon) con una Esfera del Dragón de botón (DB Survivors); se genera con
  `tools/icono.py`.

## Añadir un juego al catálogo

```json
{
  "id": "nuevo",
  "nombre": "Nombre",
  "desc": "Una línea.",
  "repo": "moportor6-art/Repo",
  "android": { "paquete": "com.ejemplo.app", "apk": "\\.apk$", "version": "nombre" },
  "windows": { "tipo": "web", "apk": "\\.apk$", "dentro": "assets/www", "raw": "web", "inicio": "index.html" }
}
```

- `apk` / `zip`: expresión para elegir el archivo de la versión publicada.
- `version` (Android): `nombre` si la etiqueta (`v0.7`) es igual al versionName de la app; `codigo` si el número de la
  etiqueta (`build-49`, `v178`) es su versionCode.
- `dentro`: carpeta del juego dentro de la APK; `raw`: la misma carpeta en el repo (para bajar solo lo que cambia,
  con el `contenido.json` de cada versión).
- Para un juego con su propio `.exe`: `"windows": { "tipo": "zip", "zip": "…\\.zip$", "exe": "Juego.exe" }`
  (`"extras": ["…\\.pck$"]`: archivos de la versión que van junto al `.exe`). Un solo `.exe` portátil:
  `"windows": { "tipo": "exe", "archivo": "…\\.exe$" }`.
- `base` (Android, con `codigo`): lo que el versionCode suma al número de la etiqueta.
- Sin Releases: `"rama": { "tag": "build-<versionCode>", "manifiesto": "<url del manifiesto.json>", "archivos": [{ "nombre", "url", "tam" }] }`.
- Sin versión de Windows: `"windows": null`. El icono va en `ui/iconos/<id>.png`.

## Estructura

| Carpeta | Qué hay |
|---|---|
| `ui/` | La interfaz, la misma en Android y Windows |
| `android/` | App de Android (WebView + instalador) |
| `desktop/` | App de Windows (Electron) |
| `.github/workflows/compilar.yml` | Compila las dos y las publica como versión `v<VERSION>` |

## Probar en el PC

```
cd desktop
npm install
npm start
```
