# Guía de uso

Cómo se usa Tlacuache en tablet, teléfono y modo escritorio. Lo técnico (umbrales, tokens, decisiones) está en [UI_SPEC.md](UI_SPEC.md).

## La pantalla según el tamaño

Tlacuache elige la distribución por el **ancho de la ventana**, no por el dispositivo: una tablet en vertical, un teléfono en horizontal y una ventana de escritorio a medio ancho se ven igual. Al girar o redimensionar no se pierden pestañas, selección ni desplazamiento.

| Ventana | Ejemplos | Barra lateral | Paneles |
|---|---|---|---|
| Angosta (< 600 dp) | Teléfono en vertical | Cajón (☰) | Uno a la vez, con el alternador **A \| B** |
| Media (600–840 dp) | Tablet en vertical, plegable abierto | Riel de íconos | Dos, lado a lado |
| Amplia (≥ 840 dp) | Tablet en horizontal, DeX, escritorio de Pixel | Fija; F9 o ☰ la reducen a riel | Dos, lado a lado |

Con poca altura (teléfono en horizontal) el encabezado se reduce a una fila y las pestañas pasan a un botón con su número.

## En la tablet

![Tablet en horizontal con dos paneles](capturas/tablet-dual.png)

- **Panel activo**: el que tocaste por última vez; lo marca una línea de color arriba. Las acciones «al otro panel» van del activo al otro.
- **Franja central**: con algo seleccionado, **Copiar →** y **Mover →** lo mandan al otro panel; la flecha apunta hacia el destino. Arrastra la franja para cambiar el ancho de cada panel.
- **Doble panel** en ⋮ (o F3) apaga el segundo panel cuando quieres una sola lista ancha; el alternador A/B sigue disponible.
- **Pestañas**: + abre una en la carpeta actual; mantén presionada una pestaña para Duplicar o Cerrar las demás, o para arrastrarla a otro lugar de la tira o al otro panel.
- **Lista o íconos**: cada pestaña recuerda su vista (⋮ › Vista de íconos). En íconos se ven miniaturas de fotos, videos y PDF.
- **Pantalla dividida**: abre otra app al lado y arrastra archivos entre las dos.

![Tablet en vertical: riel de íconos y dos paneles](capturas/tablet-vertical.png)

## En el teléfono

- **A | B** cambia de panel; cada uno conserva su carpeta, sus pestañas y su selección.
- **☰** abre la barra lateral: lugares, favoritos, volúmenes y Papelera.
- Con algo seleccionado, la barra inferior ofrece **Copiar a B**, **Mover a B**, **Compartir** y **Papelera**.
- El gesto Atrás cierra lo que esté abierto, luego limpia el filtro, luego sale de la selección y por último regresa en el historial.

## Gestos

| Para | Con el dedo | Con mouse o touchpad |
|---|---|---|
| Abrir | Toque | Doble clic (o Enter) |
| Seleccionar | Mantén presionado; luego cada toque suma o quita | Clic; Ctrl+clic suma o quita; Shift+clic, un rango |
| Menú del elemento | ⋮ en la barra de selección | Clic derecho |
| Arrastrar | Mantén presionado y mueve | Arrastra |
| Subir de carpeta | Gesto Atrás o ↑ | ↑, botones laterales del mouse |

Con el mouse las filas se compactan (32 dp) y con el dedo crecen (48 dp); en Preferencias puedes fijar una de las dos.

**Al soltar** archivos en una carpeta, un favorito o un volumen: en el mismo volumen se mueven y entre volúmenes se copian. Con Ctrl presionado se copian siempre y con Shift se mueven siempre.

## Atajos de teclado

Con un teclado conectado; Meta+/ muestra la lista del sistema.

| Acción | Atajo |
|---|---|
| Escribir la ruta | Ctrl+L |
| Atrás / Adelante / Subir | Alt+← / Alt+→ / Retroceso o Alt+↑ |
| Mover la selección / extenderla | ↑ ↓ / Shift+↑ ↓ |
| Abrir | Enter |
| Filtrar la carpeta | Escribe directamente; Esc limpia |
| Mostrar ocultos | Ctrl+H |
| Recargar | Ctrl+R |
| Vista de lista / íconos | Ctrl+1 / Ctrl+2 |
| Seleccionar todo / nada | Ctrl+A / Esc |
| Copiar / Cortar / Pegar | Ctrl+C / Ctrl+X / Ctrl+V |
| Copiar / Mover al otro panel | F5 / F6 |
| Renombrar | F2 |
| Nueva carpeta / nuevo archivo | F7 o Ctrl+Shift+N / Ctrl+Alt+N |
| Enviar a la papelera / borrar para siempre | Supr / Shift+Supr |
| Deshacer la última operación | Ctrl+Z |
| Cambiar de panel / doble panel | Tab / F3 |
| Barra lateral | F9 |
| Pestaña nueva / cerrar / siguiente / anterior | Ctrl+T / Ctrl+W / Ctrl+Tab / Ctrl+Shift+Tab |
| Ventana nueva | Ctrl+N |
| Preferencias | Ctrl+, |

## Modo escritorio (DeX y escritorio de Pixel)

- Redimensiona la ventana: a partir de 600 dp vuelven los dos paneles.
- **Ventana nueva** (⋮ o Ctrl+N) y **Abrir en ventana nueva** sobre una carpeta. Las ventanas comparten la cola de operaciones, el portapapeles y los favoritos, y puedes arrastrar entre ellas.
- Clic central sobre una pestaña la cierra; Shift+rueda desplaza la ruta y la tira de pestañas.

## Operaciones y Papelera

- Copiar, mover y borrar corren en segundo plano; la notificación y el indicador **▸** muestran el avance, la velocidad y el tiempo restante. Puedes cancelar.
- Si un nombre ya existe, eliges **Reemplazar**, **Combinar** (carpetas), **Omitir** o **Conservar ambos**, y puedes aplicarlo a todos.
- Al terminar, el aviso trae **Deshacer**.
- **Papelera** envía a la papelera propia de Tlacuache: se restaura desde la barra lateral y se vacía sola a los 30 días. **Borrar permanentemente** siempre pide confirmación.
- La raíz de cada volumen, las carpetas estándar (DCIM, Download…) y `Android/` no se mueven, renombran ni borran.

## Temas y preferencias

![Diálogo de temas](capturas/tablet-temas.png)

- ⋮ › **Tema…**: Nord, Consola, Claro, Cyberpunk, Talavera y los tuyos. Con **Seguir al sistema** eliges uno para modo claro y otro para oscuro.
- ⋮ › **Preferencias**: ocultos y doble panel al abrir, preguntar antes de la papelera, vista de las pestañas nuevas, alto de filas y mostrar la carpeta `Android/` (solo lectura).
- **Exportar** e **Importar** `config.toml`: es el mismo archivo de Tlacuache para Linux, así que tus temas y favoritos pasan de una a otra.
