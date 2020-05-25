Tomemos el ejemplo de la sección que explica comó crear un modelo conceptual con la notación de Chen





![Modelo ER - Ejemplo Unity](https://i.imgur.com/kYnNfhV.png)
---



Para pasar dicho modelo a tablas, es necesario tomar toda entidad y relación del modelo conceptual y crear una tabla para cada una. En el caso de las entidades, se pueden crear junto a sus propiedades (que ahora pasan a ser representadas por columnas) en una misma sentencia. He aquí el ejemplo para la clase Videojuego

`CREATE TABLE Videojuego (id_videojuego CHAR(6) UNIQUE NOT NULL, nombre VARCHAR(30), plataforma VARCHAR(10))`

`ALTER TABLE Videojuego ADD CONSTRAINT videojuego_pk PRIMARY KEY ( id_videojuego );`
> Note que la llave primaria, id_videojuego, lleva las restricciones UNIQUE y NOT NULL. Su tipo CHAR lleva un 6 en paréntesis que indica la cantidad fija de caracteres que lleva.
 Esto crea la tabla Videojuego y agrega las restricciones de integridad para su llave primaria, pero la tabla sigue vacía. Para agregar una tupla, referirse al capítulo sobre la sintaxis de SQL y utilice la instrucción INSERT INTO.
Ahora, para crear una tabla para las relaciones del modelo conceptual, creemos la que corresponde a la relación 'implementó-unity-en' que existe entre las entidades Videojuego y Desarrolladora

``