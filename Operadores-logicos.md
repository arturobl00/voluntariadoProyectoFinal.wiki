Trabajar con [condicionales](https://www.codecademy.com/resources/docs/javascript/conditionals) significa que usaremos booleanos trueo falsevalores. En JavaScript existen [operadores](https://www.codecademy.com/resources/docs/javascript/operators) que trabajan con valores booleanos conocidos como operadores lógicos . Podemos usar operadores lógicos para agregar lógica más sofisticada a nuestros condicionales. Hay tres operadores lógicos:

el operador y&& ( )
el operador o|| ( )
el operador not , también conocido como operador bang ( !)
Cuando utilizamos el &&operador, estamos comprobando que dos cosas son true:

if (stopLight === 'green' && pedestrians === 0) {
  console.log('Go!');
} else {
  console.log('Stop');
}

Cuando se utiliza el &&operador, ambas condiciones deben evaluarse truepara que toda la condición se evalúe truey se ejecute. De lo contrario, si cualquiera de las condiciones es false, la &&condición se evaluará falsey el elsebloque se ejecutará.

Si solo nos importa que cualquiera de las condiciones sea true, podemos usar el ||operador:

if (day === 'Saturday' || day === 'Sunday') {
  console.log('Enjoy the weekend!');
} else {
  console.log('Do some work.');
}

Cuando se utiliza el ||operador, solo una de las condiciones debe evaluarse como truepara que la declaración general se evalúe como true. En el ejemplo de código anterior, si o day === 'Saturday'se day === 'Sunday'evalúa truela ifcondición, se evaluará truey se ejecutará su bloque de código. Si la primera condición de una ||declaración se evalúa como true, la segunda condición ni siquiera se comprobará. Sólo si day === 'Saturday'se evalúa a falseserá day === 'Sunday'evaluado. El código de la elsedeclaración anterior se ejecutará solo si ambas comparaciones se evalúan como false.

El ! operador not invierte o niega el valor de un booleano:

let excited = true;
console.log(!excited); // Prints false

let sleepy = false;
console.log(!sleepy); // Prints true

Esencialmente, el !operador tomará un truevalor y lo devolverá false, o tomará un falsevalor y lo devolverá true.

Los operadores lógicos se utilizan a menudo en [declaraciones](https://www.codecademy.com/resources/docs/javascript/statements) condicionales para agregar otra capa de lógica a nuestro código.

Instrucciones
Punto de control 1 superado
1 .
En main.js hay dos variables moody tirednessLevel.

Creemos una if...elsedeclaración que verifique si moodes 'sleepy'y tirednessLeveles mayor que 8.

Si ambas condiciones se evalúan como true, entonces console.log()la cadena 'time to sleep'. De lo contrario, deberíamos console.log() 'not bed time yet'.

Después de presionar "Ejecutar", ¡juegue con el ||operador y el !operador! ¿Qué sucede si niegas el valor de toda la declaración con !y cambias a ||en lugar de &&?

`let mood = 'sleepy';
let tirednessLevel = 6;

if(mood === 'sleepy' && tirednessLevel > 8){
  console.log('time to sleep')
}else{
  console.log('not bed time yet')
}
`