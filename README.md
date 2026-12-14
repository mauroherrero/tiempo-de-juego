[README.md](https://github.com/user-attachments/files/36327785/README.md)
# Tiempos de juego · Hockey

Aplicación web para registrar el tiempo que juega cada jugador en un partido de hockey. Funciona en el navegador y se instala como app (PWA) en tablet, teléfono y PC. No necesita servidor ni cuenta: los datos se guardan en el propio dispositivo.

## Modalidades

| Modalidad | Esquema | Máx. convocados | Duración |
|---|---|---|---|
| Hierba 7:7 (alevín) | P-3-3, medio campo | 12 | 2×25' o 4×15' |
| Sala | P-2-1-2, en dado | 12 | 2×20' o 4×10' |
| Hierba 9:9 | P-3-3-2, 3/4 de campo | 16 | 2×25' o 4×15' |
| Hierba 11:11 | P-4-3-3 | 18 | 2×25' o 4×15' |

El máximo de 12 en alevín lo confirmó el entrenador. La app no aplica otras reglas de competición (mínimos de tiempo, jugadores de categorías inferiores, etc.).

## Uso

1. **Equipos:** en *Equipos* se crea cada equipo con su modalidad, nombre y jugadores (dorsal y nombre). Se puede pegar una lista de texto, una línea por jugador (`dorsal nombre`).
2. **Convocatoria:** en *Inicio* se elige el equipo, se marcan los convocados y los porteros, y se indica rival, fecha y duración.
3. **Alineación:** en el partido, tocar un jugador del banquillo lo coloca en el primer hueco libre del campo. Para un cambio, tocar al que sale y al que entra. Dos jugadores del campo intercambian posición al tocarlos en secuencia.
4. **Tiempos:** cada tarjeta muestra el nombre arriba, dorsal y posición debajo, el tiempo total en grande y el tiempo desde el último cambio en pequeño. La altura de la tarjeta no varía.
5. **Acciones:** se elige la acción (gol, asistencia, provoca P.C., tarjeta verde o amarilla) y se toca al jugador. Los goles en contra y las tarjetas del rival se registran sin identificar jugador.
6. **Deshacer:** revierte el último cambio o acción.
7. **Resumen:** tiempo por jugador (vista simplificada) y tiempo por posición (vista detallada). Admite ajustes de ±30 s y notas por jugador.

## Reparto de tiempo

- Los porteros marcados se comparan solo entre sí.
- El resto se compara con el tiempo que le correspondería si todos los jugadores de campo se repartieran los puestos por igual.
- Si no hay portero marcado, todos comparten los puestos.

## Exportar

Desde el resumen y el archivo de partidos:

- **Excel (.xlsx):** hojas *Tiempos* (dorsal, nombre, 1.ª parte, 2.ª parte, total, notas), *Posiciones* y *Partido*.
- **CSV:** separador `;`, con BOM para que Excel lo abra con acentos.

Nombre de archivo: `tiempos_<fecha>_<equipo>_<rival>.xlsx`.

## Instalar

Requiere HTTPS (por ejemplo, GitHub Pages).

1. Subir a un repositorio los archivos de esta carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`.
2. En *Settings → Pages*, publicar la rama `main`, carpeta raíz.
3. Abrir la dirección publicada en Chrome o Edge y elegir *Instalar app* o *Añadir a pantalla de inicio*.

**Actualizar:** sustituir `index.html` en el repositorio y hacer commit. La app instalada carga la versión nueva al abrirla con conexión. Si no cambia, cerrarla del todo y abrirla de nuevo.

## Datos

- Todo se guarda en el almacenamiento local del dispositivo (`localStorage`, clave `tiempos-hockey-v1`).
- Los equipos y partidos **no se sincronizan** entre dispositivos. Cada dispositivo empieza sin equipos.
- Borrar los datos del sitio en el navegador elimina equipos y partidos. Exportar antes a Excel.
- Si se recarga la página con un partido en marcha, el partido queda en pausa. El tiempo se calcula con marcas de hora, y se guarda cada 5 s.

## Diseño

- Tablet (horizontal): campo a la izquierda, banquillo y acciones a la derecha.
- Teléfono (vertical): cabecera en dos filas, campo a todo el ancho, banquillo debajo con scroll y acciones fijas abajo.
- Teléfono (horizontal): campo a la izquierda, banquillo y acciones a la derecha.

## Limitaciones conocidas

- En 11:11 el teléfono muestra las tarjetas muy ajustadas y recorta los nombres largos.
- Las tarjetas se registran, pero no retiran al jugador del campo.
- Los parámetros de duración y de convocados son los indicados arriba.

## Estructura

```
index.html              aplicación completa (HTML, CSS y JS en un archivo)
manifest.webmanifest    datos de instalación
sw.js                   service worker (red primero, caché como respaldo)
icon-192.png
icon-512.png
icon-maskable-512.png
```
