---
{"dg-publish":true,"permalink":"/uaslp/2026-b/59-bases-de-datos/proyecto/diagramas/","dgHomeLink":true,"dgShowBacklinks":true,"dgShowLocalGraph":true,"dgShowGraphDepthControl":true,"dgShowInlineTitle":true,"dgShowFileTree":true,"dgEnableSearch":true,"dgShowToc":true,"dgLinkPreview":true,"dgShowTags":true,"dg-note-properties":{}}
---


```mermaid
erDiagram
    PERSONAL ||--o| RESPONSABLE : "es"
    PERSONAL ||--o| COLABORADOR : "es"
    PERSONAL ||--o| BECARIO : "es"
    PERSONAL ||--o{ ASISTENCIA : "atiende"
    PERSONAL ||--o{ PRESTAMO : "realiza"
    USUARIO ||--o{ ASISTENCIA : "registra"
    USUARIO ||--o{ PRESTAMO : "solicita"
    USUARIO ||--o{ SANCION : "recibe"
    MATERIA ||--o{ ASISTENCIA : "corresponde_a"
    ASISTENCIA ||--o{ PRESTAMO : "genera"
    EQUIPO ||--o{ PRESTAMO : "incluye"
    UBICACION ||--o{ EQUIPO : "ubica"

    PERSONAL {
        string RPE PK
        string nombre
        string calle
        string num_exterior
        string num_interior
        string colonia
        string codigo_postal
        string telefono
        string correo
    }
    RESPONSABLE {
        string RPE PK, FK
        string grado_academico
        date fecha_ingreso
        string tipo_contratacion
    }
    COLABORADOR {
        string RPE PK, FK
        int horas_colaboracion_semana
        string descripcion_actividades
    }
    BECARIO {
        string RPE PK, FK
        date fecha_nacimiento
        string generacion
        int horas_semana
    }
    UBICACION {
        string ubicacion_id PK
        string nombre
    }
    EQUIPO {
        string num_inventario PK
        string nombre
        string descripcion
        string modelo
        string marca
        string num_serie
        string ubicacion_id FK
    }
    USUARIO {
        string clave_usuario PK
        string nombre
        string carrera
        string generacion
    }
    MATERIA {
        string clave_materia PK
        string nombre
        string nivel
    }
    ASISTENCIA {
        string asistencia_id PK
        date fecha
        time hora_entrada
        time hora_salida
        string clave_usuario FK
        string clave_materia FK
        string RPE FK
    }
    PRESTAMO {
        string prestamo_id PK
        string asistencia_id FK
        string num_inventario FK
        string RPE FK
        string clave_usuario FK
    }
    SANCION {
        string sancion_id PK
        string descripcion
        date fecha_sancion
        date fecha_liquidacion
        string clave_usuario FK
    }
```




``` mermaid
erDiagram
    PERSONAL ||--o| RESPONSABLE : "es"
    PERSONAL ||--o| COLABORADOR : "es"
    PERSONAL ||--o| BECARIO : "es"
    PERSONAL ||--o{ ASISTENCIA : "atiende"
    PERSONAL ||--o{ PRESTAMO : "realiza"
    USUARIO ||--o{ ASISTENCIA : "registra"
    USUARIO ||--o{ PRESTAMO : "solicita"
    USUARIO ||--o{ SANCION : "recibe"
    MATERIA ||--o{ ASISTENCIA : "corresponde_a"
    ASISTENCIA ||--o{ PRESTAMO : "genera"
    EQUIPO ||--o{ PRESTAMO : "incluye"
    UBICACION ||--o{ EQUIPO : "ubica"

    PERSONAL {
        string RPE PK
        string nombre
        string domicilio "compuesto: calle, num_exterior, num_interior, colonia, codigo_postal"
        string telefono
        string correo
    }
    RESPONSABLE {
        string grado_academico
        date fecha_ingreso
        string tipo_contratacion
        int antiguedad "derivado de fecha_ingreso"
    }
    COLABORADOR {
        int horas_colaboracion_semana
        string descripcion_actividades
    }
    BECARIO {
        date fecha_nacimiento
        string generacion
        int horas_semana
    }
    UBICACION {
        string ubicacion_id PK
        string nombre
    }
    EQUIPO {
        string num_inventario PK
        string nombre
        string descripcion
        string modelo
        string marca
        string num_serie
    }
    USUARIO {
        string clave_usuario PK
        string nombre
        string carrera
        string generacion
    }
    MATERIA {
        string clave_materia PK
        string nombre
        string nivel
    }
    ASISTENCIA {
        string asistencia_id PK
        date fecha
        time hora_entrada
        time hora_salida
    }
    PRESTAMO {
        string prestamo_id PK
    }
    SANCION {
        string sancion_id PK
        string descripcion
        date fecha_sancion
        date fecha_liquidacion
    }
```
