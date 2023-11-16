# Bienvenido a voluntariadoProyectoFinal wiki!
## [Información general](https://developer.mozilla.org/es/docs/Web/JavaScript/Language_overview#informaci%C3%B3n_general)
JavaScript es un lenguaje dinámico múltiparadigma con tipos y operadores, objetos estándar integrados y métodos. Su sintaxis se basa en los lenguajes Java y C — muchas estructuras de esos lenguajes también se aplican a JavaScript. JavaScript admite la programación orientada a objetos con prototipos de objetos, en lugar de clases (consulta más información sobre herencia prototípica y ES2015 clases. JavaScript también admite la programación funcional — debido a que son objetos, las funciones se pueden almacenar en variables y pasarse como cualquier otro objeto.

Comencemos observando los componentes básicos de cualquier lenguaje: los tipos. Los programas JavaScript manipulan valores, y todos esos valores pertenecen a un tipo. Los tipos de JavaScript son:

[Números](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Number)
[Cadenas de texto (Strings)](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String)
[Booleanos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
[Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Function)
[Objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object)
[Símbolos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Symbol) (nuevo en ES2015)
... oh, y [undefined](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/undefined) y [null](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/null), que son ... ligeramente extraños. Y [Array](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array), que es un tipo de objeto especial. Y [Fechas (Date)](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Date) y [Expresiones regulares (RegExp)](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/RegExp), que son objetos que obtienes de forma gratuita. Y para ser técnicamente precisos, las funciones son solo un tipo especial de objeto. Por lo tanto, el diagrama de tipos se parece más a este:

[Números](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Number)
[Cadenas de texto (Strings)](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String)
[Booleanos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Boolean)
[Símbolos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Symbol) (nuevo en ES2015)
[Objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object)
[Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Function)
[Array](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array)
[Date](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Date)
[RegExp](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
[null](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/null)
[undefined](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/undefined)
Y también hay algunos tipos [Error](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Error) integrados. Sin embargo, las cosas son mucho más fáciles si nos atenemos al primer diagrama, por lo que discutiremos los tipos enumerados allí por ahora.

[Números](https://developer.mozilla.org/es/docs/Web/JavaScript/Language_overview#n%C3%BAmeros)
Los números en JavaScript son "valores IEEE 754 de formato de 64 bits de doble precisión", de acuerdo con las especificaciones. No existen números enteros en JavaScript (excepto [BigInt (en-US)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)), por lo que debes tener un poco de cuidado. Ve este ejemplo:

console.log(3 / 2);             // 1.5, not 1
console.log(Math.floor(3 / 2)); // 1
Entonces, un entero aparente de hecho implícitamente es un float.

Además, ten cuidado con cosas como:

JS
Copy to Clipboard

0.1 + 0.2 == 0.30000000000000004;
En la práctica, los valores enteros se tratan como enteros de 32 bits, y algunas implementaciones incluso los almacenan de esa manera hasta que se les pide que realicen una instrucción que sea válida en un Número pero no en un entero de 32 bits. Esto puede ser importante para operaciones bit a bit.

Se admiten los [operadores](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators#operadores_aritm%C3%A9ticos) estándar, incluidas la aritmética de suma, resta, módulo (o resto), etc. También hay un objeto incorporado que no mencionamos anteriormente llamado [Math](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Math) que proporciona funciones matemáticas avanzadas y constantes:

JS
Copy to Clipboard

Math.sin(3.5);
var circumference = 2 * Math.PI * r;
Puedes convertir una cadena en un número entero usando la función parseInt() incorporada. Esta toma la base para la conversión como un segundo argumento opcional, que siempre debes proporcionar:

JS
Copy to Clipboard

parseInt("123", 10); // 123
parseInt("010", 10); // 10
En los navegadores más antiguos, se supone que las cadenas que comienzan con un "0" están en octal (raíz 8), pero este no ha sido el caso desde 2013 más o menos. A menos que estés seguro de tu formato de cadena, puedes obtener resultados sorprendentes en esos navegadores más antiguos:

JS
Copy to Clipboard

parseInt("010"); //  8
parseInt("0x10"); // 16
Aquí, vemos que la función parseInt() trata la primera cadena como octal debido al 0 inicial, y la segunda cadena como hexadecimal debido al "0x" inicial. La notación hexadecimal todavía está en su lugar; solo se ha eliminado el octal.

Si deseas convertir un número binario en un entero, simplemente cambia la base:

JS
Copy to Clipboard

parseInt("11", 2); // 3
De manera similar, puedes analizar números de coma flotante utilizando la función incorporada parseFloat(). A diferencia de su primo parseInt(), parseFloat() siempre usa base 10.

También puedes utilizar el operador + unario para convertir valores en números:

JS
Copy to Clipboard

+"42"; // 42
+"010"; // 10
+"0x10"; // 16
Se devuelve un valor especial llamado [NaN](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/NaN) (abreviatura de "Not a Number" o "No es un número") si la cadena no es numérica:

JS
Copy to Clipboard

parseInt("hello", 10); // NaN
NaN es tóxico: si lo proporcionas como operando para cualquier operación matemática, el resultado también será NaN:

JS
Copy to Clipboard

NaN + 5; // NaN
Puedes probar si un valor es NaN utilizando la función incorporada isNaN():

JS
Copy to Clipboard

isNaN(NaN); // true
JavaScript también tiene los valores especiales [Infinity](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Infinity) e -Infinity:

JS
Copy to Clipboard

1 / 0; //  Infinity
-1 / 0; // -Infinity
Puedes probar los valores Infinity, -Infinity y NaN utilizando la función integrada isFinite():

JS
Copy to Clipboard

isFinite(1 / 0); // false
isFinite(-Infinity); // false
isFinite(NaN); // false
Nota: Las funciones parseInt() y parseFloat() analizan una cadena hasta que alcancen un caracter que no es válido para el formato de número especificado, luego devuelve el número analizado hasta ese punto. Sin embargo, el operador "+" simplemente convierte la cadena a NaN si contiene un caracter no válido. Intenta analizar la cadena "10.2abc" con cada método tú mismo en la consola y comprenderás mejor las diferencias.

[Strings](https://developer.mozilla.org/es/docs/Web/JavaScript/Language_overview#strings)
Las cadenas en JavaScript son secuencias de [caracteres Unicode (en-US)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#unicode). Esta debería ser una buena noticia para cualquiera que haya tenido que lidiar con la internacionalización. Exactamente, son secuencias de unidades de código UTF-16; cada unidad de código está representada por un número de 16 bits. Cada caracter Unicode está representado por 1 o 2 unidades de código.

Si deseas representar un solo caracter, simplemente usa una cadena que consta de ese único caracter.

Para encontrar la longitud de una cadena (en unidades de código), accede a su propiedad lenght:

JS
Copy to Clipboard

"hello".length; // 5
¡Aquí está nuestra primer pincelada con objetos JavaScript! ¿Mencionamos que también puedes usar cadenas como [objetos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object)? También tienen [métodos](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String#m%C3%A9todos) que te permiten manipular la cadena y acceder a información sobre la cadena:

JS
Copy to Clipboard

"hello".charAt(0); // "h"
"hello, world".replace("world", "mars"); // "hello, mars"
"hello".toUpperCase(); // "HELLO"
[Otros tipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Language_overview#otros_tipos)
JavaScript distingue entre [null](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/null), que es un valor que indica un no valor deliberado (y solo se puede acceder a él mediante la palabra clave null), y [undefined](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/undefined), que es un valor de tipo undefined que indica una variable no iniciada es decir, que aún no se le ha asignado un valor. Hablaremos de variables más adelante, pero en JavaScript es posible declarar una variable sin asignarle un valor. Si hace esto, el tipo de la variable es undefined. undefined en realidad es una constante.

JavaScript tiene un tipo booleano, con valores posibles true y false (ambos son palabras clave). Cualquier valor se puede convertir a booleano de acuerdo con las siguientes reglas:

false, 0, cadenas vacías (""), NaN, null, y undefined todos se vuelven false.
Todos los demás valores se vuelven true.
Puedes realizar esta conversión explícitamente utilizando la función Boolean():

JS
Copy to Clipboard

Boolean(""); // false
Boolean(234); // true
Sin embargo, esto rara vez es necesario, ya que JavaScript realizará silenciosamente esta conversión cuando espera un booleano, como en una declaración if (ve más adelante). Por esta razón, a veces hablamos simplemente de "valores verdaderos" y "valores falsos", es decir, valores que se convierten en true y false, respectivamente, cuando se convierten en booleanos. Alternativamente, estos valores se pueden llamar "veracidad" y "falsedad", respectivamente.

Operaciones booleanas como && (and lógico), || (or lógico) y ! (not lógico) son compatibles; ve más adelante.

[Variables](https://developer.mozilla.org/es/docs/Web/JavaScript/Language_overview#variables)
Las nuevas variables en JavaScript se declaran utilizando una de tres palabras clave: let, const o var.

let te permite declarar variables a nivel de bloque. La variable declarada está disponible en el bloque en el que está incluida.

JS
Copy to Clipboard

let a;
let name = "Simon";
El siguiente es un ejemplo de alcance con una variable declarada con let:

JS
Copy to Clipboard

// myLetVariable *no* es visible aquí

for (let myLetVariable = 0; myLetVariable < 5; myLetVariable++) {
  // myLetVariable solo es visible aquí
}

// myLetVariable *no* es visible aquí
const te permite declarar variables cuyos valores pretendes nunca cambiar. La variable está disponible en el bloque en el que se declara.

JS
Copy to Clipboard

const Pi = 3.14; // establece la variable Pi
Pi = 1; // arrojará un error porque no puede cambiar una variable constante.
var es la palabra clave declarativa más común. No tiene las restricciones que tienen las otras dos palabras clave. Esto se debe a que tradicionalmente era la única forma de declarar una variable en JavaScript. Una variable declarada con la palabra clave var está disponible en la función en la que se declara.

JS
Copy to Clipboard

var a;
var name = "Simon";
Un ejemplo de ámbito con una variable declarada con var:

JS
Copy to Clipboard

// myVarVariable *es* visible aquí

for (var myVarVariable = 0; myVarVariable < 5; myVarVariable++) {
  // myVarVariable es visible para toda la función
}

// myVarVariable *es* visible aquí
Si declaras una variable sin asignarle ningún valor, su tipo es undefined.

Una diferencia importante entre JavaScript y otros lenguajes como Java es que en JavaScript, los bloques no tienen alcance; solo las funciones tienen alcance. Entonces, si una variable se define usando var en una declaración compuesta (por ejemplo, dentro de una estructura de control if), será visible para toda la función. Sin embargo, a partir de ECMAScript 2015, las declaraciones let y const te permiten crear variables con alcance de bloque.

[Operadores](https://developer.mozilla.org/es/docs/Web/JavaScript/Language_overview#operadores)
Los operadores numéricos de JavaScript son +, -, *, / y % que es el operador de residuo o resto ([que es lo mismo que módulo (en-US)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#remainder_())). Los valores se asignan usando =, y también hay declaraciones de asignación compuestas como += y -=. Estas se extienden hasta x = x operador y.

JS
Copy to Clipboard

x += 5;
x = x + 5;
Puedes usar ++ y -- para incrementar y disminuir respectivamente. Estos se pueden utilizar como operadores prefijos o sufijos.

El [operador + (en-US)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#addition) también hace concatenación de cadenas:

JS
Copy to Clipboard

"hello" + " world"; // "hello world"
Si agregas una cadena a un número (u otro valor), todo se convierte primero en cadena. Esto podría hacerte tropezar:

JS
Copy to Clipboard

"3" + 4 + 5; // "345"
3 + 4 + "5"; // "75"
Agregar una cadena vacía a algo es una forma útil de convertirla en cadena.

[Se pueden realizar comparaciones (en-US)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators) en JavaScript utilizando <, >, <= y >=. Estas funcionan tanto para cadenas como para números. La igualdad es un poco menos sencilla. El operador doble-igual realiza la coerción de tipos si le das diferentes tipos, con resultados a veces interesantes:

JS
Copy to Clipboard

123 == "123"; // true
1 == true; // true
Para evitar la coerción de tipos, usa el operador triple-igual:

JS
Copy to Clipboard

123 === "123"; // false
1 === true; // false
También hay operadores != y !==.

JavaScript también tiene [operaciones bit a bit (en-US)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators). Si quieres usarlas, ahí están.
