Las cadenas son un tipo de datos primitivo. Son cualquier agrupación de caracteres (letras, espacios, números o símbolos) entre comillas simples 'o dobles ".

Concatenación
En JavaScript, se pueden concatenar o unir varias cadenas mediante el + [operador](https://www.codecademy.com/resources/docs/javascript/operators) .

En el siguiente ejemplo, se han concatenado varias cadenas y variables que contienen valores de cadena. Después de ejecutar el bloque de código, la displayTextvariable contendrá la cadena concatenada:

let servicio = 'tarjeta de crédito' ; 
let mes = '30 de mayo' ; 
let displayText = 'Su factura de ' + servicio + ' vence el ' + mes + '.' ;     

consola . iniciar sesión ( mostrar texto ) ;
// Salida: La factura de su tarjeta de crédito vence el 30 de mayo.

Interpolación
La interpolación de cadenas es el proceso de evaluar literales de cadenas que contienen uno o más marcadores de posición (expresiones, variables, etc.). Se puede realizar utilizando literales de plantilla ( text ${expression} text), como en el siguiente ejemplo:

sea ​​edad = 7 ; 

// concatenación de cadenas
'Tommy tiene ' + edad + ' años.' ;  

// interpolación de cadenas
` Tommy tiene ${ edad } años. ` ;

Instrumentos de cuerda
[.charAt()](https://www.codecademy.com/resources/docs/javascript/strings/charAt)
Devuelve un solo carácter en el índice especificado de una cadena.
[.concat()](https://www.codecademy.com/resources/docs/javascript/strings/concat)
Concatena o combina cadenas.
[.incluye()](https://www.codecademy.com/resources/docs/javascript/strings/includes)
Devuelve verdadero si un valor determinado está incluido en una cadena.
[.índice de()](https://www.codecademy.com/resources/docs/javascript/strings/indexOf)
Busca en una cadena un valor determinado y devuelve el primer índice si lo encuentra.
[.longitud](https://www.codecademy.com/resources/docs/javascript/strings/length)
Devuelve el número de caracteres de una cadena.
[.repetir()](https://www.codecademy.com/resources/docs/javascript/strings/repeat)
Repite una cadena un número específico de veces. La cadena se concatenará.
[.reemplazar()](https://www.codecademy.com/resources/docs/javascript/strings/replace)
Busca en una cadena un valor de cadena o una expresión regular y devuelve una nueva cadena donde se reemplazan algunas o todas las coincidencias.
[.reemplaza todo()](https://www.codecademy.com/resources/docs/javascript/strings/replaceAll)
Devuelve una nueva cadena reemplazando todas las coincidencias de un valor de búsqueda determinado con un valor de reemplazo determinado.
[.buscar()](https://www.codecademy.com/resources/docs/javascript/strings/search)
Toma un argumento de expresión regular y devuelve la posición del carácter del inicio de la primera subcadena coincidente o -1 si no hay coincidencia.
[.rebanada()](https://www.codecademy.com/resources/docs/javascript/strings/slice)
Devuelve una porción seleccionada de una cadena.
[.dividir()](https://www.codecademy.com/resources/docs/javascript/strings/split)
Devuelve una nueva matriz de subcadenas basada en una cadena determinada.
[.comienza con()](https://www.codecademy.com/resources/docs/javascript/strings/startsWith)
Comprueba si una cadena comienza con los caracteres especificados. Devuelve verdadero si es así; en caso contrario, devuelve falso.
[.subcadena()](https://www.codecademy.com/resources/docs/javascript/strings/substring)
Devuelve una parte de una cadena de un índice inicial determinado o entre el índice inicial y final. El índice comienza en cero.
[.toLowerCase()](https://www.codecademy.com/resources/docs/javascript/strings/toLowerCase)
Convierte una cadena a letras minúsculas.
[.Encadenar()](https://www.codecademy.com/resources/docs/javascript/strings/toString)
Devuelve una cadena que representa el objeto.
[.toUpperCase()](https://www.codecademy.com/resources/docs/javascript/strings/toUpperCase)
Convierte una cadena a letras mayúsculas.
[.recortar()](https://www.codecademy.com/resources/docs/javascript/strings/trim)
Elimina los espacios en blanco existentes en ambos extremos de una cadena.
[.valor de()](https://www.codecademy.com/resources/docs/javascript/strings/valueOf)
Devuelve el valor de un objeto String como una cadena.