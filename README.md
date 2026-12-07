# Boceto Orquestal

Boceteador orquestal que funciona en el navegador, sin instalar nada. Piano roll, pistas ilimitadas, instrumentos sintetizados con Web Audio, mezclador con reverb, detección de acordes y exportación a MIDI y WAV.

## Qué incluye

- Piano roll con lápiz, selección, borrador y mano
- Plantilla de orquesta de 15 pistas y tres vistas: piano roll, orquesta (todas las pistas apiladas) y círculo (anillos por nota de la escala, ángulo por tiempo)
- Rangos reales por instrumento, velocidad por nota y reguladores de crescendo y diminuendo
- Escalas resaltadas, acordes detectados, cambios de tempo y de compás, marcadores de sección
- Teclado en pantalla y del ordenador para grabar en vivo, metrónomo y cuenta previa
- Importación de MIDI y exportación a MIDI y WAV (dentro de un .zip), más guardado del proyecto en .json
- Guardado automático en el navegador y funcionamiento sin conexión

## Publicar con GitHub Pages

1. En el repositorio, entra a **Settings > Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
3. Espera uno o dos minutos. La página queda en `https://jjzamo.github.io/boceto-orquestal/`.

## Guardarla en el iPhone

1. Abre la dirección anterior en **Safari**.
2. Toca el botón de compartir y elige **Añadir a pantalla de inicio**.
3. Ábrela desde el ícono: corre a pantalla completa y sigue funcionando sin conexión.

Consejos para el iPhone: sube el volumen y desactiva el modo silencio para oír el audio.

## Google Drive: las mismas obras en la PC y el iPhone

1. Abre el menú de la obra y toca **Conectar** en la sección Google Drive. Usa la misma cuenta de Google en todos tus equipos.
2. Cada cambio se sube solo unos segundos después. Al volver a la app, abre la versión más reciente que haya en Drive.
3. En **Mis obras** ves todas tus obras guardadas y puedes abrir o eliminar cualquiera.

Las obras se guardan en la carpeta privada de la app en tu Drive (la misma conexión que usa Mustang EB), así que no aparecen entre tus archivos normales. La sesión de Google dura una hora; después basta con tocar **Reconectar**.

## Tema e intro

La app usa un solo tema oscuro, **Noche** (azul noche, diseño H). Al abrirla aparece una breve intro con el logo (anillos de las familias, la línea de reproducción y una clave de sol); un toque la salta.

## Uso en el teléfono

- **Arriba:** menú de la obra (título, tempo, compás, tonalidad, cuadrícula, archivo y guía), título con la posición, y el selector de vista Roll, Orquesta o Círculo.
- **Tiras de pistas:** cada pista con su color y un medidor que se enciende al sonar; tocar una la elige. Debajo, la pista activa (abre la lista) con deshacer y rehacer.
- **Abajo, junto al pulgar:** Lápiz, Selección y Borrador; volver al inicio, grabar, bucle y reproducir.
- **Pestañas:** Pistas (mezcla y pistas), Edición (copiar, cuantizar, dinámicas, vista, zoom, teclado), Ajustes (pista, armonía, pieza) y Exportar.
- **Línea de reproducción:** arrástrala desde su marca en la regla de compases. Arrastrar en otra parte de la regla marca una región.
- **Gestos en el piano roll:**
  - Un dedo dibuja, mueve y alarga notas.
  - Dos dedos desplazan la vista; pellizca para acercar o alejar.
  - Toque largo sobre una nota la agrega a la selección.
  - Doble toque sobre una nota la borra.
- **Vista circular:** toca un anillo para escribir y arrastra para alargar; el borde mueve la reproducción y el centro reproduce o pausa.
- Con notas seleccionadas aparece una barra con −8ª, −, +, +8ª y, debajo, Copiar, Cortar, Pegar (en la línea de reproducción), Duplicar y Borrar.
- Al terminar la obra aparece una tarjeta con **Escuchar de nuevo**. La guía inicial se puede volver a abrir desde el menú, en **Guía**.

## Archivos

- `index.html`: toda la aplicación
- `manifest.webmanifest` e `icon-*.png`: datos e íconos de la app web
- `sw.js`: caché para usarla sin conexión
