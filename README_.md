# Sistema Académico — Gestión de Estudiantes y Profesores

Proyecto del taller de Programación Orientada a Objetos (POO) II. Sistema de consola en Python para gestionar estudiantes y profesores, con persistencia en archivos JSON y arquitectura en capas.

---

## Requisitos

Python 3.8 o superior. Sin dependencias externas.

## Instalación

```bash
git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio
python main.py
```

La carpeta `data/` se genera automáticamente en el primer arranque.

---

## Estructura

```
proyecto/
├── main.py
├── data/
│   ├── students.json
│   └── teachers.json
└── src/
    ├── models/
    │   ├── student.py
    │   └── teacher.py
    ├── storage/
    │   └── json_storage.py
    ├── services/
    │   ├── student_service.py
    │   └── teacher_service.py
    └── ui/
        ├── menu.py
        └── teacher_menu.py
```

---

## Arquitectura

El proyecto sigue una arquitectura en cuatro capas con responsabilidades separadas:

**models** — Define la estructura de cada entidad (`Student`, `Teacher`). Incluye serialización a/desde diccionario y representación en string.

**storage** — `JSONStorage` maneja exclusivamente la lectura y escritura de archivos. Crea el directorio `data/` si no existe y genera un backup automático si detecta un JSON corrupto.

**services** — Contiene la lógica de negocio: operaciones CRUD, validaciones y búsquedas. Usa inyección de dependencias para recibir el storage, lo que facilita pruebas unitarias.

**ui** — Gestiona los menús y la entrada del usuario. No contiene lógica de negocio ni accede directamente al almacenamiento.

---

## Conceptos de POO aplicados

| Pilar | Aplicación |
|---|---|
| Encapsulamiento | `_save_changes()` es privado; cada capa expone solo su interfaz pública |
| Abstracción | `JSONStorage` oculta los detalles del manejo de archivos |
| Herencia | `TeacherService` sigue el mismo patrón que `StudentService` |
| Polimorfismo | `JSONStorage` sirve para estudiantes y profesores con distintas rutas |

---

## Módulos pendientes

- Gestión de Materias
- Gestión de Notas
- Relaciones entre entidades

---

Desarrollado en [CEFIT.EDU.CO](https://cefit.edu.co) — 2025
