# HealthSync – Guía de instalación, despliegue y explicación del código

> Proyecto PHP + MySQL para gestionar **pacientes, médicos y citas** con Bootstrap 5.3 y Font Awesome.

---

## 1) Requisitos

- **SO**: Windows, macOS o Linux
- **Servidor web + PHP**: XAMPP (recomendado) con PHP ≥ 8.0
- **Base de datos**: MySQL/MariaDB (incluido en XAMPP)
- **Navegador**: Chrome/Edge/Firefox

---

## 2) Estructura del proyecto

```
HealthSync/
├─ config.php
├─ header.php
├─ footer.php
├─ index.php
├─ pacientes.php
├─ paciente_agregar.php
├─ paciente_detalle.php
├─ medicos.php
├─ medico_agregar.php
├─ medico_detalle.php
├─ citas.php
├─ citas_hoy.php
├─ cita_agregar.php
└─ healthsync_db.sql
```

---

## 3) Paso a paso para ponerlo a funcionar (local con XAMPP)

1. **Instalar XAMPP**  
   Descarga e instala XAMPP (incluye Apache + MySQL/MariaDB + PHP). Inicia **Apache** y **MySQL**.

2. **Crear la base de datos**  
   - Abre `http://localhost/phpmyadmin/`  
   - Ve a **Importar** y carga `healthsync_db.sql`.  
   - Esto creará la BD **healthsync_db** y las tablas con datos de ejemplo.

3. **Copiar el proyecto a htdocs**  
   - Copia la carpeta `HealthSync/` a:  
     - Windows: `C:\xampp\htdocs\HealthSync\`  
     - macOS: `/Applications/XAMPP/htdocs/HealthSync/`  
     - Linux: `/opt/lampp/htdocs/HealthSync/`

4. **Configurar conexión** (`config.php`)  
   - Verifica **puerto** de MySQL que usa XAMPP (usualmente **3306**; algunos instaladores usan **3307**).  
   - Ajusta la variable `$port` según tu caso y deja usuario `root` sin contraseña si es local por defecto:
   ```php
   $servername = "127.0.0.1";
   $username   = "root";
   $password   = "";
   $database   = "healthsync_db";
   $port       = 3306; // ó 3307 según tu XAMPP
   ```

5. **Abrir la app**  
   - Visita `http://localhost/HealthSync/index.php`  
   - Deberías ver el dashboard con totales y próximas citas.

> ✅ Si algo falla: revisa el puerto, que el servicio MySQL esté arriba y que importaste el SQL sin errores.

---

## 4) Modelo de datos (tablas principales)

- **especialidades**: catálogo de especialidades médicas.  
- **pacientes**: datos básicos del paciente (nombre, apellido, fecha_nacimiento, teléfono, correo).  
- **medicos**: datos del médico (nombre, apellido, cédula profesional) con FK a **especialidades**.  
- **consultorios**: catálogo de consultorios (número).  
- **citas**: relaciona paciente + médico + consultorio + fecha/hora + estado + motivo.

Estados de cita manejados: `PROGRAMADA`, `CANCELADA`, `COMPLETADA` (por convención, el código evita listar canceladas en varios módulos).

---

## 5) Explicación de cada archivo y su lógica

### `config.php`
- Crea la conexión **MySQLi** a la BD y define **charset `utf8mb4`**.
- Si falla la conexión, se detiene la ejecución con mensaje claro.

**Puntos técnicos clave**
- `$conexion = new mysqli(...)`  
- `if ($conexion->connect_error) die(...);`  
- `$conexion->set_charset("utf8mb4");`

---

### `header.php` y `footer.php`
- **header.php**: HTML `<head>` con **Bootstrap 5.3** (CDN) y **Font Awesome** + barra de navegación y apertura del contenedor `.container`.
- **footer.php**: Cierre del contenedor y carga de `bootstrap.bundle.min.js`.

**Beneficios**: DRY/plantilla; todas las pantallas comparten cabecera/menú/JS.

---

### `index.php` (Dashboard)
- Consulta totales: pacientes, médicos y citas.
- Muestra **citas de hoy** (no canceladas) y **próximas 7 días** (TOP 5) con JOIN a pacientes y médicos.
- Usa `prepare` y `bind_param` para el rango de fechas.

**Consultas destacadas**
- `SELECT COUNT(*) AS total FROM pacientes` (análogo para médicos/citas).  
- Próximas citas (rango de hoy a +7 días) con JOIN y `ORDER BY fecha_cita, hora_cita`.

---

### `pacientes.php`
- Lista todos los pacientes, ordenados por **apellido, nombre**.
- Botón para **agregar** un paciente (`paciente_agregar.php`).
- En cada fila suele haber enlace a **detalle** (si se incluye en la plantilla).

**Consulta base**:  
`SELECT * FROM pacientes ORDER BY apellido, nombre`

---

### `paciente_agregar.php`
- Muestra un **formulario** (POST) para: nombre, apellido, fecha de nacimiento, teléfono, correo.
- **Validaciones mínimas**: nombre, apellido y correo obligatorios.
- Inserta el registro y redirige al listado si todo sale bien.

**Inserción típica**
```php
$stmt = $conexion->prepare("INSERT INTO pacientes (nombre, apellido, fecha_nacimiento, telefono, correo) VALUES (?, ?, ?, ?, ?)");
$stmt->bind_param('sssss', $nombre, $apellido, $fecha, $telefono, $correo);
$stmt->execute();
```

---

### `paciente_detalle.php`
- Recibe `id` por **GET**; si no es válido redirige al listado.
- Carga los datos del paciente y sus **últimas citas** (JOIN con médicos + estado, fecha, hora).

**Seguridad**: usa `prepare` + `bind_param('i', $id)` para evitar inyección.

---

### `medicos.php`
- Lista médicos con su **especialidad** mediante JOIN.
- Ordenados por **apellido, nombre**.
- Botón para **agregar** médico.

**Consulta base**  
```sql
SELECT m.id_medico, m.nombre, m.apellido, m.cedula_profesional, e.nombre_especialidad
FROM medicos m
JOIN especialidades e ON m.id_especialidad = e.id_especialidad
ORDER BY m.apellido, m.nombre;
```

---

### `medico_agregar.php`
- Formulario para crear un médico. Carga el **combobox de especialidades** desde BD.
- Valida datos y hace `INSERT` con **prepared statements**.

---

### `medico_detalle.php`
- Recibe `id` por GET, valida y muestra los datos del médico + **últimas citas** asociadas.

---

### `citas.php`
- Lista todas las citas con paciente, médico, especialidad y consultorio.
- Permite **cancelar** una cita (cambia `estado` a `CANCELADA`) al pasar `?cancelar=ID`.
- Usa `UPDATE` con `prepare` para la cancelación.

**Nota de UX**: Idealmente pedir confirmación con modal/alert y proteger con token CSRF (mejora sugerida).

---

### `citas_hoy.php`
- Lista solo las **citas del día actual** (`CURDATE()`), excluyendo canceladas, con JOIN a pacientes, médicos y consultorios.

---

### `cita_agregar.php`
- Formulario para **agendar** una nueva cita: selecciona **paciente**, **médico**, **consultorio**, **fecha**, **hora**, **motivo**.
- Validaciones clave:
  - La **fecha** no puede ser pasada.
  - El **médico** no debe tener **otra cita en el mismo horario** (verificación con `SELECT` previa).
- Inserta en la tabla `citas` usando `prepare` + `bind_param`.

---

## 6) Cómo replicarlo en otra máquina o servidor

1. Exporta la base desde phpMyAdmin (**Exportar** → `healthsync_db`).
2. Copia la carpeta **HealthSync/**.
3. En el servidor destino:
   - Crea BD y **Importa** el `.sql`.
   - Ajusta **`config.php`** (host, usuario, contraseña, puerto).
   - Configura el **VirtualHost** o subcarpeta en Apache/Nginx.
   - Asegura PHP ≥ 8 y extensiones mysqli habilitadas.
4. Prueba URL pública o `localhost` según corresponda.

---

## 7) Recomendaciones de seguridad y buenas prácticas (sugeridas)

- **Usuarios y contraseñas**: no usar `root` en producción; crear usuario con privilegios mínimos.
- **Variables de entorno**: mover credenciales fuera del repositorio (por ejemplo, `.env` + `vlucas/phpdotenv`).
- **CSRF** en formularios que cambian estado (crear, cancelar).
- **Validación** y **sanitización** más estricta (correo válido, longitudes máximas, etc.).
- **Manejo de errores**: registrar en logs (`error_log`) en lugar de imprimir detalles en producción.
- **Índices** en columnas de búsqueda frecuente (por ejemplo `citas(fecha_cita, hora_cita, id_medico)`).

---

## 8) Troubleshooting rápido

- **Pantalla en blanco / error 500** → Activar `display_errors` en `php.ini` (solo en desarrollo) o revisar `apache/error.log`.
- **“Error de conexión”** → valida puerto, usuario/clave, que el servicio MySQL esté arriba, y que existe la BD `healthsync_db`.
- **No carga estilos** → Revisa conexión a CDN de Bootstrap/Font Awesome o usa versión local.
- **Fechas/hora incorrectas** → Ajusta `date.timezone = America/Bogota` en `php.ini` si es necesario.

---

## 9) Créditos y stack

- **PHP 8**, **MySQL/MariaDB**, **Bootstrap 5.3 (CDN)**, **Font Awesome (CDN)**, **MySQLi** (prepared statements).

---

### Anexo A – Tablas creadas por `healthsync_db.sql`
- especialidades, pacientes, medicos, consultorios, citas

