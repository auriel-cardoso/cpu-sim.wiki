
# Cómo se implementará primero
El interprete de instrucciones será algo simple, tendremos una estructura PCB que será manipulada por una instrucción que haya sido decodificada. La decodificación determinará que instrucción y que registros manipular dentro de PCB.
- Las instrucciones serán implementadas internamente por simples funciones en C que manipulen los "registros" de la estructura, estos únicamente podrán manipular los "registros" del PCB indicado.
- Haremos una correspondencia de registros a índices de un arreglo así la cadena "AX" corresponderá con el valor entero de una enumeración 
- El registro IR será también un entero, este será codificado de forma que se usarán los siguientes bits: 0-4 instrucción, 5-8 registro a, 9-12 registro b, 12-32 desocupado.
- Una instrucción cargada será almacenada de forma compacta en una estructura, contendrá un apuntador a la función que realizará y dos cadenas indicando que registros serán manipulados.

# Como será implementado después
Será requerida una factorización del código que separe bien lo que es el hardware simulado y el sistema operativo diseñado sobre ese hardware. Principalmente tendrá que ser separado el PCB de la ejecución de instrucciones, así primeramente las instrucciones solo manipularán registros y no se preocuparán de nada del PCB.
- Podría hacer una estructura de datos que sea llamada CPU.
- Falta también hacer que las instrucciones puedan tomar valores enteros.z