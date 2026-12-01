# Bot de TikTok LIVE (chica anime) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Un bot en Python que escucha un LIVE de TikTok y una página web local (fuente de navegador en TikTok LIVE Studio/OBS). La página reproduce clips del personaje: reposo aleatorio, saludo con gracias bilingüe y bailes, según los regalos, los "me gusta" y las entradas.

**Architecture:** `livebot/` es un paquete Python asyncio:
- `tiktok_source` adapta los eventos de TikTokLive (o del simulador) a eventos propios.
- `rules` decide la reacción de cada regalo.
- `director` mantiene la cola y manda órdenes.
- `server` (aiohttp) sirve la página y los clips y habla con la página por WebSocket.

La página `overlay/` es HTML/JS sin framework, con dos `<video>` alternados, banner, TTS del navegador (`speechSynthesis`) y música de fondo con atenuación (ducking). Los clips los genera el usuario con ComfyUI siguiendo `comfyui/GUIA.md`.

**Tech Stack:** Python ≥3.11 (`tomllib`), TikTokLive 7.0.1, aiohttp, pytest + pytest-asyncio, Playwright (solo prueba de humo de la página), ffmpeg (clips de prueba).

**Spec:** `docs/superpowers/specs/2026-11-30-tiktok-live-anime-bot-design.md`

## Global Constraints

- Todo vive en `live-bot/` en la raíz del repo; las rutas de abajo son relativas a `live-bot/`.
- Textos de cara al usuario (README, mensajes de error de config, guía) en **español**.
- Agradecimientos **bilingües ES + EN**; `thanks.mode = "both"` (ambas frases) o `"alternate"` (alterna por reacción).
- **Nunca** se leen comentarios del chat en voz alta.
- Las entradas de espectadores solo muestran banner sobre el reposo, nunca el clip de saludo. Voz opcional, como máximo una cada `joins.voice_min_seconds`.
- Los "me gusta" y las entradas **no entran en la cola de regalos**; los regalos tienen prioridad.
- Las rachas (combos) de regalos producen **una** reacción al terminar la racha, con el total.
- El reposo elige el siguiente clip al azar, sin repetir el mismo dos veces seguidas si hay ≥2.
- Formato de clips: vertical 1080×1920, MP4 (H.264) o WebM.
- Música solo libre de derechos; la de cada reacción se configura por reacción.
- Servidor solo en `127.0.0.1` por defecto.

## Review Focus

1. **La página se recarga o se desconecta a mitad de una reacción** → el director no se queda bloqueado: cada reacción tiene timeout (`director.max_clip_seconds`) y la cola sigue. Prueba en Task 3.
2. **Falta un archivo de clip o tiene un nombre mal escrito** → al arrancar se avisa en español, listando cuáles faltan. Si se pide uno inexistente, la página responde `done` con `error` y vuelve al reposo. Pruebas en Task 1 y Task 6.
3. **Nombre de usuario con HTML o emojis** (`<img onerror=…>`, "🌹Ana🌹") → se muestra como texto literal (`textContent`), sin romper la página. Prueba en Task 6.
4. **Ráfaga de 50 regalos en segundos** → nadie se queda sin agradecer y la cola no crece sin fin: regalos consecutivos del mismo usuario con la misma reacción se fusionan en uno (`count` acumulado). Prueba en Task 3.
5. **TikTok corta la conexión o el LIVE aún no empezó** → reintento con espera creciente (5 s → 60 s máx.), sin cerrar el servidor; la página sigue en reposo. Prueba en Task 5.

---

## Protocolo WebSocket (`/ws`), fijo para Tasks 4–6

Servidor → página (JSON):
- `{"type":"config","idle":["idle1.mp4",…],"thanks_mode":"both","ducking":0.25}` al conectar.
- `{"type":"play","id":7,"clip":"baile1.mp4","music":"baile.mp3"|null,"user":"ana","count":3,"text_es":"¡Gracias, ana!","text_en":"Thank you, ana!","speak":true}`
- `{"type":"banner","text":"¡Bienvenid@, ana! / Welcome, ana!","speak":false,"lang":"es"}`
- `{"type":"queue","items":["baile para @ana","saludo para @luis"]}`

Página → servidor:
- `{"type":"done","id":7}` o `{"type":"done","id":7,"error":"clip_not_found"}`

Los archivos se sirven en `/clips/<nombre>` (carpeta `clips/`) y `/music/<nombre>` (carpeta `music/`). La página se sirve en `/`.

---

### Task 1: Esqueleto y carga de configuración

**Files:**
- Create: `pyproject.toml`, `livebot/__init__.py`, `livebot/config.py`, `config.toml` (ejemplo comentado en español), `clips/.gitkeep`, `music/.gitkeep`
- Test: `tests/test_config.py`

**Interfaces:**
- Produces:
  - `@dataclass(frozen=True) Reaction(name: str, clips: list[str], music: str | None, text_es: str, text_en: str)`
  - `@dataclass(frozen=True) Config(host: str, port: int, idle: list[str], thanks_mode: str, ducking: float, reactions: dict[str, Reaction], gifts: dict[str, str], small_max_coins: int, small_reaction: str, big_reaction: str, likes_every: int, likes_reaction: str | None, join_text_es: str, join_text_en: str, join_voice: bool, join_voice_min_seconds: float, max_clip_seconds: float)`. `gifts` tiene las claves en minúsculas.
  - `class ConfigError(Exception)` (mensaje en español).
  - `load_config(path: Path) -> Config`
  - `missing_files(cfg: Config, base: Path) -> list[str]`: rutas relativas de clips y músicas que no existen.

Esquema TOML (las secciones del ejemplo `config.toml` son estas):
```toml
[server]   host="127.0.0.1"  port=8765
[idle]     clips=["idle1.mp4","idle2.mp4","idle3.mp4"]
[thanks]   mode="both"  ducking=0.25
[reactions.saludo]  clips=["saludo1.mp4"]  music=""  text_es="¡Gracias, {user}!"  text_en="Thank you, {user}!"
[reactions.baile]   clips=["baile1.mp4","baile2.mp4"]  music="baile.mp3"  text_es="¡Gracias, {user}! ¡A bailar!"  text_en="Thank you, {user}! Let's dance!"
[gifts]    Rose="saludo"  Rosa="saludo"  Lion="baile"  "León"="baile"  Galaxy="baile"  Galaxia="baile"
[value_rules] small_max_coins=99  small="saludo"  big="baile"
[likes]    every=500  reaction="saludo"      # reaction="" desactiva
[joins]    text_es="¡Bienvenid@, {user}!"  text_en="Welcome, {user}!"  voice=false  voice_min_seconds=30
[director] max_clip_seconds=60
```

- [ ] **Step 1: Write failing tests** in `tests/test_config.py`:
  - `test_loads_example_config`: `load_config(Path("config.toml"))` → `cfg.gifts["rose"] == "saludo"`, `cfg.gifts["león"] == "baile"`, `cfg.reactions["baile"].music == "baile.mp3"`, `cfg.reactions["saludo"].music is None` (la cadena vacía pasa a `None`), `cfg.port == 8765`.
  - `test_gift_to_unknown_reaction_errors`: un TOML con `[gifts] Rose="bailecito"` → `ConfigError` cuyo mensaje contiene `"bailecito"` y `"Rose"`.
  - `test_bad_thanks_mode_errors`: `mode="ambos"` → `ConfigError`.
  - `test_missing_files_lists_absent`: tmp dir con solo `clips/idle1.mp4` → `missing_files` incluye `"clips/idle2.mp4"` y `"music/baile.mp3"`, y no incluye `"clips/idle1.mp4"`.
- [ ] **Step 2:** `cd live-bot && pip install -e ".[test]" && pytest tests/test_config.py -v` → FAIL (import error).
- [ ] **Step 3:** Implementar `livebot/config.py` con `tomllib`. Validar que cada destino de `gifts`, `value_rules.small/big` y `likes.reaction` existe en `reactions`, que `mode ∈ {"both","alternate"}`, que hay al menos 1 clip de reposo y que cada reacción tiene al menos 1 clip. `pyproject.toml`: dependencias `TikTokLive==7.0.1`, `aiohttp>=3.9`; extra `test`: `pytest`, `pytest-asyncio`, `pytest-aiohttp`; `asyncio_mode = "auto"`.
- [ ] **Step 4:** `pytest tests/test_config.py -v` → PASS.
- [ ] **Step 5:** Commit `feat(live-bot): config loader y ejemplo`.

### Task 2: Reglas de regalos y rachas

**Files:**
- Create: `livebot/events.py`, `livebot/rules.py`
- Test: `tests/test_rules.py`

**Interfaces:**
- Consumes: `Config`, `Reaction` (Task 1).
- Produces:
  - `events.py`:
    - `@dataclass GiftIn(user: str, gift_name: str, coins_each: int, count: int, streaking: bool)`
    - `@dataclass LikeIn(user: str, count: int)`
    - `@dataclass JoinIn(user: str)`
    - `@dataclass CommentIn(user: str, text: str)`
    - `Event = GiftIn | LikeIn | JoinIn | CommentIn`
  - `rules.py`:
    - `@dataclass PlannedReaction(reaction: Reaction, user: str, count: int)`
    - `resolve_gift(g: GiftIn, cfg: Config) -> PlannedReaction | None`

- [ ] **Step 1: Write failing tests:**
  - `test_mapped_gift_case_insensitive`: `GiftIn("ana","ROSE",1,1,False)` → reacción `saludo`, `count == 1`.
  - `test_streaking_returns_none`: `streaking=True` → `None`.
  - `test_streak_end_carries_total`: `GiftIn("ana","Rose",1,30,False)` → `count == 30`, una sola reacción.
  - `test_unmapped_small_by_value`: `"Donut"`, 30 monedas ×1 → `saludo`.
  - `test_unmapped_big_by_total_value`: `"Heart Me"`, 1 moneda ×100 → total 100 > `small_max_coins` 99 → `baile`.
- [ ] **Step 2:** `pytest tests/test_rules.py -v` → FAIL.
- [ ] **Step 3:** Implementar `resolve_gift`: busca `gift_name.lower()` en `cfg.gifts`; si no está, decide por `coins_each*count <= small_max_coins`.
- [ ] **Step 4:** `pytest tests/test_rules.py -v` → PASS.
- [ ] **Step 5:** Commit `feat(live-bot): reglas regalo→reacción con rachas`.

### Task 3: Director (cola, likes, entradas)

**Files:**
- Create: `livebot/director.py`
- Test: `tests/test_director.py`

**Interfaces:**
- Consumes: `resolve_gift`, `PlannedReaction`, los eventos (Task 2) y `Config`.
- Produces: `class Director`:
  - `__init__(self, cfg: Config, send: Callable[[dict], Awaitable[None]], rng: random.Random | None = None, clock: Callable[[], float] = time.monotonic)`
  - `async handle(self, ev: Event) -> None`
  - `async on_done(self, msg_id: int) -> None`
  - `async run(self) -> None`: bucle que reproduce la cola; se cancela con la tarea.
  - `queue_labels(self) -> list[str]`: textos como `"baile para @ana"`.

Comportamiento:
- **Regalos:**
  - La reacción resuelta va a una cola FIFO.
  - Si la última de la cola (todavía no enviada) tiene el mismo `user` y la misma `reaction.name`, se fusiona sumando `count`.
  - `run` saca una reacción, elige el clip con `rng.choice`, formatea los textos con `{user}` y envía `play` con un `id` creciente.
  - Si `thanks_mode == "alternate"`, alterna en qué idioma va el texto (el otro queda `""`).
  - Espera `on_done(id)` o `max_clip_seconds` y pasa a la siguiente.
  - Tras cada cambio de la cola envía un mensaje `queue`.
- **Likes:** acumula `count`. Al cruzar un múltiplo de `likes_every`, si la cola de regalos está vacía y no hay nada reproduciéndose, encola la reacción `likes_reaction` con `user` = quien la cruzó. Si no, la descarta.
- **Entradas:** envía `banner` con los textos ES y EN unidos por `" / "`. `speak = True` solo si `join_voice` está activo y han pasado `voice_min_seconds` desde la última voz.
- **Comentarios:** se ignoran (no se hablan).

- [ ] **Step 1: Write failing tests** (con `send` falso que guarda los mensajes y `clock` controlable):
  - `test_gift_plays_and_waits_done`: un regalo Rose → se envía `play` con `clip == "saludo1.mp4"` y `text_es == "¡Gracias, ana!"`. El segundo regalo no se envía hasta `on_done`.
  - `test_timeout_advances_queue` (Review Focus 1): sin `on_done` y con `max_clip_seconds = 0.05`, el segundo `play` llega antes de 0.5 s.
  - `test_burst_merges_same_user` (Review Focus 4): 50 × Rose de "ana" mientras se reproduce otro clip → la cola queda con 1 elemento y `count == 50`. Rose de "luis" en medio rompe la fusión (3 elementos: ana, luis, ana).
  - `test_likes_only_when_idle`: `likes_every = 10`; 10 likes con la cola vacía → 1 `play`; 10 likes más con un regalo en cola → ningún `play` extra de likes.
  - `test_join_banner_rate_limited_voice`: `join_voice = True`, `voice_min_seconds = 30`; dos entradas a t = 0 y t = 5 → dos `banner`, el primero con `speak = True` y el segundo con `speak = False`.
  - `test_comment_never_spoken`: un `CommentIn` no produce ningún mensaje.
- [ ] **Step 2:** `pytest tests/test_director.py -v` → FAIL.
- [ ] **Step 3:** Implementar con `asyncio.Event` por `id` para esperar el `done`.
- [ ] **Step 4:** `pytest tests/test_director.py -v` → PASS.
- [ ] **Step 5:** Commit `feat(live-bot): director con cola, likes y entradas`.

### Task 4: Servidor web + WebSocket

**Files:**
- Create: `livebot/server.py`
- Test: `tests/test_server.py`

**Interfaces:**
- Consumes: `Config`, `Director.on_done`.
- Produces:
  - `class Hub`:
    - `async broadcast(self, msg: dict) -> None`: envía a todas las páginas conectadas e ignora las cerradas.
    - `on_done: Callable[[int], Awaitable[None]] | None`
  - `make_app(cfg: Config, base: Path, hub: Hub) -> web.Application`: rutas `/` → `overlay/index.html`, `/overlay/*`, `/clips/*`, `/music/*`, `/ws`. Al conectar a `/ws` envía el mensaje `config`; los `done` recibidos llaman a `hub.on_done`.

- [ ] **Step 1: Write failing tests** (con `aiohttp_client`):
  - `test_ws_sends_config_on_connect`: el primer mensaje es `type == "config"` y su `idle` es igual a `cfg.idle`.
  - `test_broadcast_reaches_two_clients`.
  - `test_done_calls_hub`: el cliente envía `{"type":"done","id":3}` → se llama a `on_done(3)`.
  - `test_serves_clip_file`: `GET /clips/idle1.mp4` → 200.
  - `test_path_traversal_blocked`: `GET /clips/../config.toml` → 403 o 404.
- [ ] **Step 2:** `pytest tests/test_server.py -v` → FAIL.
- [ ] **Step 3:** Implementar con `web.static` para las carpetas y un `WebSocketResponse` por cliente.
- [ ] **Step 4:** `pytest tests/test_server.py -v` → PASS.
- [ ] **Step 5:** Commit `feat(live-bot): servidor aiohttp y WebSocket`.

### Task 5: Fuente TikTok, simulador y arranque

**Files:**
- Create: `livebot/tiktok_source.py`, `livebot/simulator.py`, `livebot/__main__.py`
- Test: `tests/test_tiktok_source.py`, `tests/test_main.py`

**Interfaces:**
- Consumes: los eventos (Task 2), `Director` (Task 3), `Hub`/`make_app` (Task 4).
- Produces:
  - `to_gift_in(ev) -> GiftIn`: lee `ev.user.unique_id`, `ev.gift.name`, `ev.gift.diamond_count`, `ev.repeat_count` y `ev.streaking` (propiedad de TikTokLive 7.0.1).
  - `to_like_in(ev)`, `to_join_in(ev)`, `to_comment_in(ev)`.
  - `async run_tiktok(unique_id: str, on_event: Callable[[Event], Awaitable[None]], client_factory=TikTokLiveClient, sleep=asyncio.sleep) -> None`: conecta, registra los handlers de `GiftEvent`, `LikeEvent`, `JoinEvent` y `CommentEvent`, y reconecta con espera de 5, 10, 20, 40 y 60 s (máximo 60). La espera vuelve a 5 s tras conectar bien. Registra en el log, en español, "LIVE no encontrado / reintentando".
  - `simulator.py`: `async run_simulator(on_event)`. Lee líneas de stdin: `rose ana`, `lion luis`, `rose ana x30`, `like ana 100`, `join pepe`, `galaxy maria`. Monedas de ejemplo: rose = 1, galaxy = 1000, lion = 29999; nombre desconocido = 1.
  - CLI: `python -m livebot --user @cuenta [--config config.toml]` o `python -m livebot --simulate`. Arranca el servidor, avisa de los archivos que faltan (`missing_files`) e imprime la URL `http://127.0.0.1:8765/`.

- [ ] **Step 1: Write failing tests:**
  - `test_to_gift_in_maps_fields`: con un objeto falso `SimpleNamespace` con esos atributos → `GiftIn` correcto.
  - `test_reconnect_backoff` (Review Focus 5): una fábrica falsa cuyo `start()` lanza error 3 veces y después termina → `sleep` recibe `[5, 10, 20]`.
  - `test_simulator_parses_streak`: `"rose ana x30"` → `GiftIn("ana","rose",1,30,False)`.
  - `test_main_warns_missing_clips`: `main(["--simulate"], …)` en un directorio vacío imprime "Faltan archivos" y el nombre del clip (con `capsys` y el servidor parado enseguida).
- [ ] **Step 2:** `pytest tests/test_tiktok_source.py tests/test_main.py -v` → FAIL.
- [ ] **Step 3:** Implementar. `main` monta `Hub`, `Director(send=hub.broadcast)`, `hub.on_done = director.on_done` y ejecuta a la vez el servidor, `director.run()` y la fuente (TikTok o simulador).
- [ ] **Step 4:** `pytest -v` → PASS (toda la suite).
- [ ] **Step 5:** Commit `feat(live-bot): conexión TikTokLive, simulador y CLI`.

### Task 6: Página de la pantalla (overlay)

**Files:**
- Create: `overlay/index.html`, `overlay/overlay.css`, `overlay/overlay.js`
- Create: `scripts/make_test_clips.sh` (con ffmpeg `testsrc` genera clips de 3 s a 1080×1920 con los nombres de `config.toml` y un `baile.mp3` de silencio)
- Test: `tests/test_overlay_smoke.py` (Playwright; se salta si `playwright` no está instalado)

**Interfaces:**
- Consumes: el protocolo WebSocket de arriba.
- Produces: la página en `/`, a 1080×1920 con fondo transparente.
  - Dos `<video muted playsinline>` (`#a`, `#b`) superpuestos: el siguiente se precarga y se cambia la opacidad al empezar, para que no haya pantallazo negro.
  - Reposo: elige al azar entre `idle` sin repetir el anterior y, al terminar (`ended`), pasa a otro.
  - `play`: reproduce el clip una vez. Si hay `music`, la pone en `<audio id="music">`. Muestra el banner `#thanks` con `text_es` y `text_en` (más `" ×N"` si `count > 1`). Si `speak`, dice `text_es` con una voz `es-*` y después `text_en` con una voz `en-*` (`speechSynthesis`), bajando la música a `ducking` mientras habla. Al terminar el clip envía `done` y vuelve al reposo.
  - Si el clip falla (`error` del video), envía `done` con `error:"clip_not_found"` y vuelve al reposo (Review Focus 2).
  - `banner`: muestra `#welcome` 4 s.
  - `queue`: lista en `#queue` (máximo 3 elementos visibles).
  - Todo texto de usuario se pone con `textContent` (Review Focus 3).
  - WebSocket con reconexión cada 2 s; mientras no hay conexión sigue en reposo.

- [ ] **Step 1: Write failing smoke test** (arranca el CLI `--simulate` en un puerto libre con los clips de prueba y abre Chromium):
  - `test_idle_plays`: en 3 s algún `<video>` tiene `currentTime > 0`.
  - `test_gift_shows_bilingual_thanks`: se envía al simulador `rose ana` → `#thanks` contiene "¡Gracias, ana!" y "Thank you, ana!".
  - `test_html_username_is_text`: `rose <img src=x onerror=alert(1)>` → `#thanks` tiene ese texto literal y no hay ningún `<img>` dentro de `#thanks`.
  - `test_missing_clip_returns_to_idle`: con un config cuyo `baile` apunta a `noexiste.mp4`, `lion luis` → el servidor recibe `done` con `error` y en 5 s vuelve a sonar el reposo.
- [ ] **Step 2:** `bash scripts/make_test_clips.sh && pytest tests/test_overlay_smoke.py -v` → FAIL.
- [ ] **Step 3:** Implementar los tres archivos.
- [ ] **Step 4:** `pytest -v` → todo PASS.
- [ ] **Step 5:** Commit `feat(live-bot): pantalla con reposo aleatorio, agradecimientos y cola`.

### Task 7: Guía de ComfyUI y README para el usuario

**Files:**
- Create: `README.md` (español): instalar en Windows (Python 3.11+, `pip install -e .`), poner los clips en `clips/` y la música en `music/`, editar `config.toml`, probar con `--simulate`, añadir la fuente de navegador `http://127.0.0.1:8765/` a 1080×1920 en LIVE Studio/OBS, conectar con `--user`, la etiqueta de IA en el título del LIVE y los avisos de riesgo (cuenta personal, bucles).
- Create: `comfyui/GUIA.md` (español), paso a paso para la RTX 5080 (16 GB):
  1. Instalar ComfyUI y ComfyUI-Manager.
  2. Crear la chica anime con un checkpoint SDXL/Illustrious y fijar una imagen de referencia (frente, cuerpo entero, fondo liso).
  3. Hacer los clips de reposo y de saludo con imagen a video (familia Wan 2.x I2V en versión cuantizada fp8/GGUF, con descarga de bloques a la RAM).
  4. Hacer los bailes con transferencia de pose (DWPose sacado de un video de baile + Wan Animate/VACE).
  5. Exportar a 1080×1920 con los mismos nombres que `config.toml` y con el mismo encuadre y fondo.
  6. Lista de comprobación de coherencia (cara, pelo, ropa).
  Las referencias a nodos y modelos van como "buscar en ComfyUI-Manager: …", sin enlaces que no se hayan comprobado.

- [ ] **Step 1:** Escribir los dos documentos.
- [ ] **Step 2:** Verificación: cada comando del README se ejecuta en limpio en un directorio temporal (`pip install -e .`, `bash scripts/make_test_clips.sh` y `python -m livebot --simulate` arranca y muestra la URL).
- [ ] **Step 3:** Commit `docs(live-bot): README y guía de ComfyUI`.
