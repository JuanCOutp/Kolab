# Arquitectura de KOLAB

Monolito de un solo repositorio: backend, vistas y estilos viven juntos y se despliegan como un
`.jar`. Spring Boot 3.5 sobre Java 21, plantillas Thymeleaf, PostgreSQL.

## Carpetas

El código va por capas: una carpeta por capa, y cada clase en la capa que le toca. Así la arquitectura
se ve en las carpetas.

    com.kolab
    ├── controlador         un controlador por pantalla (la C de MVC)
    ├── servicio            las interfaces de lo que hace la aplicación
    │   ├── impl            sus implementaciones, con las reglas del negocio
    │   └── excepcion       los errores del negocio
    ├── dao                 repositorios de Spring Data JPA y lo que no es una tabla, como el archivo de log
    ├── modelo
    │   ├── entidad         las tablas como clases JPA y sus estados
    │   └── dto             formularios y datos que llegan a las vistas
    ├── seguridad           ingreso, permisos, bloqueo por intentos, sesión suspendida y bitácora
    ├── configuracion       configuración web, tareas programadas y datos de ejemplo (solo en desarrollo)
    └── util                piezas compartidas: fechas, fotos, Excel y código público

Una misma entidad puede tener dos controladores cuando se usa desde dos lados. Pasa con la solicitud:
`SolicitudController` es el catálogo donde se explora y se oferta, y `MisSolicitudesController` es lo
que hace el autor con las suyas.

## Capas

    Navegador
       │
    seguridad        Spring Security: sesión, permisos, CSRF y bloqueo por intentos.
       │
    controlador      recibe la petición, arma el modelo, elige la vista. No toca el repositorio.
       │
    servicio         las reglas del negocio. El controlador conoce la interfaz; Spring le inyecta la
       │             implementación de servicio/impl.
    dao              Spring Data JPA. Es la capa DAO, no hay otra encima.
       │
    PostgreSQL

Las entidades no salen a las vistas cuando hay un formulario de por medio: para eso están las
clases `*Form` con Bean Validation. Para mostrar datos van registros `*Resumen` y `*Detalle`, que
llevan solo lo que la pantalla necesita.

## Base de datos

Nueve tablas: `usuario`, `perfil`, `categoria`, `perfil_categoria`, `solicitud`, `oferta`,
`servicio`, `mensaje` y `calificacion`. Más la vista `v_precios_categoria`, que calcula al
consultar lo que se está pagando en cada rubro.

El esquema está versionado con Flyway. Cada archivo se aplica una vez y no se reescribe nunca:
para cambiar algo se agrega el siguiente número. Van en dos carpetas:

- `db/migration/comun` corre en cualquier motor. Ahí está el esquema.
- `db/migration/postgresql` corre solo contra PostgreSQL. Ahí van los permisos, que no tienen
  equivalente en H2 y romperían las pruebas.

`spring.jpa.hibernate.ddl-auto=validate` está puesto a propósito. Hibernate no crea ni modifica
tablas, solo comprueba al arrancar que las entidades y el esquema coincidan. Si alguien cambia una
entidad y se olvida de la migración, la aplicación falla al arrancar en vez de corromper datos
callada.

Dos roles: `kolab_migracion` es dueño del esquema y lo usa Flyway para crear y cambiar tablas;
`kolab_app` es con el que se conecta la aplicación y solo puede leer, insertar y actualizar. No
puede borrar filas: una solicitud se cancela cambiando su estado. La única excepción es
`perfil_categoria`, donde sí borra, porque quitar una categoría declarada es quitar una relación.

Las pruebas corren contra H2 en memoria con las mismas migraciones, así que no hace falta un
PostgreSQL levantado para compilar.

## Los datos de ejemplo

Todas las pantallas leen y escriben en la base. Los JSON de `src/main/resources/ejemplos` no los
lee ninguna pantalla: son la semilla con la que se llena una base vacía en una máquina de desarrollo.

La carga está en `configuracion` (`CargaDeEjemplos` y `CargaDeTratos`) y pasa por los mismos
servicios que usa la aplicación (registrar, publicar, ofertar, aceptar, cerrar y calificar), así los
ejemplos cumplen las mismas
reglas que los datos reales. Los archivos se apuntan entre sí por correo, por nombre de categoría o
por una clave propia, nunca por id.

Solo carga si la tabla `solicitud` está vacía: arrancar dos veces no duplica nada. Para que entre un
cambio en los JSON se usa «reiniciar datos», que borra el esquema con el rol de migraciones, vuelve
a migrar y carga de nuevo.

La carga y las herramientas (`HerramientasController`) dependen de `kolab.desarrollo`. Fuera de
desarrollo no se cargan y sus rutas no existen.

## Fotos

Las fotos se encuentran por nombre, sin columna en la base. La de una categoría se llama como la
categoría (`img/categoria/hogar-y-reparaciones.jpg`), la de una persona como su correo antes de la
arroba (`img/persona/luis.mendoza.jpg`) y la de las pantallas de acceso es `img/acceso.jpg`. Si
falta el archivo se muestra el ícono de la categoría o las iniciales.

## Agregar una pantalla

1. El registro de vista en `modelo/dto`: un `record` con lo que la pantalla muestra, no la entidad.
2. El método que lo arma: en la interfaz de `servicio` y en su implementación de `servicio/impl`.
3. El método del controlador, en `controlador`: `@GetMapping`, llena el modelo, devuelve el nombre de
   la plantilla.
4. La plantilla en `templates/<dominio>/`, con `layout :: base` y los fragmentos de
   `fragmentos/componentes.html`. El nombre del archivo dice qué pantalla es.
5. Si la ruta es pública, agregarla a `SecurityConfig`. Si no, queda protegida sola.
6. Estilos en `static/css/kolab.css`, clases con prefijo `k-`. Buscar el nombre antes de
   inventarlo: reusar uno que ya existe rompe la pantalla en silencio.

## Correr con PostgreSQL en Windows

La conexión sale de variables de entorno. No hay contraseñas en el repositorio ni en los scripts.

`instalar-base.cmd` llama a `scripts\crear-base-local.ps1`, que busca psql en `C:` o `D:`, propone el
puerto de esa instalación, crea la base, ejecuta `kolab-roles.sql` y deja las variables con `setx`.
Solo pide la clave de `postgres`: las de los dos roles las genera al azar y quedan únicamente en las
variables. Se puede volver a correr: pide confirmación, borra la base y sus roles y los crea de cero.

Las variables que deja:

- `KOLAB_DB_URL`: la conexión, con el puerto.
- `KOLAB_DB_USER` y `KOLAB_DB_PASSWORD`: `kolab_app`, con el que corre la aplicación.
- `KOLAB_MIGRACION_USER` y `KOLAB_MIGRACION_PASSWORD`: `kolab_migracion`, con el que migra Flyway.
- `KOLAB_DESARROLLO=true`: carga los ejemplos y muestra las herramientas de desarrollo.

Otras que se pueden definir: `KOLAB_COMISION` (porcentaje, 5 si no se define) y
`KOLAB_CLAVE_ENLACES`, que firma los enlaces para recuperar la contraseña. Sin ella se genera una al
arrancar y los enlaces vencen al reiniciar.

Con `setx` hay que cerrar y volver a abrir el editor o la terminal. Las pruebas no necesitan
ninguna de estas variables.

## Servidor en Azure

KOLAB está publicado en Azure App Service (Linux, Java 21) con un PostgreSQL flexible aparte. El jar
lo compila y lo sube el workflow `.github/workflows/develop_kolab-g4.yml` cada vez que algo entra a
`develop`. La configuración va en las variables de entorno de la App Web, no en el código.

En Azure la aplicación se conecta con `kolabadmin`, el usuario que crea Azure con la base, y no con
los dos roles de arriba. Es una base de curso que se arma solo desde el portal, sin consola. Por eso
ahí se define `SPRING_FLYWAY_LOCATIONS=classpath:db/migration/comun`, que salta la migración de
permisos de `kolab_app` (ese rol no existe en Azure). En la PC de cada uno siguen los dos roles.

Los logs se guardan en `/home/logs` porque el comando de inicio entra a `/home` antes de arrancar el
jar, y `/home` es la única carpeta que App Service no borra al reiniciar.

## Monitoreo y mantenimiento

Logback escribe dos archivos: `logs/kolab.log` en texto y `logs/kolab.json`, una línea JSON por evento,
con nivel y origen. La pantalla Historial del panel lee ese JSON (`ArchivoDeLog` en `dao`) y lo muestra
con la hora de Lima. La pantalla Monitoreo junta lo que miden Actuator y Micrometer: peticiones,
tiempos, errores, la base y el servidor.

`TareasProgramadas`, en `configuracion`, corre cada hora con `@Scheduled` una revisión de salud: anota en
el log las peticiones, la memoria, el disco y la base, y deja un WARN si algo pasa del 80 % o la base no
responde. Las copias de la base las hace Azure cada día y se restauran desde el portal.

## Correo

El correo para recuperar la contraseña sale por la API de Brevo. En la App Web van
`KOLAB_BREVO_CLAVE` (la clave de la API), `KOLAB_CORREO_REMITENTE` (el correo de la cuenta de Brevo) y
`KOLAB_URL_PUBLICA` (la dirección de KOLAB en Azure, con la que se arma el enlace). El enlace no se arma
con el Host del pedido porque cualquiera lo puede cambiar y mandar el correo con un enlace a otro sitio.
