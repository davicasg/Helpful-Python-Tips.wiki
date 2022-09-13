## Ciclos

La ejecución de una determinada parte del código más de una vez se denomina bucle. Existen dos tipos de bucles en _Python_: `while` y `for`:

* El bucle `while` ejecuta una sentencia o un conjunto de sentencias siempre que una condición booleana especificada sea verdadera.
* El bucle `for` ejecuta un conjunto de sentencias muchas veces; se usa para iterar sobre una secuencia (por ejemplo, una lista, un diccionario, una tupla o un conjunto) u otros objetos que son iterables (por ejemplo, cadenas). Puedes usar el bucle `for`para iterar sobre una secuencia de números usando la función incorporada `range()`. 

### Las sentencias `break` y `continue`
Hasta ahora, hemos tratado el cuerpo del bucle como una secuencia indivisible e inseparable de instrucciones que se realizan completamente en cada giro del bucle. Sin embargo, como desarrollador, podrías enfrentar las siguientes opciones:

Parece que no es necesario continuar el bucle en su totalidad; se debe abstener de seguir ejecutando el cuerpo del bucle e ir más allá.
Parece que necesitas comenzar el siguiente giro del bucle sin completar la ejecución del turno actual.

_Python_ proporciona dos instrucciones especiales para la implementación de estas dos tareas. Estas dos instrucciones son:

* `break`: sale del bucle inmediatamente, e incondicionalmente termina la operación del bucle; el programa comienza a ejecutar la instrucción más cercana después del cuerpo del bucle.
* `continue` : se comporta como si el programa hubiera llegado repentinamente al final del cuerpo; el siguiente turno se inicia y la expresión de condición se prueba de inmediato.

Ambas palabras son **palabras clave reservadas**.

### Cláusula `else` en los bucles `for` y `while`

La cláusula `else` se ejecuta después de que el bucle finalice su ejecución siempre y cuando no haya terminado con `break`
