# Arquitectura de AlexYah Transportation

La versión larga de la [página principal](../README.es.md): cómo viaja una petición, qué se guarda, cómo falla y qué cambiaría. [Also in English](architecture.md).

## Las tres partes

| Parte | Quién la usa | Qué hace |
|---|---|---|
| Sitio público y páginas de ciudad | Quien busca trabajo de conductor | Aparece en las búsquedas locales y recibe la postulación |
| Panel de contratación | Quien recluta, y el dueño | Mueve a los candidatos por las etapas y vigila cada documento |
| Panel del dueño | El dueño | Ciudades, textos legales, mensajes de contacto, estadísticas y actividad |

Un solo servidor de Express atiende las tres. En el navegador no hay framework ni compilación: cada página es HTML con su propio JavaScript.

## De la postulación a la decisión

```mermaid
flowchart TD
    subgraph Publico["Abierto a cualquiera"]
        City["Página de ciudad<br/>escrita desde la lista de ciudades"]
        Form["Postulación<br/>quince archivos opcionales"]
    end

    subgraph Entrada["Por donde pasa toda postulación"]
        Limit["Límite de peticiones"]
        Files["Revisión de archivos<br/>imágenes y PDF, 10 MB cada uno"]
        Trap["Campo oculto<br/>al bot se le dice que sí y se descarta"]
    end

    subgraph Disco["Disco persistente"]
        Data[("Candidatos<br/>JSON, escritura atómica")]
        Vault[("Documentos<br/>nombres generados,<br/>fuera de la carpeta pública")]
    end

    subgraph Panel["Con sesión"]
        Login["Entrada<br/>bcrypt y límite de intentos"]
        Role{"Rol"}
        Owner["Panel del dueño"]
        Hiring["Panel de contratación"]
    end

    Mail["Correo<br/>si falla, no se pierde nada"]
    Digest["Correo diario<br/>lo que vence en treinta días"]

    City --> Form --> Limit --> Files --> Trap
    Files --> Vault
    Trap --> Data
    Data -.-> Mail
    Login --> Role
    Role -->|dueño| Owner
    Role -->|dueño o quien recluta| Hiring
    Hiring --> Data
    Hiring --> Vault
    Data --> Digest
```

La postulación se guarda primero y los correos salen después: uno al equipo y otro al candidato.

## La vida de un documento

Un documento nunca está solo presente o ausente. Su estado se calcula cuando alguien lo lee, a partir de la fecha en que se pidió y la fecha en que vence.

```mermaid
stateDiagram-v2
    state "Sin pedir" as SinPedir
    state "Por vencer" as PorVencer
    [*] --> SinPedir: se postula sin él
    [*] --> Recibido: lo adjunta al postularse
    SinPedir --> Pedido: quien recluta lo pide
    Pedido --> Atrasado: siete días sin archivo
    Pedido --> Recibido: llega
    Atrasado --> Recibido: llega tarde
    Recibido --> PorVencer: quedan treinta días
    PorVencer --> Vencido: pasa la fecha
    PorVencer --> Recibido: se sube uno nuevo
    Vencido --> Recibido: se sube uno nuevo
```

Ocho de los quince documentos tienen fecha de vencimiento. Esos son los que vigila el correo diario.

## Sesiones y roles

- **Dos cuentas, ninguna tabla de usuarios.** Las contraseñas viven en la configuración del servidor como hashes bcrypt, cada una con su rol. Registro, invitaciones y recuperación de contraseña serían tres subsistemas para dos filas.
- **La sesión viaja en el token.** Es un JWT que dura ocho horas y lleva el rol. El servidor no guarda sesiones, así que no hay nada que almacenar ni limpiar.
- **Cada ruta declara quién puede entrar.** Revisar el token y revisar el rol son dos pasos separados, y cada ruta nombra el suyo. Esconder un botón en la página es una cortesía, nunca la protección.
- **La entrada limita los intentos** y responde lo mismo si el usuario no existe que si la contraseña está mal.

## Los documentos en el disco

- Viven fuera de la carpeta pública. Ninguna dirección sirve uno sin sesión y sin el rol correcto.
- El nombre en el disco es generado. El original queda solo como etiqueta.
- La extensión en el disco sale del tipo aceptado, nunca del nombre que se envió, y al navegador se le pide que no guarde copia.
- Antes de leer o borrar, el servidor revisa que la ruta siga dentro de la carpeta de documentos.
- El documento que se pide se compara con la lista de quince antes de tocar el disco.
- Al subir una versión nueva de un documento de un solo archivo, la anterior se borra, y así no se acumulan copias.

## Qué se valida

Todo en el servidor, contra listas de lo permitido:

- Una etapa desconocida responde 400 y no escribe nada.
- Una dirección de correo mal formada se rechaza antes de guardarla desde el panel o desde el formulario de contacto, y nunca se le envía nada.
- La lista de ciudades tiene que venir con la forma esperada antes de reemplazar a la que está en uso.
- El texto que termina dentro de un correo se escapa como HTML. Al que termina en una cabecera se le quitan los saltos de línea, porque así es como se inyecta una segunda.
- Los dos formularios públicos llevan un campo oculto. El bot que lo llena recibe una respuesta de éxito y se descarta: un error le enseñaría a probar otra cosa.

## Cuando algo falla

- **El correo.** Las postulaciones y los mensajes de contacto se guardan antes de enviar. Un correo fallido queda en el registro y el visitante recibe su confirmación, porque lo importante sí llegó.
- **Una caída a mitad de un guardado.** Cada guardado escribe un archivo temporal y lo renombra sobre el viejo. En el mismo disco, renombrar ocurre entero o no ocurre.
- **Un archivo demasiado grande o de otro tipo.** El visitante recibe un mensaje que se entiende, y el detalle queda en el registro del servidor.
- **Dos guardados en el mismo instante.** Uno puede perderse, porque cada guardado reescribe el archivo completo. Con dos personas no ha pasado. El arreglo es una base de datos, no un candado.

## Páginas de ciudad y buscadores

La lista de ciudades del dueño es la única fuente. De ella el servidor escribe una página por ciudad, el mapa del sitio y los datos que lee Google Empleos. Lo hace al arrancar, una vez por semana y cada vez que se guarda la lista, así que una ciudad nueva no necesita ningún despliegue.

La fecha de publicación de cada ciudad no se mueve. Una versión anterior la renovaba en cada despliegue, y eso les decía a los buscadores que las fechas no significaban nada.

## Despliegue

- Un servicio web de Node.js en Render, sin contenedor.
- Los datos y los documentos viven en un disco montado. Sin él, cada despliegue los borraría. La primera vez que arranca con un disco vacío, el servidor copia los archivos iniciales y no toca nada que ya exista.
- El dominio sin `www` redirige al que lo lleva, y `/index.html` a `/`.
- El correo diario sale de un temporizador dentro del servidor, y una dirección protegida permite que un planificador externo también lo pida. La fecha del último queda guardada, así que nunca sale dos veces en un día.

## Modelo de datos

La forma de los datos, no el esquema real del cliente.

```mermaid
erDiagram
    CANDIDATO ||--|{ DOCUMENTO : "tiene quince"
    DOCUMENTO ||--o{ ARCHIVO : "guarda"
    CANDIDATO ||--o{ ACTIVIDAD : "deja un rastro de"

    CANDIDATO {
        string id
        string contacto "nombre, correo, telefono"
        string lugar "estado y ciudad"
        string etapa "new, reviewing, interview, background, approved, rejected"
        date entrevista "opcional"
        string notas
    }
    DOCUMENTO {
        string tipo "uno de quince"
        boolean recibido
        date pedido "opcional"
        date vence "opcional, ocho de ellos"
    }
    ARCHIVO {
        string guardado "nombre generado"
        string original "solo una etiqueta"
        date subido
    }
    ACTIVIDAD {
        string que
        string quien
        date cuando
    }
```

El modelo de documentos llegó cuando ya había postulaciones reales dentro. Los registros viejos toman la forma nueva al leerlos, así que los dos convivieron sin ventana de migración y sin apagar nada.

## Lo que haría diferente

1. **SQLite en lugar de archivos JSON.** Quita el guardado perdido, le da consultas de verdad a la tabla de documentos y sigue siendo un archivo en el mismo disco. Elegí JSON cuando esto era un sitio web con un formulario de contacto. El alcance cambió y el almacenamiento no lo siguió.
2. **Pruebas.** No hay. El servidor ya se puede cargar sin arrancarlo, y la primera suite probaría cada ruta protegida con cada rol y sin sesión.
3. **Partir el servidor.** Rutas, plantillas de correo, archivos y tareas programadas comparten un solo archivo de unas 1,800 líneas. Está ordenado, pero deberían ser varios.
4. **Almacenamiento de objetos con enlaces de corta vida.** Los documentos dejarían de depender de la máquina donde corre el servidor.
5. **Registros estructurados y avisos de error.** Leer la consola alcanza hoy, y deja de alcanzar el día que nadie esté mirando.
