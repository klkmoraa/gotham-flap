# Gotham Flap

Juego estilo Flappy Bird con nueve héroes y cuatro ciudades. Todo el juego está en `index.html`, sin dependencias ni proceso de compilación.

**Jugar:** https://klkmoraa.github.io/gotham-flap/

Funciona en computadora y en el móvil (Safari en iPhone y Chrome en Android), en vertical y en horizontal. En el iPhone puedes usar *Compartir → Añadir a pantalla de inicio* para abrirlo a pantalla completa con su propio icono.

## Cómo jugar

| Acción | Teclado | Táctil / ratón |
| --- | --- | --- |
| Aletear | `Espacio`, `↑` o `W` | Tocar o hacer clic en la pantalla |
| Poder especial (cuando la barra está llena) | `E`, `Shift` o `Q` | Botón inferior del poder |
| Cambiar de héroe en el menú | `←` `→` o `1` a `9` | Tarjetas del menú |
| Pausa | `P` o `Esc` | Botón de pausa |
| Sonido | `M` | Botón de sonido |

Cada torre que cruzas suma un punto. Apunta al diamante dorado en el centro para un **Perfecto** y carga más rápido. El primer poder llega con tres pasos normales o dos perfectos; a partir de ahí se carga al ritmo de cada héroe.

**Volver a volar** conserva el patrón de la ruta para que puedas practicarlo. Vuelve al menú para iniciar una ruta nueva. Las aperturas se van estrechando y la velocidad sube conforme avanzas.

## Héroes

El selector tiene una vista previa de cada héroe, nueve tarjetas y un indicador de récord. Al girar el dispositivo durante el vuelo, la partida se pausa para que puedas retomar el control.

| Héroe | Rasgo | Poder especial |
| --- | --- | --- |
| **Batman** | Cae más despacio y carga el poder cada 6 torres | **Visión detective**: frena el tiempo y muestra el arco del próximo salto |
| **Flash** | El mundo va un 15 % más rápido y su silueta es la más delgada | **Fuerza de la velocidad**: cruza cuatro huecos a toda velocidad sin romperlos |
| **Superman** | Flota más y empieza cada vuelo con un escudo | **Embestida de acero**: invulnerable durante unos segundos, destroza vigas y torres |
| **Wonder Woman** | Buen control en vuelo | **Lazo de la verdad**: alinea los tres próximos huecos a tu altura |
| **Aquaman** | Vuelo más lento y flotante | **Marea atlante**: cubre las torres inferiores y te impulsa al rozar el suelo |
| **Linterna Verde** | Impulso fuerte | **Constructo esmeralda**: dos barreras absorben choques o caídas |
| **Detective Marciano** | Vuelo ligero | **Intangibilidad**: recarga al atravesar paredes sólidas, pero no evita el suelo |
| **Cyborg** | Caída rápida | **Pulso magnético**: atrae una mejora ×2, un escudo y un Mini |
| **Canario Negro** | Vuelo veloz | **Grito del Canario**: derriba los dos próximos obstáculos |

Cada héroe tiene su propia animación: la capa planeadora de Batman con aleteo en dos tiempos, la carrera de Flash con estela eléctrica e imágenes residuales, y la capa de Superman simulada con física (cadena verlet empujada por el aire). Todos tienen contorno de tinta, luz de borde según la ciudad, parpadeo, *squash & stretch* al aletear y sombra sobre la azotea.

## Ciudades

- **Gotham**: medianoche con lluvia que salpica las azoteas, rayos, bati-señal, gárgolas y torres góticas.
- **Central City**: atardecer eléctrico, letreros de neón, brasas flotando y rayos dorados.
- **Metrópolis**: mediodía soleado, rascacielos de cristal, grúas, dirigible, paneles solares y bandadas de pájaros.
- **Fortaleza ártica**: aurora boreal, estrellas, montañas nevadas, cristales de hielo y nieve.

En modo **Recorrido** el vuelo empieza en la ciudad del héroe y cambia de ciudad cada 10 torres con un fundido. También puedes fijar una ciudad desde el menú.

## Power-ups

| Power-up | Efecto |
| --- | --- |
| Escudo | Absorbe un golpe (acumula hasta 2) |
| Puntos ×2 | Cada torre vale doble durante 10 s |
| Mini | El héroe se encoge durante 8 s |
| Poder lleno | Llena la barra del poder especial |

Los power-ups se acercan solos al héroe cuando pasa cerca.

## Detalles técnicos

- Canvas 2D con física a paso fijo (240 Hz), cámara con paralaje vertical y momentos de cámara lenta al activar un poder o al chocar.
- Fondos generados por código y cacheados por ciudad (con liberación de memoria pensada para Safari).
- Sonido sintetizado con Web Audio, sin archivos de audio; se desbloquea con el primer toque en iOS.
- Táctil sin zoom ni desplazamiento accidental, zonas seguras del notch y de la barra de inicio, y diseño propio para móviles en horizontal.
- El récord de cada héroe, el héroe elegido y el ajuste de sonido se guardan en `localStorage`.
- Respeta `prefers-reduced-motion`: sin destellos, sin sacudidas de cámara y con menos partículas.

---

Proyecto de fans sin fines comerciales. Los personajes y sus ciudades pertenecen a DC Comics; este repositorio no está afiliado a DC.
