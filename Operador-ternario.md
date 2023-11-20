Con el ánimo de utilizar sintaxis abreviada, podemos utilizar un operador ternario para simplificar una if...elsedeclaración.

Eche un vistazo al if...elseejemplo de declaración:

let isNightTime = true;

if (isNightTime) {
  console.log('Turn on the lights!');
} else {
  console.log('Turn off the lights!');
}

Podemos usar un operador ternario para realizar la misma funcionalidad:

isNightTime ? console.log('Turn on the lights!') : console.log('Turn off the lights!');

En el ejemplo anterior:

La condición, isNightTime, se proporciona antes de ?.
Dos expresiones siguen a ?y están separadas por dos puntos :.
Si la condición se evalúa como true, se ejecuta la primera expresión.
Si la condición se evalúa como false, se ejecuta la segunda expresión.
Al igual que if...else [las declaraciones , ](https://www.codecademy.com/resources/docs/javascript/statements)[los operadores](https://www.codecademy.com/resources/docs/javascript/operators) ternarios se pueden utilizar para condiciones que se evalúan como trueo false.

Instrucciones
Punto de control 1 superado
1 .
Refactorice o edite el primer if...elsebloque para utilizar un operador ternario.


¿Atascado? Obtén un consejo
Punto de control 2 superado
2 .
Refactorice el segundo if...elsebloque para utilizar un operador ternario.

Punto de control 3 superado
3 .
Refactorice el tercer if...elsebloque para utilizar un operador ternario.
`let isLocked = false;

isLocked ? console.log('You will need a key to open the door.') : console.log('You will not need a key to open the door.');


let isCorrect = true;

isCorrect ? console.log('Correct!') : console.log('Incorrect!');

let favoritePhrase = 'Love That!';

favoritePhrase === 'Love That!' ? console.log('I love that!') : console.log("I don't love that!");`