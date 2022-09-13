## Función `print()` e `input()`

### `print()`
La función `print()` es una función integrada, imprime/envía un mensaje específico a la pantalla/ventana de consola.

Para llamar a una función (**invocación de función**), debe utilizarse el nombre de la función seguido de un paréntesis. Puedes pasar argumentos a una función colocándolos dentro de los paréntesis. Se Deben separar los argumentos con una coma, por ejemplo, `print("¡Hola,", "Mundo!")`. Una función `print()` "vacía" imprime una línea vacía a la pantalla.

En las cadenas de Python, la barra diagonal inversa (`\`) es un carácter especial que anuncia que el siguiente carácter tiene un significado diferente, por ejemplo, `\n` (el carácter de nueva línea) comienza una nueva línea de salida.

Los parámetros `end` y `sep` se pueden usar para dar formato la salida de la función `print()`. El parámetro `sep` especifica el separador entre los argumentos emitidos, mientras que el parámetro `end` especifica que imprimir al final de la declaración de impresión.

**Ejemplo:** 
```
print("H", "E", "L", "L", "O", sep="-")
print("Hello", end=". ")
print('Hello again')
```

**Salida:**
```
H-E-L-L-O
Hello.Hello again
```
### `input()`
La función `input()` viene con un parámetro inicial: un mensaje de tipo cadena para el usuario. Permite escribir un mensaje antes de la entrada del usuario, por ejemplo:

```
name = input("Ingresa tu nombre: ")
print("Hola, " + name + ". ¡Un gusto conocerte!")
```

Cuando la función `input()` es llamada o invocada, el flujo del programa se detiene, el símbolo del cursor se mantiene parpadeando (le está indicando al usuario que tome acción ya que la consola está en modo de entrada) hasta que el usuario haya ingresado un dato y/o haya presionado la tecla Enter.