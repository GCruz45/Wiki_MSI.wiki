En esta página, se listará el proceso general por el que se pasa a la hora de construir un modelo conceptual. Más adelante, se realizará este proceso en dos notaciones de modelado conceptuales: la de Chen y la de Pata de Gallina.
Para hacer más claro y fácil de ilustrar este proceso, se hará más precisión en el ejemplo ya dado sobre el servicio de juegos en línea:

# Unity Games
Unity Games es una plataforma emergente que busca entrar en el servicio de juegos en línea, apoyando la idea del juego libre y abierto entre las distintas plataformas. Para ello, Unity busca crear una nueva alternativa a los servicios ya existentes, en la que los usuarios se puedan conectar y jugar en linea con sus amigos, sin que haya ningún problema.
Para entrar a jugar con Unity, lo primero que cada usuario debe hacer es registrarse. Para ello, se le pide información básica, cómo su nombre, edad, correo electrónico y plataforma desde la que entra a registrarse.    
Además de ello, cada que un usuario adquiera un nuevo juego, debe registrar al sistema que lo hizo. Para esto, es necesario dar el nombre del juego y la plataforma en la que se adquirió. El sistema, entonces, guardará el juego en su base de datos con un identificador único del juego.    
Por otro lado, cómo Unity busca que sea fácil conectarse y jugar en línea con amigos, cada usuario puede agregar a cualquier otro cómo amigo en la plataforma. Cuando esto ocurra, se registrará la fecha en que se hizo, para que se pueda celebrar un aniversario de amistad entre los usuarios.    
Además, cómo Unity es una plataforma emergente, busca premiar a las compañías desarrolladoras de videojuegos con un incentivo monetario para que estas implementen la opción de jugar en sus servidores. Para lograr esto, las desarrolladoras deben realizar una asociación con Unity, especificando qué juegos hacen parte de esta asociación, y por cuanto tiempo se mantiene el contrato. Unity, además, guardará el identificador unico de mercado de la desarrolladora y el número télefonico de contacto, en caso de ser necesario contactar con esta.     
Finalmente, cómo el objetivo de Unity es que todos puedan jugar con todos, sin importar la plataforma en que lo hagan, se da la posibilidad de que el usuario se conecté a los servidores privados propios de Unity, en los que se puede conectar cualquiera sin importar desde dónde esté jugando. Cada que un jugador decida crear un nuevo servidor privado, puede asignar un límite de jugadores y debe asignar una contraseña al servidor, para que sólo sus amigos se puedan unir al mismo.

# Proceso de Construcción de un Modelo Conceptual
Con el anterior ejemplo ya dado, se puede pasar a explicar cómo se realiza un Modelo Conceptual. El proceso cómo tal se da en 5 pasos, los cuales son los siguientes:
* **1. Identificar los Entidades y Atributos:**    
Es importante mantener siempre en cuenta el contexto de el sistema de información que se está manejando, para evitar esfuerzo innecesario al buscar entidades o relaciones que no sean relevantes en nuestro contexto. Con esto dicho, el identificar entidades y atributos es básicamente buscar los sustantivos en el enunciado. Una vez los tengamos listados, se pasa por un filtro, preguntandonos _¿me interesa almacenar esta información?_, y si lo hace, _¿este sustantivo tiene caracteristicas y datos complejos que me interesa almacenar?_ o _¿este sustantivo es más bien una de esas características?_.    Con la primera pregunta filtramos lo que nos interesa almacenar de lo que no. Con la segunda, separamos e identificamos las posibles entidades importantes para nuestro modelo, y en la tercera, identificamos los atributos de estas entidades.    Estas son las entidades y atributos que encontramos del ejemplo anterior:
   * Unity (no es relevante)
   * Plataforma (Atributo)
   * Juego (Entidad)
   * Servicio (no es relevante)
   * Usuario (Entidad)
   * Amigo (no es relevante)
   * Nombre (Atributo)
   * Edad (Atributo)
   * Correo (Atributo)
   * Aniversario (no es relevante)
   * Desarrolladora (Entidad)
   * Identificador de Mercado (Atributo)
   * Número telefonico de contacto (Atributo)
   * Incentivo (no es relevante)
   * Tiempo de Contrato (Atributo)
   * Servidor (Entidad)
   * Limite (Atributo)
   * Contraseña (Atributo)

* **2. Identificar las Relaciones**    
Con los entidades identificadas en el paso anterior, se puede empezar a pensar cómo se asocian estas entre sí. Una aproximación simple a esto es encontrar los verbos que conectan los sustantivos que llamamos entidades. Sin embargo, esta aproximación no siempre es precisa, y es mejor realizar otro método. Para ello, se puede realizar una matriz, en la que la primera fila y columna estén llenas con las entidades identificadas, y cada celda interna sea una posible relación entre las entidades que representan esa fila y columna. Suena complejo, pero es más sencillo verlo en un ejemplo:

| Entidades      	| Usuario             	| Juego                  	| Desarrolladora           	| Servidor          	|
|----------------	|---------------------	|------------------------	|--------------------------	|-------------------	|
| Usuario        	| -                   	| tiene uno o más        	|                          	| juega en un       	|
| Juego          	| es de un            	| -                      	| fue desarrollado por una 	| está en uno o más 	|
| Desarrolladora 	|                     	| implementa a Unity en 	| -                        	|                   	|
| Servidor       	| conecta a uno o más 	| tiene a un             	|                          	| -                 	|

Así, cada una de las celdas representa una relación entre dos entidades. Estas se leen de derecha a izquierda, siendo el elemento en la fila el primero en la relación, y el elemento de la columna el segundo. Por ejemplo, entonces, una relación sería "Un usuario tiene uno o más juegos".    
Notese que el primer elemento de la relación es siempre en singular, mientras que el segundo puede no serlo. Esto es para ayudar a la hora de identificar cardinalidades y participaciones en los pasos posteriores.    

* **3. Identificar a quién pertenecen los atributos.**    
Ya conocidos cuales son nuestras entidades y la forma en que se relacionan, podemos pasar a definir cuales son los atributos de estas. Para ello, volviendo a la lista que obtuvimos del primer punto, procedemos a hacer otra tabla. En esta, cada columna corresponde a las entidades que encontramos, y en las filas de cada columna vamos a poner los atributos que identificamos de estas.    
Esta es la forma en que clasificamos Entidades y Atributos:

| Usuario            	| Juego               	| Desarrolladora      	| Servidor           	|
|--------------------	|---------------------	|---------------------	|--------------------	|
| Nombre             	| Nombre              	| Nombre              	| Limite de Usuarios 	|
| Edad               	| Plataforma          	| Identificador único 	|                    	|
| Correo Electronico 	| Identificador único 	| Número de contacto  	|                    	|
| Plataforma         	|                     	|                     	|                    	|

Sin embargo, es de notar que quedan dos atributos que no fueron asignados a ninguna entidad. ¿Qué ocurre con estos?

* **4. Identificar los atributos de relaciones.**    
En algunos casos, es necesario mantener información únicamente cuando exista una relación entre dos entidades. Este tipo de información se conoce cómo atributos de la relación a la que pertenece, y usualmente expresan información que no es necesariamente propia de alguna de las entidades participantes en esta, sino de la relación cómo tal.    
Ejemplo de esto es el atributo Tiempo de Contrato, que, si bien no es propio de la desarrolladora, es propio de la relación que tiene con juego. Así, se sabe por cuanto tiempo el contrato del incentivo monetario se mantiene entre Unity y la Desarrolladora.

* **5. Representación del Modelo Conceptual en un Lenguaje de Modelado**    
Con los elementos obtenidos en los pasos anteriores, debería ser posible ya pasar a representar el modelo conceptual en un lenguaje de modelado de datos, con su sintaxis y reglas propias.    
En las paginas siguientes se explicarán dos notaciones de Lenguajes de Modelado: El Modelo de Chen y el Modelo de Pata de Gallina (Crow's Foot).