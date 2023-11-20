A menudo realizamos una tarea en función de una condición. Por ejemplo, si hoy hace buen tiempo, saldremos. Si suena el despertador, lo apagaremos. Si estamos cansados, entonces nos iremos a dormir.

En programación, también podemos realizar una tarea basada en una condición usando una ifdeclaración:

if (true) {
  console.log('This message will print!'); 
}
// Prints: This message will print!

Observe que en el ejemplo anterior tenemos una ifdeclaración. El ifcomunicado está compuesto por:

La ifpalabra clave seguida de un conjunto de paréntesis ()seguido de un bloque de código , o declaración de bloque , indicado por un conjunto de llaves {}.
Dentro de los paréntesis (), se proporciona una condición que se evalúa como trueo false.
Si la condición se evalúa como true, el código dentro de las llaves {}se ejecuta o ejecuta .
Si la condición se evalúa como false, el bloque no se ejecutará.
Hagamos una ifdeclaración.

Instrucciones
Punto de control 1 superado
1 .
Usando la letpalabra clave, declare una variable llamada sale. Asígnale el valor true.


¿Atascado? Obtén un consejo
Punto de control 2 superado
2 .
Ahora crea una ifdeclaración. Proporcione a la ifdeclaración una condición de sale.

Dentro del bloque de código de la ifdeclaración, console.log()la cadena 'Time to buy!'.


¿Atascado? Obtén un consejo
Punto de control 3 superado
3 .
Observe que el código dentro de la ifdeclaración se ejecutó, ya que 'Time to buy!'se registró en la consola.

Debajo de la saledeclaración de variable, pero antes de la ifdeclaración, reasigne salea false. Ejecute su código y observe lo que sucede; cambiaremos este comportamiento en el próximo ejercicio.

Code Lección

`let sale = true

if (sale){
  console.log("Time to buy!")
}

sale = false
if (sale){
  console.log("Time to buy!")
}`