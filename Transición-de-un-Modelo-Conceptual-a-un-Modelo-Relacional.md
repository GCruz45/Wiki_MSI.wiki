En el proceso de transformación de un modelo conceptual a un modelo relacional, es necesario definir diversos aspectos de los datos que se van a manejar en el sistema de información. Estos aspectos son conocidos cómo estándares de nombrado, y comprenden una nueva definición de los atributos, entidades y relaciones que se venían manejando en el modelo conceptual.

Lo primero que se debe notar es que en el modelo relacional, las entidades pasan a verse cómo tablas. Similar a cómo se explicaba al inicio de esta Wiki, las columnas de una tabla representan los atributos que esta entidad tiene. Así, la entidad juego pasaría a verse de esta manera:
![Modelo Relacional - Entidad](https://i.imgur.com/9WmviGG.png)

Cómo se puede observar, es a partir de aquí que se empieza a pensar la forma que tienen los datos introducidos en nuestro sistema de información. Es por esto que existen los estándares de nombrado, y aquí se procede a nombrar los principales de estos:

## Dominios
Si se piensa detenidamente, no tiene sentido que en un campo cómo _nombre_ dentro de la entidad _Juego_ se introduzca una fecha; o que en el campo de _nombre_ de la entidad _usuario_ alguien decida usar su correo electrónico. Es precisamente para evitar esto que son necesarios los dominios: un conjunto de reglas aplicables a los atributos que definen cómo se comportan estos.
Los dominios se definen, según SQL, de la siguiente manera:
* BOOLEAN    Un valor de verdad. Puede ser falso o verdadero.
* CHAR(n)    Una cadena de texto que tiene exactamente n caracteres.
* VARCHAR(n)   Similar a CHAR, es una cadena de texto que puede tener hasta n caracteres. Su nombre viene de Variable Character, o carácter variable.
* NUMERIC(p,s), DECIMAL(p,s)    Son valores numéricos que pueden ser definidos con exactitud en un nivel de precisión de p, con una cantidad s de decimales.
* INTEGER    Es un valor numérico entero.
* FLOAT(p,s)    Son números que no pueden ser definidos con exactitud. Usualmente utilizados para bases de datos científicas, en la que los datos son reunidos con incertidumbre en ellos.
* DATE    Son valores de fecha, y representan un momento dado en el tiempo.

## Restricciones a los datos
En algunos casos, es necesario que se realicen restricciones a los datos almacenados. Esto es para que se cumpla una serie de reglas que el sistema de información encuentre necesarias.
A continuación se definen algunas restricciones comunes en SQL:
* CHECK( _attribute_ (IN _domain_))    Verifica que la entrada en este atributo se encuentre siempre en el conjunto de valores que se desee. Por dar un ejemplo, en una tabla cómo Usuario, si se desea guardar la información del sexo del mismo, se puede ver `CHECK (sex IN ('M','F'))`, la restricción CHECK también puede utilizarse en muchos otros casos, cómo verificar si una fecha es menor a la actual, entre otros.
* NOT NULL    Determina que, a la hora de ingresar una entrada a esta tabla, este atributo debe existir. Usualmente se utiliza para definir atributos en los que es obligatorio tener información registrada par que el sistema de información pueda trabajar sin fallas.
* UNIQUE    Determina que el valor de un cierto atributo sea único para cada entidad de las existentes en esta tabla. Si se intenta ingresar una entrada que tenga un valor igual en este atributo a alguno ya en la tabla, se produce un error y no se completa el registro.

## Tablas y Relaciones
Ya se mencionó anteriormente que las entidades en el Modelo Relacional pasan a entenderse cómo tablas. Queda añadir, entonces, que cuando se forma una relación entre dos entidades, se traduce a que estas dos tablas se combinan. A continuación, un ejemplo de este caso:

![MR - Relacion](https://i.imgur.com/AyKXhQq.png)

En este caso, las entidades Juego y Desarrolladora se relaciona, y cada uno de los juegos es representado cómo una fila de la tabla combinada. Notese que Epic Games aparece dos veces, esto es porque dicha desarrolladora ha llevado a cabo más de un juego a lo largo de su historia.

## Llaves Primarias y Foraneas

Las llaves primarias siguen siendo funcionalmente iguales. Se puede definir una llave Primaria en SQL con el comando `PRIMARY KEY (atributo)`, y el campo `atributo` será utilizado cómo llave primaria de esta tabla.
Para ello, se debe definir antes que el atributo sea NOT NULL y UNIQUE, pues son condiciones necesarias para que este pueda ser considerado cómo una llave primaria.

Las llaves foraneas, por otro lado, definen la forma en que se relacionan unas entidades con otras. Son atributos de alguna tabla con la que esta tabla se encuentre relacionada. En SQL Se definen mediante `FOREIGN KEY (atributo) REFERENCES (tabla)`, dónde `atributo` es la llave a tratarse cómo foranea, y `tabla` es la tabla a la que hace referencia esta llave.
