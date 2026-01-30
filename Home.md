### BITACORA SISTEMAS OPERATIVOS POSIX


Tarea #991 Realizar una investigacion de la unidad 1 y documentar su investigacion en la wiki de su repositorio de tareas.


Explicar los elementos constitutivos y la filosofía de trabajo de un sistema POSIX para el conocimiento de fundamentos.
1) Historia de los S.O. POSIX
2) Definición de los S.O. POSIX
3) Elementos de los S.O. POSIX


### -INVESTIGACIÓN-

_**1) Historia de los S.O. POSIX**_

La idea de tener un estándar para los sistemas Unix se propuso por primera vez a finales de la década de 1970. En aquella época, Unix era un sistema operativo relativamente nuevo y desconocido, pero mucha gente sabía que era extremadamente eficiente y potente. Para hacerlo más útil en las empresas, se propuso establecer un estándar para los sistemas Unix con el fin de aumentar su portabilidad. En aquella época, había muchos tipos diferentes de sistemas Unix, por lo que tener un estándar ayudaría a los usuarios y programadores de esos sistemas a ser más compatibles. Cuando el [IEEE](https://www.profesionalreview.com/?s=ieee) publicó su primera edición del estándar en 1988, Unix llevaba muchos años en el mercado y estaba bastante establecido. Esto facilitó la estandarización de los sistemas Unix y la compatibilidad entre ellos.

Es una norma escrita por la [IEEE](https://es.wikipedia.org/wiki/IEEE). Dicha norma define una interfaz estándar del sistema operativo y el entorno, incluyendo un intérprete de comandos (o «shell»), y programas de utilidades comunes para apoyar la portabilidad de las aplicaciones a nivel de código fuente. El nombre POSIX surgió de la recomendación de Richard Stallman, que por aquel entonces en la década de 1980 formaba parte del comité de IEEE.

Una serie de pruebas acompañan al estándar POSIX. Son llamadas «PCTS» en alusión al [acrónimo](https://es.wikipedia.org/wiki/Acr%C3%B3nimo) «Posix Conformance Test Suite». Desde que la IEEE empezó a cobrar altos precios por la documentación de POSIX y se ha negado a publicar los estándares, ha aumentado el uso del modelo [Single Unix Specification](https://es.wikipedia.org/wiki/Single_Unix_Specification). Este modelo es abierto, acepta entradas de todo el mundo y está libremente disponible en [Internet](https://es.wikipedia.org/wiki/Internet).


_**2) Definición de los S.O. POSIX**_

El estándar POSIX es un conjunto de normas para los sistemas operativos tipo Unix. La palabra «estándar» puede ser malinterpretada aquí; no significa «lo mejor», sino sólo un conjunto de normas y convenciones. Básicamente, POSIX describe el comportamiento de un sistema informático, las convenciones que deben seguir los sistemas operativos y las interfaces que debe utilizar el software.

El estándar describe la interfaz que los programas deben utilizar para acceder a los servicios del sistema. También describe el comportamiento que deben mostrar estos servicios. POSIX cubre todos los aspectos de los sistemas operativos, incluyendo las convenciones del lenguaje de programación, el manejo de errores, los formatos de archivo y la administración del sistema. Especifica un conjunto de normas a las que deben ajustarse los sistemas operativos tipo Unix.

**_3) Elementos de los S.O. POSIX_**

Los sistemas operativos compatibles con [POSIX](https://www.google.com/search?q=POSIX&client=safari&hs=11Fp&sca_esv=f2c259abd1bdf684&rls=en&sxsrf=ANbL-n4btA950ZN6OWZ56US64L7p1URHrw%3A1769746647236&ei=1zB8aa-WDtWTwbkPkenUyAw&ved=2ahUKEwjM3ZeGtLKSAxVaVzABHTahFI0QgK4QegQIARAB&uact=5&oq=Elementos+de+los+S.O.+POSIX&gs_lp=Egxnd3Mtd2l6LXNlcnAiG0VsZW1lbnRvcyBkZSBsb3MgUy5PLiBQT1NJWDIFEAAY7wUyBRAAGO8FMgUQABjvBTIIEAAYgAQYogQyCBAAGIAEGKIESOgRUIsLWKcNcAF4AZABAJgBkgGgAaMDqgEDMC4zuAEDyAEA-AEBmAIDoAKxAsICChAAGLADGNYEGEfCAgcQIxiwAhgnmAMAiAYBkAYIkgcDMS4yoAerDLIHAzAuMrgHpQLCBwUyLTIuMcgHEYAIAA&sclient=gws-wiz-serp&mstk=AUtExfCXJSg2aWIh17JP59f7W-V1ltkKmY-hg4cOSYjpc3b-S7ZdBDvBamMZ3Z6jYbF0jYYJ_v9tPA1tCxG6ZBfhTSFldl8lXf5-uFMN7s3ZVlL1iYHJIINRPoIPAklIkMVL0sOGnSJdaz7b8gCuqeOvzMSLOy9Rw4QbMfWcXJL0eOjGPYMfRNMlyyBKPQVljGn6wM_M9eoGWQ9QqqYtCc7JQyiZPVeZKWGNUri4b8T87u8UvzJn8D94oHR0VXBbdpS90z5Anhxp-N0Qe9BorstkOhAK&csui=3) (Portable Operating System Interface) estandarizan la interfaz entre aplicaciones y el núcleo, garantizando la portabilidad del software, principalmente en entornos Unix/Linux. Sus elementos clave incluyen una API basada en C, gestión de procesos (fork/exec), hilos (pthreads), señales, semáforos, memoria compartida y un sistema de archivos unificado. 

Los principales elementos de los S.O. POSIX son:
API y Llamadas al Sistema (System Calls): Funciones estándar que permiten a las aplicaciones interactuar con el núcleo para gestionar recursos, como open(), read(), write() para archivos, y funciones para gestionar el tiempo y la memoria.
Gestión de Procesos e Hilos: Estandarización de la creación y control de procesos (fork, exec, wait) y el uso de hilos POSIX (pthreads) para la ejecución concurrente.

Sistema de Archivos y E/S: Definición de la estructura, permisos, y acceso a archivos y directorios, incluyendo la gestión de archivos especiales (dispositivos).
Comunicaciones y Sincronización: Elementos para la comunicación entre procesos (IPC) como señales, semáforos, paso de mensajes y memoria compartida.
Intérprete de Comandos (Shell): El estándar especifica el comportamiento del shell (sh) y las utilidades comunes de la línea de comandos (ls, grep, awk).
Funciones de Tiempo Real (POSIX.1b): Extensiones que permiten planificación de prioridad, temporizadores de alta resolución y E/S síncrona/asíncrona. 

El objetivo fundamental de estos elementos es la consistencia y portabilidad, permitiendo que programas escritos para un sistema POSIX se ejecuten en otros sin cambios significativos.