Hasta ahora, las funciones que hemos creado ejecutan una tarea sin entrada. Sin embargo, algunas funciones pueden recibir entradas y utilizarlas para realizar una tarea. Al declarar una función, podemos especificar sus parámetros . Los parámetros permiten que las funciones acepten entradas y realicen una tarea utilizando las entradas. Usamos parámetros como marcadores de posición para la información que se pasará a la función cuando se llame.

Observemos cómo especificar parámetros en nuestra declaración de función:

Sintaxis de JavaScript para declarar una función con parámetros
En el diagrama anterior, calculateArea()calcula el área de un rectángulo, basándose en dos entradas, widthy height. Los parámetros se especifican entre paréntesis como widthy height, y dentro del cuerpo de la función, actúan como variables regulares. widthy heightactúan como marcadores de posición para los valores que se multiplicarán.

![image](https://github.com/arturobl00/voluntariadoProyectoFinal/assets/44816412/5a6fab10-f735-4a21-8533-e340dd298149)


Al llamar a una función que tiene parámetros, especificamos los valores entre paréntesis que siguen al nombre de la función. Los valores que se pasan a la función cuando se llama se llaman argumentos . Los argumentos se pueden pasar a la función como valores o variables.

Sintaxis de JavaScript para invocar una función con argumentos como valores
En la llamada de función anterior, el número 10se pasa como widthy 6se pasa como height. Observe que el orden en que se pasan y asignan los argumentos sigue el orden en que se declaran los parámetros.
![image](https://github.com/arturobl00/voluntariadoProyectoFinal/assets/44816412/b6b76fd3-a9cb-48d3-b35e-4e33511258f3)

Sintaxis de JavaScript para invocar una función con argumentos como variables
Las variables rectWidthy rectHeightse inicializan con los valores de alto y ancho de un rectángulo antes de usarse en la llamada a la función.

¡Al usar parámetros, calculateArea()se puede reutilizar para calcular el área de cualquier rectángulo! Las funciones son una herramienta poderosa en la programación de computadoras, así que practiquemos cómo crear y llamar funciones con parámetros.
![image](https://github.com/arturobl00/voluntariadoProyectoFinal/assets/44816412/09384f1e-0744-4191-a30e-9c2306414fab)

Instrucciones
Punto de control 1 superado
1 .
La sayThanks()función funciona bien, pero agreguemos el nombre del cliente en el mensaje.

Agregue un parámetro llamado namea la declaración de función para sayThanks().


¿Atascado? Obtén un consejo
Punto de control 2 superado
2 .
Como nameparámetro, se puede utilizar como variable en el cuerpo de la función sayThanks().

Usando nameuna concatenación de cadenas, cambie el mensaje de agradecimiento por lo siguiente:

'Thank you for your purchase '+ name + '! We appreciate your business.'

Copie y pegue el mensaje anterior en su código.


¿Atascado? Obtén un consejo
Punto de control 3 superado
3 .
Un cliente llamado Cole acaba de comprar algo en su tienda en línea. Llama sayThanks()y pasa 'Cole'como argumento para enviarle a Cole un mensaje de agradecimiento personalizado.