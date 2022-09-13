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
