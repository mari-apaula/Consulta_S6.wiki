# Trabajo de consulta

Este trabajo consiste en realizar una función definida con la que podamos aplicar el método de SIMPSON en programación permitiéndonos llamar la función y aplicarla para cualquier tipo de funciones definidas. Para ello estaremos trabajando en IntelliJ con Scala 3.

## Pregunta 1

Para realizar este trabajo partimos de la FUNCIÓN SIMPSOM que es la siguiente:

![image](https://github.com/mari-apaula/Consulta_S6/assets/115791033/b2ba0f44-15bd-4d73-be5c-350a80b5e7b3)

Esta es una función que trabaja con limites definidos, a partir de esta podemos encontrar el valor aproximado de una integral definida. 

Una vez en código quedaría así:

`def integracion(f: Double => Double, a: Double, b: Double): Double = {
 val x: Double = (a + b) / 2
  (b - a) * (f(a) + 4 * f(x) + f(b)) / 6
}`

 Esto es una función definida que recibe tres parámetros, 2 Reales y una función que a su vez recibe un Real y devuelve un Real. También podemos observar que declaramos el valor para x, según los límites de la integral. Casi al final podemos observar la función SIMPSON.

Para comparar tomamos la siguiente integral y aplicamos la función de integración

![image](https://github.com/mari-apaula/Consulta_S6/assets/115791033/466e6671-c9e7-4a6f-8668-04eaba68b3bd)

Para ejecutarlo creamos una variable de tipo valor. En otras palabras, esta variable es un valor que recibe un Real y devuelve una función Lambda. Para realizar la integración hay que enviarle una función (EN ESTE CASO LA QUE ACABAMOS DE DECLARAR) y enviarle los límites de la integración. Entonces quedaría de este modo: 

`val ejem = (x: Double):Double => -Math.pow(x, 2) + (8 * x) - 12
integracion(ejem, 3, 5)`

Ejecutamos y el valor que nos devuelve es 7.333333333333333

Una vez con esta información ya podemos encontrar la respuesta para la siguientes preguntas:
> 1. El tipo de dato que devolverá la función integración

La función de integración devuelve un Double o Real que es lo mismo.

> 2. ¿Cuáles son los parámetros que recibe la función?

Como antes ya se mencionó recibe tres tipos de parámetros, una función que recibe un Real y devuelve un Real, y 2 variables de tipo Real.

## Pregunta 2
Para resolver esta pregunta lo que vamos a realizar es la variable que recibe una función, ya que varía según la función que se introduzca. 
De este modo tenemos las siguientes integrales definidas: 

![image](https://github.com/mari-apaula/Consulta_S6/assets/115791033/e19db092-fd47-463a-88a5-ffdb5a0ef492)

En bodigo quedaría de esta manera: 

![image](https://github.com/mari-apaula/Consulta_S6/assets/115791033/c7d9809f-0247-4204-8be6-76bff872eaa2)

Al igual que el ejemplo anterior se crea variables de tipo valor que devuelva una función Lambda de acuerdo a cada función y luego se va llamando a la función de integración y se envía la variable y los 2 números que corresponden a los límites de la integral. 

## Pregunta 3

En esta pregunta se vuelve a crear una función, pero esta vez para calcular el margen de error con respecto al valor que ya me fue dado con anterioridad con el valor que el programa saco ahora. Entonces la función que calcularía el margen de error quedaría de la siguiente manera:

`  def calculoError (x : Double, y : Double ) = {
    Math.abs(x - y)
  }`

Y para poder ponerlo en marcha se llamaría a esta función y se enviaría como parámetros el número que quiere comparar conjuntamente con el número que la computadora me devuelve y se resta en la función para calcular el margen de error. De este modo es como quedaría el llamado a esta función:

![image](https://github.com/mari-apaula/Consulta_S6/assets/115791033/08d844c6-d50d-494f-8c90-48b8400a498b)



