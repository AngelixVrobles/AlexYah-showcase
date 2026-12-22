# AlexYah Transportation — Plataforma de reclutamiento de conductores y ATS

Plataforma web en producción para una empresa de transporte escolar de estudiantes con
necesidades especiales, que opera en California, Missouri, Nevada, Oregon y Washington. Hace
tres trabajos: captar conductores mediante SEO local programático, recibir su postulación con
hasta 15 documentos de respaldo, y gestionar el proceso de contratación y el cumplimiento
documental desde un panel privado.

**En vivo:** https://www.alexyah.com · **Estado:** en producción, con mantenimiento mensual
**Stack:** Node.js · Express 5 · frontend en JS vanilla (sin framework ni bundler) · persistencia en JSON sobre disco · SMTP

![Pipeline de contratación](screenshots/04-pipeline.png)

> **Sobre el código fuente.** El código es privado: procesa identificaciones oficiales,
> certificados médicos y documentación de verificación de antecedentes de personas reales.
> Este documento está escrito para ser verificable sin él: toda afirmación arquitectónica que
> sigue es observable desde la superficie HTTP del sistema en vivo, y las capturas salen del
> sistema corriendo, con datos ficticios sembrados.

---

## El problema

El transporte escolar de estudiantes con necesidades especiales es un negocio de cumplimiento
disfrazado de negocio de conducción. Cada conductor debe mantener un conjunto de credenciales
—licencia, examen médico DOT, prueba de TB, prueba antidoping, Live Scan, CPR, pull notice— y
varias de ellas **vencen**. Una credencial vencida en un conductor activo no es papeleo: es un
vehículo que legalmente no puede transportar estudiantes esa mañana.

Antes de este sistema, la empresa reclutaba desde una bandeja de Gmail. Las postulaciones
llegaban como adjuntos. Responder "¿a cuál de nuestros candidatos le falta la prueba de TB?"
significaba desplazarse por el correo. Responder "¿a quién se le vence el examen DOT el mes que
viene?" significaba acordarse.

La plataforma reemplaza eso con tres piezas conectadas:

| Pieza | Para quién | Trabajo |
|---|---|---|
| Sitio público + páginas de empleo por ciudad | Conductores candidatos | Ser encontrable en búsqueda local y convertir a postulación |
| Embudo de postulación | Conductores candidatos | Recoger datos de contacto + hasta 15 documentos de una sola vez |
| Panel de contratación (ATS) | Dueño + reclutador | Mover candidatos por etapas y controlar el estado y vencimiento de cada documento |

---

## Flujo de extremo a extremo

```mermaid
flowchart TD
    subgraph Publico["Superficie pública (sin autenticar)"]
        SEO["/jobs/{ciudad}-{estado}.html<br/>generadas desde cities.json"]
        Home["Landing"]
        Form["driver-registration.html<br/>15 campos de archivo"]
    end

    subgraph Ingesta["POST /upload"]
        RL["Rate limit<br/>20 req / 15 min"]
        MV["Validación multer<br/>whitelist de tipo · 10 MB/archivo · campos conocidos"]
        HP["Campo honeypot<br/>al bot se le acepta y se descarta"]
    end

    subgraph Almacen["Persistencia (disco persistente)"]
        Files[("UPLOADS_DIR<br/>nombres generados<br/>fuera del web root")]
        JSON[("DATA_DIR/applications.json<br/>escritura atómica: tmp + rename")]
    end

    subgraph Correo["SMTP — si falla, no bloquea"]
        M1["Notificación al equipo<br/>+ adjuntos"]
        M2["Confirmación al candidato"]
    end

    subgraph Panel["Panel autenticado"]
        Login["POST /api/admin/login<br/>bcrypt · 5 intentos/min"]
        JWT{"JWT<br/>rol: admin o recruiter<br/>expira en 8h"}
        Admin["/admin — dueño<br/>contenido · mensajes · stats · actividad"]
        Hiring["/hiring — reclutador<br/>pipeline · documentos · compliance"]
    end

    subgraph Decision["Ciclo de contratación"]
        Stage["Etapa: new → reviewing → interview<br/>→ background → approved o rejected"]
        Docs["Estado por documento<br/>idle → requested → overdue → received"]
        Serve["GET .../docs/:key/file<br/>con rol · con verificación de contención de ruta"]
        Notify["Email de etapa al candidato<br/>solo si el reclutador lo pide"]
    end

    Cron["POST /api/cron/expiry-digest<br/>x-cron-secret · idempotente por día"]

    SEO --> Form
    Home --> Form
    Form --> RL --> MV --> HP
    MV --> Files
    HP --> JSON
    HP -.-> M1
    HP -.-> M2

    Login --> JWT
    JWT -->|rol admin| Admin
    JWT -->|rol admin o recruiter| Hiring
    Hiring --> Stage --> Notify
    Hiring --> Docs --> Serve
    Serve --> Files
    Stage --> JSON
    Docs --> JSON

    Cron --> Docs
    Cron -.->|credenciales que vencen en 30d| M1
```

### Ciclo de vida de un documento

La parte que carga el valor de negocio real. Un documento nunca es solo presente/ausente: tiene
un estado que se **deriva al leer**, nunca se almacena, y por eso no puede quedar desincronizado:

```mermaid
stateDiagram-v2
    [*] --> idle: se crea la postulación
    [*] --> received: lo adjunta al postularse
    idle --> requested: el reclutador lo solicita
    requested --> overdue: pasan 7 días sin nada
    requested --> received: el candidato responde, el reclutador lo sube
    overdue --> received: llega tarde
    received --> expiring: vence dentro de 30 días
    expiring --> received: se sube el reemplazo
    received --> [*]: archivo borrado (higiene de PII)

    note right of overdue
        Se deriva de requestedAt + 7d,
        no se persiste — sin flags obsoletos.
    end note
    note right of expiring
        Alimenta el digest diario
        de las 8 credenciales que vencen.
    end note
```

---

## Decisiones técnicas

Escritas como decisiones con su costo, no como lista de funcionalidades. Donde una decisión
tiene un costo conocido, el costo está declarado.

### Autenticación y manejo de sesión

**Dos cuentas, sin tabla de usuarios.** Las credenciales vienen de variables de entorno como
hashes bcrypt (`ADMIN_PASSWORD_HASH`, `RECRUITER_PASSWORD_HASH`) con un rol asociado. No hay
tabla de usuarios, ni registro, ni flujo de recuperación de contraseña.

*Por qué:* el sistema tiene exactamente dos operadores humanos, el dueño y una reclutadora. Una
tabla de usuarios, un flujo de invitación y uno de recuperación serían tres subsistemas
mantenidos para dos filas. *Costo:* agregar un tercer operador exige cambiar una variable de
entorno y redesplegar. Es el trade correcto a este tamaño y el equivocado con diez operadores;
la ruta de migración es una tabla `users` con el mismo claim `role`, y nada más cambia.

**JWT sin estado, expiración de 8 horas, rol en el claim.** Se verifica en cada request; el
guard de rol corre como middleware separado después de la verificación, de modo que cada ruta
declara su propio requisito (`requireAdmin` vs `requireHiringAccess`) en lugar de inspeccionar
el token por dentro.

*Por qué sin estado:* no hay almacén de sesiones en la arquitectura, y montar Redis para dos
usuarios no se justifica. *Costo:* no hay revocación del lado del servidor — un token robado
vale hasta que expira. Las 8 horas son el punto medio entre "la reclutadora inicia sesión una
vez por turno" y el radio de daño. Si la revocación se vuelve necesaria, un claim de versión
comparado contra un contador es el arreglo más barato que conserva el diseño.

**`sessionStorage`, no `localStorage`.** El token muere con la pestaña en vez de quedarse en el
perfil del navegador. Para una herramienta interna que se usa en la máquina donde toque, una
huella más corta es el valor por defecto más barato.

*Costo:* ambos son legibles desde JavaScript, así que esto acorta la ventana, no detiene el XSS.
La respuesta correcta es una cookie `httpOnly` con tokens CSRF, que la arquitectura de frontend
estático encarecía más de lo que valía en su momento. Está en el roadmap y no pretendo lo
contrario.

*Una arista que vale la pena nombrar:* los dos paneles guardan su token bajo la misma entrada de
`sessionStorage`, así que una reclutadora que llegue a `/admin` rebota por el dashboard del
dueño, la rechaza el guard de rol y termina en una pantalla de login — habiendo perdido de paso
su sesión del panel de contratación. Es un arreglo de dos líneas (claves separadas por panel)
que encontré automatizando capturas, lo que es un buen argumento a favor de la suite de pruebas
del roadmap.

**El login tiene rate limit de 5 intentos por minuto** y devuelve un único error genérico tanto
para usuario inexistente como para contraseña incorrecta.

### Almacenamiento y protección de documentos

**Los archivos viven fuera del web root.** `UPLOADS_DIR` no está bajo `public/` ni se monta como
estático. No existe URL que sirva un documento de un candidato sin un JWT válido y una
verificación de rol. Los archivos se guardan con nombres generados (timestamp + aleatorio); el
nombre original se conserva solo como metadato de visualización.

**Toda lectura de archivo verifica contención de ruta.** El nombre almacenado se une a
`UPLOADS_DIR` y se comprueba que la ruta resuelta siga dentro antes de cualquier lectura o
borrado. Las claves de documento se validan contra una lista de los 15 documentos conocidos
definida en el servidor, así que `:docKey` nunca direcciona el sistema de archivos directamente.

**Un diseño que cambió en producción, y por qué.** La versión 1 enviaba los documentos por
correo y luego los borraba del disco — atractivo en el papel: cero PII en reposo. Estaba mal.
Las reclutadoras necesitaban reabrir un documento semanas después durante la revisión de
cumplimiento, y la única copia era un adjunto de correo: es decir, el flujo que se estaba
reemplazando (buscar en Gmail) sobrevivía dentro de la herramienta que venía a reemplazarlo. La
versión 2 retiene los archivos en un vault accesible solo por rutas autenticadas y con control
de rol, y agrega un endpoint explícito de borrado para que la PII se elimine a propósito y no
como efecto secundario.

*Costo:* el sistema ahora guarda PII en reposo y eso hay que defenderlo — de ahí las
verificaciones de contención, el control por rol, la ruta de borrado deliberada, y que los
documentos de archivo único reemplacen (y borren del disco) el anterior en lugar de acumular
copias.

**Límites de subida:** 10 MB por archivo, whitelist de tipo de contenido (imágenes y PDF), solo
nombres de campo conocidos, y límites de cantidad por documento aplicados en el servidor.

### Aislamiento del panel de administración

Dos superficies sobre un mismo backend. `/admin` es el panel del dueño: contenido del sitio,
ciudades, páginas legales, mensajes de contacto, estadísticas, log de actividad y generador de
hashes de contraseña. `/hiring` es el espacio de trabajo de la reclutadora: pipeline, documentos,
entrevistas, matriz de cumplimiento.

El aislamiento se aplica a nivel de ruta, no de interfaz: los tokens con rol de reclutador son
rechazados por toda ruta `requireAdmin`. Una reclutadora no puede leer mensajes de contacto,
editar la política de privacidad ni generar el hash de una contraseña nueva, y ocultar esos
botones en el frontend no es lo que se lo impide.

`robots.txt` bloquea `/admin/` y `/hiring/`. Eso es una medida de SEO para mantener los paneles
fuera del índice — se declara como tal y no forma parte del modelo de seguridad.

### Validación

En el servidor, siempre, contra listas blancas explícitas en vez de rechazar lo malo conocido:

- Las transiciones de etapa se validan contra la lista `STAGES`; una etapa desconocida es un 400,
  no una escritura.
- Las claves de documento se validan contra las 15 conocidas antes de tocar disco o estado.
- El formato de email se valida antes de enviarle algo; el formulario de contacto y el panel además
  rechazan una dirección mal formada antes de guardarla.
- Validación estructural en las escrituras de contenido del admin (las ciudades deben ser un
  objeto de arreglos de strings).
- Un campo honeypot en ambos formularios públicos; el bot que lo llena recibe una respuesta de
  éxito y su envío se descarta — rechazarlo le enseñaría a reintentar de otra forma.

El correo saliente recibe dos tratamientos distintos, porque la amenaza es distinta en cada
sitio. Los valores que se interpolan en el **cuerpo** HTML se escapan como HTML: el riesgo es un
candidato inyectando marcado que se renderiza en el cliente de correo de la reclutadora. Los
valores que acaban en una **cabecera** (asunto, nombre del reply-to) se limpian de CR, LF y
caracteres de control, y la dirección del reply-to se valida antes de construir la cabecera;
escapar HTML no hace nada contra un salto de línea, y un salto de línea en una cabecera es
precisamente cómo se inyecta otra.

### Manejo de errores

**Un fallo de correo nunca pierde un registro entrante.** En los dos formularios públicos el
envío corre dentro de su propio `try`: si el SMTP da timeout, el fallo queda en el log, la
postulación o el mensaje se escribe a disco igual, y el request responde éxito. Perder un
candidato porque el proveedor de correo tosió es un fallo peor que una notificación faltante, y
la notificación es recuperable desde el panel. El contador de correos enviados solo incrementa
cuando el envío realmente sale, así que la métrica no absorbe en silencio los fallos.

**Las escrituras son atómicas.** Las postulaciones, los mensajes y el contenido del sitio se
escriben a un archivo temporal que se renombra sobre el destino, así un crash a mitad de
escritura no puede dejar un archivo de datos truncado: un `rename` es atómico en el mismo sistema
de archivos, un `write` parcial no.

**Un manejador de errores central de Express** convierte los errores lanzados —incluidos los de
multer— en JSON consistente, mapeando subidas demasiado grandes a 413 en vez de un 500 genérico.

**Limitación conocida, dicha sin adornos:** las lecturas y escrituras son read-modify-write sobre
un archivo JSON completo, sin bloqueo. Dos escrituras simultáneas sobre el mismo archivo pueden
perder una. Con dos operadores esto no ha ocurrido y no es la restricción que importa; con más
concurrencia de escritura es lo primero que se rompe, y el arreglo es una base de datos, no un
mutex.

### Despliegue

Servicio web en Render. Proceso Node, `npm install` / `npm start`, sin contenedor. Las
respuestas traen cabeceras de Cloudflare: es el edge propio de Render, no un CDN que yo haya
configurado — el DNS del dominio no está en Cloudflare.

**El disco persistente es obligatorio, no opcional.** `DATA_DIR` y `UPLOADS_DIR` apuntan a un
disco montado; el sistema de archivos del contenedor es efímero, así que sin él cada despliegue
destruiría en silencio todos los registros de postulación y todos los documentos subidos. En el
primer arranque contra un disco vacío el servidor lo siembra con los archivos de datos por
defecto del repositorio, copiando solo lo que falta, para que un disco recién montado arranque
funcionando sin paso manual.

**El SEO es parte del despliegue, no un plugin.** Las páginas por ciudad, `sitemap.xml` y
`robots.txt` se generan desde `cities.json` con un script que el servidor corre al arrancar, cada
semana y cada vez que el dueño guarda la lista de ciudades: una ciudad nueva tiene su página sin
desplegar nada, y la vigencia de las vacantes se mantiene al día de cara a Google Empleos. La
landing saca sus estados y su número de ciudades de la misma lista. El `datePosted` es estable por
ciudad — una versión anterior lo regeneraba en cada build, lo que hacía cambiar el `lastmod` en
cada despliegue y le enseñaba a los crawlers que las fechas no significaban nada.

**Host canónico y URLs limpias:** el dominio pelado hace 301 a `www`, y `/index.html` hace 301 a `/`.

**El trabajo programado** corre a través de un endpoint autenticado (`POST /api/cron/expiry-digest`,
con header de secreto compartido) y no solo desde un timer en proceso, de modo que un
planificador externo es dueño del disparo. El digest es idempotente por día calendario y ese
hecho se persiste, así que un ciclo de reinicios no puede enviarlo dos veces.

**Headers de seguridad** vía Helmet: HSTS, `nosniff`, `X-Frame-Options`, política de referrer y
políticas cross-origin de opener/resource. Verificable con `curl -I https://www.alexyah.com`.

---

## Modelo de datos (alto nivel)

Generalizado: esta es la forma del modelo, no el esquema del cliente.

```mermaid
erDiagram
    APPLICATION ||--|{ DOCUMENT : "tiene 15, uno por credencial exigida"
    DOCUMENT ||--o{ FILE : "0..n archivos guardados"
    APPLICATION ||--o{ ACTIVITY : "rastro de auditoría por candidato"

    APPLICATION {
        string id "timestamp mas sufijo aleatorio"
        string contact "nombre, email, telefono (PII)"
        string location "estado, ciudad"
        enum stage "new, reviewing, interview, background, approved, rejected"
        date interview_at "nullable"
        text notes
        date created
    }
    DOCUMENT {
        string key "una de 15 claves definidas en el servidor"
        bool received
        date requestedAt "nullable, deriva requested y overdue"
        date expiry "nullable, solo para las 8 credenciales que vencen"
    }
    FILE {
        string stored "nombre generado en disco"
        string originalName "solo metadato de visualizacion"
        int size
        string mime
        date uploadedAt
    }
    ACTIVITY {
        string what
        string who "usuario operador"
        date when
    }
```

Dos notas de diseño que valen más que la lista de campos:

**Estado derivado en vez de estado almacenado.** `requested`, `overdue` y `expiring` se calculan
al leer, a partir de `requestedAt` y `expiry`. Persistirlos exigiría un job que los mantenga
verdaderos y garantizaría una clase de bug donde la bandera y la fecha se contradicen.

**Migración aditiva y compatible hacia atrás.** El modelo de ciclo de vida de documentos se
agregó a un sistema que ya tenía postulaciones en vivo. Una función `migrateApplication`
normaliza los registros viejos a la forma actual en el momento de leerlos, así que los registros
v1 y v2 conviven sin ventana de migración ni despliegue con downtime. Colecciones laterales
separadas guardan el contenido del sitio (ciudades, páginas legales), los mensajes de contacto
entrantes, un log global de actividad limitado a 200 entradas, y contadores con desglose diario.

---

## Qué haría diferente hoy

Ordenado por lo que arreglaría primero de verdad.

1. **SQLite en lugar de archivos JSON.** Este es el techo real. Elimina la carrera de
   read-modify-write, da consultas de verdad para las vistas de cumplimiento (hoy son un escaneo
   completo y filtrado en JavaScript) y no cuesta casi nada operativamente: sigue siendo un
   archivo en el mismo disco persistente. Elegí JSON porque el alcance inicial era un sitio de
   marketing con formulario de contacto; el ATS creció encima. El alcance cambió y la decisión de
   almacenamiento no lo siguió, que es la versión honesta de esa historia.

2. **Partir el monolito.** El backend es un solo `server.js` de ~1.800 líneas. Es coherente y
   está ordenado, pero es un archivo haciendo ruteo, autenticación, plantillas de correo, manejo
   de archivos y planificación. Routers por dominio más una capa de servicios, y las plantillas
   de correo fuera del camino del request.

3. **Pruebas.** No hay. La app ya se exporta y está protegida con un flag `NO_LISTEN`
   precisamente para poder importarla desde un test runner: la costura se construyó y nunca se
   usó. Supertest contra la app exportada, empezando por la matriz de autorización: cada ruta
   protegida × cada rol × sin token. Esa es la suite cuya ausencia sí me preocupa.

4. **Content-Security-Policy, y después cookies httpOnly.** El CSP está desactivado porque el
   frontend se apoya en scripts inline y recursos de CDN. Esa es una razón real, no una buena
   razón: el arreglo es mover los scripts inline a archivos externos para poder activar una
   política estricta, y recién entonces mover el token de `sessionStorage` a una cookie
   `httpOnly` con protección CSRF vale su costo.

5. **Almacenamiento de objetos con URLs firmadas de corta vida** (S3/R2) en lugar de disco
   persistente. Desacopla los documentos de la instancia de cómputo, hace el servicio escalable
   horizontalmente, y regala cifrado en reposo y políticas de expiración sin escribir nada de eso.

6. **Validación de archivos por magic bytes.** La aceptación de tipo todavía confía en el
   content-type declarado en la parte del multipart, que lo controla el cliente. Lo que ya no
   puede hacer es cambiar cómo se guarda ni cómo se sirve un archivo: tanto la extensión en disco
   como el `Content-Type` de la respuesta se derivan del tipo validado, y todo lo que quede fuera
   de la whitelist se sirve como descarga. Leer la firma real del archivo es el paso que falta, y
   corresponde al módulo extraído más que a una ruta.

7. **Logging estructurado y seguimiento de errores.** `console.log` y un contador de estadísticas
   no son observabilidad. Pino más Sentry, con IDs de request a lo largo del camino de subida.

---

## Qué vale la pena extraer

Tres piezas de este sistema son lo bastante generales para vivir fuera de él. Van aquí como
diseño, no como paquetes publicados; cuando alguna se extraiga y se pruebe, se enlaza desde aquí.

- **Una máquina de estados para el ciclo de vida documental.** Sin dependencias y sin E/S: dado
  un registro y un reloj, deriva `idle → requested → overdue → received` y detecta credenciales
  por vencer. La idea entera es que esos estados se calculan y nunca se almacenan, de modo que
  una bandera no pueda contradecir a su fecha.
- **Un vault para subidas sensibles.** Middleware de Express para recibir, guardar y servir
  archivos que nunca deben ser públicos: tipo verificado por firma y no por lo que declara el
  cliente, nombres generados, contención de rutas en cada lectura, descarga autenticada, y el
  borrado como operación de primera clase.
- **JWT con guards de rol para equipos pequeños.** No otra librería de JWT, sino el patrón
  concreto de cuentas de operador configuradas como hashes bcrypt desde el entorno, con la
  verificación y la autorización como middlewares separados, para sistemas de dos a cinco
  operadores sin razón para mantener una tabla de usuarios.

---

## Capturas

Todas las capturas son del sistema corriendo con un conjunto de datos ficticios: nombres
inventados, direcciones `@example.com`, teléfonos `555-01xx` y documentos de muestra marcados
"SAMPLE — NOT REAL". **No aparece información de ningún candidato real.**

### El panel de contratación

| Matriz de cumplimiento | Ficha del candidato |
|:---:|:---:|
| ![Matriz de cumplimiento](screenshots/06-compliance.png) | ![Ficha del candidato](screenshots/08-candidate-record.png) |
| 15 documentos × candidato, con el porcentaje en mano por documento y el cuello de botella señalado | Estado derivado de cada documento —vencido de plazo, solicitado, por vencer— y aprobación bloqueada por lo que falta |

| Board | Entrevistas |
|:---:|:---:|
| ![Board](screenshots/05-board.png) | ![Entrevistas](screenshots/07-interviews.png) |

### El sitio público y el panel del dueño

| Landing | Página de empleo por ciudad | Documentos de la postulación | Panel del dueño |
|:---:|:---:|:---:|:---:|
| ![Landing](screenshots/01-landing.png) | ![Página de empleo](screenshots/02-job-page.png) | ![Documentos](screenshots/03-application-documents.png) | ![Panel del dueño](screenshots/09-admin-dashboard.png) |

### La autorización, como salida y no como afirmación

La separación por roles es la afirmación que más vale la pena comprobar, así que va como
respuestas crudas. La misma ruta, tres llamantes:

```console
$ curl -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $RECLUTADOR" /api/admin/messages
403  {"success":false,"error":"Forbidden: insufficient permissions."}

$ curl -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $ADMIN" /api/admin/messages
200  {"success":true,"messages":[ ... ]}

$ curl -o /dev/null -w '%{http_code}' /api/admin/messages
401  {"success":false,"error":"No token provided."}
```

Y el mismo token de reclutador en una ruta que su rol **sí** puede alcanzar:

```console
$ curl -o /dev/null -w '%{http_code}' -H "Authorization: Bearer $RECLUTADOR" /api/admin/applications
200  {"success":true,"applications":[ ... ]}
```

401 sin token, 403 con el rol equivocado, 200 con el correcto — lo decide el middleware de la
ruta, no los botones que dibuja el frontend.

---

## Alcance de mi trabajo

Desarrollador único. Arquitectura, backend, frontend, SEO, despliegue y mantenimiento mensual
continuo. El sistema está en producción y se usa activamente para contratar conductores.

**English version:** [README.md](README.md)

**Contacto:** Angelix Vásquez R. · [GitHub](https://github.com/AngelixVrobles)
