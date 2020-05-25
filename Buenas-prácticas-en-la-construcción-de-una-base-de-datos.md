Además de las consideraciones que son independientes del lenguaje de programación que se use como, por ejemplo, comentar adecuadamente el código, nombrar las variables con nombres que signifiquen algo y evitar largas concatenaciones de llamados a operaciones, existen ciertas buenas prácticas exclusivas a SQL que lo vuelven claro y mantenible:

- El uso de mayúsculas en SQL depende de la preferencia personal y del estilo preferido de la compañía en la que se encuentre. Usualmente, se usan mayúsculas sostenidas para las palabras reservadas del lenguaje y minúsculas para el nombre de atributos, columnas o tablas.
> Ej: `CREATE TABLE dulces;`
- Los nombres de variables de más de una palabra pueden unirse con un Underscore o con las dos palabras juntas.
> Ej: 'nombreEjemplo' o 'nombre_ejemplo'
- La indentación es opcional pero muy útil para dar una claridad jerárquica a las instrucciones.

Por último, para que el código sea fácil de leer, las consultas deben ser divididas en varias líneas si son muy largas, aunque la sintaxis de SQL la permita en una sola.