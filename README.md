# NONAMED MEJORADO (MSX1)

Versión mejorada no oficial del juego Nonamed, de Dinamic (1986).

En la versión 1.2 está el juego con el parche ya incluido, se han quitado los dos EXTRAS, dado que provocaba fallos en el marcador de vidas. Intentaré solucionarlo en una versión futura. Gracias por la comprensión.

En la versión 1.1 está el juego con el parche ya incluido, se ha quitado el extra de al terminar el juego, el mensaje final va acompañado de una frase nueva elegida al azar.

## CÓMO APLICAR EL PARCHE  (YA NO ES NECESARIO, EL PARCHE YA ESTÁ INCLUIDO EN EL TSX)

1. Necesitas el TSX original. El nombre del fichero da igual, pero el contenido tiene que ser exactamente este volcado (el usado para el parche se llama así):

   `Nonamed (1986)(Dinamic Software)(ES)[!][RUN'CAS-'][v0.8.4b][Alt CRC].tsx`

   | Dato | Valor |
   |---|---|
   | Tamaño | 46016 bytes |
   | CRC32 | `A3D57F8E` |
   | SHA-1 | `de20084adf1f39e09bf3f6951a45e75f2224ad60` |

2. Aplica `nonamed-mejorado.ips` al TSX con un programa compatible con parches IPS, como [Floating IPS (Flips)](https://github.com/Alcaro/Flips). Comprueba antes los datos de la tabla: IPS no avisa si el fichero de partida no es el correcto.

   openMSX admite IPS en cartuchos y discos, pero no en cintas, así que hay que parchear el fichero antes de cargarlo.
3. El TSX resultante debe ocupar 47604 bytes (CRC32 `11266F5F`).
4. Cárgalo en el MSX con `RUN"CAS:"`.

## REQUISITOS

- Probado en openMSX con una máquina MSX1 Sony HB-20P. No se ha probado en un MSX real.
- El parche usa la memoria alta, así que probablemente no funcione en un MSX con disquetera.

## CAMBIOS RESPECTO A LA VERSIÓN ORIGINAL

### Controles

- **Teclas predefinidas:** cursores IZQUIERDA y DERECHA para moverse, cursor arriba para SALTAR, cursor abajo para AGACHARSE y ESPACIO para golpear.
- **Agacharse:** el personaje sigue agachado mientras mantienes la tecla y se levanta al soltarla. En el original se levantaba solo cada 6 fotogramas.
- **Toques cortos (teclado):** el teclado se mira varias veces por fotograma y se recuerdan las pulsaciones nuevas.
- **Prioridad (teclado):** con las dos direcciones pulsadas, gana la más reciente.
- **Pausa:** se pausa y se reanuda con P o STOP. Si asignas la P a un control, solo vale STOP.

### Velocidad

El juego va casi al doble: de unos 5,3 fotogramas por segundo a unos 9,5 (medido en emulador).

### Giro del personaje

El original sufría un congelamiento de todo el juego cada vez que el personaje se giraba (también ocurre en la versión de Spectrum). Se ha eliminado: el fotograma del giro pasa de 0,29 segundos a 0,12 como máximo.

### Enemigos en los bordes

Cuando el personaje está cerca del borde de la pantalla, al final de un scroll, los enemigos podían aparecer de golpe. Los programadores ya lo tuvieron en cuenta, pero se quedaron cortos: el margen era de 6 columnas por la izquierda y 4 por la derecha. Ahora es de unas 10 por cada lado.

### Sonido

- Eliminado el chasquido de las teclas.
- La música del menú pasa de volumen 6 a 12, sobre un máximo de 15. Los efectos de la partida suenan a 15.

### Extras (ELIMINADOS LOS EXTRAS EN LA VERSIÓN 1.2)

- Al conseguir la llave aparece un mensaje con una pista sutil sobre lo que debes hacer, y una pista visual ayuda a identificar el paso final.
- Al terminar el juego, el mensaje final va acompañado de una frase nueva elegida al azar. (ELIMINADO EN LA VERSIÓN 1.1. daba errores en las vidas)

## DETALLES TÉCNICOS

### Velocidad

La mayor mejora viene de copiar la pantalla a la memoria de vídeo de forma más eficiente y reescribir solo los colores que cambian.

- **Borrado del búfer** (`92A6h`): se sustituye `LDIR` por escrituras con `PUSH`.
- **Copia a vídeo** (`EA5Bh`): bucle desenrollado. Los colores solo se reescriben en las celdas que cambian, comparando con una copia de 512 bytes en `8000h`.
- **Invalidación de esa copia** (`EB84h`, `8938h`, `8831h`): cuando otra rutina escribe en vídeo, se repintan todos los colores.
- **Dibujo del decorado** (`92F3h`): bucle de 8 bytes desenrollado.

### Giro

La causa del congelamiento era que, en cada cambio de sentido, el juego volteaba en espejo de golpe todos los dibujos del protagonista (unos 2400 bytes), se fueran a pintar o no.

- **Ahora** (`9235h`, `9162h`): al girar solo se anota el sentido, y cada bloque de 8 filas se voltea justo antes de pintarlo.
- **Espejo** (`9270h`): usa una tabla de 256 bytes en `5C00h` en lugar de invertir bit a bit.

### Controles

- **Agacharse** (`952Dh`): la cuenta atrás no avanza mientras mantienes abajo.
- **Toques cortos** (`9021h`, `9342h`): lectura del teclado repartida por el fotograma.

### Carga

- Solo cambia el bloque principal del TSX, que crece unos 1600 bytes.
- Al arrancar (`84FCh`), copia el código nuevo a `EE80h` y aplica los parches en memoria.

## CURIOSIDADES DEL JUEGO ORIGINAL

- Mientras suena la música del menú, mantén pulsada la COMA y el volumen irá bajando y subiendo.
- Mantén pulsada la tecla CERO mientras eliges el control en el menú y tendrás vidas infinitas.

## LICENCIA

El juego original pertenece a sus titulares (Dinamic Software, 1986). Esto es una modificación no oficial, sin ánimo de lucro, con fines de preservación y experimentación.

