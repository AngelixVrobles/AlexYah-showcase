<picture><source media="(max-width: 999px)" srcset="screenshots/portada-es-movil.svg"><img src="screenshots/portada-es.svg" width="100%" alt="AlexYah Transportation. Contrata a quienes llevan a la escuela a estudiantes con necesidades especiales: una página por ciudad, la postulación y quince documentos al día. Hecho con Node.js, Express, JavaScript y JWT. En la imagen, se aprueba desde su ficha a una conductora con los quince documentos y aparece en la columna de aprobados del tablero."></picture>

Un conductor con una credencial vencida no puede llevar estudiantes a la escuela esa mañana. La empresa contrataba desde una bandeja de Gmail: las postulaciones llegaban como adjuntos, y saber a quién le faltaba la prueba de tuberculosis era ponerse a buscar correo por correo.

El sitio está en vivo en [www.alexyah.com](https://www.alexyah.com). Lo que se ve aquí es el sistema real con [candidatos inventados](#mi-parte-y-el-código). [Also in English](README.md).

## De la página de empleo al último documento

### Se agrega una ciudad y su página se escribe sola

El dueño la agrega desde el panel y el servidor escribe su página de empleo, con los datos que lee Google Empleos. El sitio tiene 84, en cinco estados.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-ciudades-movil.svg"><img src="screenshots/escena-ciudades.svg" width="100%" alt="Tres teléfonos. El primero enseña el panel del dueño con las cinco ciudades de Nevada. Los otros dos, las páginas que el servidor escribió para Las Vegas y Henderson, cada una con su título y el botón para postularse."></picture>

### Postularse toma un minuto y ningún documento

Bastan el nombre, un contacto y la ciudad. Quien ya tenga los quince documentos puede adjuntarlos, y los demás se piden después de la entrevista.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-postular-movil.svg"><img src="screenshots/escena-postular.svg" width="100%" alt="En el teléfono, la postulación que llenó un candidato inventado, bajo un aviso que dice que toma un minuto y no pide documentos. Al lado, los quince documentos opcionales en tres grupos: conductor, vehículo, y formación y formularios."></picture>

### La lista empieza por quien necesita algo

Un documento atrasado, un mensaje de voz sin respuesta, una entrevista a las 2:30: cada candidato lleva una sola señal. El panel no deja aprobar a nadie con un documento pendiente.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-candidatos-movil.svg"><img src="screenshots/escena-candidatos.svg" width="100%" alt="El panel de selección: cuántas personas hay en cada etapa, los avisos de documentos y la lista, con quien necesita algo primero. La ficha de Denise Okafor está abierta y su aprobación está bloqueada porque le faltan dos documentos."></picture>

### Se pide solo lo que falta

Quien recluta marca los documentos, y el candidato recibe un correo con esa lista y nada más. El otro botón abre los mensajes del teléfono con el texto ya escrito.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-pedir-movil.svg"><img src="screenshots/escena-pedir.svg" width="100%" alt="Denise tiene trece documentos guardados, uno pedido y uno atrasado. La persona de selección marca Safe Ride y W9 y pulsa enviar por correo. Al lado, el correo que recibe Denise, con esos dos documentos en la lista."></picture>

### Quince documentos por conductor, en una tabla

Una fila por persona y una columna por documento. La última fila dice qué papeles están frenando a todo el grupo.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-matriz-movil.svg"><img src="screenshots/escena-matriz.svg" width="100%" alt="La matriz de documentos: catorce personas en filas y quince documentos en columnas, cada casilla recibida, pedida, atrasada, vencida o por vencer. La última fila dice qué parte de cada documento está guardada, y los más bajos son Safe Ride y W9."></picture>

### Cada documento sabe en qué estado está

Nadie marca nada como atrasado. El estado sale de dos fechas cada vez que alguien mira, y el equipo recibe un correo al día con lo que se vence en los próximos treinta.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-vence-es-movil.svg"><img src="screenshots/escena-vence-es.svg" width="100%" alt="Los cinco estados de un documento en una línea: sin pedir, pedido, atrasado a los siete días, recibido y por vencer cuando le quedan treinta días o menos. Debajo, esos estados en la ficha de Denise y el correo diario con tres credenciales que atender."></picture>

## Un servidor y un disco

Un solo proceso de Node.js atiende el sitio público y los dos paneles. Los datos y los documentos viven en un disco persistente que sobrevive a cada despliegue.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-plano-es-movil.svg"><img src="screenshots/escena-plano-es.svg" width="100%" alt="Arriba, el sitio público y los dos paneles. Los tres hablan con un solo servidor de Node.js y, debajo de él, están los datos, los documentos protegidos y el correo."></picture>

## Decisiones técnicas

<details>
<summary><b>Los documentos se quedan, bajo llave</b></summary>
<br>

La primera versión enviaba cada documento por correo y luego lo borraba, para no guardar datos personales. Fue un error: semanas después había que volver a abrir uno, y la única copia estaba en la bandeja que el sistema venía a reemplazar. Ahora cada archivo se guarda con un nombre generado, fuera de la carpeta pública, y solo sale por una ruta que revisa la sesión y el rol.

El coste es tener datos personales que proteger. Por eso borrarlos es un botón aparte y nunca un efecto secundario.
</details>

<details>
<summary><b>Dos cuentas y ninguna tabla de usuarios</b></summary>
<br>

Los paneles los usan dos personas: el dueño y quien recluta. Sus contraseñas viven en la configuración del servidor como hashes bcrypt, cada una con su rol, y cada ruta dice qué roles acepta. La misma petición, hecha por tres:

```console
$ curl -H "Authorization: Bearer $RECLUTA" /api/admin/messages
403  {"success":false,"error":"Forbidden: insufficient permissions."}

$ curl -H "Authorization: Bearer $DUENO" /api/admin/messages
200  {"success":true,"messages":[ ... ]}

$ curl /api/admin/messages
401  {"success":false,"error":"No token provided."}
```

El coste es que una tercera persona pide cambiar la configuración y volver a desplegar. Para diez, sería una tabla.
</details>

<details>
<summary><b>Los estados se calculan, no se guardan</b></summary>
<br>

Pedido, atrasado y por vencer salen de la fecha en que se pidió y de la fecha en que vence, en el momento de leer. Una marca guardada necesitaría una tarea que la mantuviera cierta y, tarde o temprano, contradiría a su propia fecha.

El coste es que cada lectura recorre a todos los candidatos, y a este tamaño no se nota.
</details>

<details>
<summary><b>El correo puede fallar y nadie se pierde</b></summary>
<br>

La postulación se guarda antes de que salga ningún correo. Si el proveedor está caído, el candidato ya está en el panel y el error queda en el registro.

El coste es que un aviso puede no llegar sin que nadie se dé cuenta. Por eso el equipo trabaja desde el panel y no desde la bandeja.
</details>

<details>
<summary><b>Archivos JSON en lugar de una base de datos</b></summary>
<br>

Empezó como un sitio web con un formulario de contacto, y el panel de contratación creció encima. Cada guardado escribe un archivo nuevo y lo cambia por el viejo, así que una caída nunca deja uno a medias.

El coste es que dos guardados en el mismo instante pueden perder uno. Es lo primero que cambiaría, por SQLite en ese mismo disco.
</details>

## Calidad y límites

- Todavía no tiene pruebas automáticas. El servidor ya se puede cargar sin arrancarlo, y la primera suite debería revisar cada ruta con cada rol.
- El panel de contratación está hecho para la computadora. El sitio público y el panel del dueño también funcionan en el teléfono.
- Los mensajes de texto salen del teléfono de quien recluta: detrás del botón no hay un proveedor de SMS.
- Ningún documento se borra solo: alguien tiene que decidirlo.

## Mi parte y el código

Soy su único desarrollador: arquitectura, servidor, interfaz, SEO local, despliegue y mantenimiento mensual. El código es privado porque maneja identificaciones y resultados médicos de personas reales. Las personas de esta página son inventadas, con correos de `example.com` y teléfonos 555; las ciudades sí son las de verdad.

El [documento técnico](docs/arquitectura.md) trae el flujo completo, el modelo de datos, cada validación y lo que haría diferente.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), desarrollador full-stack en República Dominicana.
