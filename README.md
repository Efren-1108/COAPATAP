# Sistema de Control de Activos Fijos — COAPATAP

**Comité de Agua Potable y Alcantarillado del Municipio de Tapachula**

**Versión de la aplicación:** 1.0.0.  

## Descripción general

Sistema web para centralizar el registro, consulta, administración y seguimiento de los bienes que forman parte del patrimonio institucional de COAPATAP. Permite organizar los activos por adscripción, área y empleado resguardante, controlar movimientos de almacén, consultar bienes inservibles y generar resguardos institucionales.

La aplicación está orientada al uso interno. La información visible y las operaciones disponibles dependen del rol, los permisos y el alcance de áreas asignados al usuario.

## Objetivo

Fortalecer los procesos relacionados con el registro, control y administración de los bienes que forman parte del patrimonio institucional, facilitando la consulta de información, la identificación de responsables y el seguimiento de los movimientos de los activos.

## Funcionalidades principales

- Registro, consulta, modificación y eliminación de activos, de acuerdo con los permisos y las restricciones aplicables.
- Organización de bienes por adscripción, área y empleado resguardante.
- Registro de fotografías y datos de identificación de los bienes.
- Control de la situación del inventario, incluyendo bienes asignados, sin asignar y en almacén general.
- Registro de entradas y salidas de almacén con motivo e historial de movimientos.
- Declaración y consulta de bienes inservibles, con motivo y número de diagnóstico cuando corresponda.
- Suspensión y reactivación de activos sin eliminar su información.
- Consulta e impresión de resguardos con logotipos, leyenda y firmas institucionales.
- Descarga de resguardos y listados en Excel.
- Importación de activos desde archivos Excel con análisis y confirmación previa.
- Administración de usuarios, roles, permisos y alcance por áreas.
- Panel de indicadores y gráficas del inventario.
- Registro de actividades y diagnóstico del entorno de ejecución.

## Tecnologías utilizadas

| Componente     | Tecnología                                     |
|----------------|------------------------------------------------|
| Interfaz       | HTML5, CSS3 y JavaScript                       |
| Backend        | PHP                            |
| Base de datos  | PostgreSQL                                     |
| Acceso a datos | PDO y controlador `pdo_pgsql`                  |
| Servidor web   | Apache           |
| Gráficas       | Chart.js, incluido en `assets/js/vendor/`      |
| Documentos     | HTML/CSS de impresión y archivos Excel `.xlsx` |

## Requisitos

- PHP 8.0 o superior; se recomienda PHP 8.2 o posterior compatible con la instalación. El código utiliza características de PHP 8, como tipos `mixed` y funciones de cadenas.
- PostgreSQL y una base de datos compatible con el esquema completo de la aplicación.
- Apache u otro servidor web configurado para ejecutar PHP.
- Extensiones PHP: `pdo`, `pdo_pgsql`, `fileinfo`, `json`, `zip`, `dom` y soporte XML. Para las operaciones de imágenes, revisar también las extensiones requeridas por la instalación, como `gd`.
- Navegador actualizado con JavaScript habilitado.
- Permisos de escritura del servicio web en las carpetas de fotografías, historial de imágenes institucionales y registros de la aplicación.

## Estructura del proyecto

``` text
sistema-activos/
├── api/                         # Servicios PHP que devuelven JSON
│   ├── activos.php
│   ├── adscripciones.php
│   ├── areas.php
│   ├── auth.php
│   ├── buscar_empleado.php
│   ├── buscar_empleados_nombre.php
│   ├── consulta.php
│   ├── dashboard.php
│   ├── empleados.php
│   ├── roles.php
│   ├── stock.php
│   ├── suspension_activos.php
│   ├── upload.php
│   ├── usuarios.php
│   └── usuarios_area.php
├── assets/
│   ├── css/
│   │   ├── styles.css
│   │   ├── importacion.css
│   │   ├── impresion.css
│   │   └── resguardo-impresion.css
│   ├── js/                      # Lógica de interfaz y exportación
│   │   ├── vendor/              # Chart.js
│   │   └── ...
│   └── img/
│       ├── icons/
│       └── resguardos/historial/ # Versiones de imágenes institucionales
├── config/
│   └── config.php               # Configuración de la aplicación y PostgreSQL
├── database/
│   ├── migracion.sql            # Esquema base inicial; revisar advertencias
│   └── migracion_auth.sql       # Autenticación inicial
├── includes/
│   ├── auth.php                 # Sesiones, permisos y alcance de áreas
│   ├── header.php
│   ├── footer.php
│   └── importacion_celdas.php   # Lectura de celdas para importación
├── logs/
│   └── app.log                  # Registro de la aplicación
├── public/                      # Pantallas del sistema
│   ├── index.php
│   ├── login.php
│   ├── logout.php
│   ├── activos.php
│   ├── empleados.php
│   ├── adscripciones.php
│   ├── areas.php                # Redirección al módulo combinado
│   ├── stock.php
│   ├── importar_activos.php
│   ├── vista_previa_resguardo.php
│   ├── configuracion_impresion.php
│   ├── usuarios.php
│   ├── usuarios_area.php
│   ├── roles.php
│   ├── perfil.php
│   ├── diagnostico.php
│   └── uploads/                 # Fotografías de los activos
├── tools/
│   ├── seed_admin.php           # Alta inicial de administrador
│   ├── migrate_permissions.php  # Inicialización parcial de permisos
│   └── fix_user_nomina.php      # Utilidad de ajuste de nómina
├── index.php                    # Entrada y redirección desde la raíz
├── login.php                    # Redirección al inicio de sesión
└── README.md
```

## Instalación y configuración

### 1. Copiar el proyecto

Para una instalación local con XAMPP, colocar la carpeta en:

``` text
C:\xampp\htdocs\sistema-activos
```

Iniciar Apache desde el panel de XAMPP. PostgreSQL debe estar instalado y en ejecución por separado. El proyecto utiliza PostgreSQL, no MySQL ni MariaDB.

### 2. Preparar PostgreSQL

Crear una base de datos, por ejemplo `activos_fijos`, y un usuario con los permisos necesarios. La instalación debe disponer del esquema completo y de sus actualizaciones, compatibles con la versión de la aplicación.

**Importante:** los dos archivos SQL incluidos en `database/` corresponden a una estructura inicial y no contienen por sí solos todas las ampliaciones utilizadas por los módulos actuales. El código también utiliza tablas y columnas posteriores para adscripciones, stock, inservibles, imágenes y permisos por acción y área. Solicitar al responsable técnico el respaldo o las migraciones completas de la versión desplegada antes de realizar una instalación nueva.

`database/migracion.sql` contiene instrucciones `DROP TABLE ... CASCADE` y datos de ejemplo. **No ejecutarlo sobre una base de datos institucional existente.** Realizar primero un respaldo y validar los scripts en un entorno de pruebas. No ejecutar herramientas de migración sin revisar sus efectos y la compatibilidad con el esquema existente.

### 3. Configurar la conexión

El archivo `config/config.php` lee las variables de entorno siguientes y utiliza valores predeterminados si no están definidas:

| Variable  | Uso                                   |
|-----------|---------------------------------------|
| `DB_HOST` | Servidor PostgreSQL                   |
| `DB_PORT` | Puerto, normalmente `5432`            |
| `DB_NAME` | Nombre de la base de datos            |
| `DB_USER` | Usuario de conexión                   |
| `DB_PASS` | Contraseña de conexión                |
| `APP_ENV` | Entorno: `development` o `production` |

Configurar los valores para la instalación real. No publicar contraseñas ni incluir credenciales institucionales en el repositorio. Las variables deben estar disponibles para el proceso de PHP/Apache; si se modifican, reiniciar el servicio según corresponda. Revisar también `APP_URL` y la configuración de rutas según el despliegue.

### 4. Preparar las carpetas de escritura

El servicio web necesita acceso de escritura a:

- `public/uploads/` — fotografías de los bienes.
- `assets/img/resguardos/historial/` — imágenes de los resguardos.
- `logs/` — registros de la aplicación.

Conceder únicamente los permisos necesarios al usuario del servicio web. Mantener los archivos y sus rutas en los respaldos del sistema.

### 5. Acceder al sistema

Abrir en el navegador:

``` text
http://localhost/sistema-activos/
```

La entrada raíz redirige al inicio de sesión o al módulo disponible para la cuenta. En una instalación institucional, utilizar la dirección configurada por el administrador del servidor.

Si se requiere crear el administrador inicial en una base preparada, revisar `tools/seed_admin.php` y ejecutarlo únicamente bajo control del responsable técnico:

``` bash
php tools/seed_admin.php
```

La herramienta utiliza una contraseña inicial conocida; cambiarla inmediatamente tras el primer acceso. No ejecutar la inicialización sobre una instalación operativa sin revisar el estado de las cuentas. El script no sustituye las migraciones completas del esquema.

### 6. Verificar el entorno

Con una cuenta autorizada, consultar `public/diagnostico.php` para revisar PHP, extensiones, conexión a PostgreSQL y parte de las tablas esperadas. El diagnóstico incluido no sustituye una validación completa del esquema de todos los módulos.

## Módulos del sistema

### Consulta y panel principal

Permite buscar resguardantes y consultar los bienes asociados a su nómina. El panel muestra indicadores como activos y valor por adscripción, áreas con mayor cantidad de bienes, empleados con más activos y valor de adquisiciones por año, según el alcance permitido.

### Adscripciones

Administra las unidades u oficinas institucionales que agrupan áreas. Se registran clave, nombre, dirección física y descripción, según los permisos disponibles.

### Empleados y áreas

Permite registrar empleados resguardantes y administrar áreas vinculadas a una adscripción. El empleado puede identificarse por su número de nómina, nombre, cargo y área. Los registros importados pueden requerir confirmar identidades o quedar sin nómina cuando corresponda.

Un empleado puede tener varios activos asignados. El empleado resguardante no es necesariamente una cuenta de acceso al sistema.

### Activos fijos

Permite registrar y consultar bienes con datos como descripción, número de inventario, marca, modelo, serie, material, estado físico, fecha de adquisición, factura, costo, observaciones, fotografía, área y responsable.

Los listados pueden consultarse por adscripción, área, empleado o conjunto de activos. Incluyen filtros, estadísticas y opciones de exportación según la pantalla. También permiten suspender o reactivar registros sin eliminarlos, cuando se cuenta con autorización.

### Stock — almacén general

Controla los bienes disponibles en almacén. Permite registrar entradas y salidas, asignar un bien a un empleado autorizado y consultar el historial de movimientos. Cada movimiento requiere un motivo. El listado de stock puede descargarse en Excel.

La situación de inventario se distingue del estado físico del bien. Un bien inservible no debe enviarse ni asignarse desde stock; un activo suspendido debe reactivarse antes de su asignación desde almacén.

### Bienes inservibles

Permite documentar la declaración de inservibilidad, conservar el motivo y los datos del último responsable o área, y registrar el número de diagnóstico mediante la edición del bien cuando corresponda. Los bienes inservibles se conservan para el control patrimonial y no se eliminan mediante la operación normal de activos.

El listado de inservibles puede exportarse a Excel. El registro de inservibilidad no equivale por sí mismo a una baja contable o patrimonial.

### Impresión de resguardos

1.  Ingresar al módulo de impresión con una cuenta autorizada.
2.  Seleccionar adscripción, área y resguardante.
3.  Revisar los bienes visibles y los datos de los firmantes.
4.  Seleccionar o capturar los datos de entrega y autorización, según las opciones del formulario.
5.  Revisar la vista previa y utilizar la opción de imprimir o guardar como PDF desde el navegador. También se ofrece la descarga del resguardo en Excel.

El documento incluye encabezado institucional, logotipos, tabla de bienes, leyenda de responsabilidad y espacios para las firmas de quien entrega, recibe y autoriza.

**Paginación:** la corrección de impresión incluida por separado ajusta la distribución de filas en la vista previa mediante la medición de su altura en el navegador. El número de bienes por hoja puede variar según el contenido; un registro excepcionalmente extenso puede requerir más espacio. La exportación a Excel mantiene su distribución propia, con bloques de hasta ocho bienes. Para aplicar la corrección, reemplazar `public/vista_previa_resguardo.php` y `assets/css/resguardo-impresion.css` por los archivos de la corrección correspondiente. Verificar el resultado con registros reales y con la configuración de impresión utilizada en la institución.

### Configuración de imágenes de resguardo

El superusuario puede administrar las imágenes institucionales: logotipo de COAPATAP, logotipo de Tapachula e imagen inferior. El módulo conserva un historial de versiones y permite activar una imagen anterior. Las imágenes se almacenan en `assets/img/resguardos/historial/` y sus datos en la base de datos.

### Importación de activos desde Excel

La importación admite archivos `.xlsx` de hasta 10 MB según la interfaz. El sistema analiza las hojas y los encabezados de los formatos institucionales antes de guardar información.

1.  Seleccionar el archivo y, si se requiere, indicar la hoja.
2.  Analizar el contenido y revisar los resguardos detectados.
3.  Confirmar la identidad de los responsables y los catálogos faltantes.
4.  Revisar los activos aptos, las advertencias y los registros pendientes.
5.  Confirmar la importación de los activos validados.

El sistema no debe asumir que dos personas con el mismo nombre son la misma. Los casos con identidad no confirmada o datos inválidos pueden quedar pendientes; deben corregirse y volver a analizarse. Las advertencias de costo, fecha o estado pueden conservarse como pendientes cuando el flujo lo permita. La importación de usuarios comunes se limita a su propia área; no se amplía por el solo hecho de tener permisos de consulta sobre otras áreas.

### Usuarios, roles y permisos

El sistema distingue entre empleados resguardantes y usuarios que operan la aplicación. Los roles controlan el acceso a módulos y, cuando corresponde, las acciones de crear, modificar y eliminar. El alcance de áreas puede ser el área propia del usuario o un conjunto de áreas seleccionadas para el rol.

El superusuario dispone de acceso general. Los usuarios comunes operan conforme a los permisos y áreas autorizados. La importación está disponible para las sesiones válidas, con restricciones de área en el servidor. Los movimientos de stock requieren el permiso correspondiente; no son exclusivos del superusuario.

### Mi perfil

Permite consultar los datos de la cuenta y cambiar la contraseña mediante la verificación de la contraseña actual.

### Bitácora y diagnóstico

El sistema registra actividades en la base de datos y errores de aplicación en `logs/app.log`. La página de diagnóstico ayuda a identificar problemas del entorno y de conexión; debe limitarse a personal autorizado.

## Modelo de datos de referencia

El código actual utiliza las siguientes entidades principales. El esquema desplegado debe verificarse directamente en PostgreSQL; la lista no sustituye un respaldo ni una migración completa.

| Tabla                      | Finalidad                                            |
|----------------------------|------------------------------------------------------|
| `adscripciones`            | Unidades u oficinas institucionales                  |
| `areas`                    | Áreas vinculadas a adscripciones                     |
| `empleados`                | Personal resguardante                                |
| `activos`                  | Bienes y su situación de inventario                  |
| `usuarios`                 | Cuentas de acceso                                    |
| `roles`                    | Roles de operación                                   |
| `modulos`                  | Catálogo de módulos                                  |
| `rol_permisos`             | Permisos de acceso y acciones por rol                |
| `rol_areas`                | Áreas autorizadas por rol                            |
| `movimientos_stock`        | Historial de entradas y salidas                      |
| `declaraciones_inservible` | Datos e historial de declaraciones de inservibilidad |
| `imagenes_resguardo`       | Versiones de imágenes institucionales                |
| `log_actividades`          | Registro de actividades                              |

Relación general: una adscripción agrupa áreas; un área agrupa empleados; un empleado puede tener varios activos asignados. Los bienes sin responsable pueden consultarse según su situación y los permisos aplicables. La vista `v_resguardo` se define en el script inicial para consultas de resguardo.

## Consideraciones de operación y mantenimiento

- Realizar respaldos periódicos de PostgreSQL, fotografías, imágenes de resguardo y configuración. Probar la restauración en un entorno separado.
- Mantener la aplicación, PHP, Apache y PostgreSQL actualizados según las políticas institucionales.
- Usar cuentas individuales y permisos acordes con las funciones del personal.
- Cambiar las contraseñas iniciales y evitar credenciales predeterminadas en producción.
- Configurar HTTPS y restringir el acceso a archivos internos, registros, respaldos y herramientas de diagnóstico según la infraestructura institucional.
- Revisar periódicamente `logs/app.log`, el espacio disponible y los permisos de escritura.
- Después de actualizar los archivos de impresión, recargar con `Ctrl + F5` y verificar resguardos de distintos tamaños. Comprobar la vista previa y la impresión real con el papel, orientación y escala definidos por la institución.
- Las herramientas de `tools/` son utilidades administrativas. Revisar su contenido y realizar un respaldo antes de ejecutarlas.

## Alcance y limitaciones

El sistema apoya el control operativo y la trazabilidad del inventario patrimonial. No sustituye los procesos contables especializados, la valoración contable, la depreciación, el deterioro ni las autorizaciones formales de baja que correspondan a la institución.

La importación depende de que los formatos de Excel sean reconocibles y de que los datos se validen. Los registros pendientes deben revisarse antes de su incorporación. La paginación y la impresión pueden variar según el navegador, la impresora y la configuración del papel.

## Solución de problemas frecuentes

| Problema                                     | Revisión recomendada                                                                                                              |
|----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| No conecta a PostgreSQL                      | Revisar servicio, host, puerto, base, usuario y extensión `pdo_pgsql`.                                                            |
| No se cargan fotografías                     | Revisar archivos en `public/uploads/` y permisos del servicio web.                                                                |
| No se guardan imágenes de resguardo          | Revisar permisos de `assets/img/resguardos/historial/` y la tabla `imagenes_resguardo`.                                           |
| No se puede importar Excel                   | Verificar formato `.xlsx`, límite de 10 MB, extensiones ZIP y DOM/XML, permisos y datos pendientes.                               |
| Un usuario no ve un módulo                   | Revisar rol, permiso del módulo y alcance de áreas.                                                                               |
| No se puede realizar un movimiento           | Revisar permiso de modificación de stock, área autorizada y situación del bien.                                                   |
| Error por tablas o columnas faltantes        | Confirmar que se instaló el esquema completo correspondiente a la versión. No ejecutar el script inicial sobre la base existente. |
| La impresión no se distribuye como se espera | Confirmar la instalación de la corrección, recargar la página y revisar el tamaño del contenido y los ajustes del navegador.      |

## Licencia y uso

Proyecto desarrollado para el control institucional de activos fijos de COAPATAP. La distribución y el uso del código y de los datos institucionales deben ajustarse a las autorizaciones de la organización. No se establece una licencia pública de redistribución en esta documentación.
