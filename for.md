## Bucle `for`

Otro tipo de bucle disponible en _Python_ proviene de la observación de que a veces es más importante **contar los "giros o vueltas"** del bucle que verificar las condiciones. En realidad, el bucle `for` está diseñado para realizar tareas más complicadas, puede "explorar" grandes colecciones de datos elemento por elemento. Se presenta la variante más sencilla de su aplicación.

```
for i in [iterable]:
    instruction_1
    instruction_2  
```

Existen algunos elementos a tener en cuenta:

* La palabra reservada `for` abre el bucle `for`; nota - No hay condición después de eso; no tienes que pensar en las condiciones, ya que se verifican internamente, sin ninguna intervención.
* Cualquier variable después de la palabra reservada `for` es la **variable de control** del bucle; cuenta los giros del bucle y lo hace automáticamente.
* La palabra reservada `in` introduce un elemento de sintaxis que describe el rango de valores posibles que se asignan a la variable de control.

### Las sentencias `break` y `continue`
Hasta ahora, hemos tratado el cuerpo del bucle como una secuencia indivisible e inseparable de instrucciones que se realizan completamente en cada giro del bucle. Sin embargo, como desarrollador, podrías enfrentar las siguientes opciones:

Parece que no es necesario continuar el bucle en su totalidad; se debe abstener de seguir ejecutando el cuerpo del bucle e ir más allá.
Parece que necesitas comenzar el siguiente giro del bucle sin completar la ejecución del turno actual.

_Python_ proporciona dos instrucciones especiales para la implementación de estas dos tareas. Estas dos instrucciones son:

* `break`: sale del bucle inmediatamente, e incondicionalmente termina la operación del bucle; el programa comienza a ejecutar la instrucción más cercana después del cuerpo del bucle.
* `continue` : se comporta como si el programa hubiera llegado repentinamente al final del cuerpo; el siguiente turno se inicia y la expresión de condición se prueba de inmediato.

Ambas palabras son **palabras clave reservadas**.