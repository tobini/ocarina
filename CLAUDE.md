# Ocarina Academy

App web para aprender a tocar una **ocarina transversal de 12 agujeros** (por defecto en Do alto). Enseña digitaciones con un diagrama donde los agujeros a tapar brillan en dorado, ordena canciones por dificultad, tiene lecciones paso a paso, afinador con micrófono y reconocimiento de melodías con efectos visuales.

Interfaz y textos en **español rioplatense** (voseo: «tocá», «elegí»).

## Stack y estructura

- Un solo archivo: `index.html` (HTML + CSS + JS vanilla, sin build, sin dependencias). Mantenerlo así salvo que se decida migrar explícitamente.
- Única carga externa: Google Fonts (Cinzel para el título y las notas grandes, Barlow Semi Condensed para encabezados y Barlow para el texto). La app tiene que funcionar bien aunque no carguen.
- Se publica en **GitHub Pages** desde la raíz de `main`. El micrófono necesita HTTPS: funciona en Pages y en `localhost`, no con `file://`.
- Todo el JS está dentro de un único bloque `{ ... }` al final del `<body>`. Respetar ese orden: los datos primero, el render después y los listeners al final.

## Modelo de datos

- **Notas** (`BASE` → `NOTES`): 12 notas, de `A4` a `F6`. Los `id` están escritos como si la ocarina estuviera en Do alto (nota base `C5`, `ROOT = 72`) y son internos.
  - `m` = nota MIDI en Do. `keyOff` traspone (por defecto `0`; Re = `2`): `mm = m + keyOff`, y de ahí salen `f` (Hz) y `es` (nombre en solfeo).
  - Sufijos de nombre: `↓` para la octava grave (debajo de la nota base) y `'` para la aguda.
- **Digitación** (`fg`): array de 12 posiciones en este orden:
  `[L1, L2, L3, L4, R1, R2, R3, R4, LT, RT, LS, RS]`
  (índice, medio, anular y meñique de cada mano; LT/RT = pulgares; LS/RS = subagujeros). Valores: `1` tapado, `0` abierto, `2` medio agujero.
  - Sistema estándar de 12 agujeros: con los 10 primarios tapados suena la nota base. Se destapa en orden R4→R1, después L4→L1 y por último LT y RT. Tapando también los dos subagujeros sale la nota más grave.
  - Los diagramas son solo de lectura: los agujeros no se pueden tocar para editar la digitación.
- **Botones del juego → notas** (`GAME`): A→D5, ▼→F5, ▶→A5, ◀→B5, ▲→D6, sin importar la tonalidad. En Do suenan Re Fa La Si Re'; en Re, Mi Sol Si Do# Mi'.
- **Canciones**: `{id, name, d (1–5), fx, notes: [ids]}`.
  - `DEMO`: canciones de la app, siempre visibles. Ni en la lista ni en la lección se muestra el nombre del efecto. En «Lección», ◀ y ▶ pasan a la canción anterior o a la siguiente.
  - `mine`: las del usuario, en `localStorage` (`oc12-songs`). Se cargan a mano, pegando una lista (`#bulkForm`) o importando JSON.
  - `autoDiff()` estima la dificultad de las canciones pegadas en lista.
- Claves de `localStorage`: `oc12-key`, `oc12-songs`, `oc12-mic` (si el micrófono quedó prendido, se reactiva solo al cargar cuando el permiso ya está concedido), `oc12-base` (marca `'C'` cuando ya se migraron los datos guardados con los `id` viejos en Re). `oc12-fg` y `oc12-demo` quedaron sin uso. Si cambia el formato, migrar lo guardado: no romper datos existentes.

## Partes principales

- `ocSVG(fg)`: dibuja la ocarina (cuerpo azul en forma de gota, boquilla con banda dorada, vista de atrás para los pulgares). Coordenadas en `HOLES`, viewBox `0 0 320 262`. Los gradientes están definidos una sola vez, en un `<svg>` oculto al principio del `<body>` (`ocBody`, `ocGold`, `ocGlow`, `ocHole`). No moverlos adentro de secciones con `display:none`, porque dejan de renderizar.
- Audio: `startTone` y `stopTone` sintetizan un timbre de ocarina con Web Audio (seno, armónico, vibrato y ruido de soplido). `quietUntil` silencia el micrófono mientras suena la app, para que no detecte sus propios sonidos.
- `pitch()`: autocorrelación normalizada (rango 220–1800 Hz). `nearestC()` devuelve la nota más cercana con su desvío en cents, ajustando la octava si cae fuera del rango.
- Micrófono en vivo: una nota cuenta cuando se detecta igual durante 4 cuadros seguidos (`candN === 4`). Para repetir la misma nota hace falta un silencio breve (`silent > 3`).
- El micrófono escucha en todas las pestañas (`onMicNote`): cada nota pasa por el reconocimiento sin cambiar de pestaña; en «Lección» además avanza el paso a paso.
- Reconocimiento: `playNote()` guarda las últimas notas en `trail` y busca si terminan en la secuencia de alguna canción (prueba primero las más largas).
- Efectos: un `<canvas id="fx">` con partículas y una capa de color (`#tint`). Tipos: `rain, sun, night, wind, leaves, fire, sparkle, hearts, pulse, water, sand`. Para agregar uno nuevo: sumarlo en `FX`, `TINT`, `spawn()`, en la tasa de `add` dentro de `loop()`, en su bloque de dibujo y en `fxFrom()` (palabras clave en español).
- Pestañas por hash: `#tocar #canciones #leccion #basicos #mias`.

## Reglas del proyecto

- `DEMO` incluye las secuencias de las canciones de ocarina de Zelda por decisión del dueño del proyecto (diciembre de 2026), sabiendo que podrían pedir que se den de baja. No agregar logos, símbolos, personajes ni arte de Nintendo (nada de Trifuerza). Si hubiera que quitarlas, reemplazarlas por melodías originales: los usuarios pueden cargar las suyas desde «Mis canciones».
- Estilo: fantasía y aventura con fondo verde azulado oscuro (`--bg #0f2629`), dorado (`--gold`) y ocarina azul. Interfaz tipo menú de inventario de juego de aventura: paneles oscuros translúcidos con borde fino (`--panel`, `--line`), esquinas de 6 px, encabezados en mayúsculas espaciadas (`.label`) y el elemento elegido con borde blanco brillante (`--glow`, clase `.sel`). Las teclas de notas son casilleros. En «Tocar», en desktop la ocarina va al centro, las notas a la izquierda y la secuencia a la derecha; en mobile se apilan en ese orden: ocarina, notas, secuencia. Los agujeros a tapar brillan en dorado; los abiertos se ven oscuros y hundidos.
- Accesibilidad: botones de 44 px como mínimo, foco visible, `prefers-reduced-motion` desactiva animaciones (los efectos quedan como una capa de color breve).
- Mobile first: tiene que verse bien en 360 px de ancho.
- Escapar siempre con `esc()` los textos que vienen del usuario, o usar `textContent`.

## Probar

```
python3 -m http.server 8000   # abrir http://localhost:8000
```

Checklist rápido después de cada cambio:
1. La consola no muestra errores en ninguna pestaña.
2. Teclas `1`–`=` hacen sonar las 12 notas y el diagrama cambia.
3. Pegar en «Mis canciones» una línea como `Prueba ▲▶▼▲▶▼ (efecto lluvia)`, tocarla en «Tocar» y verificar que se lanza el efecto.
4. Activar el micrófono en `localhost`: la aguja del afinador responde y la lección avanza sola.
5. Cambiar la tonalidad en «Lo básico»: se actualizan los nombres en las teclas, el diagrama y la ayuda de los botones del juego.

## Ideas pendientes

- Modo «canción completa» con ritmo (duración de cada nota), no solo la secuencia.
- Instalarla como app (PWA con manifest y service worker) para usarla sin conexión.
- Sincronizar las canciones entre dispositivos (hoy se usa el texto de respaldo).
- Calibración del micrófono (umbral de volumen ajustable para ambientes con ruido).
