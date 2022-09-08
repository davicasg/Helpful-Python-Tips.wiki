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
