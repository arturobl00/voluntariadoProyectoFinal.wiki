En programación, una variable es un contenedor para un valor. Puedes pensar en las [variables](https://www.codecademy.com/resources/docs/javascript/variables) como pequeños contenedores de información que viven en la memoria de una computadora. La información almacenada en variables, como un nombre de usuario, un número de cuenta o incluso un saludo personalizado, se puede encontrar en la memoria.

Las variables también proporcionan una forma de etiquetar los datos con un nombre descriptivo, de modo que el lector y nosotros mismos podamos entender nuestros programas con mayor claridad.

En resumen, las variables etiquetan y almacenan datos en la memoria. Sólo hay unas pocas cosas que puedes hacer con las variables:

## Cree una variable con un nombre descriptivo.

Almacenar o actualizar información almacenada en una variable.
Referenciar u “obtener” información almacenada en una variable.
Es importante distinguir que las variables no son valores; contienen valores y los representan con un nombre. Observa el diagrama con los cuadros de colores. Cada cuadro representa variables; los valores están representados por el contenido y el nombre está representado por la etiqueta.

En esta lección, cubriremos cómo usar las palabras clave var, let y const para crear variables.

![image](https://github.com/arturobl00/voluntariadoProyectoFinal/assets/44816412/a4a98b34-e793-497f-9566-c9536033ce58)

Se introdujeron muchos cambios en la versión ES6 de JavaScript en 2015. Uno de los cambios más importantes fueron dos nuevas palabras clave, y let, constpara crear o declarar [variables](https://www.codecademy.com/resources/docs/javascript/variables) . Antes de ES6, los programadores solo podían usar la varpalabra clave para declarar variables.

var myName = 'Arya';
console.log(myName);
// Output: Arya

Consideremos el ejemplo anterior:

var, abreviatura de variable, es una palabra clave de JavaScript que crea o declara una nueva variable.
myNamees el nombre de la variable. Usar mayúsculas de esta manera es una convención estándar en JavaScript llamada mayúsculas de camello . En mayúsculas de camello, agrupas las palabras en una, la primera palabra está en minúscula, luego cada palabra que sigue tendrá su primera letra en mayúscula. (por ejemplo, camelCaseEverything).
=es el operador de asignación . Asigna el valor ( 'Arya') a la variable ( myName).
'Arya'es el valor asignado ( =) a la variable myName. También puedes decir que la myNamevariable se inicializa con un valor de 'Arya'.
Después de declarar la variable, el valor de la cadena 'Arya'se imprime en la consola haciendo referencia al nombre de la variable: console.log(myName).
Existen algunas reglas generales para nombrar variables:

Los nombres de variables no pueden comenzar con números.
Los nombres de las variables distinguen entre mayúsculas y minúsculas, por lo que myNamey mynameserían variables diferentes. Es una mala práctica crear dos variables que tengan el mismo nombre usando casos diferentes.
Los nombres de las variables no pueden ser los mismos que las palabras clave . Para obtener una lista completa de palabras clave, consulte [la documentación de palabras clave de MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#Keywords) .
En los próximos ejercicios, aprenderemos por qué ES6 lety constson las palabras clave variables preferidas por muchos programadores. Debido a que todavía hay una gran cantidad de código escrito antes de ES6, es útil estar familiarizado con la varpalabra clave anterior a ES6.

Si desea obtener más información sobre varlas peculiaridades asociadas con él, consulte la [documentación de MDN var](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var) .

var favoriteFood = 'pizza';
var numOfSlices = 8;

console.log(favoriteFood);
console.log(numOfSlices);


Como se mencionó en el ejercicio anterior, la let palabra clave se introdujo en ES6. La letpalabra clave indica que a la variable se le puede reasignar un valor diferente. Eche un vistazo al ejemplo:

let meal = 'Enchiladas';
console.log(meal); // Output: Enchiladas
meal = 'Burrito';
console.log(meal); // Output: Burrito

Otro concepto que debemos tener en cuenta al usar let(e incluso var) es que podemos declarar una variable sin asignarle un valor. En tal caso, la variable se inicializará automáticamente con un valor de undefined:

let price;
console.log(price); // Output: undefined
price = 350;
console.log(price); // Output: 350

Observe en el ejemplo anterior:

Si no asignamos un valor a una variable declarada usando la letpalabra clave, automáticamente tiene un valor de undefined.
Podemos reasignar el valor de la variable.

## Crear una variable: constante
La const palabra clave también se introdujo en ES6 y es la abreviatura de la palabra constante. Al igual que con vary letpuedes almacenar cualquier valor en una constvariable. La forma de declarar una constvariable y asignarle un valor sigue la misma estructura que lety var. Eche un vistazo al siguiente ejemplo:

const myName = 'Gilberto';
console.log(myName); // Output: Gilberto

Sin embargo, una constvariable no se puede reasignar porque es constante . Si intenta reasignar una constvariable, obtendrá un archivo TypeError.

[A las variables](https://www.codecademy.com/resources/docs/javascript/variables) constantes se les debe asignar un valor cuando se declaran. Si intentas declarar una constvariable sin valor, obtendrás un archivo SyntaxError.

Si está tratando de decidir entre qué palabra clave usar leto const, piense si necesitará reasignar la variable más adelante. Si necesita reasignar la variable use let; de lo contrario, use const.



