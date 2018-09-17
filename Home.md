# Práctica de Software Colaborativo
## Descripción del proyecto

El proyecto consta de diferentes clases, que son:

* **Point**, maneja coordenadas de dos dimensiones, ofreciendo diversas funcionalidades
* **User**, almacena un identificador, el nombre y apellido, controlando el formato del mismo y mostrando diferentes representaciones
* **DecimalCollection**, maneja una colección de valores decimales de tipo double
* **Fraction**, maneja fracciones matemáticas

## Mejoras del proyecto

### Clase Point
1. Aumentar a una tercera coordenada toda la clase, para que se pueda trabajar con la nueva coordenada llamada "z".

### Clase User
1. Se creará un metodo llamado upper, el cual devolverá el nombre completo en mayúsculas.

### Clase DecimalCollection
1. Incluir método lower. El método devolverá el número mas pequeño de la colección.

### Clase Fraction
1. Incluir métodos como isPropia e isImpropia. Las fracciones propias son aquellas cuyo numerador es menor que el denominador, y las fracciones impropias el resto
2. Incluir métodos para comparar fracciones: mayor, menor
3. Incluir métodos para sumar y restar fracciones
Se pueden realizar otras, pero cuidado!!! es responsabilidad del Arquitecto finalizar la ampliación del proyecto :-o.

## Futuras mejoras del proyecto (no hacer por ahora)

### Clase Point
1. Limitar los límites posibles: 0..100, -10..+10 ...
2. Poder modificar las coordenadas

### Clase User
1. Incluir métodos con otras formas de presentar el nombre completo
2. Permitir nombres compuestos, separados por blancos y controlar las mayúsculas y minúsculas

### Clase DecimalCollection
1. Incluir método multiply. El método devolverá la multiplicación de todos los números de la colección.
2. Incluir método average. El método devolverá la media del total de números de la colección.

### Clase Fraction
1. Incluir el método isEquivalente. Dos fracciones son equivalentes cuando el producto de extremos es igual al producto de medios
2. Incluir métodos para multiplicar y dividir fracciones.

## Como realizar las mejoras

1. Se asignarán [tickets/issues](https://github.com/dpb-upm/IWVG.SwC.DanielPerez/issues) a cada programador/a.

2. El/La programador/a deberá mover el ticket/issue en el tablero [kanban](https://github.com/dpb-upm/IWVG.SwC.DanielPerez/projects/1) para ver que con que está cada programador.

3. El/La programador/a se creará una rama nueva llamada issue#numero_ticket, donde realizará los oportunos commits. Éstas nuevas ramas partirán de develop.

**NOTA: Todas las nuevas funcionalidades deben llevar su Test oportunos. Tienen que pasar la prueba antes de mergear a develp.**

3. Una vez terminada la mejora, hacer un fetch o pull de la rama develop para comprobar si hay cambios y, habrá que hacer un merge de la rama develop a la issue de cada progamador/a (para evitar posibles conflictos en la rama develop en el futuro).

4. Una vez hecho esto, se hará un merge de la issue a develop para que se combinen todos los cambios.

5. No olvidar cerrar el ticket/issue en el tablero para que el arquitecto sepa que se ha terminado la tarea.

## Donde consultar las mejoras

En el la pestaña de projects en github [aquí](https://github.com/dpb-upm/IWVG.SwC.DanielPerez/projects/1) aparecerá el listado de tickets que tendra cada programador.