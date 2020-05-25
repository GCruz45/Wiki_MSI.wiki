Son restricciones que se colocan sobre cada relacion de una base de datos sobre sus datos y sobre como operan, con el fin de proteger la base de datos frente a inconsistencias en la informacion.
Se expresan mediante sentencias de codigo y establecen reglas que los valores de cierta propiedad deben cumplir. Son necesarias, por ejemplo, para declarar una propiedad como llave primaria o foranea de una relacion.
Existen de cinco tipos:
	Datos Requeridos: Indica que una celda no puede contener el valor Null.
		Ej: position VARCHAR(10) NOT NULL
	Restricciones de Dominio: Revisa que los valores de una propiedad son los esperados. En otras palabras, que pertenecen a cierto dominio. Puede ser puesta sobre una columna o sobre una relacion.
		Ej: CHECK (condition) [Para toda la relacion]
		retired CHECK (retired IN('M', 'F')) [Para una columna en particular]
	Integridad de Entidad: Asigna una propiedad de la relacion como llave primaria por medio de la sentencia PRIMARY KEY, la cual asegura que el atributo sea no nulo y unico.
		Ej: PRIMARY KEY (contractNumber)
	Integridad de Referencia: Asegura que los valores en las llaves foraneas correspondan, en efecto, a una fila valida en la relacion referenciada. Asigna el atributo en cuestion como llave foranea.
		Ej: FOREIGN KEY (evaluationNo) REFERENCES (thirdBranch)
	Restricciones Generales: Son restricciones genericas que se crean segun la necesidad particular de quien maneja la base de datos. Revisa que una condicion especificada se este cumpliendo. Permite la creacion de dichas condiciones.
		Ej: CREATE ASSERTION highWordsPerMinute
			CHECK (EXISTS (SELECT participantNo FROM Participants GROUP BY participantNo HAVING COUNT(*) > 80))
