En la segunda entrega para sistemas operativos nos encargaremos de implementar un sistema operativo sencillo que sea capaz de ejecutar el esquema de planificación round-robin. Esta entrega será considerada como exitosa cuando podamos asignar múltiples procesos al sistema operativo y que este permita su ejecución exitosa.

# Definición de procesos
- Los procesos tendrán nombre legible por humanos, este nombre hará referencia al archivo que cargan en memoria y servirán para referirse al conjunto de instrucciones cargadas desde ese archivo a la memoria principal.
- El nombre del proceso para manejo del sistema operativo será su process id, que será único y creado secuencialmente.
    - Si se crea a 1, 2 y 3, después 1 completa su ejecución, y se agrega un nuevo proceso este tomará el valor de 4. No reutilizaremos PIDs.
- Estos procesos serán guardados en múltiples listas de procesos:
    - listos: procesos que no están en ejecución de la CPU pero estan listos para ejecutarse.
    - ejecución: procesos en ejecución actualmente por la CPU, por ahora será uno solo
    - terminados: procesos que llegaron a su END o recibieron una señal KILL.
- El sistema operativo tomará procesos de la lista de listos y lo pasará a la lista de ejecución. Cuando el sistema operativo inicie verá que la lista de ejecución estará vacía y el primer proceso de listos.
- KILL {PID} será uno de los nuevos comandos que agregaremos.
## Implementación de procesos con PCB
- Los procesos serán representados internamente usando los PCB, este PCB guardará el contexto de ejecución del proceso (sus registros). El contexto solo será actualizado cuando se requiera cambiar de proceso, el contexto deberá de poder ser obtenido a través de los registros expuestos de la CPU a través de una función `cpu_dump_context`.
- Cada proceso tendrá un PC propio, este PC será relativo al propio proceso que se está ejecutando por simplicidad del proyecto.
    - ¿Cómo sería si la CPU tuviera una única memoria de instrucciones? Eso parece bastante complejo y ni idea de como implementarlo.

# Especificación de Round robin
- Para implementar round-robin implementaremos el concepto de rebanadas de tiempo. Definiremos un MAX_QUANTUM el cual indicará la cantidad máxima de instrucciones consecutivas por proceso, cada proceso en ejecución tendrá un quantum que indique la cantidad de instrucciones ejecutadas consecutivamente por el proceso.
- Una vez que se llega al MAX_QUANTUM el proceso deja de estar en ejecución y pasa a la lista de listos.

# Diseño de la API/Biblioteca del SO
- Crearemos un proceso en el sistema operativo con `new process`, este recibirá un programa y el sistema operativo ya manejará internamente a este proceso.
- La lista que usaremos para implementar los procesos será una lista enlazada, a través de ella implementaremos las funciones del sistema operativo: `os_process_new`, `os_process_next` (privado solo para manejo interno) , `os_process_kill`.
- PENSAR: ¿Qué otras funciones tendrá que tener el sistema operativo para esta entrega?
- Otras funcione que tendrá que tener expuesto el SO serían: `os_process_current`.

# Diseño de la lista
- La lista tendrá que tener `list_push_back`, `list_search`, `list_peek`, `list_remove_first`, `list_remove` con el fin de implementar las siguientes acciones: insertar el último proceso en el último lugar, buscar si existe un proceso para manipularlo, tomar el primero de los procesos sin quitarlo de la lista, tomar el primer proceso y quitarlo de la lista.

# Diseño/requisitos de interfaz gráfica
- Haremos un apartado PCB en la interfaz de ncurses, este mostrará la información acerca de las tres listas: procesos listos, en ejecución y terminados.
    - Cada uno de estos procesos será mostrado de forma que quepan en pantalla y en su apartado tomando aproximadamente otros 80x24.
- Para mayor flexibilidad haremos que la frecuencia de la CPU pueda cambiar tanto con el comando `FREQ {FREQ_IN_HZ}` como con los atajos o bien -> <-, esto queda por decidirse.

# Dudas
- DUDA: la lista de ejecución siempre será de un proceso?, llegaremos a implementar concurrencia? no implementaremos concurrencia, puede no ser una lista
- DUDA: la meta de esta entrega es implementar round-robin? si
- DUDA: ¿IR es la instrucción que se ejecutará próximamente? ¿la cpu toma la instrucción de IR para ejecutarla? si
- DUDA: PC apunta a la instrucción que está en IR o apunta un lugar más adelante? sí, apunta una más adelante.
- DUDA: Los PCB de los procesos deberían actualizar sus registros únicamente cuando se recuperan para cambiar el contexto de la CPU? Yo digo que sí pues el valor del proceso actual lo podemos ver en los registros. el profe dice que se actualiza siempre que cambien.