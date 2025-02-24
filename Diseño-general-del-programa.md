# Separación entre CPU y Sistema Operativo
El código dentro de este repositorio será enfocado a la creación y mantenimiento de una arquitectura simple de computadora simulada en C, sobre este código será construida una interfaz de terminal que permitirá interactuar con la CPU, dicha interfaz también estará disponible en este mismo repositorio. Más adelante, será construido un sistema operativo sobre la cpu simulada, y a se usará la interfaz para realizar pruebas dentro de este sistema operativo, siendo la primera parte de este sistema operativo la creación de un o varios PCB para el manejo de la ejecución de múltiples procesos. Será necesario hacer una buena separación de entre lo que es el hardware simulado y el sistema operativo diseñado sobre ese hardware. La siguiente parte del documento se preocupará de como se interpretarán las instrucciones y se dejará en otro lado más detalles sobre la construcción del sistema operativo.

# Simulación de Hardware
Tendremos una CPU cuyas únicas capacidades serán:
- Almacenamiento de valores en memoria a través de seis registros enteros.
- Ejecución de operaciones básicas sobre ellos: ADD, SUB, MUL, DIV, INC, DEC, y END

Esto implementará todo lo requerido de la CPU.

# Detalles de implementación
## CPU
Se realizará una estructura de datos llamada CPU, esta cargará en su memoria instrucciones dadas desde un archivo y al evaluarlas hará alteraciones en sus registros propios. Si ocurre algún error dentro de la ejecución de esta CPU simplemente será notificado.
Para facilitar el desarrollo de esta CPU se le dará una frecuencia de actualización y se asumirá además que cada instrucción que toma le tardará un ciclo en ejecutarse. Estará disponible una función que permita avanzar en los ciclos de la computadora, y será además posible obtener los valores de cada registro mientras la CPU está "pausada" (no se ha llamado la función de siguiente ciclo).
- Haremos una correspondencia de registros a índices de un arreglo así la cadena "AX" corresponderá con el valor entero de una enumeración 
- El registro IR será también un entero, este será codificado de forma que se usarán los siguientes bits: 0-6 instrucción, 7-12 registro a, 13-18 registro b, 19-32 desocupado.

## Instrucciones de registros vs inmediatas
La CPU al decodificar instrucciones tendrá que determinar si una instrucción utiliza únicamente registros o utiliza un valor inmediato, para conocer si esta es una u otra se usará una unión etiquetada que indicará si la instrucción es inmediata o no. 

## Front-end del simulador
El front-end mostrará en una interfaz de terminal el estado actual de la CPU así como mensajes de depuración generados por ella y un prompt de comandos disponible que permitirá modificar la ejecución de la CPU interactivamente.