# NONAMED MEJORADO (MSX1)

Versión mejorada no oficial del juego Nonamed, de Dinamic (1986).

## VERSIÓN ACTUAL

La versión más nueva es la **1.3**, donde se soluciona el bug de las vidas infinitas y se vuelven a añadir los extras que se habían quitado en la 1.2. Esperemos que todo este bien y no aparezcan más fallos. Gracias por la comprensión. 
Se ofrece como un fichero TSX con el parche ya incluido.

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

El juego va casi al doble: de unos 5,3 fotogramas por segundo a unos 9,5 (medido en emulador). La mayor mejora viene de copiar la pantalla a la memoria de vídeo de forma más eficiente y reescribir solo los colores que cambian.

### Giro del personaje

El original sufría un congelamiento de todo el juego cada vez que el personaje se giraba (también ocurre en la versión de Spectrum). Se ha eliminado: el fotograma del giro pasa de 0,29 segundos a 0,12 como máximo. 
La causa del congelamiento era que, en cada cambio de sentido, el juego volteaba en espejo de golpe todos los dibujos del protagonista (unos 2400 bytes), se fueran a pintar o no.

### Enemigos en los bordes

Cuando el personaje está cerca del borde de la pantalla, al final de un scroll, los enemigos podían aparecer de golpe. Los programadores ya lo tuvieron en cuenta, pero se quedaron cortos: el margen era de 6 columnas por la izquierda y 4 por la derecha. Ahora es de unas 10 por cada lado.

### Sonido

- Eliminado el chasquido de las teclas.
- La música del menú pasa de volumen 6 a 12, sobre un máximo de 15. Los efectos de la partida suenan a 15.

### Fallos corregidos

- **Marcador de vidas:** tras un rato de juego, cada muerte podía empezar a quitar 2 vidas o más. Con pocas vidas, el marcador daba la vuelta (de 1 pasaba a 255) y en la práctica eran vidas infinitas. La causa era que la cantidad que resta cada muerte compartía memoria con el contador de números al azar. 

### Extras

- Al conseguir la llave aparece un mensaje con una pista sutil sobre lo que debes hacer, y una pista visual ayuda a identificar el paso final.
- Al terminar el juego, el mensaje final va acompañado de una frase nueva elegida al azar.


## CURIOSIDADES DEL JUEGO ORIGINAL

- Mientras suena la música del menú, mantén pulsada la COMA y el volumen irá bajando y subiendo.
- Mantén pulsada la tecla CERO mientras eliges el control en el menú y tendrás vidas infinitas.

## LICENCIA

El juego original pertenece a sus titulares (Dinamic Software, 1986). Esto es una modificación no oficial, sin ánimo de lucro, con fines de preservación y experimentación.

