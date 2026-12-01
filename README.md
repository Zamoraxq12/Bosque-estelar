# Bosque Estelar · Proyecto final (Three.js)

Juego 3D en el navegador en tres fases por nivel:

1. **Cristales:** recoge la meta de cristales del bosque generado con L-Systems antes de que acabe el tiempo.
2. **Invasores:** llegan naves enemigas que cortan los árboles con un láser (el árbol tiembla y luego cae). Si te acercas, te atacan.
3. **Nave nodriza:** un jefe con mucha vida que derriba árboles, dispara en abanico y, a media vida, llama refuerzos.

Al terminar el nivel se abre la **tienda**, donde gastas las monedas ganadas.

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
| Enter | Empezar / siguiente nivel / reintentar |

## Monedas y mejoras
- Cristal: 2 monedas · Invasor: 10 + 2 × nivel · Nodriza: 100 + 50 × nivel
- Mejoras: propulsores, escudo reforzado, cañón de plasma, refrigeración, multicañón (doble/triple) y misiles teledirigidos.

## Cómo se pierde
- Te quedas sin vidas.
- Se acaba el tiempo de la fase de cristales.
- Los invasores derriban la mitad del bosque.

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
- **Dificultad:** `parametrosNivel()`, la vida de la nodriza en `iniciarJefe()` y los precios en `MEJORAS`.
