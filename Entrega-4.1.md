# La esencia de la práctica
Implementaremos una memoria SWAP capaz de mantener un máximo de 65536 instrucciones. La unidad de almacenamiento en la SWAP será la instrucción (en nuestro caso toma 8 bytes, en los demás 32 bytes) o mejor dicho, la palabra. Esta memoria SWAP se seccionará en 4096 marcos de 16 palabras cada uno.
Como tal será el SO quien cargará programas en memoria SWAP tomando los marcos libres que se necesitan. Más tarde la CPU cargará instrucciones desde la SWAP con ayuda del MMU que tendrá conocimiento del proceso en ejecución, su tabla de marcos y el valor del PC obteniendo la instrucción adecuada desde la SWAP.
La TUI ahora nos permitirá visualizar: marcos usados (especificando a cual proceso pertenece), instrucciones almacenadas en swap (mostrando marco, offset, posición real en memoria y la instrucción decodificada), además, ahora mostraremos un cuadro especial para el proceso que incluirá información de los marcos que usa en SWAP, la dirección real del PC en SWAP e información de relevancia del PCB no mostrada en el cuadro de las listas. Se podrá desplazar las listas de marcos y swap usando combinaciones de teclas (por definir). 

Detalles clave del documento:
- Tendremos páginas/marcos de 16 instrucciones.
- PC relativo a un proceso, será su dirección virtual.
- En la info del proceso mostraremos el PC y dirección real en SWAP, en formato hexadecimal.
- Marcos enumerados en hexadecimal.
- La SWAP estará expuesta literalmente como un archivo en el disco duro, esta deberá actualizarse cada que se hace una operación en ella.
- Procesos hermanos se repetirán; procesos iguales pero de otros usuarios no son hermanos
- Se notificará un error cuando haya un proceso más grande que la SWAP que se intenta cargar.

Detalle clave de la implementación:
- Leemos el archivo, lo traducimos a nuestro formato de instrucciones y buscamos el su espacio en la SWAP, si no hay espacio metemos el PCB de este en "nuevos".
- Para cargar programas en SWAP, revisamos cuantos frames hay disponibles, y empezamos a agregar frames de instrucciones desde `instmem` al frame correspondiente en SWAP, colocando las instrucciones en los primeros marcos libres que hallemos.
- La CPU tendrá como memoria principal al SWAP ahora, `instmem` será simplemente de tamaño 65535, y las instrucciones que se carguen en IR serán cargadas ahora con un MMU.

# Plan
1. Hacer que CPU recurra a un MMU abstracto para recibir la siguiente instrucción y guardarla en IR.
2. Implementar todo el aspecto de TUI para visualización del SWAP y marcos.
    1. Definir combinaciones de teclas para desplazarse en listas de marcos y swap.
3. Crear funciones y abstracciones necesarias para manipular SWAP. Será externamente un archivo el cálculo del offset es algo trivial en el archivo, siguiendo algo del estilo `fseek(swapfile, (frame_size*curr_frame) * sizeof(struct instruction)` seguido de `fwrite(new_frame, sizeof(struct instruction), 16, swapfile)` para escribir un marco completo sobre el marco antiguo.