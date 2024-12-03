```js
// Q1. Listar las materias que un alumno ha cursado
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Estudiantes" },
    { $match: { "Estudiantes.ID_curp": "CURP123456789" } },
    { $project: { "Estudiantes.Expediente académico.materia": 1, _id:0 } },
    { $limit: 1}
]);

// Q2. Listar los alumnos que están cursando una materia específica de un grupo específico
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $match: { "ID_grupo": "G1" } },
    { $unwind: "$Estudiantes" },
    { $match: { "Materia.ID": "MATH101" } },
    { $project: { "Estudiantes.Nombre": 1, _id:0 } }
]);

// Q3. Listar las calificaciones de un alumno en todas sus materias cursadas
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Estudiantes" },
    { $match: { "Estudiantes.ID_curp": "CURP123456789" } },
    { $project: { "Estudiantes.Expediente académico": 1, _id:0 } },
    { $limit: 1}
]);

// Q4. Listar los docentes que imparten una materia específica
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Docente" },
    { $match: { "Materia.ID": "MATH101" } },
    { $project: { "Docente.Nombre": 1, _id:0 } }
]);

// Q5. Listar los alumnos que han obtenido una calificación superior a 90 en una materia específica
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Estudiantes" },
    { $match: { "Materia.ID": "MATH101" } },
    { $unwind: "$Estudiantes.Expediente académico" },
    { $match: { "Estudiantes.Expediente académico.calificacion": { $gt: 90 } } },
    { $project: { "Estudiantes.Nombre": 1, _id:0 } }
]);

// Q6. Listar los grupos que correspondan a una materia específica
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $match: { "Materia.ID": "MATH101" } },
    { $project: { "ID_grupo": 1, _id:0 } }
]);

// Q7. Listar las materias que cursa un alumno en específico (horario)
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Estudiantes" },
    { $match: { "Estudiantes.ID_curp": "CURP123456789" } },
    { $project: { "Materia.Nombre": 1, "Horario": 1, _id:0 } }
]);

// Q8. Listar las materias que faltan por cursar a un alumno en específico
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Estudiantes" },
    { $match: { "Estudiantes.ID_curp": "CURP123456789" } },
    { $project: { "Estudiantes.Expediente académico.materia": 1, "Materia.Plan de estudios": 1, _id:0 } },
    {
        $project: {
            "Faltan por cursar": {
                $setDifference: ["$Materia.Plan de estudios", "$Estudiantes.Expediente académico.materia"]
            }
        }
    },
    { $limit: 1 }
]);

// Q9. Listar las materias que imparte un docente en específico, junto con los alumnos que cursan cada una de las materias
use('AvanceAcademicoTecNM');
db.grupos.aggregate([
    { $unwind: "$Docente" },
    { $match: { "Docente.Nombre": "Marta García" } },
    { $unwind: "$Materia" },
    { $unwind: "$Estudiantes" },
    {
        $group: {
            _id: "$Materia.Nombre",
            Alumnos: { $push: "$Estudiantes.Nombre" }
        }
    }
]);
```