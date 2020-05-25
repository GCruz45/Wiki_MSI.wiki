La unidad más importante del modelo relacional son las relaciones. Estas pueden entenderse como un conjunto de tuplas que representan información. Los demás conceptos relacionados se expresan a continuación:
# Elementos base
- **Relación:** Es una tabla con columnas y filas.
- **Atributo:** Es el nombre de una columna en una relación.
- **Dominio:** Es el conjunto de valores permitidos en un atributo.
- **Tupla:** Es una fila en una relación.
- **Grado:** Es el número de atributos que tiene una relación.
- **Cardinalidad:** Es el número de tuplas que contiene una relación.
- **Base de datos relacional:** Es un conjunto de relaciones normalizadas y con nombres diferentes.

# Propiedades de una relación
1. Toda relación tiene un nombre único.
2. Toca celda de información contiene valores atómicos (condición para la 1ra forma normal).
3. Los atributos de una relación tienen nombres únicos.
4. Los valores de un atributo pertenecen a un mismo dominio.
5. No contiene tuplas repetidas.
6. El orden de las tuplas y/o de las columnas no es importante.

# Llaves relacionales
Son un atributo (o conjunto de estos) que identifica de forma única cualquier tupla de una relación. Hay de varios tipos:
- **Super Key:** Conjunto de atributos que son llaves relacionales.
- **Candidate Key:** Es toda Super Key para la cual ningún subconjunto de esta es en sí una Super Key.
- **Primary Key:** Es la Candidate Key electa para identificar las tuplas de una relación.
- **Foreign Key:** Es el atributo o conjunto de atributos en la relación que son un Candidate Key de otra relación.

# Database Schemas 
Son formas de representar una base de datos en un lenguaje formal por medio de un conjunto de sentencias llamadas Restricciones de Integridad. Estas aseguran que las diferentes partes del Schema sean compatibles entre sí.