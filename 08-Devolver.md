Cuando se llama a una función, la computadora ejecutará el código de la función y evaluará el resultado de llamarla. Por defecto, el valor resultante es undefined.

function rectangleArea(width, height) {
  let area = width * height;
}
console.log(rectangleArea(5, 7)) // Prints undefined

En el ejemplo de código, definimos nuestra función para calcular el areaparámetro widthay height. Luego rectangleArea()se invoca con los argumentos 5y 7. Pero cuando fuimos a imprimir los resultados que obtuvimos undefined. ¿Escribimos mal nuestra función? ¡No! De hecho, la función funcionó bien y la computadora calculó el área como 35, pero no la capturamos. Entonces, ¿cómo podemos hacer eso? Con la palabra clave return!

usando la palabra clave return en una función
Para devolver información de la llamada a la función, utilizamos una [declaración de devolución](https://www.codecademy.com/resources/docs/javascript/functions?page_ref=catalog) . Para crear una declaración de devolución, usamos la returnpalabra clave seguida del valor que deseamos devolver. Como vimos arriba, si se omite el valor, undefinedse devuelve en su lugar.
![image](https://github.com/arturobl00/voluntariadoProyectoFinal/assets/44816412/d93e8a3f-0dd4-4e4c-aad5-11449a47c9bd)

Cuando returnse utiliza una declaración en el cuerpo de una función, la ejecución de la función se detiene y el código que sigue no se ejecutará. Mira el ejemplo de abajo:

function rectangleArea(width, height) {
  if (width < 0 || height < 0) {
    return 'You need positive integers to calculate area!';
  }
  return width * height;
}

Si un argumento a favor widthde o heightes menor que 0, rectangleArea()devolverá 'You need positive integers to calculate area!'. La segunda declaración de devolución width * heightno se ejecutará.

La returnpalabra clave es poderosa porque permite que las funciones produzcan una salida. Luego podemos guardar el resultado en una variable para su uso posterior.

Instrucciones
Punto de control 1 superado
1 .
Imagínese si tuviéramos que pedir monitores para todos en una oficina y esta oficina estuviera convenientemente dispuesta en forma de cuadrícula. ¡Podríamos usar una función que nos ayude a calcular la cantidad de monitores necesarios!

Declara una función monitorCount()que tiene dos parámetros. El primer parámetro es rowsy el segundo parámetro es columns.


¿Atascado? Obtén un consejo
Punto de control 2 superado
2 .
Calculemos la cantidad de monitores multiplicando rowsy columnsluego devolviendo el valor.

En el cuerpo de la función que acaba de escribir, use la returnpalabra clave para devolver rows * columns.


¿Atascado? Obtén un consejo
Punto de control 3 superado
3 .
Ahora que la función está definida, podemos calcular la cantidad de monitores necesarios. Digamos que la oficina tiene 5 filas y 4 columnas.

Declare una variable nombrada numOfMonitorsusando la constpalabra clave y asigne numOfMonitorsel valor de invocación monitorCount()con los argumentos 5y 4.


¿Atascado? Obtén un consejo
Punto de control 4 superado
4 .
Para comprobar que la función funcionó correctamente, inicie sesión numOfMonitorsen la consola.

`function monitorCount(rows, columns){
  return rows *= columns;
}

monitorCount(90,4);
const numOfMonitors = 100;
console.log(numOfMonitors);`