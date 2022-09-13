## El Código _Python_

En el mundo de _Python_, hay una regla que dice: "es mejor manejar un error cuando ocurre que tratar de evitarlo".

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