# PRD — Super Plataformas (Juego 2D estilo Mario Bros)

- **Producto:** Super Plataformas
- **Tipo:** Juego web 2D de plataformas (single-player)
- **Plataforma:** Navegador (HTML5 + Canvas + JavaScript, sin dependencias)
- **Autor:** Osval
- **Fecha:** 2026-07-07
- **Versión del documento:** 1.0

---

## 1. Resumen ejecutivo

Super Plataformas es un juego de plataformas 2D inspirado en Mario Bros, ejecutable
directamente en cualquier navegador desde un único archivo HTML, sin instalación ni
servidores. El jugador avanza por niveles con scroll lateral, salta sobre enemigos,
recoge monedas y llega a una bandera para completar cada nivel.

El objetivo del producto es ofrecer una experiencia divertida, accesible e inmediata,
ideal como demo educativa de desarrollo de videojuegos con tecnologías web nativas.

---

## 2. Objetivos

| # | Objetivo | Métrica de éxito |
|---|----------|------------------|
| O1 | Jugabilidad inmediata (sin instalación) | Abrir el `.html` y jugar en < 3 s |
| O2 | Curva de dificultad accesible | El jugador completa el nivel 1 en el primer intento |
| O3 | Retroalimentación audiovisual satisfactoria | Sonido y animación en cada acción clave |
| O4 | Código autocontenido y mantenible | Un solo archivo, sin dependencias externas |

---

## 3. Público objetivo

- Jugadores casuales que buscan diversión rápida en el navegador.
- Estudiantes y curiosos del desarrollo de videojuegos.
- Docentes que necesitan un ejemplo funcional de física 2D y Canvas.

---

## 4. Alcance

### Dentro del alcance (MVP actual)
- Motor de física 2D (gravedad, salto, fricción, colisiones AABB).
- 3 niveles con dificultad creciente y suelo continuo (fácil).
- Enemigos que patrullan y se eliminan saltándoles encima.
- Monedas y bloques `?` recolectables.
- Sistema de vidas, puntuación y progresión de niveles.
- Cámara con scroll lateral y fondo parallax.
- Efectos de sonido (moneda, salto, enemigo, daño, bandera) vía Web Audio API.

### Fuera del alcance (por ahora)
- Multijugador.
- Guardado de partidas / cuentas de usuario.
- Backend o servidores.
- Gráficos 3D.

---

## 5. Requisitos funcionales

| ID | Requisito | Prioridad | Estado |
|----|-----------|-----------|--------|
| RF1 | El jugador se mueve con flechas / A-D | Alta | ✅ Hecho |
| RF2 | El jugador salta con Espacio / ↑ / W | Alta | ✅ Hecho |
| RF3 | Física con gravedad y colisiones sólidas | Alta | ✅ Hecho |
| RF4 | Enemigos patrullan y mueren al ser pisados | Alta | ✅ Hecho |
| RF5 | Monedas y bloques `?` suman puntos | Alta | ✅ Hecho |
| RF6 | Sistema de 3 vidas y game over | Alta | ✅ Hecho |
| RF7 | Bandera final que completa el nivel | Alta | ✅ Hecho |
| RF8 | 3 niveles con dificultad progresiva | Media | ✅ Hecho |
| RF9 | Efectos de sonido en acciones clave | Media | ✅ Hecho |
| RF10 | Niveles fáciles con suelo casi continuo | Media | ✅ Hecho |
| RF11 | Rediseño visual del jugador (sprite detallado) | Alta | ✅ Hecho |
| RF12 | Rediseño visual de los enemigos | Alta | ✅ Hecho |
| RF13 | Animaciones fluidas (caminar, saltar, morir) | Media | ✅ Hecho |
| RF14 | Paleta de colores y estilo coherente | Media | ✅ Hecho |
| RF15 | Power-up hongo: el jugador crece y aguanta un golpe | Media | ✅ Hecho |
| RF16 | Power-up estrella: invencibilidad temporal | Media | ✅ Hecho |
| RF17 | Tuberías como obstáculos sólidos | Media | ✅ Hecho |
| RF18 | Nuevos enemigos (erizo con púas, volador) | Media | ✅ Hecho |
| RF19 | Controles táctiles para móvil | Media | ✅ Hecho |
| RF20 | Menú de pausa (tecla P / Esc) | Media | ✅ Hecho |
| RF21 | Ajuste de volumen y silencio | Media | ✅ Hecho |
| RF22 | Música de fondo en bucle (chiptune) | Baja | ✅ Hecho |
| RF23 | Editor de niveles con guardar/cargar | Baja | ✅ Hecho |
| RF24 | Tabla de puntuaciones (localStorage) | Baja | ✅ Hecho |
| RF25 | Sistema de logros persistente | Baja | ✅ Hecho |

---

## 6. Requisitos no funcionales

- **Rendimiento:** 60 FPS estables en un portátil estándar.
- **Compatibilidad:** Chrome, Edge, Firefox y Safari modernos.
- **Portabilidad:** Un único archivo `.html` autocontenido.
- **Accesibilidad:** Controles alternativos (flechas y WASD) y feedback visual + sonoro.

---

## 7. Roadmap de mejoras (fases)

### Fase 1 — MVP jugable ✅ (completado)
Motor base, 3 niveles, enemigos, monedas, vidas y bandera.

### Fase 2 — Feedback y dificultad ✅ (completado)
Sonidos (moneda, salto, pisar, daño, bandera) y rediseño de niveles más fáciles
con suelo continuo.

### Fase 3 — Diseño de personajes ✅ (completado)
Rediseño visual de los modelos/sprites del jugador y los enemigos: mayor detalle,
animaciones fluidas (caminar, saltar, morir), expresividad y una paleta de colores
coherente y atractiva. Es la base estética antes de añadir nuevas mecánicas.

### Fase 4 — Jugabilidad ampliada ✅ (completado)
Power-ups (hongo que agranda y da un golpe extra, estrella de invencibilidad),
tuberías como obstáculos sólidos y dos nuevos enemigos (erizo con púas que no se
puede pisar y enemigo volador).

### Fase 5 — Accesibilidad y multiplataforma ✅ (completado)
Controles táctiles en pantalla (se muestran en dispositivos táctiles), menú de pausa
(tecla P / Esc / botón), ajuste de volumen con silencio y música de fondo tipo chiptune
generada en el navegador y reproducida en bucle. Ajustes persistentes en `localStorage`.

### Fase 6 — Contenido y rejugabilidad ✅ (completado)
Editor de niveles con cuadrícula, paleta de elementos, pintado por arrastre, probar en vivo
y guardar/cargar en `localStorage`. Tabla de mejores puntuaciones (top 5) y sistema de
6 logros persistentes con notificaciones emergentes.

---

## 8. Métricas de éxito

- Tasa de finalización del nivel 1 al primer intento ≥ 80 %.
- Tiempo medio de sesión ≥ 3 minutos.
- Sin caídas de FPS por debajo de 50 durante el juego normal.

---

## 9. Riesgos y mitigaciones

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Autoplay de audio bloqueado por el navegador | Medio | Inicializar audio en la primera interacción del usuario |
| Rendimiento en móviles antiguos | Medio | Mantener el render simple y evitar objetos innecesarios |
| Dificultad mal calibrada | Bajo | Iterar niveles según feedback de jugadores |

---

## 10. Anexos

- Archivo del juego: `mario.html`
- Presentación de mejoras: `slides.html`
