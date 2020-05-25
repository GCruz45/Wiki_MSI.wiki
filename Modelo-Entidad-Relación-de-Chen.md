En 1976 Peter Chen propuso un lenguaje de modelado de datos con su propia sintaxis. A continuación se explican diversas características de esta sintaxis:
# Atributo
Son la unidad básica del Modelo Entidad Relación (MER). Representan una característica relevante dentro del contexto de la que se desee almacenar información. En el MER de Chen, se representan cómo un óvalo, con el nombre del atributo dentro de este.
![Modelo ER - Atributos](https://i.imgur.com/xezpqEn.png)

# Entidad
Las entidades en el MER son aquellas unidades de las que nos interese almacenar datos en nuestro sistema de información. Tienen atributos asociados a estas, y siempre tienen un atributo especial, conocido cómo el atributo clave. Este atributo se diferencia de los demás por tener su nombre subrayado.    En la notación de Chen, se representan como un rectángulo, con el nombre de la entidad dentro de este.
![Modelo ER - Entidades](https://i.imgur.com/5iG3sTl.png)

# Relaciones
Son la forma en que se asocian dos entidades. Existen de diversos tipos: binaria, trinaria y recursiva. Dentro de la notación de Chen, se representan cómo un rombo con el nombre de la relación en el centro, y también pueden tener atributos, de ser necesario. La cardinalidad y participación de las entidades en una relación se representa cómo un carácter al final de la linea que las une: un 1 cuando es obligatorio para la entidad participar en esta relación, o una N cuando o bien no es necesaria la participación de la entidad, o cuando se trata de una relación con cardinalidad diferente de 1.
![Modelo ER - Relaciones](https://i.imgur.com/zQDkKMz.png)

# Entidades Débiles
En algunos casos, no tiene sentido que una entidad exista a menos que esta haga parte de una relación. A este tipo de entidades se les conoce cómo entidades débiles, y no es necesario almacenar información de estas por fuera de una relación en la que participen. Estas entidades no tienen un atributo clave, y se representan en la notación de Chen cómo un rectángulo de doble borde.
![Modelo ER - Entidades Débiles](https://i.imgur.com/CQafcGK.png)

# Modelo Final
En la notación de Chen, este es el modelo Entidad-Relación que representa el ejemplo de Unity Games:

![Modelo ER - Ejemplo Unity](https://i.imgur.com/kYnNfhV.png)