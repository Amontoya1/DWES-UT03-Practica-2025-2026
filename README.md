# DWES-UT03-Practica-2025-2026

Proyecto Django de gestión de tareas, desarrollado como práctica de la asignatura DWES. Permite crear, visualizar y gestionar tareas con fechas de recordatorio.

---


## Tabla de Contenido
- [Estructura del proyecto](#estructura-del-proyecto)
- [Modelo De Tarea](#modelo_tarea)
- [Objetivos](#objetivos)

---

<a id="estructura-del-proyecto"></a>
## 🗂 Estructura del proyecto

```plaintext
tareas_dwes/
├── manage.py
├── tareas_dwes/
│ ├── init.py
│ ├── settings.py
│ ├── urls.py
│ └── wsgi.py
├── tareas/
│ ├── migrations/
│ ├── templates/
│ │ └── tareas/
│ │ └── detalle_tarea.html
│ ├── admin.py
│ ├── apps.py
│ ├── models.py
│ ├── views.py
│ └── urls.py
└── .gitignore
```

---

<a id="modelo_tarea"></a>
## Modelo de Tarea

| Campo              | Tipo          | Descripción                            |
| ------------------ | ------------- | -------------------------------------- |
| id                 | UUIDField     | Identificador único (primary key)      |
| titulo             | CharField     | Nombre o título de la tarea            |
| descripcion        | TextField     | Descripción detallada                  |
| completada         | BooleanField  | Estado de la tarea (por defecto False) |
| fecha_creacion     | DateTimeField | Fecha de creación (auto_now_add=True)  |
| fecha_recordatorio | DateTimeField | Fecha del recordatorio                 |


---

<a id="objetivos"></a>
## Objetivos
- Comprender la arquitectura **Modelo–Vista–Controlador (MVC)** aplicada a Django **(Modelo–Vista–Template)**
- Realizar **commits claros, organizados y separados**  
- Aprender a crear, estructurar y ejecutar un proyecto Django desde cero.
- Diseñar una aplicación web funcional que permita crear, listar, editar y eliminar tareas.
- Utilizar patrones de diseño y buenas prácticas de organización del código
- Descartar archivos innecesarios mediante `.gitignore`  
- Practicar habilidades del módulo **Desarrollo Web Entorno Servidor — FP DAW Campus Virtual**



