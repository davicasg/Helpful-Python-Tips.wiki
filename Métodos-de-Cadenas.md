Las cadenas de _Python_ son secuencias inmutables y se pueden indexar, dividir en rebanadas e iterar como cualquier otra secuencia, además de estar sujetas a los operadores ```in``` y ```not in```. Existen dos tipos de cadenas en _Python_:

* Cadenas de una **línea**: las cuales no pueden cruzar los límites de una línea, las denotamos usando apóstrofes (`'cadena'`) o comillas (`"cadena"`).

* Cadenas **multilínea**: ocupan más de una línea de código fuente, delimitadas por apóstrofes triples:

```
'''
cadena
'''
```

o

```
"""
cadena
"""
```
## Operando cadenas
Las cadenas pueden ser concatenadas empleando el operador `+`, y replicadas utilizando el operador `*`. Por ejemplo:
```
asterisk = '*'
plus = "+"
decoration = (asterisk + plus) * 4 + asterisk
print(decoration)
```
Salida: `*+*+*+*+*`

### Funciones que aplican para cadenas
* `list()` â crea una lista que consta de todos los caracteres de la cadena.
* `max()` â encuentra el carácter con el punto de código máximo.
* `min()` â encuentra el carácter con el punto de código mínimo.


### Index()
Encuentra el índice de una subcadena dada dentro de la cadena. El método devuelve el índice de la primera aparición del argumento

```
cadena = "aAbByYzZaA"
cadena.index("b")
```
Salida: `2`

Nota: el elemento buscado debe aparecer en la secuencia - su ausencia causará una excepción `ValueError`.

### capitalize()

El método ```capitalize()``` crea una nueva cadena en la que la primera letra se convierte a mayúscula y las restantes se convierten a minúsculas
 
```
cadena = 'aBcD'
cadena.capitalize()
```
Resultado:
```
'Abcd'
```
