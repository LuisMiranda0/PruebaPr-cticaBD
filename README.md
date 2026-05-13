PARTE 4 — ANÁLISIS PROFESIONAL
1. Atomicidad
La atomicidad es una propiedad de las transacciones que garantiza que una operación se ejecute completamente o no se ejecute.
Si ocurre un error durante una transacción, Oracle revierte todos los cambios utilizando ROLLBACK.

Ejemplo:
Si se registra una consulta médica y falla la receta, toda la transacción se cancela.

2. DELETE sin WHERE
Un DELETE sin cláusula WHERE elimina todos los registros de una tabla.
Ejemplo:
DELETE FROM PACIENTE;
Esto eliminaría todos los pacientes.
Además, debido al ON DELETE CASCADE también se eliminarían consultas y recetas relacionadas.
Por eso siempre debe utilizarse WHERE.


3. ON DELETE CASCADE
ON DELETE CASCADE permite eliminar automáticamente registros hijos cuando se elimina un registro padre.

Ejemplo:
Si se elimina un paciente:
se eliminan sus consultas
se eliminan sus recetas

Ventajas:
mantiene integridad referencial
evita registros huérfanos
automatiza eliminaciones relacionadas

EXPLICACIÓN DE ENTIDADES
PACIENTE
Almacena información personal de los pacientes registrados.

MEDICO
Contiene información de los médicos del hospital.

ESPECIALIDAD
Guarda las especialidades médicas disponibles.

CONSULTA
Registra las atenciones médicas realizadas.

RECETA
Almacena medicamentos e indicaciones médicas.

EXPLICACIÓN DE RELACIONES
TIENE CONSULTA
Relación entre PACIENTE y CONSULTA.

ATIENDE
Relación entre MEDICO y CONSULTA.

GENERA
Relación entre CONSULTA y RECETA.

PERTENECE A
Relación entre MEDICO y ESPECIALIDAD.
