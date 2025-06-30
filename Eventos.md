La sección "Eventos" permite gestionar, visualizar y filtrar las actividades académicas registradas en la plataforma. Esta sección incluye múltiples endpoints para facilitar el acceso según el rol del usuario, la modalidad del evento, ubicación o propiedad.

## 📂 Rutas disponibles

### /tablero/eventos

Descripción: Muestra el listado completo de todos los eventos disponibles en el sistema ordenados del más reciente al más antiguo. Es el punto de entrada principal para la navegación y gestión de eventos. La vista de eventos se limita a 20 por página.

![Tablero general de eventos](https://github.com/user-attachments/assets/3800c149-9149-4c71-8584-45ef337d492f)

### /tablero/eventos/proximos

Descripción: Filtra y muestra únicamente los eventos cuya fecha de inicio es posterior a la fecha actual. Útil para planificación o seguimiento de actividades por venir.

### /tablero/eventos/anteriores

Descripción: Muestra los eventos ya realizados (fecha de fin anterior a la fecha actual) ya sea en el estado finalizado o cerrado.

### /tablero/eventos/digitales

Descripción: Filtra eventos cuya modalidad es digital o en línea. Útil para diferenciar entre actividades presenciales y virtuales.

### /tablero/eventos/abiertos

Descripción: Muestra únicamente los eventos que se encuentran abiertos para inscripción o participación en ese momento. Este estado puede depender de fechas o condiciones de inscripción definidas por el organizador.

### /tablero/eventos/mios

Descripción: Muestra únicamente los eventos creados o gestionados por el usuario autenticado. Permite acceder rápidamente a sus propios eventos para edición, seguimiento o análisis.

### /tablero/eventos/mios/digitales

Descripción: Filtra tus propios eventos para mostrar únicamente aquellos que son digitales. Permite una gestión específica de actividades virtuales bajo tu responsabilidad.

### /tablero/eventos/provincias

Descripción: Ofrece un listado agrupado o filtrado por provincia, permitiendo la organización territorial de los eventos. Disponible solamente para usuarios con rol de coordinador regional.