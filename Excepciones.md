## El Código _Python_

En el mundo de _Python_, hay una regla que dice: "es mejor manejar un error cuando ocurre que tratar de evitarlo". En Python, existe una distinción entre dos tipos de errores:

1. **Errores de sintaxis** (errores de análisis), que ocurren cuando el analizador encuentra una sentencia de código que no es correcta
2. **Excepciones**, ocurren incluso cuando una sentencia o expresión es sintácticamente correcta. Estos son los errores que se detectan durante la ejecución, cuando tu código da como resultado un error que no es incondicionalmente fatal.

Puedes "capturar" y manejar excepciones en _Python_ usando el bloque `try-except`.

### Bloque `try-except`

```
try:
    # instruction_1
    # instruction_1

except:
    # error_generated
```

Puedes ver dos bloques aquí:

* El primero, comienza con la palabra clave reservada `try`: este es el lugar donde se coloca el código que se sospecha que es riesgoso y puede terminar en caso de un error.
* El segundo, la parte del código que comienza con la palabra clave reservada `except`: esta parte fue diseñada para manejar la excepción; depende de ti lo que quieras hacer aquí: puedes limpiar el desorden o simplemente puede barrer el problema debajo de la alfombra.

Como funciona ? 
* Cualquier fragmento de código colocado entre `try` y `except` se ejecuta de una manera muy especial: cualquier error que ocurra aquí dentro no terminará la ejecución del programa. En cambio, el control saltará inmediatamente a la primera línea situada después de la palabra clave reservada `except`, y no se ejecutará ninguna otra línea del bloque `try`.
* El código en el bloque `except` se activa solo cuando se ha encontrado una excepción dentro del bloque `try`. No hay forma de llegar por ningún otro medio.
* Cuando el bloque `try` o `except` se ejecutan con éxito, el control vuelve al proceso normal de ejecución y cualquier código ubicado más allá en el archivo fuente se ejecuta como si no hubiera pasado nada.


Puedes utilizar varios bloques `except` dentro de una sentencia `try`, y especificar nombres de excepciones. Si se ejecuta alguno de los `except`, los otros se omitirán. Recuerda: puedes especificar una excepción integrada solo una vez. Además, no olvides que la excepción por defecto (o genérica), es decir, a la que no se le especifica nombre, debe ser colocada al final (utiliza las excepciones más específicas primero, y las más generales al último).

```
try:
    # instructions
except Except_1:
    pass
except Except_2:
    pass
except:
   pass
```
También puedes especificar y manejar múltiples excepciones integradas dentro de un solo bloque `except`:

```
try:
    # instructions
except (Except_1, Except_2):
    pass
except:
   pass
```

### Algunas de las excepciones integradas más comunes en _Python_:

1. `ZeroDivisionError`: operaciones que provoquen una división en la que el divisor es cero o no se puede distinguir de cero. En _Python_ hay más de un operador que puede generar esta excepción: `/`, `//` y `%`
2. `ValueError`: en general, cuando una función (como `int()` o `float()`) reciben un argumento de un tipo adecuado, pero su valor es inaceptable
3. `TypeError`: cuando se intenta aplicar un dato cuyo tipo no se puede aceptar en el contexto actual
4. `AttributeError`: cuando se intenta activar un método que no existe en un elemento con el que se está tratando
5. `SyntaxError`: cuando el control llega a una línea de código que viola la gramática de _Python_
6. `IndexError`: cuando se intenta acceder a un índice que no existe en un iterable
7. `KeyboardInterrupt`: se genera cuando el usuario presiona la tecla de interrupción (CTRL-C o Eliminar)
8. `ArithmeticError`: excepción abstracta que incluye todas las excepciones causadas por operaciones aritméticas como división cero o dominio inválido de un argumento
9. `AssertionError`: generada por la instrucción `assert` cuando su argumento se evalúa a `False` (falso), `None` (ninguno), `0`, o una cadena vacía.
10. `LookupError`: excepción abstracta que incluye todas las excepciones causadas por errores resultantes de referencias no válidas a diferentes colecciones (listas, diccionarios, tuplas, etc.).
11. `KeyError`: se genera cuando intentas acceder al elemento inexistente de una colección (por ejemplo, el elemento de un diccionario).

_Python 3_ define 63 excepciones integradas, y todas ellas forman una jerarquía en forma de árbol, aunque el árbol es un poco extraño, ya que su raíz se encuentra en la parte superior.

Algunas de las excepciones integradas son más generales (incluyen otras excepciones) mientras que otras son completamente concretas (solo se representan a sí mismas). Podemos decir que cuanto más cerca de la raíz se encuentra una excepción, más general (abstracta) es. A su vez, las excepciones ubicadas en los extremos del árbol (podemos llamarlas hojas) son concretas.

<img width="366" alt="exceptions" src="https://user-images.githubusercontent.com/25800732/190515042-0f4ca41f-7563-4e0a-bb65-746f67cd68ab.png">

### Instrucción `raise`

La instrucción `raise` genera la excepción especificada denominada `exc` como si fuese generada de manera natural:

```
raise exc
```

**Nota:** `raise` es una palabra clave reservada.

La instrucción te permite:

* **Simular excepciones** reales.
* Parcialmente, **manejar una excepción** y hacer que otra parte del código sea responsable de completar el manejo.

### Instrucción `assert`
otra instrucción de _Python_, llamada `assert` (afirmar). Esta es una palabra clave reservada.

```
assert expression
```
¿Cómo funciona?

* Se evalúa la expresión.
* Si la expresión se evalúa como `True` (Verdadera), o un valor numérico distinto de cero, o una cadena no vacía, o cualquier otro valor diferente de `None`, no hará nada más.
* De lo contrario, automáticamente e inmediatamente se genera una excepción llamada `AssertionError` (en este caso, decimos que la afirmación ha fallado).


¿Cómo puede ser utilizada?

* Puedes ponerlo en la parte del código donde quieras estar absolutamente a salvo de datos incorrectos, y donde no estés absolutamente seguro de que los datos hayan sido examinados cuidadosamente antes (por ejemplo, dentro de una función utilizada por otra persona).
* El generar una excepción `AssertionError` asegura que tu código no produzca resultados no válidos y muestra claramente la naturaleza de la falla.
* Las aserciones no reemplazan las excepciones ni validan los datos, son suplementos.


Por el momento, si deseas obtener más información sobre las excepciones por tu cuenta, consulta la Biblioteca Estándar de _Python_ en https://docs.python.org/3.6/library/exceptions.html.