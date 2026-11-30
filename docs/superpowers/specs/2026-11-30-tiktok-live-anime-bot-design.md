# Bot de LIVE de TikTok: chica anime que reacciona a regalos — Diseño

Fecha: 2026-11-30 · Estado: borrador para aprobación

## 1. Intención y porqué

El usuario quiere hacer directos de TikTok en los que **solo aparece un personaje animado** (él no sale en cámara). El personaje es una **mujer en estilo anime, creada desde cero**, generada con **ComfyUI**.

- Sin regalos, el personaje está "vivo" en reposo: se mueve un poco, como un muñeco que respira.
- Con un regalo pequeño (p. ej. **Rosa**), **saluda y dice "thank you"** a quien lo mandó.
- Con un regalo grande (p. ej. **León**, **Galaxia**), **le da las gracias a esa persona y baila un baile de tendencia**.

Referencia aportada por el usuario: un video sobre la cuenta **@afrobeat.ia**. Muestra bailarines generados por IA en un LIVE, un mapa regalo → coreografía (Rosa, Dona, Galaxia) con **cola** de coreografías, y un bot en Python con la librería **TikTokLive**, que se conecta a la sala vía el servidor de firmas **Euler Stream**, sin Playwright.

Objetivo supuesto (propuesto por Claude, no confirmado por el usuario): ganar regalos con un personaje de IA, igual que la cuenta de referencia.

## 2. Objetivos, no-objetivos, anti-objetivos

**Objetivos**
- Un catálogo de clips de video del mismo personaje, coherentes entre sí: reposo (varios), saludo/gracias y 2–3 bailes de tendencia.
- Un bot que escucha el LIVE en tiempo real (regalos, y también comentarios y entradas) y decide qué clip reproducir.
- Una pantalla (página web local) que se añade como fuente de navegador en TikTok LIVE Studio u OBS y reproduce los clips sin cortes visibles, con el agradecimiento "¡Gracias, @usuario!" en texto y por voz.
- Una tabla regalo → reacción que el usuario puede editar sin programar.

**No-objetivos (primera versión)**
- Generar video con IA en tiempo real durante el directo, porque es demasiado lento.
- Directos 24/7 sin supervisión.
- Vender productos (TikTok Shop), que tiene reglas más estrictas sobre voces de IA.

**Anti-objetivos** (fallaría aunque funcione técnicamente)
- Que TikTok lo marque como "LIVE de baja calidad" por ser un **video en bucle**, y le baje el alcance o lo restrinja.
- Que el personaje cambie de cara, pelo o ropa entre clips: se notaría que son videos distintos pegados.
- Que un regalo se pierda o se agradezca a la persona equivocada.

## 3. Restricciones

- **PC del usuario:** RTX 5080 (16 GB VRAM), 128 GB RAM DDR5-5200. Ahí corren ComfyUI, el bot y la pantalla. Este entorno en la nube no tiene GPU: aquí solo se escribe y se prueba el código del bot y la pantalla. La generación en ComfyUI la ejecuta el usuario en su PC.
- **16 GB de VRAM:** los modelos de video grandes necesitan versiones cuantizadas (fp8/GGUF) y descargar parte del modelo a la RAM, lo que los 128 GB permiten.
- **TikTok no tiene API oficial de regalos en LIVE.** TikTokLive es no oficial y depende de Euler Stream, que tiene límites en su plan gratuito. Puede romperse cuando TikTok cambie algo.
- **Reglas de TikTok (2026)**, según fuentes secundarias, sin verificar en el texto oficial: los videos en bucle o las salas vacías cuentan como baja calidad, y condicionar el contenido a regalos "como transacción" es problemático. Hay que tener 18+ para hacer LIVE y recibir regalos.
- Para hacer LIVE desde PC hace falta TikTok LIVE Studio (o una clave de stream para OBS), y TikTok solo los da a cuentas que cumplen requisitos. **Cuenta del usuario:** su TikTok personal, con unos 2000 seguidores (supera el mínimo habitual de 1000 para hacer LIVE). Falta comprobar en la app si ya tiene acceso a LIVE Studio.
- **Riesgo para la cuenta personal:** si TikTok castiga el directo por "baja calidad", afecta a la cuenta personal del usuario. El usuario lo acepta al elegir esa cuenta.
- **Música:** solo **música libre de derechos** (decisión del usuario). Los bailes se inspiran en los de tendencia, pero no usan las canciones originales.
- **Etiqueta de IA:** TikTok pide marcar el contenido generado con IA. Se indica en el título o la descripción del LIVE (decisión de Claude).

## 4. Enfoques considerados

| Enfoque | Ventajas | Desventajas |
|---|---|---|
| **A) Video generado en ComfyUI** (elegido) | Es lo que el usuario imagina y lo que hace la referencia: aspecto de ilustración anime, bailes fluidos de cuerpo entero | Necesita GPU (la tiene). La coherencia del personaje exige pruebas. Cada baile se genera aparte. La boca no puede decir el nombre en vivo |
| B) Modelo 3D anime (VRoid) animado en vivo con archivos de baile | Gratis, tiempo real, sincroniza la boca con la voz, variedad infinita, menos aspecto de "bucle" | Se ve 3D tipo videojuego, no ComfyUI |
| C) Live2D estilo VTuber | Expresivo para hablar | Sirve para medio cuerpo, no para bailar; mucho trabajo manual de preparación |

**Elegido: A**, por el usuario, tras la recomendación de Claude. El bot, la cola y la pantalla son independientes de cómo se hacen los clips, así que se podría cambiar a B más adelante sin rehacerlos.

## 5. Diseño

### 5.1 Producción de clips (ComfyUI, en el PC del usuario)
1. **Hoja de personaje:** se genera la chica con un modelo de imagen anime (familia SDXL/Illustrious o Flux) y se fijan una imagen de referencia principal y la ropa.
2. **Clips de reposo** (3 o más variantes de 5–10 s): imagen a video con un prompt de movimiento sutil (respirar, parpadear, balancearse). Que empiecen y terminen en una pose parecida para encadenarlos.
3. **Saludo/gracias:** imagen a video de saludo con la mano y sonrisa.
4. **Bailes:** se descarga un video de baile de tendencia, se extrae la pose (OpenPose/DWPose) y se transfiere el movimiento a la imagen del personaje con un modelo de animación por pose (familia Wan 2.x Animate/VACE o equivalente que quepa en 16 GB).
5. Todos los clips se exportan en **vertical 1080×1920 (9:16)**, con el mismo encuadre y fondo, en MP4/WebM.
6. Los workflows de ComfyUI (JSON) y una guía paso a paso se guardan en el repo.

### 5.2 Bot (Python, librería TikTokLive)
- Se conecta al LIVE por el @usuario de la cuenta.
- Escucha regalos. Ojo con los regalos en racha (combos): se cuenta el total cuando la racha termina, para no reaccionar 30 veces a 30 rosas. También escucha comentarios y entradas de espectadores.
- Busca el regalo en la tabla de reacciones y mete la reacción en una **cola**.
- Envía órdenes a la pantalla por WebSocket local: "reproduce clip X, muestra/di gracias a @usuario".
- Reconexión automática si se cae.

### 5.3 Tabla de reacciones (archivo de configuración editable)
- Ejemplo: `Rosa → saludo`, `León → baile`, `Galaxia → baile`. Cualquier regalo no listado usa una regla por valor en monedas (pequeño → saludo, grande → baile).
- Para cada reacción: lista de clips posibles (se elige uno al azar) y el texto de agradecimiento.

### 5.4 Pantalla (página web local)
- Página que se añade como "fuente de navegador" en TikTok LIVE Studio/OBS.
- Dos reproductores de video alternados para cambiar de clip sin pantallazo negro.
- En reposo, reproduce los clips de reposo en **orden aleatorio** para que no parezca un bucle fijo.
- Al llegar una reacción: reproduce el clip, muestra el banner "¡Gracias, @usuario!" y lo dice con voz (TTS) por encima del clip. Al terminar, vuelve al reposo o pasa a la siguiente reacción de la cola.
- Muestra la cola en pantalla ("Siguiente: baile para @x").

### 5.5 Medidas para el riesgo con TikTok
- Reposo variado y aleatorio, nunca un único bucle.
- Reacciones también al chat y a las entradas de espectadores (saludo breve al que entra o lee un comentario), no solo a regalos.
- El usuario supervisa el directo; no se diseña para 24/7 desatendido.

### 5.5b Audio
- La pantalla reproduce una pista de música libre de derechos de fondo. Cada baile tiene su pista asignada en la configuración.
- La voz de agradecimiento (TTS) se mezcla por encima, y la música baja de volumen mientras habla.
- **Idioma: español e inglés** (decisión del usuario). Banner y voz bilingües, p. ej. "¡Gracias, @x! Thank you!". Cada frase tiene versión ES y EN en la configuración, con voz TTS en español y en inglés. Como no se sabe el idioma de cada espectador, se usan ambos en cada agradecimiento, o se alterna (configurable).

### 5.6 Chat, entradas y "me gusta" (decisión de Claude)
- **No se leen comentarios en voz alta.** Así se evita que alguien haga decir groserías al personaje. Como mucho, un banner breve.
- **Entradas de espectadores:** banner "¡Bienvenid@, @x!" encima del clip de reposo. No reproducen el clip de saludo, para no crear un bucle cuando hay mucha gente entrando. Voz opcional, limitada a una cada N segundos.
- **"Me gusta":** cada N "me gusta" acumulados se reproduce un movimiento corto o un baile. Así hay contenido que no depende de los regalos.
- Estos eventos **no entran en la cola de regalos**. Los regalos tienen prioridad.

### 5.7 Alcance y "terminado" (decisión de Claude)
- **Bot y pantalla:** se construyen y prueban aquí con un simulador de regalos, y se dan por terminados cuando pasan las pruebas.
- **ComfyUI:** se entregan los workflows y la guía sin probar aquí (no hay GPU). La calidad y la coherencia del personaje se validan en rondas con el usuario en su PC.
- **Euler Stream:** se empieza con el plan gratuito y reconexión automática. La clave de pago queda como opción si los límites no alcanzan.

## 6. Lo que queda al constructor
- Elección exacta de los checkpoints y nodos de ComfyUI que quepan en 16 GB y den buena coherencia.
- Motor de TTS (preferir uno gratuito y local o del navegador).
- Estructura de carpetas, formato del archivo de configuración y protocolo del WebSocket.
- Modo de prueba sin TikTok: un simulador que envía regalos falsos, para probar la pantalla.
