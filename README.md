# KOLAB

Plataforma para intercambiar habilidades y servicios en la que quien pide pone el precio: publicas
lo que necesitas con el monto que quieres pagar, y quien sabe hacerlo lo acepta o te propone otro.
Una misma cuenta sirve para pedir y para ofrecer.

Proyecto del curso Integrador I: Sistemas - Software, Universidad Tecnológica del Perú, 2026.

Está publicado en Azure: https://kolab-g4-fwhfebbqgdaphca3.chilecentral-01.azurewebsites.net (el
panel del administrador entra por `/admin/login`). Fuera de las demostraciones queda en el plan
gratuito y la primera carga puede tardar.

Versión actual: 0.4.0, la de la entrega final (detalle en el [registro de cambios](CHANGELOG.md)). Tiene
225 pruebas automáticas que corren en cada Pull Request.

## Documentación

- [Guía de uso](docs/GUIA-DE-USO.md): cómo se usa KOLAB pantalla por pantalla, también el panel del
  administrador.
- [Guía de instalación y despliegue](docs/GUIA-DE-INSTALACION.md): instalar en la PC, variables de
  entorno, desplegar en Azure, monitoreo y mantenimiento.
- [Arquitectura](ARQUITECTURA.md): módulos, capas, base de datos y servidor.
- [Registro de cambios](CHANGELOG.md).
- El código lleva Javadoc; en HTML se genera con `mvnw.cmd javadoc:javadoc`.

## Equipo

| Integrante | Rol | GitHub |
|---|---|---|
| Marco Antonio Campos Llanos | Director del proyecto | [@marcocll159-bot](https://github.com/marcocll159-bot) |
| Paolo Rodríguez Paredes | Líder técnico y responsable del repositorio | [@paolo2711](https://github.com/paolo2711) |
| Erick Alexander Marcos Laupa | Requisitos y desarrollo | [@erickmarcoslaupa-lgtm](https://github.com/erickmarcoslaupa-lgtm) |
| Walter Huete Castillo | Interfaz y experiencia de usuario | [@huetecastillowalter-cloud](https://github.com/huetecastillowalter-cloud) |
| Juan Enrique Carhuallanqui Osorio | Base de datos y pruebas | [@JuanCOutp](https://github.com/JuanCOutp) |

## Capturas

Portada, para quien todavía no tiene cuenta:

![Portada](docs/capturas/portada.jpg)

Inicio con sesión:

![Inicio con sesión](docs/capturas/inicio.jpg)

Una solicitud con las ofertas que recibió:

![Solicitud y ofertas](docs/capturas/solicitud-y-ofertas.jpg)

El perfil, con la calificación y lo que dicen de la persona:

![Perfil](docs/capturas/perfil.jpg)

Mi resumen, de alguien que pide y también ofrece:

![Mi resumen](docs/capturas/mi-resumen.jpg)

El panel del administrador, con las cifras del mes y de los últimos seis meses:

![Panel del administrador](docs/capturas/panel.jpg)

Monitoreo, en el mismo panel: la aplicación, la base y el servidor:

![Monitoreo](docs/capturas/monitoreo.jpg)

## Requisitos

- JDK 21 o superior (https://adoptium.net).
- PostgreSQL 16 o superior, con el instalador de Windows (https://www.postgresql.org/download/windows/).
  Durante la instalación te pide una clave para el usuario `postgres`: anótala.

Maven no hace falta, el wrapper va incluido.

## Instalar, una sola vez

1. Doble clic en `instalar-base.cmd`, en la raíz del proyecto. Te propone el puerto de tu PostgreSQL
   (Enter para aceptarlo) y te pide la clave de `postgres`. Crea la base `kolab` y deja guardado lo
   que la aplicación necesita para conectarse. Si la base ya existía, te pide confirmar y la crea
   de cero.
2. Cierra VS Code y vuelve a abrirlo. Sin esto no ve lo que dejó el paso anterior.

## Ejecutar

En VS Code, con la extensión Extension Pack for Java, abre la carpeta del proyecto y dale Run a
`src/main/java/com/kolab/KolabApplication.java`. Después abre http://localhost:8080.

La primera vez la base se llena sola con datos de ejemplo.

## Cuentas de ejemplo

    cliente@kolab.pe / kolab1234
    experto@kolab.pe / kolab1234

Todas las personas de `src/main/resources/ejemplos/personas.json` entran con `kolab1234`.

## Mientras se desarrolla

Al pie de la pantalla de ingreso están las cuentas de ejemplo y dos enlaces:

- reiniciar datos: borra todo y vuelve a cargar los ejemplos. Sirve cuando cambias un JSON de
  `ejemplos` o cuando la base quedó desordenada.
- cargar ejemplos: los carga solo si la base está vacía.

Para recuperar una contraseña, en desarrollo la misma pantalla muestra el enlace para cambiarla. En el
servidor el enlace llega al correo, enviado con la API de Brevo.

Nada de esto existe en el servidor. Depende de `KOLAB_DESARROLLO`, que solo deja puesto
`instalar-base.cmd`.

## Pruebas

    mvnw.cmd test

Corren contra H2 en memoria con las mismas migraciones, así que no necesitan PostgreSQL.

Cada clase de prueba lleva una etiqueta con su tipo, y se puede correr un tipo solo:

| Tipo | Qué prueba | Ejemplo | Comando |
|---|---|---|---|
| Unitaria | Una clase sola, sin levantar Spring; con Mockito cuando depende de otras | `UsuarioServiceImplTest` | `mvnw.cmd test -Dgroups=unitaria` |
| Controlador | Un controlador con MockMvc: ruta, vista y validaciones, con los servicios simulados | `CuentaControllerTest` | `mvnw.cmd test -Dgroups=controlador` |
| Integración | La aplicación completa contra H2: servicios, base y pantallas juntos | `FlujoPrincipalTest` | `mvnw.cmd test -Dgroups=integracion` |
| Seguridad | Ingreso, bloqueo por intentos, CSRF, lo ajeno, redirecciones y política de contenido | `SeguridadTest` | `mvnw.cmd test -Dgroups=seguridad` |

Una sola prueba: `mvnw.cmd test -Dtest=UsuarioServiceImplTest#nuncaGuardaLaContrasenaEnClaro`.

Reporte en HTML, con el total, los fallos, las omitidas y la duración:

    mvnw.cmd surefire-report:report

Queda en `target/reports/surefire.html`. GitHub Actions lo arma en cada Pull Request y lo guarda
como artefacto `reporte-de-pruebas`, en la página de la ejecución.

## Análisis de seguridad del código

SpotBugs con las reglas de seguridad de FindSecBugs revisa el código compilado:

    mvnw.cmd compile spotbugs:check

Lista cada aviso en la consola y termina en `BUILD FAILURE` mientras quede alguno. Para verlos uno por
uno, con el código al lado:

    mvnw.cmd spotbugs:gui

La primera vez encontró 121 avisos:

- 10 de saltos de línea en el log (`CRLF_INJECTION_LOGS`): un dato con un salto de línea podía
  escribir una línea falsa en el log. Es el único riesgo real. Se arregló en `logback-spring.xml`, que
  cambia cualquier salto de línea del mensaje por `_`, y lo cuida `BitacoraSinLineasFalsasTest`.
- 47 de rutas públicas (`SPRING_ENDPOINT`): solo informan qué rutas atiende cada controlador. Quién
  puede entrar a cada una lo decide `SecurityConfig` y lo prueba `SeguridadTest`.

Esos dos quedan excluidos en `spotbugs-exclude.xml`, cada uno con su razón. En la versión 0.4.0 quedan
75, y ninguno se puede aprovechar desde afuera:

- 63 de objetos que se pueden modificar desde afuera (`EI_EXPOSE_REP` y `EI_EXPOSE_REP2`): las
  entidades y los registros reciben y devuelven listas y fechas sin copiarlas. Es un aviso de diseño;
  ningún dato de la persona llega a esos objetos sin pasar por los formularios.
- 2 de manejo de Unicode (`IMPROPER_UNICODE`) en `HistorialServiceImpl`: pasa a minúsculas lo que busca
  el administrador para encontrarlo sin importar mayúsculas. Solo filtra lo que se muestra, no decide
  ningún permiso.
- 10 de estilo: `toLowerCase` sin indicar el idioma (3), un `SecureRandom` que se crea para usarlo una
  sola vez (sigue siendo seguro; el aviso es de rendimiento), un posible nulo en `MensajeController`,
  una excepción en el constructor de `Fotos`, dos de `UsuarioAutenticado` (`equals` y
  `serialVersionUID`), la ruta `/` con la que `MonitoreoServiceImpl` lee el disco del servidor y el
  `throws Exception` de `ManejoDeErrores`, que le devuelve a Spring los errores que él sabe responder.

## Stack

Java 21, Spring Boot 3.5, Thymeleaf, Spring Security, Spring Data JPA, PostgreSQL, Flyway y Maven.
Logback y Spring Boot Actuator con Micrometer para el monitoreo, y la API de Brevo para el correo.
CSS propio. En el servidor, Azure App Service y Azure Database for PostgreSQL.

## Mapa del código

El código está ordenado por capas. Las carpetas de Java están en `src/main/java/com/kolab/`.

| Carpeta | Qué contiene | Ejemplo |
|---|---|---|
| `controlador/` | Una clase por pantalla: recibe el pedido, llama al servicio y elige la vista | `SolicitudController` |
| `servicio/` | Las interfaces de lo que hace la aplicación | `SolicitudService` |
| `servicio/impl/` | Las implementaciones de esas interfaces y las piezas que arman sus resultados, como el envío de correos con Brevo | `SolicitudServiceImpl`, `CorreoServiceImpl` |
| `servicio/excepcion/` | Los errores del negocio que lanzan los servicios | `RecursoNoEncontradoException` |
| `dao/` | El acceso a los datos: repositorios de Spring Data JPA y lo que no es de una tabla, como el estado de la base y el archivo de log | `SolicitudRepository`, `ArchivoDeLog` |
| `modelo/entidad/` | Las tablas como clases JPA y sus estados | `Solicitud` |
| `modelo/dto/` | Formularios y datos que llegan a las vistas | `SolicitudForm` |
| `seguridad/` | Ingreso, permisos, bloqueo por intentos, sesión suspendida y bitácora | `SecurityConfig` |
| `configuracion/` | Configuración web, las tareas programadas (cron) y la carga de datos de ejemplo en desarrollo | `WebConfig`, `TareasProgramadas` |
| `util/` | Piezas compartidas: fechas, fotos, Excel, código público | `Tiempo` |
| `src/main/resources/templates/` | Las vistas en Thymeleaf | `solicitud/detalle.html` |
| `src/main/resources/db/migration/` | Las migraciones de Flyway, que crean la base | `comun/V7__solicitud_oferta_servicio_mensaje_calificacion.sql` |

Las pruebas siguen las mismas carpetas en `src/test/java/com/kolab/`. Las que recorren varias capas
a la vez, como `FlujoPrincipalTest` y `SeguridadTest`, están en la raíz.

## Cómo trabaja el equipo

Ramas:

    main                versiones publicadas, con su etiqueta
    develop             lo que ya está terminado y se integra
    feature/<tarea>     una por Issue, sale de develop
    release/<versión>   para cerrar una versión

Nadie sube directo a `main` ni a `develop`. Cada tarea es un Issue, su rama sale de `develop` y
vuelve por Pull Request con al menos una aprobación. Las fusiones se hacen con commit de fusión,
para que el historial muestre qué entró junto.

Las pruebas corren solas en cada Pull Request (`.github/workflows/pruebas.yml`); si fallan, no se
fusiona.

Las versiones siguen el versionado semántico y cada una se anota en
[CHANGELOG.md](CHANGELOG.md).
