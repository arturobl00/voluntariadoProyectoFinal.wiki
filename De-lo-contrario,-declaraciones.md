Podemos agregar más condiciones a nuestro if...elsecon una [else ifdeclaración](https://www.codecademy.com/resources/docs/javascript/conditionals?page_ref=catalog) . La else ifdeclaración permite más de dos resultados posibles. ¡Puedes agregar tantas else if [declaraciones](https://www.codecademy.com/resources/docs/javascript/statements) como quieras para crear condicionales más complejos!

La else ifdeclaración siempre viene después de la ifdeclaración y antes de la elsedeclaración. La else ifdeclaración también requiere una condición. Echemos un vistazo a la sintaxis:

let stopLight = 'yellow';

if (stopLight === 'red') {
  console.log('Stop!');
} else if (stopLight === 'yellow') {
  console.log('Slow down.');
} else if (stopLight === 'green') {
  console.log('Go!');
} else {
  console.log('Caution, unknown!');
}

Las else ifdeclaraciones le permiten tener múltiples resultados posibles. if// else ifLas elsedeclaraciones se leen de arriba a abajo, por lo que la primera condición que se evalúa truede arriba a abajo es el bloque que se ejecuta.

En el ejemplo anterior, dado que stopLight === 'red'se evalúa falsey stopLight === 'yellow'se evalúa hasta , se ejecuta trueel código dentro de la primera declaración. else ifEl resto de condiciones no se evalúan. Si ninguna de las condiciones se evaluó como true, entonces el código de la elsedeclaración se habría ejecutado.

Instrucciones
Punto de control 1 superado
1 .
Creemos un programa que realice un seguimiento de la forma en que el entorno cambia con las estaciones. ¡Escribe una declaración condicional para que esto suceda!

En main.js ya existe una if...elsedeclaración. Agreguemos una else ifdeclaración que verifique si seasones igual a 'winter'.

Dentro del bloque de código de la else ifdeclaración, agregue un console.log()que imprima la cadena 'It\'s winter! Everything is covered in snow.'.

Asegúrese de que la estructura utilice if, else ify else.


¿Atascado? Obtén un consejo
Punto de control 2 superado
2 .
Agregue otra else ifdeclaración que verifique si seasones igual a 'fall'.

Dentro del bloque de código de la else ifdeclaración que acaba de crear, agregue un console.log()que imprima la cadena 'It\'s fall! Leaves are falling!'.


¿Atascado? Obtén un consejo
Punto de control 3 superado
3 .
Agregue una else ifdeclaración final que verifique si seasones igual a 'summer'.

Dentro del bloque de código de la else ifdeclaración que acaba de crear, agregue un console.log()que imprima la cadena 'It\'s sunny and warm because it\'s summer!'.

`let season = 'summer';

if (season === 'spring') {
  console.log('It\'s spring! The trees are budding!');
} else if (season === 'winter'){
  console.log('It\'s winter! Everything is covered in snow.');
} else if (season === 'fall'){
  console.log('It\'s fall! Leaves are falling!');
} else if (season === 'summer'){
  console.log('It\'s sunny and warm because it\'s summer!');
} else {
  console.log('Invalid season.');
}`