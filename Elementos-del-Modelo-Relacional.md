La unidad mas importante del modelo relacional son las relaciones, que pueden entenderse como un conjunto de tuplas que representan informacion. Los demas conceptos relacionados se expresan a continuacion:
# Propiedades básicas
	Relacion: Es una tabla con columnas y filas.
	Atributo: Es el nombre de una columna en una relacion.
	Dominio: Es el conjunto de valores permitidos en un atributo.
	Tupla: Es una fila en una relacion.
	Grado: Es el numero de atributos que tiene una relacion.
	Cardinalidad: Es el numero de tuplas que contiene una relacion.
	Base de datos relacional: Es un conjunto de relaciones normalizadas y con nombres diferentes

	Propiedades de una relacion:
		Toda relacion tiene un nombre unico.
		Toca celda de informacion contiene valores atomicos (condicion para la 1ra forma normal).
		Los atributos de una relacion tienen nombres unicos.
		Los valores de un atributo pertenecen a un mismo dominio.
		No contiene tuplas repetidas
		El orden de las tuplas y/o de las columnas no es importante.

	Llaves relacionales:
		Son un atributo (o conjunto de estos) que identifica de forma unica cualquier tupla de una relacion. Hay de varios tipos:
			Super Key: Conjunto de atributos que son llaves relacionales.
			Candidate Key: Es toda Super Key para la cual ningun subconjunto de esta es en sí una Super Key.
			Primary Key: Es la Candidate Key electa para identificar las tuplas de una relacion.
			Foreign Key: Es el atributo o conjunto de atributos en la relacion que son un Candidate Key de otra relacion.

	Database Schemas:
		Son formas de representar una base de datos en un lenguaje formal por medio de un conjunto de sentencias llamadas Restricciones de Integridad. Estas aseguran que las diferentes partes del Schema sean compatibles entre si.