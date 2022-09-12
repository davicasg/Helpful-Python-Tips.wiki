## Enteros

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

### números octales y hexadecimales
Existen dos convenciones adicionales en _Python_. Si un número entero está precedido por un código `0O` o `0o` (cero-o), el número será tratado como un valor **octal**. Esto significa que el número debe contener dígitos en el rango del [0..7] únicamente.

`0o123` es un número octal con un valor (decimal) igual a `83`.

La segunda convención nos permite emplear números en hexadecimal. Dichos números deben ser precedidos por el prefijo `0x` o `0X` (cero-x).

**Nota:** en ambos casos la función `print()` realiza la conversión automáticamente, es decir, si haces esto `print(0o123)` y `print(0x123)` el resultado será `83` y `291`, respectivamente

