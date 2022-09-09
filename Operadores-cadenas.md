### Operador `+` y `*`
Las cadenas pueden ser **concatenadas** empleando el operador `+`, y **replicadas** utilizando el operador `*`. Por ejemplo:
```
asterisk = '*'
plus = "+"
decoration = (asterisk + plus) * 4 + asterisk
print(decoration)
```
Salida: `*+*+*+*+*`

### Operador `in` y `not in`
El operador `in` en cadenas comprueba si el argumento izquierdo (una cadena) se puede encontrar en cualquier lugar dentro del argumento derecho (otra cadena). El resultado es simplemente `True(Verdadero)` o `False(Falso)`.

### Indexación y Rebanadas
Las cadenas de _Python_ son secuencias. Las cadenas no son listas, pero pueden ser tratadas como tal en muchos casos. Por ejemplo:
```
the_string = 'silly walks'
print(the_string[4])
```
Salida: `y`

Todo lo que sabes sobre rebanadas es utilizable. Ejemplo:
```
alpha = "abdefg"
print(alpha[1:3])
print(alpha[3:])
print(alpha[:3])
print(alpha[3:-2])
print(alpha[-3:4])
print(alpha[::2])
print(alpha[1::2])
```
Resultado:
```
bd
efg
abd
e
e
adf
beg
```

### Iterando cadenas
Es igualmente posible iterar sobre ellas, ejemplo:

```
the_string = 'silly walks'

for character in the_string:
    print(character, end=' ')
```
```
Salida: `s i l l y   w a l k s`
```

### Funciones que aplican para cadenas
* `len()` devuelve el número de caracteres que contiene el argumento. `len("aAbByYzZ") -> 8`
* `ord()` retorna el código _ASCII/UNICODE_ de un carácter específico 
* `chr()` toma un punto de código y devuelve su carácter. 
* `list()` crea una lista que consta de todos los caracteres de la cadena. `list("aAbByYzZ") -> ['a', 'A', 'b', 'B', 'y', 'Y', 'z', 'Z']`
* `max()` encuentra el elemento máximo de la secuencia. `max("aAbByYzZ") -> z`
* `min()` encuentra el elemento mínimo de la secuencia pasada como argumento. `min("aAbByYzZ") -> A`

Es posible ordenar una lista que contiene **SOLO** cadenas, útiles para ordenar listas de nombres, productos, ciudades, etc.
* `sorted([])` crea una nueva lista ordenada  
* `sort([])` ordena la lista en el momento
