Son restricciones que se colocan sobre cada relación de una base de datos sobre sus datos y sobre cómo operan, con el fin de proteger la base de datos frente a inconsistencias en la información.
Se expresan mediante sentencias de código y establecen reglas que los valores de cierta propiedad deben cumplir. Son necesarias, por ejemplo, para declarar una propiedad como llave primaria o foránea de una relación.
# Tipos de restricciones
- Datos Requeridos: Indica que una celda no puede contener el valor Null.
> Ej: `position VARCHAR(10) NOT NULL;`
- Restricciones de Dominio: Revisa que los valores de una propiedad son los esperados. En otras palabras, que pertenecen a cierto dominio. Puede ser puesta sobre una columna o sobre una relación.
> Ej: `CHECK (condition);` Para toda la relación

> `retired CHECK (retired IN('M', 'F'));` Para una columna en particular
- Integridad de Entidad: Asigna una propiedad de la relación como llave primaria por medio de la sentencia PRIMARY KEY, la cual asegura que el atributo sea no nulo y único.
> Ej: `PRIMARY KEY (contractNumber);`
- Integridad de Referencia: Asegura que los valores en las llaves foráneas correspondan, en efecto, a una fila válida en la relación reverenciada. Asigna el atributo en cuestión como llave foránea.
> Ej: `FOREIGN KEY (evaluationNo) REFERENCES (thirdBranch);`
- Restricciones Generales: Son restricciones genéricas que se crean según la necesidad particular de quien maneja la base de datos. Revisa que una condición especificada se esté cumpliendo. Permite la creación de dichas condiciones.
> Ej: `CREATE ASSERTION highWordsPerMinute;`

> `CHECK (EXISTS` 

> `(SELECT participantNo` 

> `FROM Participants` 

> `GROUP BY participantNo` 

> `HAVING COUNT(*) > 80));`