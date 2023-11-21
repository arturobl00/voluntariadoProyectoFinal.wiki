En JavaScript, hay muchas formas de crear una [función](https://www.codecademy.com/resources/docs/javascript/functions?page_ref=catalog) . Una forma de crear una función es mediante una declaración de función . Al igual que una declaración de variable vincula un valor a un nombre de variable, una declaración de función vincula una función a un nombre o identificador . Eche un vistazo a la anatomía de una declaración de función a continuación:

Diagrama que muestra la sintaxis de una declaración de función.
Una declaración de función consta de:

La functionpalabra clave.
El nombre de la función, o su identificador, seguido de paréntesis.
El cuerpo de una función, o el bloque de declaraciones necesarias para realizar una tarea específica, encerrado entre llaves de la función { }.
Una declaración de función es una función que está vinculada a un identificador o nombre. En el siguiente ejercicio veremos cómo ejecutar el código dentro del cuerpo de la función.

También debemos tener en cuenta la función de elevación en JavaScript que permite el acceso a las declaraciones de funciones antes de que se definan.

Mire el ejemplo de elevación:

greetWorld(); // Output: Hello, World!

function greetWorld() {
  console.log('Hello, World!');
}

¡Observe cómo se permitía greetWorld()llamar a hoisting antes de que greetWorld()se definiera la función! Dado que izar no se considera una buena práctica, simplemente queremos que conozca esta característica.

Si desea leer más sobre elevación, consulte [la documentación de MDN sobre elevación](https://developer.mozilla.org/en-US/docs/Glossary/Hoisting) .

Instrucciones
1 .
 Creemos una función que imprima un recordatorio en la consola. Usando una declaración de función, cree una función llamada getReminder().


2 . En el cuerpo de la función getReminder(), registre el siguiente recordatorio en la consola:'Water the plants.'

3 . Creemos otra función que imprima una útil frase de viaje en español en la consola.
Usando una declaración de función, cree una función llamada greetInSpanish().

4 . Agregue código al cuerpo de la función de greetInSpanish():

En el cuerpo de la función console.log()la siguiente frase en español a la consola:'Buenas tardes.'

`//Crea esta función
geetWorld();
getReminder();
greetInSpanish();

function geetWorld(){
  console.log("Hello, World!");
}

function getReminder(){
  console.log("Water the plants");
}

function greetInSpanish(){
  console.log("Buenas tardes");
}
`