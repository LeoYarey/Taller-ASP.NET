Sistema de Gestión de Tareas

Aplicación web robusta construida con ASP.NET Core MVC para la gestión eficiente de tareas personales. Este proyecto implementa un sistema seguro donde cada usuario administra su propia información de forma aislada.

## Características Principales
* Autenticación Segura: Sistema de registro e inicio de sesión. Cada usuario tiene acceso exclusivo y privado a sus propias tareas (aislamiento de datos).
* Gestión de Tareas:
    * Crear: Agrega nuevas tareas pendientes.
    * Leer: Visualiza el listado completo de actividades.
    * Actualizar: Modifica el contenido o estado de las tareas.
    * Eliminar: Borra tareas que ya no son necesarias.
* Organización Avanzada: Herramientas de filtrado por niveles de prioridad y ordenamiento para mejorar la productividad.
* Interfaz MVC: Arquitectura limpia separando Modelos, Vistas y Controladores.

## Tecnologías Utilizadas

* Framework: ASP.NET Core MVC
* Lenguaje: C#
* ORM: Entity Framework Core
* Base de Datos: SQL Server (o la que estés usando, ej. SQLite)
* Autenticación: ASP.NET Core Identity

## Instalación y Ejecución

Sigue estos pasos para ejecutar el proyecto localmente:

1.  Clonar el repositorio:
    ```bash
    git clone <URL_DEL_REPOSITORIO>
    ```
2.  Restaurar dependencias:
    Navega a la carpeta del proyecto y ejecuta:
    ```bash
    dotnet restore
    ```
3.  Configurar Base de Datos:
    Aplica las migraciones para crear la estructura de la base de datos:
    ```bash
    dotnet ef database update
    ```
4.  Ejecutar la aplicación:
    ```bash
    dotnet run
    ```
    La aplicación estará disponible en `https://localhost:5001` o `http://localhost:5000`.

## Uso

1.  Registra un nuevo usuario en la opción **"Register"**.
2.  Inicia sesión con tus credenciales.
3.  Comienza a crear tareas asignando prioridades.
4.  Usa los filtros en la parte superior de la lista para organizar tu vista.


            ├── appsettings.json    # Configuración
            └── README.md           # Documentación del proyecto
