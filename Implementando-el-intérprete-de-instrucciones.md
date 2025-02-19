Para el interprete de instrucciones tendremos que implementar tanto la estructura PCB como las instrucciones:
- Las instrucciones serán implementadas internamente por simples funciones en C que manipulen los "registros" de la estructura.
- ¿Cómo es que las funciones conocerán que registros manipular? las funciones solo manipularán direcciones en memoria, será el interprete disponible el que será capaz de decodificar y determinar los registros a manipular.
- El PCB será el que contendrá los registros, será manipulado al ejecutar las instrucciones.
- Una instrucción cargada será almacenada de forma compacta en una estructura, contendrá un apuntador a la función que realizará y dos cadenas indicando que registros serán manipulados.
- Al ejecutarse una instrucción, esta tomará el PCB y lo manipulará.

## Decodificación
Las instrucciones serán tomadas desde una cadena, esta cadena será interpretada parte en parte
- Primero identificamos la instrucción
- Después, el primer argumento
- Y si se es provisto tomamos el tercer argumento.
Identificaremos el registro del que se trata