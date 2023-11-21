Consideremos cómo se evalúan [los tipos de datos](https://www.codecademy.com/resources/docs/javascript/data-types) no booleanos , como [cadenas o números, cuando se verifican dentro de una condición.](https://www.codecademy.com/resources/docs/javascript/strings)

A veces, querrás verificar si existe una variable y no necesariamente querrás que sea igual a un valor específico; solo verificarás si a la variable se le ha asignado un valor.

He aquí un ejemplo:

let myVariable = 'I Exist!';

if (myVariable) {
   console.log(myVariable)
} else {
   console.log('The variable does not exist.')
}

El bloque de código en la ifdeclaración se ejecutará porque myVariabletiene un valor veraz ; aunque el valor de myVariableno es explícitamente el valor true, cuando se usa en un contexto booleano o condicional, se evalúa trueporque se le ha asignado un valor no falso.

Entonces, ¿qué valores son falsos o se evalúan falsecuando se marcan como condición? La lista de valores falsos incluye:

0
Cadenas vacías como ""o''
nullque representan cuando no hay ningún valor en absoluto
undefinedque representan cuando una variable declarada carece de un valor
NaN, o no es un número
Aquí hay un ejemplo con números:

let numberOfApples = 0;

if (numberOfApples){
   console.log('Let us eat apples!');
} else {
   console.log('No apples left!');
}

// Prints 'No apples left!'

La condición se evalúa como falseporque el valor de numberOfAppleses 0. Como 0es un valor falso, elsese ejecutará el bloque de código de la declaración.

Instrucciones
Punto de control 1 superado
1 .
Cambie el valor de wordCountpara que sea verdadero. Este valor aún debería ser un número.

Después de realizar este cambio y ejecutar su código, 'Great! You've started your work!'debe iniciar sesión en la consola.


¿Atascado? Obtén un consejo
Punto de control 2 superado
2 .
Cambie el valor de favoritePhrasepara que siga siendo una cadena pero falsa.

Después de realizar este cambio y ejecutar su código, 'This string is definitely empty.'debe iniciar sesión en la consola.

`let wordCount = 1;

if (wordCount) {
  console.log("Great! You've started your work!");
} else {
  console.log('Better get to work!');
}


let favoritePhrase = "";

if (favoritePhrase) {
  console.log("This string doesn't seem to be empty.");
} else {
  console.log('This string is definitely empty.');
}`