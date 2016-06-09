En Java los errores en tiempo de ejecución (cuando se esta ejecutando el programa) se denominan excepciones, y esto ocurre cuando se produce un error en alguna de las instrucciones de nuestro programa, como por ejemplo cuando se hace una división entre cero,  cuando un objeto es 'null' y no puede serlo, cuando no se abre correctamente un fichero, etc. Cuando se produce una excepción se muestra en la pantalla un mensaje de error y finaliza la ejecución del programa.

En Java (al igual que en otros lenguajes de programación), existen mucho tipos de excepciones. Ejemplos de situaciones que provocan una excepción:

* No hay memoria disponible para asignar
* Acceso a un elemento de un array fuera de rango
* Leer por teclado un dato de un tipo distinto al esperado
* Error al abrir un fichero
* División por cero
* Problemas de Hardware

Si la excepción no se trata, el manejador de excepciones realiza lo siguiente:
* Muestra la descripción de la excepción.
* Muestra la traza de la pila de llamadas.
* Provoca el final del programa.

**JERARQUÍA DE EXCEPCIONES**

Todas las excepciones lanzadas automáticamente en un programa Java son objetos de la clase Throwable o de alguna de sus clases derivadas.
La clase Throwable deriva directamente de Object y tiene dos clases derivadas directas: Error y Exception.
![](http://4.bp.blogspot.com/-JGK77cC3lW8/U0Vv3YYM1hI/AAAAAAAAAW0/HIm7B0y5Ot8/s1600/java-jerarquia-excepciones.jpg)

