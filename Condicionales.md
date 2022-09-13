
### Sentencia `if`
Cuando deseas ejecutar algún código solo si se cumple una determinada condición,  _Python_ ofrece una instrucción especial. Debido a su naturaleza y su aplicación, se denomina **instrucción condicional** (o sentencia condicional).

```
if true_or_not:
    do_this_if_true
```

Esta sentencia condicional consta de los siguientes elementos, estrictamente necesarios en este orden:

La palabra clave reservada `if`.
* Uno o más espacios en blanco.
* Una expresión (una pregunta o una respuesta) cuyo valor se interpretar únicamente en términos de `True` (cuando su valor no sea cero) y `False` (cuando sea igual a cero).
* Unos dos puntos seguido de una nueva línea.
* Una instrucción con sangría o un conjunto de instrucciones (se requiere absolutamente al menos una instrucción)

¿Cómo funciona esta sentencia?

* Si la expresión `true_or_not` representa la verdad (es decir, su valor no es igual a cero), las sentencias con sangría se ejecutarán.
* Si la expresión `true_or_not` no representa la verdad (es decir, su valor es igual a cero), las sentencias con sangría se omitirán , y la siguiente instrucción ejecutada será la siguiente al nivel de la sangría original.


### Sentencia `if-else`
Otra variante de la sentencia condicional, que también permite realizar una acción adicional cuando no se cumple la condición._Python_ nos permite expresar dichos planes alternativos. Esto se hace con una segunda forma, ligeramente mas compleja, de la sentencia condicional, la sentencia `if-else`:

```
if true_or_false_condition:
    perform_if_condition_true
else:
    perform_if_condition_false
```

La parte del código que comienza con else dice que hacer si no se cumple la condición especificada por el `if` (observa los dos puntos después de la palabra).

La ejecución de `if-else` es la siguiente:

* Si la condición se evalúa como `True` (su valor no es igual a cero), la instrucción `perform_if_condition_true` se ejecuta, y la sentencia condicional llega a su fin.
Si la condición se evalúa como `False` (es igual a cero), la instrucción `perform_if_condition_false` se ejecuta, y la sentencia condicional llega a su fin.

### Sentencia `elif`

Un caso especial presenta otra nueva palabra clave de _Python_: `elif`. Como probablemente sospechas, es una forma más corta de `else-if`.`elif` se usa para verificar más de una condición, y para detener cuando se encuentra la primera sentencia verdadera.

```
if true_or_false_condition:
    perform_if_condition_true
elif true_or_false_condition:
    perform_if_condition_true
else:
    perform_if_condition_false
```

La forma de ensamblar las siguientes sentencias `if-elif-else` a veces se denomina cascada.

Se debe prestar atención adicional a este caso:

* No debes usar `else` sin un `if` precedente.
* `else` siempre es la última rama de la cascada, independientemente de si has usado `elif` o no.
* `else` es una parte opcional de la cascada, y puede omitirse.
* Si hay una rama `else` en la cascada, solo se ejecuta una de todas las ramas.
* Si no hay una rama `else`, es posible que no se ejecute ninguna de las opciones disponibles.
