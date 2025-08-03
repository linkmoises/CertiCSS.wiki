## 👥 Crear usuario

En la plataforma **CertiCSS**, los usuarios con ciertos roles tienen la capacidad de registrar nuevos coordinadores de docencia y personal de apoyo operativo según su nivel de permiso. Esta funcionalidad está diseñada para mantener una estructura jerárquica ordenada y descentralizada en la gestión de usuarios.

---

### 🔐 Reglas de permisos por rol

- 👤 Rol **Coordinador regional de docencia e investigación**: puede crear usuarios con rol de **coordinador local**, **departamental** o de **apoyo operativo**.
- 👤 Rol **Coordinador local de docencia e investigación**: puede crear usuarios con rol de **coordinador departamental** o **apoyo operativo**
- 👤 Rol **DENADOI**: tiene permisos para crear usuarios de **cualquier rol**.
- 👤 Rol **Coordinador de docencia de programa de salud o unidad administrativa**: puede crear solamente usuarios con rol **apoyo operativo**.


---

### 📝 Campos del formulario de registro

| Campo | Descripción |
|-------|-------------|
| **Nombre completo** | Ingresar nombres y apellidos de la persona a registrar. |
| **Género** | Seleccione una opción: Masculino, Femenino, o Prefiero no especificar. |
| **Identificación** | Número de cédula (ej: 8-123-456). |
| **Perfil ORCID** | Código ORCID si aplica. Este campo es opcional para trazabilidad académica. |
| **Región de Salud** | Seleccione la región administrativa en la que se encuentra asignada la persona. |
| **Unidad ejecutora** | Seleccione la unidad a la que pertenece el usuario. |
| **Servicio o departamento adscrito** | Área funcional o clínica específica donde labora la persona. |
| **Cargo** | Nombre del puesto que ocupa dentro de la institución. |
| **Rol** | Seleccione el rol que tendrá el usuario en la plataforma (ver tabla de roles más abajo). |
| **Teléfono móvil de contacto** | Número de contacto en formato internacional: +507-6XXX-XXXX. |
| **Correo electrónico institucional** | Dirección oficial con dominio `@css.gob.pa`. |
| **Contraseña** | Contraseña inicial para acceder al sistema (puede ser cambiada luego por el usuario). |

---

### 🧩 Roles de usuario disponibles

| Rol | Descripción |
|-----|-------------|
| **Coordinador departamental** | Gestiona eventos y usuarios dentro de su departamento específico. |
| **Coordinador local** | Gestiona eventos y usuarios dentro de su unidad ejecutora o instalación. |
| **Coordinador regional** | Supervisa la gestión académica de todas las unidades dentro de su región de salud. |
| **Coordinador de programa** | Responsable de actividades académicas dentro de un programa de salud específico. |
| **DENADOI** | Usuario del Departamento Nacional de Docencia e Investigación, con permisos de nivel nacional. |

---

> 💡 **Nota:** Los usuarios creados deben contar con un correo institucional válido y una contraseña segura. La contraseña puede ser modificada posteriormente por el usuario desde su perfil.

---

### ✅ Acceso al formulario

El formulario de creación de usuario se encuentra en el módulo de gestión de usuarios, visible únicamente para quienes tengan permisos para registrar nuevos perfiles.