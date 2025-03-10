@workspace Buenos días Copilot, actualmente estamos diseñando un conjunto de proyectos para la materia de "Sistemas Operativos" que yo y unos compañeros estamos teniendo. Como objetivo final tendremos un sistema operativo construido sobre una CPU simulada creada por nosotros mismos. Ahora, para que este proyecto pueda ser bien desarrollado tenemos que tener bien definido un plan que seguiremos para el desarrollo y de cierta forma predecir que es lo que haremos en el código. Requiero de ayuda para definir la estructura que seguirá este proyecto.
¿Qué es lo que llevo actualmente? Tenemos casi completa la CPU simulada, así como un front-end en Ncurses que nos permite manipularla, también tenemos definido que este proyecto se separará en otros tres proyectos más pequeños para hacerlo más modular (cpu simulada, estructuras de datos que ocuparemos, sistema operativo, intefaz gráfica que te permita manipular a la CPU y el SO).
¿Qué nos hace falta? Definir un plan para llevar a cabo la implementación de la base del sistema operativos, en este caso implementar una cola de Process Control Blocks que nos permita manejar la ejecución de múltiples programas. De este plan queda claro ya que tendrá que ser hecho como un proyecto separado de 'cpu-sim', en esta caso será llamado simplemente 'os'.

Recopilando información del área de trabajo# Plan para la Implementación de un Sistema Operativo Simulado

## Visión General de la Arquitectura Modular

Basado en tu código actual, te sugiero la siguiente estructura para el proyecto de sistema operativo (`os`) que debe interactuar con tu CPU simulada:

```
os/
├── include/
│   ├── pcb.h          (Definición de Process Control Block)
│   ├── scheduler.h    (Planificador de procesos)
│   ├── process.h      (Funciones de gestión de procesos)
│   └── ipc.h          (Comunicación entre procesos)
├── src/
│   ├── pcb.c
│   ├── scheduler.c
│   ├── process.c
│   └── ipc.c
├── tests/
│   ├── pcb_tests.c
│   └── scheduler_tests.c
└── meson.build
```

## Componentes Principales

### 1. Process Control Block (PCB)

```c
// pcb.h
struct pcb {
    uint32_t pid;                  // Identificador de proceso
    enum process_state state;      // READY, RUNNING, BLOCKED, TERMINATED
    int64_t priority;              // Prioridad del proceso
    struct cpu_context {           // Estado de la CPU para este proceso
        int64_t regs[REG_LIMIT];   // Copia de los registros
        struct inst *next_inst;    // Próxima instrucción a ejecutar
    } context;
    struct timespec creation_time; // Tiempo de creación
    struct timespec cpu_time;      // Tiempo de CPU acumulado
};
```

### 2. Scheduler (Planificador)

```c
// scheduler.h
enum scheduler_algorithm {
    SCHED_FIFO,          // First-In-First-Out
    SCHED_ROUND_ROBIN,   // Round Robin con quantum
    SCHED_PRIORITY       // Basado en prioridades
};

struct scheduler {
    enum scheduler_algorithm algorithm;
    struct queue *ready_queue;     // Cola de procesos listos
    struct queue *blocked_queue;   // Cola de procesos bloqueados
    struct pcb *current_process;   // Proceso en ejecución
    struct timespec quantum;       // Para Round Robin
};
```

### 3. Funciones de API para el Sistema Operativo

```c
// Inicialización del SO
int32_t os_init(struct cpu *cpu);

// Creación de proceso
int32_t os_create_process(const char *program_file, int priority);

// Planificación y ejecución
int32_t os_schedule_next(void);
int32_t os_run_process(struct pcb *process);

// Cambio de contexto
int32_t os_context_switch(struct pcb *from, struct pcb *to);

// Para la interfaz gráfica
struct pcb *os_get_process_info(uint32_t pid);
struct queue *os_get_ready_queue(void);
```

## Plan de Implementación

### Fase 1: Estructuras Básicas
1. Implementar estructura del PCB
2. Crear colas para procesos (ready, blocked)
3. Implementar funciones básicas para cambio de contexto
4. Agregar soporte para guardar/cargar estado de CPU

### Fase 2: Integración con la CPU
1. Modificar CPU para soportar interrupciones
2. Implementar mecanismo para guardar contexto de proceso
3. Adaptar el ciclo de ejecución para trabajar con el scheduler

### Fase 3: Algoritmos de Planificación
1. Implementar FIFO (más simple)
2. Añadir planificación Round Robin
3. Implementar planificación por prioridades

### Fase 4: Gestión de Procesos
1. Interfaz para crear/terminar procesos
2. Soporte para bloqueo/desbloqueo
3. Implementar contabilidad básica (tiempo de ejecución)

### Fase 5: Integración y Pruebas
1. Conectar con la interfaz gráfica existente
2. Pruebas de integración con múltiples programas
3. Visualización del estado de los procesos

## Comunicación entre Módulos

Para mantener la modularidad, deberías definir interfaces claras entre:

1. **cpu-sim → os**: Para notificar interrupciones, finalización de instrucciones
2. **os → cpu-sim**: Para cargar/guardar contexto, ejecutar instrucciones
3. **os → interfaz**: Para mostrar estado de procesos, colas

## Propuesta para Implementación Inicial

Comienza implementando PCB y un scheduler FIFO simple:

```c
// pcb.c básico
struct pcb *pcb_new(uint32_t pid, const char *program_file) {
    struct pcb *new_pcb = calloc(1, sizeof(*new_pcb));
    if (!new_pcb) return NULL;
    
    new_pcb->pid = pid;
    new_pcb->state = PROCESS_READY;
    // Cargar programa desde archivo
    // ...
    return new_pcb;
}

// scheduler.c básico
int32_t scheduler_add_process(struct scheduler *sched, struct pcb *process) {
    if (queue_enqueue(sched->ready_queue, process) != 0)
        return -1;
    return 0;
}

struct pcb *scheduler_next_process(struct scheduler *sched) {
    return queue_dequeue(sched->ready_queue);
}
```

¿Te gustaría que desarrolle algún aspecto específico de este plan con más detalle?