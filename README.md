# Sistema de Gestión y Toma de Asistencia Escolar (Prototipo Web)

Prototipo web desarrollado con fines académicos para la gestión de acceso por roles y el registro de asistencia estudiantil mediante tecnologías web del lado del cliente (**HTML5** y **JavaScript**), utilizando **`localStorage`** para la persistencia de datos en el navegador.

## Estructura del proyecto

- **`index.html`**: Pantalla de ingreso y selección de rol (`preceptor`, `director`, entre otros) que almacena el rol activo en `localStorage` y redirige a la vista correspondiente.
- **`preceptor.html`**: Módulo de toma de asistencia que valida el rol del usuario, genera dinámicamente la lista de estudiantes con casillas de verificación (`checkbox`), actualiza el estado de asistencia (`presente`) y guarda los cambios serializados en formato JSON en `localStorage`.
- **`directivo.html`**: Vista restringida al rol `director` con control de acceso basado en el rol almacenado y opción para cerrar sesión o cambiar de rol.

## Aspectos técnicos y alcance

- Manipulación dinámica del DOM para renderizar listados a partir de arreglos de objetos en JavaScript.
- Serialización y deserialización de datos (`JSON.stringify` y `JSON.parse`) sobre `localStorage`.
- Prototipo orientado a prácticas escolares; al operar íntegramente en el navegador sin backend ni base de datos centralizada, la autenticación y el almacenamiento son locales al equipo/navegador utilizado.
-
