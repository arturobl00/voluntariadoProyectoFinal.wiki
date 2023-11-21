En programación, una variable es un contenedor para un valor. Puedes pensar en las [variables](https://www.codecademy.com/resources/docs/javascript/variables) como pequeños contenedores de información que viven en la memoria de una computadora. La información almacenada en variables, como un nombre de usuario, un número de cuenta o incluso un saludo personalizado, se puede encontrar en la memoria.

Las variables también proporcionan una forma de etiquetar los datos con un nombre descriptivo, de modo que el lector y nosotros mismos podamos entender nuestros programas con mayor claridad.

En resumen, las variables etiquetan y almacenan datos en la memoria. Sólo hay unas pocas cosas que puedes hacer con las variables:

Las variables se utilizan siempre que es necesario almacenar un dato. Una variable contiene datos que se pueden utilizar en el programa en otros lugares. El uso de variables también garantiza la reutilización del código, ya que se puede utilizar para reemplazar el mismo valor en varios lugares.

moneda constante = '$' ; 
dejar ingreso de usuario = 85000 ; 

consola . log ( moneda + ingreso del usuario + 'es mayor que el ingreso promedio' ) ; 
// Producción: $85000 es más que el ingreso promedio.

Declarar una variable
Para declarar una variable en JavaScript, se puede utilizar cualquiera de estas tres palabras clave junto con el nombre de la variable:

var se utiliza en versiones anteriores a ES6 de JavaScript. Tiene un alcance funcional.
letes la forma preferida de declarar una variable cuando se puede reasignar. Tiene alcance de bloque.
constes la forma preferida de declarar una variable con un valor constante. También tiene alcance de bloque.
var edad ;
dejar peso ;
número constante de dedos = 20 ; 

Escritura dinámica
A diferencia de muchos lenguajes de programación, JavaScript no requiere que el usuario especifique el [tipo de datos](https://www.codecademy.com/resources/docs/javascript/data-types) de una variable . Asume el tipo de datos según el valor. El siguiente ejemplo asigna una cadena a una variable encerrando algunos números entre comillas simples. Sin ellos, JavaScript lee el valor como un número.

let movieTitle = '300' ; // Cadena  
dejar número de audiencia = 300 ; // Número


