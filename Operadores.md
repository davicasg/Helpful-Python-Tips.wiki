## Los operadores básicos

Un operador es un símbolo del lenguaje de programación, el cual es capaz de realizar operaciones con los valores.

Por ejemplo, como en la aritmética, el signo de `+` (más) es un operador el cual es capaz de sumar dos números, dando el resultado de la suma.

Sin embargo, no todos los operadores de _Python_ son tan simples como el signo de más, veamos algunos de los operadores disponibles en _Python_, las reglas que se deben seguir para emplearlos, y como interpretar las reglas que realizan.

Se comenzará con los operadores que están asociados con las operaciones aritméticas más conocidas:

`+, -, *, /, //, %, **`

## Operadores de Comparación

| Operador | Descripción                                                 | Ejemplo |
|----------|-------------------------------------------------------------|---------|
| `==`     | Devuelve `True` si ambos operandos son iguales              |         |
| `!=`     | Devuelve `True` si los operandos no son iguales             |         |
| `>`      | `True` si el operando izquierdo es mayor al derecho         |         |
| `<`      | `True` si el operando izquierdo es mejor al derecho         |         |
| `>=`     | `True` si el operando izquierdo es igual o mayor al derecho |         |
| `<=`     | `True` si el operando izquierdo es menor o igual al derecho |         |


## Operadores Lógicos
Está claro que _Python_ debe tener operadores para construir conjunciones y disyunciones. Sin ellos, el poder expresivo del lenguaje se debilitaría sustancialmente. Se llaman operadores lógicos.
* `and`: si ambos operandos son verdaderos, la condición es verdadera,
* `or`: si alguno de los operandos es verdadero, la condición es verdadera
* `not`: devuelve `False` si el resultado es verdadero y devuelve `True` si es falso

## Operadores bit a bit

* `&` requiere exactamente dos 1's para proporcionar 1 como resultado.
* `|` requiere al menos un 1 para proporcionar 1 como resultado.
* `^` requiere exactamente un 1 para proporcionar 1 como resultado.
* `~` retorna 1 si la entrada es 0 y 0 si la entrada es 1
* `>>` hace un desplazamiento bit a bit a la derecha
* `<<` hace un desplazamiento bit a bit a la izquierda

## Operadores y sus prioridades

_Python_ define la jerarquía de todos los operadores, y asume que los operadores de mayor jerarquía deben realizar sus operaciones antes que los de menor jerarquía.

## Operadores y sus enlaces

El enlace de un operador determina el orden en que se computan las operaciones de los operadores con la misma prioridad, los cuales se encuentran dentro de una misma expresión.

La mayoría de los operadores de Python tienen un enlazado hacia la izquierda, lo que significa que el cálculo de la expresión es realizado de izquierda a derecha.

## Operadores Abreviados

Es tiempo de explicar el siguiente conjunto de operadores que harán la vida del programador/desarrollador más fácil. Muy seguido, se desea utilizar la misma variable al lado derecho y al lado izquierdo del operador `=`.

Por ejemplo, si se necesita calcular una serie de valores sucesivos de la potencia de 2, se puede usar el siguiente código:

```
x = x + 2
```

Python ofrece una manera más corta de escribir operaciones como estas, lo cual se puede codificar de la siguiente manera:

```
x *= 2
sheep += 1
```
A continuación se intenta presentar una descripción general para este tipo de operaciones.

Si `op` es un operador de dos argumentos (esta es una condición muy imporante) y el operador es utilizado en el siguiente contexto:
```
variable = variable op expresión
```

Puede ser simplificado como:
```
variable op= expresión
```

Observa los siguientes ejemplos:
```
i = i + 2 * j ⇒ i += 2 * j

var = var / 2 ⇒ var /= 2

rem = rem % 10 ⇒ rem %= 10

j = j - (i + var + rem) ⇒ j -= (i + var + rem)

x = x ** 2 ⇒ x **= 2
```