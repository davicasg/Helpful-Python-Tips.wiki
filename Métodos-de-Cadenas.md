|Método         |Descripción   |Ejemplo   |Salida   |
|---------------|---|---|---|
|`capitalize()` |Convierte la primera letra en mayúscula<br> y las restantes en minúsculas   |`'aBcD'.capitalize()`   |`'Abcd'`   |
|`title()`      |Convierte la primera letra de cada palabra<br> en mayúscula   |`'tEsT sTrinG'.title()`   | `'Test String'`  |
|`upper()`      |convierte todas las letras de la cadena<br> en mayúsculas|`'woRd'.upper()`   |`'WORD'`   |
|`lower()`      |Convierte todas las letras de la cadena<br> en minúsculas   |`'WORD'.lower()`   |`'word'`   |
|`swapcase()`   |Convierte mayúsculas por minúsculas y viceversa   |`'tEsTinG'.swapcase()`   |`'TeStINg'`   |
|`replace(a,b)` | Reemplaza una subcadena dada con otra.   |`'First_case_'.replace("_","*")`   |`'First*case*'`   |
|`count(ch)`    | cuenta las ocurrencias de un carácter dado   |`'_First_case_'.count("_")`   | `3`  |
|`join([])`  |Une todos los elementos de una tupla/lista<br> en una cadena.   |`'_'.join(['1','2','3'])`<br>`''.join(['pa','la','bra'])`   |`'1_2_3'`<br> `'palabra'`   |
|`center(num,ch)`     |centra la cadena dentro de una<br> longitud conocida   |`"["+'Word'.center(12)+"]"`   |`'[   Word    ]'`   |
|`strip()`      |elimina los espacios en blanco iniciales<br> y finales.   |`"   Words  ".strip()`   |`"Words"`   |
|`lstrip()`     |elimina los caracteres en blanco al<br> inicio de la cadena   |`"   Words  ".lstrip()`   |`"Words "`    |
|`rstrip()`     |elimina los caracteres en blanco al<br> final de la cadena   |`"   Words  ".rstrip()`   |`" Words"`   |
|`index()`      |encuentra una subcadena dada y retorna<br> el índice de la primera aparición   |   |   |
|`find("",s,f)`       |encuentra una subcadena dada y<br> retorna en índice de la primera aparición  |   |   |
|`rfind("",s,f)`      |encuentra una subcadena comenzando<br> por el final de la cadena   |   |   |
|`split(ch)`      |divide la cadena en una subcadena usando<br> un delimitador dado.   |   |   |
|`startswith(ch)` |¿La cadena comienza con una subcadena determinada?     |   |   |
|`endswidth(ch)`  |¿La cadena termina con una subcadena determinada?      |   |   |
|`isalnum()`    |¿La cadena consta solo de letras y dígitos?      |   |   |
|`isdigit()`    |¿La cadena consta solo de dígitos?      |   |   |
|`isalpha()`    |¿La cadena consta solo de letras?      |   |   |
|`islower()`    |¿La cadena consta solo de letras minúsculas?      |   |   |
|`isupper()`    |¿La cadena consta solo de letras mayúsculas?      |   |   |
|`isspace()`    |¿La cadena consta solo de espacios en blanco?      |   |   |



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
