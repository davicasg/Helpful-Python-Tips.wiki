## Función `print()`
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