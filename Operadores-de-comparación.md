Al escribir declaraciones condicionales, a veces necesitamos usar diferentes tipos de operadores para comparar valores. Estos operadores se denominan operadores de comparación .

Aquí hay una lista de algunos operadores de comparación útiles y su sintaxis:

Menos que:<
Mas grande que:>
Menos que o igual a:<=
Mayor qué o igual a:>=
Es igual a:===
No es igual a:!==
Los operadores de comparación comparan el valor de la izquierda con el valor de la derecha. Por ejemplo:

10 < 12 // Evaluates to true

Puede resultar útil pensar en las afirmaciones comparativas como preguntas. Cuando la respuesta es “sí”, la afirmación se evalúa como true, y cuando la respuesta es “no”, la afirmación se evalúa como false. El código anterior preguntaría: ¿10 es menor que 12? ¡Sí! Entonces 10 < 12se evalúa como true.

También podemos usar operadores de comparación en diferentes tipos de datos como cadenas:

'apples' === 'oranges' // false

En el ejemplo anterior, usamos el operador de identidad ( ===) para verificar si la cadena 'apples'es la misma que la cadena 'oranges'. Dado que las dos cadenas no son iguales, la declaración de comparación se evalúa como false.

Todas las declaraciones de comparación se evalúan como trueo falsey se componen de:

Dos valores que serán comparados.
Un operador que separa los valores y los compara en consecuencia ( >, <, <=, >=, ===, !==).
¡Practiquemos el uso de estos operadores de comparación!

Instrucciones
Punto de control 1 superado
1 .
Usando let, cree una variable llamada hungerLevely configúrela igual a 7.

Punto de control 2 superado
2 .
Escribe una if...elsedeclaración usando un operador de comparación. La condición debe verificar si hungerLeveles mayor que 7. Si es así, la declaración condicional debería registrar 'Time to eat!'. De lo contrario, debería iniciar sesión 'We can eat later!'.

Después de presionar ejecutar, juegue con la condición ajustando la comparación hungerLevelusando diferentes operadores como <=, >=, >y <.

`let hungerLevel = 7
if(hungerLevel > 7){
  console.log("Time to eat!")
}else{
  console.log("We can eat later!")
}`