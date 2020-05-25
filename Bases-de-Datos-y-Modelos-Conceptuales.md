# Bases de Datos
Cómo se dijo antes, una base de datos es un conjunto de datos almacenados por un sistema de información que son relevantes para un posterior uso de ellos. Se puede pensar en una base de datos cómo una tabla, en donde cada columna de la tabla representa un campo de información relevante, y cada fila de la tabla es una de las entradas almacenadas en la base.

## Diseño de una base de datos
Ahora bien, el diseño y desarrollo de una base de datos es un proceso cíclico de 4 pasos, que van desde la comprensión de sus requerimientos hasta  su implementación, monitoreo y manutención.
1. **Análisis de Requerimientos**    
Se parte de identificar los datos que se requieran en la base de datos. Esto se determina entrevistando a los diferentes usuarios de la base de datos, y eventualmente produciendo una especificación de requerimientos formal, incluyendo los datos requeridos a manejarse y la forma en que estos se relacionan.
1. **Diseño Lógico**    
Es en este paso que se empieza a realizar un módelo de los datos a trabajar. A partir de lenguajes de modelado de datos, cómo el Modelo Entidad-Relación (MER) o el Unified Modelling Language (UML), se crea una representación de los datos y las relaciones identificadas en el paso anterior.
1. **Diseño Físico**    
En este paso, se pasa a revisar los datos y el diseño lógico. Se determinan cuales datos se pueden particionar y de qué manera. Esto para optimizar la forma en que los procesos a llevarse a cabo dentro de la base de datos, lo cual se logra al revisar qué procesos son de mayor relevancia, evaluando costos en ciertas operaciones y analizando el rendimiento general de la Base de Datos.
1. **Implementación y Monitoreo**    
Finalmente, se reúne todo lo anterior y se traduce a un módelo propio para el manejador de bases de datos que se esté usando. Aquí, se definen primero el tipo de datos a usarse y cómo se relacionan a través de un Lenguaje de Definición de Datos (Data Definition Language - DDL); y se procede a manipularse mediante un Lenguaje de Manipulación de Datos (Data Manipulation Language - DML).
1. **Ciclo**    
Una vez se pone en operación la base de datos, es posible que se encuentren problemas de rendimiento durante un monitoreo. También, puede que las necesidades del cliente crezcan, o que sea necesario revisar algún concepto definido. Es entonces cuando se vuelve a la etapa de análisis, y se empieza nuevamente el ciclo de desarrollo de una base de datos.

# Modelos de Datos Conceptuales
En la sección anterior, en el segundo paso del ciclo de desarrollo de una base de datos (diseño lógico), se mencionaron los modelos conceptuales cómo una herramienta para realizar diseños lógicos. Aquí, procederé a ahondar algo más respecto a estos modelos.
Para empezar, hay que entender que los modelos conceptuales son modelos desarrollados para expresar los diversos datos de un sistema de información a través de conceptos propios de estos. Estos especifican las relaciones entre las entidades de mayor nivel dentro de una base de datos.
Usualmente poseen tres conceptos importantes: entidades, relaciones y atributos.
1. **Entidad**    
Es la base del modelo. Se entiende por entidad todo aquello de lo que nos interese guardar su información. Usualmente denotan una persona, lugar, evento o cosa con interés informativo. A una ocurrencia en particular de una entidad se le conoce cómo una instancia de dicha entidad.    A continuación, una representación de una entidad según el modelo entidad relación de Chen![Cuadrado con una entidad](https://i.imgur.com/xpPdSr0.png)
1. **Relación**    
Representan la forma en que dos o más entidades se asocian entre sí. Cómo tal, no hay una definición física o conceptual de las relaciones por fuera de la asociación entre dos o más entidades, y poseen diversas características dependiendo del tipo de asociación que definan.
Generalmente, una relación tiene tres características importantes: roles, participación y cardinalidad.
   1. **Rol**    
Dentro de una relación, las entidades que participan en esta pueden tener un rol específico.
   1. **Participación**    
No todas las relaciones definen asociaciones obligatorias. La participación es la característica que determina si una entidad está obligada a pertenecer a esta relación o no.
   1. **Cardinalidad**    
Esta característica define a cuantas instancias de una misma entidad aplica esta relación. Usualmente define si la relación aplica a una única instancia, o a múltiples instancias.
1. **Atributos**
Representan cada uno de los campos de información relevantes a las entidades. Representan, cómo tal, la información que compone a una entidad. En algunos modelos, también, se manejan atributos en las relaciones, pues es importante almacenar información de estas relaciones sin que haya necesidad de almacenarla en las entidades que participan en esta.    
En este ejemplo, se muestra la notación del modelo entidad relación de Chen para atributos. Aquí, las burbujas que conectan con la entidad videojuego son las que representan los atributos de esta entidad.



    ![modelo ER - Atributos](https://i.imgur.com/sUBgzgn.png)