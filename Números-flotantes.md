## Flotantes

Los números de tipo flotante representan y almacenan los números que tienen una parte decimal no vacía. Para escribir un número flotante en _Python_ se debe emplear el punto `.`, y NO una coma `,`, para separar la parte entera y la parte decimal. El número **cero punto cuatro** puede ser escrito en _Python_ como `0.4` o `.4`, ambas son válidas. Por lo tanto, el número **cuatro punto cero** se puede escribir como `4.0` o `4.`.

Por otro lado, no solo el punto hace que un número sea flotante. Se puede utilizar la letra `e`. Cuando se desea usar números que son muy pequeños o muy grandes, se puede implementar la **notación científica**.

Por ejemplo, la velocidad de la luz, expresada en metros por segundo. Escrita directamente se vería de la siguiente manera: `300000000` o `300_000_000`.

Para evitar escribir tantos ceros, los libros de texto emplean la forma abreviada, la cual probablemente hayas visto: 3 x 10 <sup>8</sup>. 

En _Python_, el mismo efecto puede ser logrado de una manera similar, observa lo siguiente:
```
3E8
```

La letra `E` (también se puede utilizar la letra minúscula `e` - proviene de la palabra exponente) la cual significa _por diez a la n potencia_.

**Nota:**

* El exponente (el valor después de la `E`) debe ser un valor entero.
* La base (el valor antes de la `E`) puede o no ser un valor entero.


Una constante de física denominada "_La Constante de Planck_" (denotada como _h_), de acuerdo con los libros de texto, tiene un valor de: 6.62607 x 10 <sup>-34</sup>

Si se quisiera utilizar en un programa, se debería escribir de la siguiente manera:
```
6.62607E-34
```