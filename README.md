# 🎹 Sensitive Key Practice

**Entrenador interactivo de lectura musical, armaduras de clave, acordes, símbolos y repertorio, con soporte MIDI real y estética metal/neón.**

Aplicación web de una sola página (HTML + CSS + JS, sin dependencias ni build) para practicar lectura de partituras y teoría musical desde el navegador, con teclado MIDI físico, piano en pantalla o las teclas `1`–`7` de la computadora.

![HTML](https://img.shields.io/badge/HTML-single%20file-e34f26?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-0-brightgreen?style=flat-square)
![Web MIDI](https://img.shields.io/badge/Web%20MIDI-compatible-blue?style=flat-square)
![License MIT](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

---

## ✨ Características

### 🎼 Lectura de notas
- **8 claves**: Sol en 2ª, Fa en 4ª, Fa en 3ª, Do en 1ª, 2ª, 3ª, 4ª y 5ª.
- Modos **Practicar** (evaluación con puntaje) y **Explorar** (tocás y ves la nota).
- Rango ajustable: notas dentro del pentagrama o con líneas adicionales.
- Ayuda visual que resalta la línea de referencia de la clave.
- Retroalimentación inteligente: si fallás, explica cuántos pasos y hacia dónde contar desde la nota de referencia.
- Estadísticas en vivo: aciertos, racha, tiempo medio y notas falladas recurrentes (que reaparecen con más frecuencia).
- **Estadísticas persistentes** en `localStorage` + botón para borrarlas.
- Tolerancia de octava configurable (MIDI exige octava o no).

### 🔑 Armaduras y tonalidades
- Las **15 armaduras** (de 7 bemoles a 7 sostenidos).
- **Cada tonalidad se presenta en sus dos formas: mayor y su relativa menor.**
- Dibujo correcto de la armadura según la clave activa (incluye el caso especial de Do en 3ª).
- **Escalas mayor y menor natural** dibujadas con nombres y botón para **escucharlas**.
- Modo **Practicar**: identifica la tonalidad mayor/menor a partir de la armadura.
- Tabla completa con **obras de ejemplo** para cada tonalidad.
- Reglas mnemotécnicas en pantalla.

### 🎵 Acordes
- **12 fundamentales** (con enarmónicos: Fa♯/Sol♭, Do♯/Re♭…).
- **11 tipos**: mayor, menor, disminuido, aumentado, sus2, sus4, 7, maj7, m7, m7♭5 y dim7.
- **Inversiones**: fundamental, 1ª, 2ª y 3ª según el tipo.
- Dibujo en el pentagrama con alteraciones y desplazamiento lateral cuando hay segundas.
- Botones **Escuchar acorde** (bloque) y **Escuchar arpegio**.
- Modo **Practicar**: tocá las notas del acorde (juntas o de a una, en cualquier octava) y la app las valida.
- En **Explorar**, reconocimiento de acordes en tiempo real: si tocás 3+ notas, dice qué acorde estás formando.

### 🎶 Canción — *Himno a la Alegría* (Beethoven) · versión completa
- **24 compases**: Verso 1 → Puente → Verso 2.
- Partitura generada en SVG por compases reales, con figuras, puntillos, corcheas y barras de compás.
- **Escuchar** la melodía completa con resaltado nota por nota.
- Modo **Tocarla yo**: seguís la melodía con feedback.
- Selector de clave y opción de mostrar/ocultar nombres de notas.
- Scroll automático a la frase activa (solo cuando cambia de pentagrama).

### 🎼 Símbolos musicales
Cuatro categorías con modo **Explorar** y modo **Practicar**:

| Categoría | Contenido |
|-----------|-----------|
| **Figuras rítmicas** | Redonda, blanca, negra, corchea, semicorchea, fusa y versiones con puntillo (10) |
| **Silencios** | Redonda, blanca, negra, corchea, semicorchea y fusa (6) |
| **Dinámicas** | pp, p, mp, mf, f, ff, sfz, fp, crescendo, decrescendo, fermata, acento, staccato, tenuto (14) |
| **Navegación** | Inicio/fin de repetición, 1ª y 2ª casilla, D.C., D.S., Segno, Coda, Fine, D.C. al Fine, D.S. al Coda (11) |

- **Explorar**: grilla de símbolos; al tocar uno se muestra en grande y **suena** con feedback coherente (duración real para figuras, volumen real para dinámicas, rampa de volumen para crescendo/decrescendo, silencio para los silencios).
- **Practicar**: símbolo al azar + 4 opciones de la misma categoría, con resaltado de la correcta y avance automático.

### 🎹 Teclado y piano roll
- **Piano virtual** de Do2 a Do6 (29 teclas blancas + negras) siempre visible.
- **Piano roll** animado con notas que brillan y se desvanecen en el tiempo.
- Las teclas se iluminan al ser pulsadas (mouse, MIDI o teclado).
- Resaltado de notas de la escala activa en la sección de armaduras.

### 🔌 Soporte MIDI (Web MIDI API)
- Panel con **selector de entrada y salida MIDI**.
- Detección automática de dispositivos y actualización en caliente al conectar/desconectar.
- Envío de notas al dispositivo de salida (útil para teclados con sonido propio o DAWs).
- Compatible con Chrome y Edge (requiere `localhost` o HTTPS).

### 🎨 Interfaz
- Estética **metal cepillado + neón cian**, con tipografías **Orbitron** y **Rajdhani**.
- Barra de navegación ajustada al contenido (sin espacio vacío).
- **Responsive**: navegación en grilla de 2 columnas en móvil, panel MIDI en una columna, piano más bajo.
- Accesibilidad: `aria-pressed`, `aria-live` en mensajes, `focus-visible`, `aria-label` en pentagrama y piano.
- Todo el sonido se genera con **Web Audio API**, sin archivos externos.

---

## 🚀 Cómo usarlo

1. Descargá `Sensitive_Key_Practice_Metal_UX_MIDI.html` (o cloná el repo).
2. Abrilo directamente en **Chrome** o **Edge**.
3. Para usar MIDI, servilo desde `localhost` o HTTPS (Web MIDI requiere contexto seguro):

   ```bash
   python -m http.server 8000
   # o
   npx serve .

   O https://sensitive-key-practice.vercel.app/
