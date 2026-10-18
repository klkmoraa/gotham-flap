# Gotham Flap

Juego estilo Flappy Bird con tres héroes y cuatro ciudades. Es un solo archivo, `index.html`, sin dependencias ni proceso de compilación: ábrelo en el navegador y a jugar.

## Cómo jugar

| Acción | Teclado | Táctil / ratón |
| --- | --- | --- |
| Aletear | `Espacio`, `↑` o `W` | Tocar o hacer clic en la pantalla |
| Poder especial (cuando la barra está llena) | `E`, `Shift` o `Q` | Botón inferior del poder |
| Cambiar de héroe en el menú | `←` `→` o `1` `2` `3` | Tarjetas del menú |
| Pausa | `P` o `Esc` | Botón de pausa |
| Sonido | `M` | Botón de sonido |

Cada torre que cruzas suma un punto. La barra de poder se carga al pasar torres; si cruzas justo por el centro del hueco («Perfecto») se carga más rápido.

## Héroes

| Héroe | Rasgo | Poder especial |
| --- | --- | --- |
| **Batman** | Cae más despacio y carga el poder cada 6 torres | **Visión detective**: frena el tiempo, resalta los obstáculos y marca la ruta segura |
| **Flash** | El mundo va un 15 % más rápido y su silueta es la más delgada | **Fuerza de la velocidad**: corre solo por los huecos a toda velocidad y atraviesa lo que toque |
| **Superman** | Flota más y empieza cada vuelo con un escudo | **Embestida de acero**: invulnerable durante unos segundos, destroza vigas y torres |

## Ciudades

- **Gotham**: medianoche con lluvia, rayos, bati-señal, gárgolas y torres góticas.
- **Central City**: atardecer eléctrico, letreros de neón, brasas flotando y rayos dorados.
- **Metrópolis**: mediodía soleado, rascacielos de cristal, grúas, dirigible y bandadas de pájaros.
- **Fortaleza ártica**: aurora boreal, estrellas, montañas nevadas, cristales de hielo y nieve.

En modo **Recorrido** el vuelo empieza en la ciudad del héroe y cambia de ciudad cada 10 torres con un fundido. También puedes fijar una ciudad desde el menú.

## Power-ups

| Power-up | Efecto |
| --- | --- |
| Escudo | Absorbe un golpe (acumula hasta 2) |
| Puntos ×2 | Cada torre vale doble durante 10 s |
| Mini | El héroe se encoge durante 8 s |
| Poder lleno | Llena la barra del poder especial |

## Detalles técnicos

- Canvas 2D con física a paso fijo (240 Hz) y paralaje en varias capas.
- Fondos generados por código y cacheados por ciudad.
- Sonido sintetizado con Web Audio (no hay archivos de audio).
- El récord de cada héroe, el héroe elegido y el ajuste de sonido se guardan en `localStorage`.
- Respeta `prefers-reduced-motion`: sin destellos, sin sacudidas de cámara y con menos partículas.

---

Proyecto de fans sin fines comerciales. Batman, Flash, Superman y sus ciudades son marcas de DC Comics; este repositorio no está afiliado a DC.
