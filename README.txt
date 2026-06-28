HABITACIÓN — Deltarune room (Asriel's drawer / love letters scene)
====================================================================

CÓMO USARLO
-----------
1. Abre "index.html" en cualquier navegador moderno (Chrome, Firefox, Edge).
   - Puedes abrirlo directamente con doble clic, o servirlo con un servidor
     local simple (recomendado para evitar restricciones de algunos
     navegadores con archivos locales):
       python3 -m http.server 8000
     y luego visita http://localhost:8000/index.html
2. Haz clic en "* CLICK PARA ENTRAR *" para iniciar la música de fondo
   (los navegadores bloquean el autoplay de audio hasta que el usuario
   interactúa con la página).
3. Mueve el mouse: el corazón (SOUL) lo sigue, siempre por encima de
   todo lo demás, incluyendo el cuadro de diálogo.
4. Haz clic sobre el cajón de la mesita de noche junto a la cama de
   Asriel (la cama izquierda) para empezar la escena de diálogo.
5. Usa clic / [espacio] / [enter] / [Z] para avanzar el texto.
   Usa flechas o clic para elegir "Si" / "No".

ESTRUCTURA DE ARCHIVOS
-----------------------
index.html              -> la página completa (HTML+CSS+JS)
assets/room.png          -> el fondo de la habitación
assets/heart.png         -> el SOUL (corazón) usado como cursor
assets/1225am.mp3        -> música de fondo (loop)
assets/astral_disc.mp3   -> "ASTRAL DISC" de goldenboy, entra con fade
                             solo si se elige "Si" y se empieza a leer
                             la carta
assets/generic2_voice.mp3-> sonido de diálogo genérico (Undertale-style)
assets/asriel_voice.mp3  -> sonido de diálogo de Asriel, reproducido a
                             mitad de velocidad (pitch -50%) durante la
                             carta

SOBRE LA FUENTE (8bitoperator JVE)
-----------------------------------
El sitio está configurado para usar la fuente "8bitoperator JVE" (la
fuente oficial de Undertale/Deltarune) si la tienes instalada en tu
computadora — el CSS hace referencia a ella con @font-face + local().

No pude empaquetar el archivo .ttf de la fuente en este entorno porque
no tengo acceso a internet aquí para descargarlo, y es un archivo con
licencia (CC BY-NC-SA) que no debo redistribuir sin verificar los
términos. El sitio funciona igual sin ella, usando una fuente
monoespaciada de respaldo (fallback) que se ve bastante similar.

Para tener la tipografía 100% exacta:
1. Descarga "8bitoperator_jve.ttf" (o "8bitoperator JVE Regular") de
   una fuente confiable, por ejemplo FontStruct (el sitio original del
   creador, nipcen) o wfonts.com.
2. Coloca el archivo .ttf dentro de la carpeta "assets/".
3. Abre index.html y reemplaza el bloque @font-face al inicio del
   <style> con esto:

   @font-face {
     font-family: '8bitoperator';
     src: url('assets/8bitoperator_jve.ttf') format('truetype');
     font-weight: normal;
     font-style: normal;
   }

   (Esto reemplaza la versión actual, que solo intenta usar la fuente
   si ya está instalada localmente en tu sistema operativo.)

NOTAS
-----
- El cajón es invisible pero está posicionado exactamente sobre el
  dibujo del cajón de la mesita; al pasar el mouse por encima brilla
  levemente para indicar que es interactivo.
- El botón "MUTE MUSIC" (arriba a la derecha) silencia tanto la música
  de fondo como el "Astral Disc".
- Puedes volver a abrir el cajón después de terminar la escena para
  releer la carta — la secuencia se reinicia desde el principio.
