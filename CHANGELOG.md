# Registro de cambios

Todo lo que cambia en KOLAB se anota aquí. El formato sigue
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones, el
[versionado semántico](https://semver.org/lang/es/).

## [Sin publicar]

### Cambiado

- El README dice la versión y cuántas pruebas hay, sus capturas son las pantallas de hoy (también el
  panel y Monitoreo) y el resumen de SpotBugs tiene los avisos de la versión 0.4.0.
- `ARQUITECTURA.md` describe las carpetas por capa, la carga de ejemplos en `configuracion` y el
  monitoreo y mantenimiento. Todavía hablaba de los paquetes por dominio.

## [0.4.0]

### Agregado

- KOLAB publicado en Azure App Service con PostgreSQL flexible. Cada cambio que entra a `develop` se
  compila y se publica solo con GitHub Actions.
- Pantalla Monitoreo en el panel del administrador: peticiones, errores, memoria, disco y estado de la
  base, con Actuator y Micrometer. El log también se escribe en JSON (`logs/kolab.json`).
- Cada prueba dice su tipo con `@Tag` (unitaria, controlador, integracion o seguridad). Un tipo se corre
  con `mvnw test -Dgroups=<tipo>` y Actions guarda el reporte HTML de las pruebas.
- SpotBugs con FindSecBugs para buscar fallas de seguridad en el código, a mano con
  `mvnw compile spotbugs:check`.
- Pantalla Historial en el panel del administrador: muestra el log de la aplicación (`logs/kolab.json`)
  en una tabla con la hora de Lima, el nivel, de qué parte viene y qué pasó. Se filtra por nivel y
  se busca por texto.
- El log anota quién publica, cancela, oferta, acepta, cierra y califica, con el número de su cuenta.
- Botón para ver la contraseña mientras se escribe, en el ingreso, el registro y el cambio de clave.
- Tarea programada cada hora: anota en el log el estado de KOLAB (peticiones, memoria, disco y base) y
  avisa con WARN si la memoria o el disco pasan del 80 % o si la base no responde. Se ve en el Historial.
- El enlace para poner una contraseña nueva llega al correo, enviado con la API de Brevo. Se configura
  con `KOLAB_BREVO_CLAVE`, `KOLAB_CORREO_REMITENTE` y `KOLAB_URL_PUBLICA`; sin clave no se manda nada.
- `docs/GUIA-DE-USO.md`: cómo se usa KOLAB pantalla por pantalla, con capturas, también el panel del
  administrador.
- `docs/GUIA-DE-INSTALACION.md`: instalar en la PC, variables de entorno, desplegar en Azure, monitoreo y
  mantenimiento.

### Corregido

- Publicar ya no acepta una fecha deseada que ya pasó.
- La hora de lectura de Monitoreo sale en hora de Lima. En el servidor de Azure salía en UTC.
- El Historial lleva el menú del panel del administrador y no el del mercado.
- El Javadoc de `UsuarioService` nombraba una excepción sin su paquete y `mvnw javadoc:javadoc` fallaba.
- Si la página de ingreso quedó abierta más de 30 minutos, al enviar vuelve al ingreso con un aviso en vez de
  mostrar la página de error. Vale para el mercado y para el panel.

### Eliminado

- El perfil `https` para probar con certificado en la PC y su script: el servidor de Azure ya da
  HTTPS.

### Seguridad

- El log cambia cualquier salto de línea del mensaje por `_`: un dato que escribe la persona, como un
  correo con un salto de línea, ya no puede inventar una línea falsa en el log.

### Cambiado

- El código pasa de paquetes por dominio a paquetes por capa: `controlador`, `servicio` (con `impl` y
  `excepcion`), `dao`, `modelo` (`entidad` y `dto`), `seguridad`, `configuracion` y `util`.
- El workflow de Azure tiene nombres en español y compila con `package` en vez de `install`.
- `ARQUITECTURA.md` explica el servidor en Azure y con qué usuario se conecta ahí la aplicación.
- El README enlaza las guías, dice dónde está publicado KOLAB y ya no dice que falta el correo.

## [0.3.2]

### Cambiado

- La clave de las cuentas que arman las pruebas está en una sola constante y no repetida en cada
  clase.

### Seguridad

- Al escribir desde el chat de una solicitud o de un servicio, el formulario solo dice a qué
  pantalla volver y su id. La ruta la arma la aplicación, y cualquier otro valor se queda en la
  conversación.

## [0.3.1]

### Seguridad

- Dependencias subidas a la última versión que funciona con Spring Boot 3.5.16: POI, Commons Lang,
  Log4j, Jackson, el driver de PostgreSQL, Hibernate Validator, Guava y Logback. Spring Framework y
  Spring Security quedan como están.
- Al escribir un mensaje, el destino de vuelta solo se sigue si es una ruta de la aplicación. Uno de
  afuera manda a la bandeja de Mensajes.

## [0.3.0]

### Agregado

- Rol de administrador con su propio ingreso y su panel: cuentas, solicitudes abiertas,
  servicios, comisión del mes y categorías más pedidas, con descarga en Excel.
- Suspender y reactivar cuentas. Una suspendida no entra y si estaba adentro se le corta la sesión.
- Foto opcional en la solicitud (JPG o PNG, hasta 2 MB), revisada por contenido y guardada fuera
  del jar. Sin foto sale la de la categoría.
- Foto de perfil y portada en Editar perfil. Sin portada, la franja de arriba toma el color de la
  foto.
- Vista previa en Publicar y Editar con lo ya escrito y la foto elegida.
- Abrir en Mensajes desde el chat chico, y Visto debajo del último mensaje propio.
- Las propuestas directas sin responder salen arriba con «Para ti», y lo publicado hace menos de
  48 horas lleva «Nuevo».
- Enlaces al perfil de la otra persona desde servicios, mensajes y reseñas.

### Cambiado

- Las pantallas usan todo el ancho. Mensajes tiene la lista a la izquierda y el chat a la derecha.
- El perfil se crea con la cuenta (migración V12 para las que ya había). El directorio solo muestra
  a quien tiene alguna categoría.
- Lo que ofrezco dice qué pasó con cada oferta.
- Los chats chicos usan las mismas burbujas y el mismo botón que Mensajes.
- El fondo de los perfiles es una franja de color según el nombre, no la foto de una categoría.

### Corregido

- La vista previa de Publicar y los chats de las ofertas no funcionaban: sus scripts estaban en la
  plantilla y la política de contenido los bloqueaba. Lo mismo el aviso antes de reiniciar los
  datos en modo desarrollo.
- En el panel, un formulario sin token daba 404 en vez de 403.

### Seguridad

- Los perfiles van por un código público al azar y no por el id de la base, que dejaba recorrer
  las cuentas una por una. Por id responde 404.
- Sin `'unsafe-inline'` en la política de contenido. Hay pruebas que fallan si vuelve un `style=`,
  un script escrito en la plantilla o un atributo `on*`.
- Pruebas de seguridad de punta a punta: rutas privadas, cosas ajenas, CSRF y bloqueo por intentos.
- Tomcat 10.1.61.

## [0.2.0]

### Agregado

- Flujo principal completo contra PostgreSQL: crear cuenta, ingresar, recuperar la contraseña,
  declarar qué sabe hacer cada uno, editar el perfil, publicar una solicitud con su precio,
  explorar con filtros, ofertar, aceptar o rechazar, conversar dentro de la oferta, cerrar el
  servicio y calificarse. Ninguna pantalla lee datos de archivos.
- Mi resumen: cómo le va a cada persona de los dos lados de su cuenta, calculado al consultar.
- Descarga de Mi resumen en Excel, con una hoja por cada lado y los montos como número.
- Registro de los eventos de las cuentas en `logs/kolab.log`, que rota por día y por tamaño y
  guarda catorce días. Van al logger `kolab.seguridad`: ingreso correcto y fallido, cuenta
  bloqueada, pedido de enlace de recuperación, cambio de contraseña y pedidos de algo ajeno. El
  correo se escribe enmascarado y nunca se registra una contraseña ni un enlace.
- Bloqueo del ingreso tras cinco intentos fallidos seguidos con el mismo correo, por quince
  minutos. Se levanta solo. El mensaje al usuario es el mismo de siempre, así que no revela si la
  cuenta existe.
- Cabeceras de seguridad: política de contenido, `X-Content-Type-Options`, `Referrer-Policy`,
  bloqueo de marcos y HSTS. Las pantallas de error dejaron de mostrar la traza y el mensaje de la
  excepción.
- Perfil `https` para levantar la aplicación en el 8443 con un certificado local, que crea
  `scripts/crear-certificado-local.ps1` y no entra al repositorio.
- OWASP Dependency-Check y versions-maven-plugin, los dos para correr a mano, sin colgarse de la
  compilación de todos los días.
- Base de datos con dos roles separados: uno migra y otro es el que usa la aplicación, que no
  puede borrar tablas.

### Cambiado

- Las herramientas de desarrollo (reiniciar la base y cargar los ejemplos) solo existen con el
  modo desarrollo encendido y solo responden desde la propia máquina.
- El armado del nombre de archivo de una foto y de las iniciales de una persona pasó a Commons
  Lang, en vez de normalizar el texto a mano.
- Las pruebas dejaron de depender de cómo está configurada la máquina: antes fallaban en toda PC
  que hubiera corrido el instalador.
- Se quitaron los métodos y las reglas de estilo que ya no usaba nadie.
