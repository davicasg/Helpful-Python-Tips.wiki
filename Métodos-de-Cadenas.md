|Método         |Parámetros  |Descripción   |Ejemplo   |Salida   |
|---------------|---|---|---|---|
|`capitalize()` |   |Convierte la primera letra en mayúscula y las restantes en minúsculas   |   |   |
|`title()`      |   |Convierte la primera letra de cada palabra en mayúscula   |   |   |
|`upper()`      |   |convierte todas las letras de la cadena en mayúsculas|   |   |
|`lower()`      |   |Convierte todas las letras de la cadena en minúsculas   |   |   |
|`replace()`    |   |   |   |   |
|`count(ch)`    |   |cuenta las ocurrencias de un carácter dado   |   |   |
|`find()`       |   |   |   |   |
|`join()`       |   |Une todos los elementos de una tupla/lista en una cadena.   |   |   |
|`center()`     |   |centra la cadena dentro de una longitud conocida   |   |   |
|`lstrip()`     |   |   |   |   |
|`rfind()`      |   |   |   |   |
|`rstrip()`     |   |   |   |   |
|`split()`      |   |   |   |   |
|`isdigit()`    |   |   |   |   |
|`strip()`      |   |   |   |   |
|`swapcase()`   |   |   |   |   |
|`startswith()` |   |   |   |   |
|`endswidth()`  |   |   |   |   |
|`isalnum()`    |   |   |   |   |
|`isalpha()`    |   |   |   |   |
|`islower()`    |   |   |   |   |
|`isspace()`    |   |   |   |   |
|`isupper()`    |   |   |   |   |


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
