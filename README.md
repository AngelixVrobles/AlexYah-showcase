# AlexYah Transportation

> Plataforma web de transporte escolar para estudiantes de educación especial: sitio corporativo, embudo de reclutamiento de conductores y panel de administración.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![JWT](https://img.shields.io/badge/Auth-JWT-purple)
![Estado](https://img.shields.io/badge/estado-en%20producción-success)

![Vista principal](screenshots/hero.png)

🔗 **Demo en vivo:** https://www.alexyah.com

---

## 📌 Qué es

AlexYah Transportation ofrece transporte seguro para estudiantes de educación especial en California, Florida, Missouri y Texas. Desarrollé su plataforma web completa: un sitio corporativo orientado a conversión, un sistema de registro de conductores con carga de documentos, y un panel de administración para gestionar solicitudes, contenido y métricas.

## ✨ Funcionalidades

- **Sitio corporativo responsive** orientado a captar y convertir conductores.
- **Registro de conductores** con carga de hasta 12 documentos (licencia, seguro, DOT, drug test, etc.) y envío automático por correo.
- **Panel de administración** protegido con autenticación JWT: solicitudes, mensajes, estadísticas, log de actividad y editor de contenido.
- **Páginas SEO por ciudad** generadas automáticamente desde un script de build.
- **SEO técnico**: URLs limpias con redirecciones 301, etiquetas canonical, sitemap y robots dinámicos.
- **Seguridad**: Helmet, rate-limiting, hashing de contraseñas con bcrypt y limpieza de archivos sensibles.
- **Optimización**: favicons generados con Sharp, CSS purgado y minificado.

## 🛠️ Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Backend | Node.js, Express |
| Seguridad | JWT, bcrypt, Helmet, express-rate-limit |
| Correo | Nodemailer |
| Archivos / imágenes | Multer, Sharp, png-to-ico |
| SEO / build | Scripts de generación (jobs, sitemap, favicons) |
| Infraestructura | Render |

## 👤 Mi rol

Diseño y desarrollo **full-stack de principio a fin**: arquitectura, backend, frontend, SEO técnico, despliegue en producción y mantenimiento mensual continuo.

## 📸 Capturas

| Inicio | Registro de conductores | Panel de administración |
|:---:|:---:|:---:|
| ![Inicio](screenshots/1.png) | ![Registro](screenshots/2.png) | ![Admin](screenshots/3.png) |

## 💡 Retos y aprendizajes

- **Manejo seguro de documentos con PII**: los archivos de los aplicantes se procesan y se eliminan del servidor tras enviarse, para no almacenar datos sensibles en disco.
- **SEO programático**: generé landing pages por ciudad desde datos estructurados, con sitemap y canonical automáticos, para captar tráfico local de conductores.
- **URLs limpias en producción**: implementé redirecciones 301 (`/index.html → /`) y canonical para evitar contenido duplicado.

## 📈 Resultados

- Sitio en producción dando servicio a 4 estados.
- Embudo de reclutamiento de conductores funcionando con panel de gestión.

---

### 🔒 Sobre el código fuente

El código fuente es **privado** por tratarse de software de cliente. Con gusto lo muestro en una entrevista o doy acceso de solo lectura bajo solicitud.

### 📬 Contacto

**Angelix Vásquez** · Angelixvrobles1234@outlook.com · [LinkedIn](https://linkedin.com/in/TU-USUARIO)

<!-- 👆 Actualiza el enlace de LinkedIn con tu URL real -->
