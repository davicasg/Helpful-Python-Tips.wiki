Los **números enteros** son aquellos que no tienen una parte fraccionaria.

Desde _Python 3.6_ se ha introducido el guion bajo en los literales numéricos, permitiendo colocar un guion bajo entre dígitos y después de especificadores de base para mejorar la legibilidad. Esta característica no está disponible en versiones anteriores de Python.

El número once millones ciento once mil ciento once se puede escribir de la siguiente manera:
```
11_111_111
```
o
```
11111111
```
Lo anterior aplica para los enteros negativos: `-11111111` o `-11_111_111`

**Nota:** Es claro que la separación de miles no es posible hacerla con espacios `11 111 111` con puntos `11.111.111` o comas `11,111,111` como se haría en lenguaje natural, _Python_ no acepta estas cosas. Para ello, _Python_ utiliza el guion bajo `_` en los literales numéricos.