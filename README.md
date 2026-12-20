# Tlacuache para Android

Gestor de archivos para Android hecho para aprovechar la pantalla: **en tablet trabajas con dos paneles lado a lado**, copias o mueves de uno a otro con un toque y ves de un vistazo qué tan reciente es cada archivo. También funciona en el teléfono y en **modo escritorio** (Samsung DeX y el escritorio de Pixel) con teclado y mouse. Es el port de [Tlacuache para Linux](https://github.com/RicardoMonroy/Tlacuache) y comparte con él su lógica, sus temas y su `config.toml`.

Sin root, sin anuncios, sin rastreadores y sin Google Play Services.

![Tlacuache en una tablet: barra lateral, dos paneles con lista y miniaturas, y la franja Copiar/Mover en medio](docs/capturas/tablet-dual.png)

## Optimizado para tablets

La tablet no es un teléfono grande: Tlacuache cambia de distribución según el ancho de la ventana, no según el dispositivo, y cada distribución está pensada para su tamaño.

- **Dos paneles de verdad.** En horizontal ves la barra lateral fija y dos carpetas a la vez; en medio, la franja **Copiar →** y **Mover →** manda la selección al otro panel con un toque. La franja también es el divisor: arrástrala para dar más espacio a un lado.
- **Vertical sin perder nada.** Al girar la tablet la barra lateral pasa a un riel de íconos y siguen los dos paneles; ninguno baja de 400 dp para que la ruta y los botones se lean completos.
- **Lista o miniaturas por pestaña.** Un panel puede mostrar la lista con tamaño y edad mientras el otro enseña las fotos, videos y PDF como miniaturas.
- **Táctil primero, teclado y mouse cuando los conectas.** Filas de 48 dp con el dedo y de 32 dp con mouse, arrastrar y soltar entre paneles, carpetas, la barra lateral y otras apps en pantalla dividida, atajos de teclado y varias ventanas.
- **Rápido en hardware de gama media.** En la tablet de pruebas (Lenovo Tab P11 Pro, Android 11) arranca en frío en ~530 ms y desplaza 1000 miniaturas a 60 fps. Las cifras están en [docs/PRD.md](docs/PRD.md#6-requisitos-no-funcionales).

| Selección y copia al otro panel | Tablet en vertical |
|---|---|
| ![Dos archivos seleccionados en el panel A con la franja Copiar/Mover activa](docs/capturas/tablet-seleccion.png) | ![Tablet en vertical: riel de íconos a la izquierda y dos paneles](docs/capturas/tablet-vertical.png) |

## En el teléfono

En un teléfono se ve un panel a la vez y el alternador **A | B** cambia entre los dos, cada uno con sus pestañas. Al seleccionar, la barra inferior dice a dónde va todo: «Copiar a B», «Mover a B».

| Miniaturas | Barra lateral | Selección |
|---|---|---|
| ![Fotos en cuadrícula en el teléfono](docs/capturas/telefono-iconos.png) | ![Cajón con lugares, favoritos y volúmenes](docs/capturas/telefono-cajon.png) | ![Dos PDF seleccionados con la barra Copiar a B, Mover a B, Compartir y Papelera](docs/capturas/telefono-seleccion.png) |

## Temas

Los cinco temas de Tlacuache para Linux (Nord, Consola, Claro, Cyberpunk y Talavera) y los que tú escribas en TOML. Cambian en vivo y pueden seguir el modo claro u oscuro del sistema.

| Talavera | Consola |
|---|---|
| ![Tema Talavera, claro, en la tablet](docs/capturas/tablet-talavera.png) | ![Tema Consola, estilo terminal, en la tablet](docs/capturas/tablet-consola.png) |

## Qué hace

- Uno o dos paneles con pestañas; ruta con migas o escrita a mano con autocompletado; filtro rápido al escribir; ocultos con Ctrl+H.
- Orden por nombre, tamaño, fecha o edad; la **edad** de cada archivo se ve con un color (horas, días, semanas, meses, años).
- Copiar, mover, renombrar, crear carpetas y archivos en una cola en segundo plano con notificación, velocidad, tiempo restante, conflictos y **Deshacer**.
- **Papelera propia**: borrar no es definitivo hasta vaciarla o pasados 30 días. Las carpetas del sistema no se pueden mover ni borrar.
- Barra lateral con lugares, favoritos en grupos y volúmenes (interno, SD, USB) con su espacio libre.
- Abrir, Abrir con… y Compartir con las apps del teléfono; arrastrar archivos hacia otras apps y desde ellas.
- Al reabrir vuelven tus paneles, pestañas, vista y orden.
- Accesible con TalkBack ([checklist](docs/ACCESSIBILITY.md)).

La guía completa, con gestos y atajos, está en [docs/GUIA.md](docs/GUIA.md).

## Instalar

Descarga el APK de la [última versión](https://github.com/RicardoMonroy/TlacuacheAndroid/releases/latest):

- `tlacuache-…-arm64-v8a.apk` para casi cualquier teléfono o tablet de los últimos años.
- `armeabi-v7a` para equipos de 32 bits y `x86_64` para emuladores y Chromebooks.

Requiere Android 10 o posterior. Al abrirla por primera vez pide acceso a los archivos: sin él no puede mostrar tus carpetas. Nada sale de tu dispositivo.

## Compilar

Requisitos: JDK 17, Android SDK (plataforma 37, build-tools 36) con `sdk.dir` en `local.properties` o `ANDROID_HOME`, Rust con `cargo-ndk` y el NDK 28.

```bash
./gradlew assembleDebug
./gradlew installDebug   # con un dispositivo conectado por adb
scripts/check.sh         # formato, clippy, lint, ktlint y pruebas
```

Para publicar una versión firmada, ver [docs/RELEASE.md](docs/RELEASE.md).

## Documentación

- [docs/GUIA.md](docs/GUIA.md): cómo se usa en tablet, teléfono y modo escritorio.
- [docs/PRD.md](docs/PRD.md): qué construimos, qué no y las cifras de rendimiento.
- [docs/UI_SPEC.md](docs/UI_SPEC.md): layouts, gestos, atajos y modo escritorio.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): módulos, puente con el core en Rust, almacenamiento y operaciones.
- [docs/DECISIONS.md](docs/DECISIONS.md): decisiones de arquitectura.
- [docs/ROADMAP.md](docs/ROADMAP.md): lo hecho y lo que sigue.
- [CHANGELOG.md](CHANGELOG.md): cambios por versión.

## Licencia

GPL-3.0-or-later. Ver [LICENSE](LICENSE).
