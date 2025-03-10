# El principio de manejo del equipo
Buscaremos que en el código siempre haya algo significativo que hacer para las entregas, es decir, que siempre haya un trabajo que cada uno pueda hacer que nos encamine a satisfacer y exceder los requisitos de todas las entregas. ¿Cómo lo haremos? primero nos aseguraremos de que todos tengamos la misma idea de lo que hay que hacer y como es que lo vamos a hacer, después, definiremos el trabajo pendiente de forma que todos podamos hacer algo, principalmente a través de la implementación de funciones y distintas funcionalidades del programa.

## Mi rol (de Aaron) en el equipo
En este equipo me encargaré principalmente de dirigir y administrar el desarrollo de todo el equipo, me encargaré de que el desarrollo sea escalable y que hagamos las cosas bien desde el principio. Realizaré también implementación de características pero me dejaré un trabajo más ligero que el de los demás en ese aspecto.

# El flujo de trabajo
En el desarrollo del proyecto trabajaremos de lo general a lo específico, primero en equipo definiremos que es lo que hará nuestro programa y empezaremos detalles acerca de como es que lo hará, así iteraremos entre este inicio hasta que tengamos definidos los prototipos de las funciones, progresivamente nos iremos encargando más en como implementar esos prototipos.

# Comentarios y documentación
Los comentarios seguirán la sintaxis de [Doxygen](https://www.doxygen.nl/), será con el descrito principalmente lo siguiente en nuestro código: que hace, los parámetros que se toman, lo que se devuelve, consideraciones para el uso del código.
Cualquier aclaración sobre **cómo** se hace alguna parte del código será comentada justo sobre el código al que se refiere.

# Comentarios y actividades
Como nuestro código estará en crecimiento pero también tendrá que ser funcional, las acciones que queden pendientes para hacer en el código quedarán definidas como `/* TODO: este es un texto de ejemplo. */`. Cada TODO tendrá que decir lo siguiente[^1]:
1. El código no debería estar como está actualmente.
2. La motivación que hizo que el código fuera hecho de tal forma.
3. Cuál es la finalidad de la modificación propuesta.
Estos comentarios serán más tarde recopilados por Doxygen y podrán ser creados también como issues de GitHub.

# El uso de la IA para el proyecto
La IA generativa es una herramienta que podemos usar para potenciar nuestras capacidades de creación, usarla para crear código por nosotros es una de sus aplicaciones pero la podemos usar de otras formas, principalmente pienso en que la podemos usar para aprender más sobre el desarrollo y la dirección que podemos tomar.
- Podemos discutir con ella el diseño y las implementaciones que vayamos realizando con el fin de obtener otra opinión. Básicamente: desarrollamos nuestro plan, lo consultamos con la IA y evaluamos que podemos mejorar en nuestro plan de desarrollo de código; también consultamos sobre la implementación del código y si esta puede ser mejorada.

En este proyecto probaremos Claude, o3-mini, Qwen y deepseek-r1 para ver cual es el modelo más adecuado para ayudarnos. Esto será una actividad que nos repartiremos para ayudarnos a determinar cual modelo es mejor.

# Pruebas unitarias e integración continua
Los ejecutables de pruebas unitarias para todos nuestros proyectos serán manejados por meson, estos preferiblemente se definirán antes que cualquier pieza de código de implementación implementada (diseñaremos pruebas como si el código estuviera hecho).
Para automatizar las pruebas de integración continua en múltiples máquinas usaremos también `GitHub Actions`, ejecutaremos la compilación en múltiples entornos y nos aseguraremos de que funcione en todas las plataformas.

# Referencias
[^1]: https://www.reddit.com/r/programming/comments/199ucll/comment/kigzh3x/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button