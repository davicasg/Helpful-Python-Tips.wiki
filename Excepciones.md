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
except ValueError:
    pass
except ZeroDivisionError:
    pass
except:
   pass
```
También puedes especificar y manejar múltiples excepciones integradas dentro de un solo bloque `except`:

```
try:
    # instructions
except (ValueError, ZeroDivisionError):
    pass
except:
   pass
```

### Algunas excepciones integradas en _Python_:

1. `ZeroDivisionError`: operaciones que provoquen una división en la que el divisor es cero o no se puede distinguir de cero. En _Python_ hay más de un operador que puede generar esta excepción: `/`, `//` y `%`
2. `ValueError`: en general, cuando una función (como `int()` o `float()`) reciben un argumento de un tipo adecuado, pero su valor es inaceptable
3. `TypeError`: cuando se intenta aplicar un dato cuyo tipo no se puede aceptar en el contexto actual
4. `AttributeError`: cuando se intenta activar un método que no existe en un elemento con el que se está tratando
5. `SyntaxError`: cuando el control llega a una línea de código que viola la gramática de _Python_
7. `IndexError`: cuando se intenta acceder a un índice que no existe en un iterable
6. `KeyboardInterrupt`: se genera cuando el usuario presiona la tecla de interrupción (CTRL-C o Eliminar)

