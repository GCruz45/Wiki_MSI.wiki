Tomemos el ejemplo de la sección que explica comó crear un modelo conceptual con la notación de Chen

> ![Modelo ER - Ejemplo Unity](https://i.imgur.com/kYnNfhV.png)
---

# Pasar entidades a tablas
Para pasar dicho modelo a tablas, es necesario tomar toda entidad y relación del modelo conceptual y crear una tabla para cada una. En el caso de las entidades, se pueden crear junto a sus propiedades (que ahora pasan a ser representadas por columnas) en una misma sentencia. He aquí el ejemplo para la clase Videojuego

`CREATE TABLE Videojuego (id_videojuego CHAR(6) UNIQUE NOT NULL, nombre VARCHAR(30), plataforma VARCHAR(10))`

`ALTER TABLE Videojuego ADD CONSTRAINT videojuego_pk PRIMARY KEY ( id_videojuego );`
> Note que la llave primaria, id_videojuego, lleva las restricciones UNIQUE y NOT NULL. Su tipo CHAR lleva un 6 en paréntesis que indica la cantidad fija de caracteres que lleva.

Esto crea la tabla Videojuego y agrega las restricciones de integridad para su llave primaria, pero la tabla sigue vacía. Para agregar una tupla, referirse al capítulo sobre la sintaxis de SQL y utilice la instrucción INSERT INTO.

# Pasar relaciones a tablas
Ahora, para crear una tabla para las relaciones del modelo conceptual, creemos la que corresponde a la relación 'implementó-unity-en' que existe entre las entidades Videojuego y Desarrolladora

`CREATE TABLE implementoUnity (id_videojuego CHAR(6) UNIQUE NOT NULL, id_desarrolladora CHAR(6) UNIQUE NOT NULL, duracionContrato VARCHAR(10))`

`ALTER TABLE implementoUnity ADD CONSTRAINT implementoUnity_pk PRIMARY KEY ( id_videojuego, id_desarrolladora );`

> Note que las restricciones que se agregan sobre los id's involucran a las llaves primarias de las entidades involucradas al ser una relación y no tener identificador único propio.

Por último, se referencian las llaves foráneas a sus respectivas tablas

`ALTER TABLE implementoUnity ADD CONSTRAINT implementoUnity_Videojuego_fk FOREIGN KEY ( videojuego_id )
        REFERENCES Videojuego ( id_videojuego);`

`ALTER TABLE implementoUnity ADD CONSTRAINT implementoUnity_Desarrolladora_fk FOREIGN KEY ( desarrolladora_id )
        REFERENCES Desarrolladora ( id_desarrolladora );`

> Note que este paso se hace una vez por cada llave foránea presente en la tabla.

De nuevo, dicha tabla está vacía. Para agregar una tupla, se repite el procedimiento para la tabla Videojuego.

Y así para toda entidad y relación del modelo conceptual. 

# Agregar comentarios al código
Una vez se han creado todas las tablas y agregados los registros deseados, se pueden agregar comentarios a las columnas de cualquier tabla para agregar legibilidad y, por lo tanto, mantenibilidad al código. Se utiliza el siguiente formato

`COMMENT ON COLUMN Videojuego.plataforma IS 'Consola en la que se juega el videojuego';`