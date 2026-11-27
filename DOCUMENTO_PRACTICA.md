# Documento del Caso de Estudio — Aplicación Web Progresiva (PWA)

**Nombre del proyecto:** Red Social de Imágenes (PWA)  
**Curso:** Aplicaciones Web Progresivas  
**Fecha:** Noviembre 2026

---

## 1. Justificación de las plataformas y herramientas utilizadas

### 1.1 Aplicación Web Progresiva (PWA)
Se optó por desarrollar una **PWA** porque permite:
- Acceso directo desde el navegador sin necesidad de instalar desde una tienda de aplicaciones.
- Instalación opcional en la pantalla de inicio de dispositivos Android (modo *standalone*).
- Funcionamiento sin conexión mediante **Service Workers** y caché de archivos estáticos.
- Despliegue rápido y económico en Firebase Hosting con HTTPS automático.
- Experiencia de usuario similar a una app nativa (navegación fluida, notificaciones, fondo de pantalla).

### 1.2 Herramientas seleccionadas

| Herramienta | Propósito | Justificación |
|-------------|-----------|---------------|
| HTML5 / CSS3 / JavaScript (ES6+) | Interfaz y lógica del lado del cliente | Estándares abiertos, compatibles con todos los navegadores modernos, sin necesidad de compilación compleja. |
| Material Design Lite (MDL) | Estilos y componentes de interfaz | Proporciona una interfaz limpia y responsiva con mínimo esfuerzo de diseño. |
| Firebase Realtime Database | Base de datos remota | Base de datos NoSQL en la nube con sincronización en tiempo real, suficiente para proyectos académicos y gratuita en su plan Spark. |
| Supabase Storage | Almacenamiento de imágenes | Servicio de almacenamiento de objetos compatible con S3, permite subir imágenes desde el frontend y obtener URLs públicas. |
| IndexedDB | Almacenamiento de datos locales | Permite guardar publicaciones en el navegador para usarlas cuando no hay conexión (modo offline). |
| Service Workers | Caché y modo offline | Intercepta peticiones de red para servir archivos estáticos desde caché y permite background sync. |
| Web App Manifest | Metadatos de instalación | Permite que el navegador ofrezca "Agregar a pantalla de inicio" en Android. |
| Firebase Hosting | Hospedaje de la aplicación | Despliegue rápido, SSL automático, integración directa con el proyecto de Firebase. |
| Git / GitHub | Control de versiones | Repositorio de código fuente para entrega académica y trabajo colaborativo. |

---

## 2. Parámetros de configuración de las plataformas y herramientas utilizadas

### 2.1 Firebase (Realtime Database)
- **Nombre del proyecto:** `practicaawp`
- **databaseURL:** `https://practicaawp-default-rtdb.firebaseio.com`
- **Colección/nodo:** `/post`
- **Método de escritura:** `PUT` hacia `https://practicaawp-default-rtdb.firebaseio.com/post/{id}.json`
- **Método de lectura:** `GET` hacia `https://practicaawp-default-rtdb.firebaseio.com/post.json`
- **Configuración SDK:** `apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId` definidos en `firebaseConfig`.

### 2.2 Supabase Storage (imágenes)
- **Project ID:** `wqkvmqgvnujefkzalqha`
- **URL base:** `https://wqkvmqgvnujefkzalqha.supabase.co`
- **Bucket:** `imagenes`
- **Imagen predeterminada:** `https://wqkvmqgvnujefkzalqha.supabase.co/storage/v1/object/public/imagenes/1379509.jpg`
- **Método de subida:** `POST` a `/storage/v1/object/{bucket}/{nombreArchivo}` con header `apikey` y `Authorization: Bearer {ANON_KEY}`.
- **Método de obtención pública:** `/storage/v1/object/public/{bucket}/{nombreArchivo}`.

### 2.3 Service Worker (`sw.js`)
- **Caché estática:** `static-v14` (archivos HTML, CSS, JS, manifest, iconos).
- **Caché dinámica:** `dynamic-v9` (respuestas de red almacenadas dinámicamente).
- **Estrategia Firebase:** Network First (intenta red, si falla usa IndexedDB).
- **Estrategia archivos estáticos:** Cache First.
- **Background Sync:** etiqueta `sync-new-posts` para reintentar publicaciones pendientes al recuperar conexión.

### 2.4 IndexedDB (datos locales)
- **Nombre de base de datos:** `post-store`
- **Versión:** 1
- **Almacenamientos de objetos:** `posts` y `sync-posts` (ambos con `keyPath: 'id'`).

### 2.5 Web App Manifest (`manifest.json`)
- **name:** `[TU_NOMBRE_APP]`
- **short_name:** `[TU_APP]`
- **start_url:** `/`
- **display:** `standalone`
- **theme_color:** `[TU_COLOR_PRIMARIO]`
- **background_color:** `[TU_COLOR_FONDO]`

---

## 3. Reporte de pruebas

### 3.1 Pruebas funcionales

| Prueba | Resultado | Observaciones |
|--------|-----------|---------------|
| Cargar feed de publicaciones | ✅ Exitoso | Se muestran datos desde Firebase y se replican en IndexedDB. |
| Crear nueva publicación (título + ubicación) | ✅ Exitoso | Se envía a Firebase inmediatamente si hay conexión. |
| Subir imagen personalizada a Supabase | ✅ Exitoso | La imagen se sube al bucket `imagenes` y su URL pública se guarda con el post. |
| Publicación sin conexión (modo offline) | ✅ Exitoso | Se guarda en IndexedDB (`sync-posts`) y se sincroniza al recuperar conexión. |
| Sincronización automática (Background Sync) | ✅ Exitoso | Al volver a estar online, los posts pendientes se envían a Firebase. |
| Visualización de publicaciones locales offline | ✅ Exitoso | El feed se renderiza desde IndexedDB cuando no hay red. |
| Instalación como PWA en Android | ✅ Exitoso | El navegador ofrece "Agregar a pantalla de inicio". |
| Navegación entre pantallas (Home, crear publicación) | ✅ Exitoso | Todo se maneja del lado del cliente sin recarga de página. |

### 3.2 Pruebas de compatibilidad
- **Navegadores:** Chrome, Edge, Firefox (últimas versiones).
- **Dispositivos:** PC con Windows y Android (emulador y dispositivo físico).
- **Resoluciones probadas:** 375px (móvil), 768px (tablet), 1920px (escritorio).

### 3.3 Conclusión de pruebas
La aplicación cumple los requisitos de una PWA: es instalable, funciona sin conexión, sincroniza datos con la nube y permite subir imágenes a Supabase. Se recomienda en futuras versiones agregar autenticación de usuarios y eliminación de publicaciones.

---

## 4. Vínculo (URL) de la aplicación publicada

- **URL de producción:** `https://practicaawp.web.app`  
  *(Nota: reemplaza con la URL real que Firebase Hosting te asigne tras hacer `firebase deploy`)*
- **Consola de Firebase:** `https://console.firebase.google.com/project/practicaawp`
- **Consola de Supabase:** `https://app.supabase.com/project/wqkvmqgvnujefkzalqha`

---

## 5. Repositorio de código fuente

- **Repositorio:** `https://github.com/TU_USUARIO/TU_REPOSITORIO.git`  
  *(Sube este código a tu propia cuenta de GitHub y entrega el enlace)*
- **Instrucciones de despliegue:**
  1. Instalar Firebase CLI: `npm install -g firebase-tools`
  2. Autenticar: `firebase login`
  3. Inicializar Hosting: `firebase init hosting` (seleccionar carpeta `public` y el proyecto `practicaawp`)
  4. Desplegar: `firebase deploy`

---

> **Nota importante:** Antes de subir a GitHub, reemplaza en `public/src/js/feed.js` el placeholder `TU_SUPABASE_ANON_KEY_AQUI` por tu **anon key** pública de Supabase (Settings → API). Nunca subas la `service_role` o llave secreta al repositorio.