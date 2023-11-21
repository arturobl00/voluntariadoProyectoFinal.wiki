ES6 introdujo la sintaxis de la función de flecha , una forma más corta de escribir funciones utilizando la [Notación de funciones](https://www.codecademy.com/resources/docs/javascript/functions) .notación especial de "flecha gruesa".() =>

[Las funciones de flecha](https://www.codecademy.com/resources/docs/javascript/arrow-functions?page_ref=catalog) eliminan la necesidad de escribir la palabra clave functioncada vez que necesita crear una función. En su lugar, primero incluye los parámetros dentro ( )y luego agrega una flecha =>que apunta al cuerpo de la función rodeada de { }esta manera:

const rectangleArea = (width, height) => {
  let area = width * height;
  return area;
};

Es importante estar familiarizado con las múltiples formas de escribir funciones porque encontrará cada una de ellas al leer otro código JavaScript.

Instrucciones
Punto de control 1 superado
1 .
Cambie plantNeedsWater()para utilizar la sintaxis de la función de flecha.

`*const plantNeedsWater = function(day) {
  if (day === 'Wednesday') {
    return true;
  } else {
    return false;
  }
};*/


const plantNeedsWater = (day) => {
  if (day === 'Wednesday') {
    return true;
  } else {
    return false;
  }
}
  
const myFunction = (day) =>{
  if (day === 'Wednesday') {
    return true;
  } else {
    return false;
  }
}

console.log(myFunction('Lunes'));
console.log(myFunction('Martes'));
console.log(myFunction('Wednesday'));
console.log(myFunction('Jueves'));
console.log(myFunction('Viernes'))`