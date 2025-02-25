# Separación entre CPU y Sistema Operativo
El código dentro de este repositorio será enfocado a la creación y mantenimiento de una arquitectura simple de computadora simulada en C, sobre este código será construida una interfaz de terminal que permitirá interactuar con la CPU, dicha interfaz también estará disponible en este mismo repositorio. Más adelante, será construido un sistema operativo sobre la cpu simulada, y a se usará la interfaz para realizar pruebas dentro de este sistema operativo, siendo la primera parte de este sistema operativo la creación de un o varios PCB para el manejo de la ejecución de múltiples procesos. Será necesario hacer una buena separación de entre lo que es el hardware simulado y el sistema operativo diseñado sobre ese hardware. La siguiente parte del documento se preocupará de como se interpretarán las instrucciones y se dejará en otro lado más detalles sobre la construcción del sistema operativo.

# Simulación de Hardware
Tendremos una CPU cuyas únicas capacidades serán:
- Almacenamiento de valores en memoria a través de seis registros enteros.
- Ejecución de operaciones básicas sobre ellos: ADD, SUB, MUL, DIV, INC, DEC, y END

Esto implementará todo lo requerido de la CPU.

# Especificación de requisitos
## Archivos de entrada (los programas)
Los programas serán archivos externos cargados por la CPU, parte del programa se dedicará a verificar la validez léxica y sintáctica de estos, para compatibilidad con las especificaciones del profesor dicho análisis será realizado línea por línea justo antes de ejecutar una instrucción.

## CPU
Se realizará una estructura de datos llamada CPU, esta únicamente cargará en su memoria instrucciones dadas desde un archivo y al evaluarlas hará alteraciones en sus registros propios, para facilitar la construcción del front-end esta CPU mantendrá expuestos los registros y el avance de la CPU podrá ser realizado paso a paso (por ciclo). Dentro de la ejecución de un paso será realizada una instrucción, la ejecución de esta instrucción siempre será correcta (pues se asume que el archivo ya fue revisado de errores sintácticos) a menos que se halle el final del programa o la instrucción `END`, que en ese caso simplemente se emitirá `EOF`.

## Front-end del simulador
El front-end mostrará un panel de control completo en la ventana de la terminal, principalmente se mostrará la siguiente información de la CPU:
- El estado actual de la CPU.
- Mensajes de depuración generados por ella.
- CLI para la escritura de comandos que permita manipular la ejecución de la CPU en forma interactiva.
- Estado de la cola de PCBs.

# Implementación
## Instrucciones de registros vs inmediatas
La CPU al decodificar instrucciones tendrá que determinar si una instrucción utiliza únicamente registros o utiliza un valor inmediato, para conocer si esta es una u otra se usará una unión etiquetada que indicará si la instrucción es inmediata o no.

## Arreglos de registros simulados
Los registros para tener una correspondencia clara entre cadenas y elementos de la CPU serán parte de un arreglo, los elementos de este arreglo serán accedidos con una enumeración que permita identificarlas claramente. Esto hará que además exista una correspondencia clara entre la cadena leída AX y el valor de enumeración AX.

## El registro de instrucciones será entero también
- El registro IR será también un entero, este será codificado de forma que se usarán los siguientes bits: 0-6 instrucción, 7-12 registro a, 13-18 registro b, 19-32 desocupado.