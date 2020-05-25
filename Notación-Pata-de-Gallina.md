Es otro tipo de notación utilizado en un modelo Entidad Relación. Se caracteriza por ser más parecido a los diagramas de clase de UML, por lo que es más fácil de comprender para aquellos que ya estén acostumbrados a este. Se puede utilizar Datamodeler de Oracle para generar Modelos de Datos 

# Entidades
Se representan por un cuadrado, dividido en dos partes. En la parte superior, aparece el nombre de la Entidad, centrada. A diferencia de la notación de Chen, visualmente, una entidad débil se representa de igual manera que una entidad fuerte. La diferencia radica ya en los contenidos que esta tenga.

![MPG - Entidades](https://i.imgur.com/e7A9UvT.png)

# Atributos
Se representan cómo filas con el nombre del atributo en la parte inferior de la entidad a la que pertenecen.    Es importante recalcar que, cómo las entidades débiles no se difieren visualmente de las fuertes, es en el contenido de sus atributos donde se encuentra su verdadera diferencia: las entidades débiles no tienen atributo clave, mientras que las fuertes sí lo tienen.    
Notese que algunos atributos tienen algún tipo de carácter antes de su nombre. Este carácter indica algunas características del atributo. El **#** representa que el atributo es un atributo clave. Un * representa que el atributo es único para una instancia de esa entidad. Un *º* representa que el atributo debe de estar obligatoriamente presente en todas las instancias de esta entidad.

![NPG - Atributos](https://i.imgur.com/hFJTZeo.png)

# Relaciones
Es de aquí que viene el nombre de esta notación, y los cambios importantes respecto a la notación de Chen. Las relaciones en la notación Pata de Gallina (Crow's Foot Notation) se muestran cómo lineas que van desde una entidad a otra. Estas lineas representan las distintas características de una relación mediante el trazo y la manera en que terminen. Procederé a explicar las diferentes lineas que existen, y lo que estas representan:
* **Participación**
Las relaciones opcionales en la notación pata de gallina se representan o bien con una linea discontinua/punteada, o con un circulo. Ambas notaciones se colocan en el extremo de la relación que sea opcional.    Las siguientes notaciones se leen ambas cómo "un usuario puede tener un servidor"

![MPDG - Relacion 1 - 0 Dashed](https://i.imgur.com/ZW9tVIj.png)

![MPDG - Relacion 1 - 0 Circulo](https://i.imgur.com/eLEjcFW.png)

* **Relación 1-1**
Las relaciones que son de 1 a 1, se representan cómo una linea continua que conecta a ambas entidades.
La siguiente notación se lee cómo "un usuario tiene un servidor". Se modifica ligeramente el enunciado para este ejemplo: ahora el usuario está obligado a usar servidores privados.

![Modelo PDG - Relación 1 - 1](https://i.imgur.com/POHmNYv.png)

* **Relación 1 a Muchos/1 a N**
La parte "muchos" de la relación se representa con la llamada pata de gallina: tres lineas diagonales al extremo múltiple de la relación.    La siguiente notación se lee cómo "un usuario tiene muchos juegos"

![Modelo PDG - Relacion 1 - N](https://i.imgur.com/VooigYM.png)

Es importante recalcar que, a la hora de trabajar con Datamodeler, la aplicación siempre considera que las relaciones 1 a Muchos/1 a N son opcionales del lado del 1. Esta notación es funcionalmente equivalente, de todos modos.

* **Relación Muchos a Muchos/M a N**
La parte de "muchos" se representa con patas de gallinas. Esta es, entonces, una linea que termina en tres lineas diagonales a ambos lados de la relación.     Para ejemplificar este caso, se modifica ligeramente el enunciado para este ejemplo: ahora, varias desarrolladoras estuvieron encargadas de la implementación de Unity en más de un mismo juego. La siguiente notación se lee cómo "varias desarrolladoras implementaron Unity en muchos juegos".

![Modelo PDG - Relación N - N](https://i.imgur.com/bkGiMnI.png)

Nuevamente, es importante recalcar que para Datamodeler, cuando uno de los lados de la relación es múltiple, el otro debe ser opcional. En este caso, uno de los dos lados múltiples de la relación será escogido para ser el opcional, pero la notación sigue siendo funcionalmente equivalente.

* **Relación Recursiva**
Igual que en la notación de Chen, es una relación que va desde una entidad hasta esta misma. Sin embargo, al representarse mucho más planamente la relación, es algo más complejo reconocer el rol que cumple cada entidad en esta relación.    En este caso, la notación se lee cómo "un Usuario es amigo de muchos otros Usuarios".

![Modelo PDG - Relación Recursiva](https://i.imgur.com/DsZNAbK.png)

* **Relaciones N-Arias**
Al ser las relaciones en la notación pata de gallina mucho más simplificadas que las habidas en la notación de Chen, es realmente imposible definir una relación entre más de dos entidades. Sin embargo, una manera de modelar este tipo de relación puede ser con una entidad auxiliar adicional, que hará los roles de relación de manera similar a cómo lo hacía en la notación de Chen. El nombre de esta entidad será entonces el nombre de la relación que cumple.    
En este caso, la notación se lee cómo "un usuario puede crear un servidor para un juego".

![Modelo PDG - Relaciones N-Arias](https://i.imgur.com/ms9VQ0P.png)

# Resultado Final ejemplo Unity Games
Este es el resultado de realizar el proceso para la creación de un Modelo Conceptual con notación de pata de gallina:

![Modelo PDG - Ejemplo Unity](https://i.imgur.com/BLxtOh7.png)

# Diferencias con Chen
Quizá la diferencia más notable es la forma en que se representan las relaciones del modelo. Se encuentra que la notación de Chen es mucho más flexible a la hora de representar relaciones, pues permite mayor control y especificación sobre roles, cardinalidades, participaciones; además de permitir relaciones complejas, cómo las N-arias.     
Sin embargo, se encuentra también que la notación pata de gallina es también más especifica y estricta con la información de las entidades, añadiendo reglas para atributos, cómo la de obligación de existencia y la de unicidad. Aparte, por la forma en que estos son añadidos y acomodados dentro de una entidad, es más fácil y organizado para la vista el utilizar notación pata de gallina.