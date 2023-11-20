En el ejercicio anterior, utilizamos una ifdeclaración que verificaba una condición para decidir si ejecutar o no un bloque de código. En muchos casos, tendremos el código que queremos ejecutar si nuestra condición se evalúa como false.

Si quisiéramos agregar algún comportamiento predeterminado a la ifdeclaración, podemos agregar una [elsedeclaración](https://www.codecademy.com/resources/docs/javascript/conditionals?page_ref=catalog) para ejecutar un bloque de código cuando la condición se evalúe como false. Fíjate en la inclusión de un elsecomunicado:

if (false) {
  console.log('The code in this block will not run.');
} else {
  console.log('But the code in this block will!');
}

// Prints: But the code in this block will!

Una elsedeclaración debe ir acompañada de una ifdeclaración y juntas se denominan if...elsedeclaración.

En el ejemplo anterior, la elsedeclaración:

Utiliza la elsepalabra clave que sigue al bloque de código de una ifdeclaración.
Tiene un bloque de código que está envuelto por un conjunto de llaves {}.
El código dentro del elsebloque de código de declaración se ejecutará cuando la ifcondición de la declaración se evalúe como false.
if...else [Las declaraciones](https://www.codecademy.com/resources/docs/javascript/statements) nos permiten automatizar soluciones a preguntas de sí o no, también conocidas como decisiones binarias .

Instrucciones
Punto de control 1 superado
1 .
Agregue una elsedeclaración a la declaración existente if. Dentro del bloque de código de la else declaración, console.log()la cadena'Time to wait for a sale.'

`let sale = true;

sale = false;

if(sale) {
  console.log('Time to buy!');
}
else{
  console.log("Time to wait for a sale.")
}`