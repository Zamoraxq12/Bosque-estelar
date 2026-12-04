# Bosque Estelar · Proyecto final (Three.js)

Juego 3D en el navegador. Cada nivel tiene:

1. **Cristales:** recoge la meta de cristales del bosque generado con L-Systems antes de que acabe el tiempo.
2. **Invasores:** llegan naves enemigas que cortan los árboles con un láser (el árbol tiembla y luego cae). Si te acercas, te atacan.

Y el final cambia en un ciclo de 5 niveles:

| Nivel | Final del nivel |
|---|---|
| 1, 2 | Termina al eliminar la oleada |
| 3 | **Cinemática:** el Explorador Zix (subordinado del Comandante Krayl) aparece, avisa que ya alertó a su superior para que traiga refuerzos y escapa |
| 4 | **Mini jefe:** el Comandante Krayl llega (con una escena de entrada) y trae 2 escoltas |
| 5 | **Jefe final:** la Nave Nodriza |

El ciclo se repite (8 = espía, 9 = Krayl, 10 = Nodriza...). En las cinemáticas: Enter / Espacio / clic para avanzar el diálogo, Esc para saltar.

Al terminar el nivel aparece el resumen con el botón **🛒 Comprar mejoras** (o tecla **T**), donde gastas las monedas ganadas en mejoras para la nave y defensas para el bosque.

Cada nivel ocurre en un **escenario distinto** (se repiten en ciclo, con bosques más grandes):

| Nivel | Escenario | Qué cambia |
|---|---|---|
| 1 | Bosque Esmeralda | Noche estrellada, luciérnagas, flores luminosas |
| 2 | Bosque Otoñal | Atardecer, hojas que caen, hongos, colinas |
| 3 | Taiga Nevada | Pinos, nieve, hielo, montañas nevadas |
| 4 | Cañón del Desierto | Acacias, cactus, polvo, mesetas rojas |
| 5 | Jungla Alienígena | Plantas moradas que brillan, esporas, cristales, agujas |
| 6 | Tierras Volcánicas | Árboles quemados, lava, brasas, volcanes |

Cada escenario cambia el cielo, la niebla, las luces, la textura del suelo, **la regla del L-System** (forma de los árboles), la geometría de las hojas, las montañas, la decoración y las partículas del clima.

## Cómo ejecutarlo
- **Rápido:** doble clic en `index.html` (necesita internet para descargar Three.js).
- **Para usar tu `models/nave.glb` o `textures/suelo.jpg`:** ábrelo con Live Server o con `python -m http.server 8000`.

Si algo falla, aparece un recuadro rojo abajo a la derecha con el error.

## Controles
| Tecla | Acción |
|---|---|
| W / S | Avanzar / retroceder |
| A / D | Girar |
| E / Q | Subir / bajar |
| Shift | Turbo |
| Mouse | Apuntar |
| Clic / Espacio | Disparar (el cañón se sobrecalienta) |
| F | Misil teledirigido (se compra en la tienda) |
| R / P | Modo wireframe / pixelado |
| T | Abrir/cerrar la tienda al terminar un nivel |
| Enter | Empezar / siguiente nivel / reintentar |

## Monedas y mejoras
- Cristal: 3 monedas · Invasor: 12 + 3 × nivel · Comandante Krayl: 70 + 25 × nivel · Nodriza: 150 + 50 × nivel · Bono: 1 moneda por cada árbol salvado al terminar el nivel
- **Mejoras de la nave:** propulsores, escudo reforzado, cañón de plasma, refrigeración, multicañón (doble/triple) y misiles teledirigidos.
- **Defensas del bosque:**
  - **Escudo del bosque:** cúpula de energía; los láseres tardan +40 % más por nivel y bloquea 2 talas completas por nivel (el atacante queda aturdido).
  - **Torretas defensivas:** 2 torretas por nivel de mejora (máx. 6) que apuntan solas con `lookAt()` y disparan a invasores y nodriza.
  - **Munición de torretas:** más cadencia, alcance y daño.

## Cómo se pierde
- Te quedas sin vidas.
- Se acaba el tiempo de la fase de cristales.
- Los invasores derriban el 60 % del bosque.

Chocar con un árbol quita una vida (si quieres que solo empuje, pon `arbolQuitaVida: false`).

## Temas del curso que usa (para la plantilla de documentación)
| Semana | Tema | Dónde está en el código |
|---|---|---|
| 2–4 | Matrices Model / View / Projection, delta time | Sección 16: nave (Model), cámara que sigue (View); sección 1: `PerspectiveCamera` (Projection) |
| 4 / 11 | Transformaciones compuestas | Sección 4: caída de árboles con la matriz T(base) · R(eje, ángulo) · T(-base) |
| 7 | Primitivas, materiales, luces, texturas | Secciones 2, 3, 5 y 10 |
| 8 | GLB, teclado, cámara de seguimiento | Sección 5 (`GLTFLoader`), secciones 13 y 16 |
| 11 | L-Systems y generación procedural | Sección 4: reescritura, tortuga 3D, pila, semilla, `InstancedMesh` |
| 12 | Shaders | Sección 7: `ShaderMaterial` (fresnel + pulso + destello de daño) en cristales y nodriza |
| 14 | Rasterización | Sección 14: wireframe y pixelado |
| 15 | Morphing | Sección 6: escudo con morph target |
| Extra | Raycasting | Sección 12: la mira usa `Raycaster` desde la cámara |

## Personalizar
- **Tu nave:** pon tu modelo en `models/nave.glb`. Si aparece mirando hacia otro lado, cambia `AJUSTE_ROTACION_GLB` al inicio del script.
- **Dificultad:** todo está en el bloque `DIFICULTAD` al inicio del script (tiempo, vidas, invasores, vida de la nodriza, monedas...). Los precios están en `MEJORAS`.
- **Jefes y cinemáticas:** `eventoNivel()` decide qué pasa en cada nivel; los jefes están en `TIPOS_JEFE` y los diálogos en `cinematicaEspia()` y `cinematicaComandante()` (sección 11a).
- **Escenarios:** edita o agrega entradas en `ESCENARIOS` (sección 3b): colores, regla del L-System, montañas, decoración y clima.
