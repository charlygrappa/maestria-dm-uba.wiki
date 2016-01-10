## For

Itera por todos los valores de un rango.

### Que es un rango?

Un rango es un conjunto de valores iterables. Por ejemplo

* 0 a 10
* La lista [1,2,3,5,6]
* La lista ['los','gatos','no', 'son','todos','buenos']

Los rangos numéricos se pueden generar con la función range de las siguientes maneras

* range(10) -> Genera un rango de 0 a 10 incrementando de a uno
* range(20,100) -> Genera un rango de 20 a 100 incrementando de a uno
* range(50,200,5) -> Genera un rango de 50 a 200 incrementando de a 5

### Ejemplos de for y rangos

    lista= [2,5,6,8]
    for elemento in lista:
        print elemento

    for x in range(10):
        print x

### Salidas del for

Hay dos formas de terminar un for

* sentencia _break_
* Se recorrió todo el rango

Si dentro de un for se ejecuta la sentencia _break_, el bucle se interrumpirá y se continuará con la ejecución del código.
En cambio si en bucle termina correctamente, también se seguirá ejecutando código, pero se puede aprovechar este evento para ejecutar código *solamente* si el bucle terminó sin ser interrumpido, mediante la sentencia _else_

    for x in range(1,200):
        print x
        if (x==25):
            break
    else:
        print "Nunca se va a ejecutar porque hubo un break"

    for x in range(2,20,2):
        print x 
    else:
        print "El bucle termino correctamente"