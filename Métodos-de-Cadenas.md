|Método   |Parámetros  |Descripción   |Ejemplo   |Salida   |
|---------------|---|---|---|---|
|`count(ch)`    |   |   |   |   |
|`capitalize()` |   |   |   |   |
|`center()`     |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |


### Index()
Encuentra el índice de una subcadena dada dentro de la cadena. El método devuelve el índice de la primera aparición del argumento. Ejemplo
```
cadena = "aAbByYzZaA"
cadena.index("b")
```
Salida: `2`

**Nota:** el elemento buscado debe aparecer en la secuencia - su ausencia causará una excepción `ValueError`.

### capitalize()

El método ```capitalize()``` crea una nueva cadena en la que la primera letra se convierte a mayúscula y las restantes se convierten a minúsculas. Por ejemplo:
 
```
cadena = 'aBcD'
cadena.capitalize()
```
Salida: `'Abcd'`

### count()
El método `count()` cuenta todas las apariciones del elemento dentro de la secuencia. Ejemplo:

```
cadena = "abcabcaa"
print(cadena.count("a"))
```
Resultado: `4`
