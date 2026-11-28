# Reporte Final - Evaluación 2 AWP

<p align="center">
  <img src="public/src/images/uteq.jpg" alt="UTEQ" width="260" />
</p>

## Datos generales

| Campo | Detalle |
|---|---|
| **Asignatura / Evaluación** | Evaluación 2 - Aplicaciones Web Progresivas (AWP) |
| **Profesor** | Ing. José Alberto Delgadillo Gutierrez |
| **Alumno** | Alan Daniel Perez Ramos |
| **Proyecto** | Mi Red Social PWA (UTEQGram) |
| **Fecha** | Noviembre 2026 |

---

## 1. Descripción del proyecto

**Mi Red Social PWA** es una aplicación web progresiva que permite crear y visualizar publicaciones con título, ubicación e imagen. La aplicación funciona con tecnologías web estándar (HTML, CSS, JavaScript), integra Firebase Realtime Database para persistencia remota, Supabase Storage para carga de imágenes, IndexedDB para soporte offline y un Service Worker para caché/background sync.

---

## 2. URL de la aplicación publicada

- **Producción (Firebase Hosting):** https://practicaawp.web.app
- **Consola Firebase:** https://console.firebase.google.com/project/practicaawp/overview
- **Consola Supabase:** https://app.supabase.com/project/wqkvmqgvnujefkzalqha

---

## 3. Repositorio de código fuente

- **Repositorio GitHub:** https://github.com/AlanRamos2212/ProyectAWP.git
- **Rama principal:** `main`

---

## 4. Plataformas y herramientas utilizadas

| Herramienta | Uso | Justificación |
|---|---|---|
| HTML5 / CSS3 / JavaScript | Estructura, estilos y lógica | Estándares web compatibles con navegadores modernos. |
| Material Design Lite (MDL) | UI | Componentes visuales responsivos y rápidos de integrar. |
| Firebase Realtime Database | Base de datos remota | Sincronización en la nube, sencilla para el caso de estudio. |
| Supabase Storage | Almacenamiento de imágenes | Subida de imágenes desde frontend y obtención de URL pública. |
| IndexedDB | Almacenamiento local | Permite consultar/guardar publicaciones sin conexión. |
| Service Worker | Caché y offline | Estrategias de caché y sincronización en segundo plano. |
| Web App Manifest | Instalabilidad PWA | Permite instalación en pantalla de inicio con modo standalone. |
| Firebase Hosting | Despliegue | Hosting con HTTPS y despliegue rápido. |
| Git / GitHub | Control de versiones | Evidencia del código fuente y entrega. |

---

## 5. Parámetros de configuración

### 5.1 Firebase

- **Proyecto:** `practicaawp`
- **Realtime Database URL:** `https://practicaawp-default-rtdb.firebaseio.com`
- **Nodo de publicaciones:** `/post`
- **Lectura:** `GET https://practicaawp-default-rtdb.firebaseio.com/post.json`
- **Escritura:** `PUT https://practicaawp-default-rtdb.firebaseio.com/post/{id}.json`
- **Hosting público:** `public/`

### 5.2 Supabase

- **Project ID:** `wqkvmqgvnujefkzalqha`
- **URL:** `https://wqkvmqgvnujefkzalqha.supabase.co`
- **Bucket:** `imagenes`
- **Subida:** `POST /storage/v1/object/imagenes/{archivo}` con `apikey` y `Authorization: Bearer <publishable/anon key>`
- **URL pública:** `https://wqkvmqgvnujefkzalqha.supabase.co/storage/v1/object/public/imagenes/{archivo}`

### 5.3 Service Worker (`public/sw.js`)

- **Caché estática:** `static-v15`
- **Caché dinámica:** `dynamic-v10`
- **Estrategia Firebase:** Network First con respaldo local.
- **Estrategia estáticos:** Cache First.
- **Background Sync:** etiqueta `sync-new-posts`.

### 5.4 IndexedDB

- **Base de datos:** `post-store`
- **Stores:** `posts`, `sync-posts`
- **keyPath:** `id`

### 5.5 Manifest (`public/manifest.json`)

- **name:** `Mi Red Social PWA`
- **short_name:** `MiRedSocial`
- **start_url:** `/`
- **display:** `standalone`
- **theme_color:** `#3b82f6`
- **background_color:** `#ffffff`

---

## 6. Pruebas realizadas

| Prueba | Resultado | Observación |
|---|---|---|
| Carga del feed | Exitoso | Se obtienen publicaciones desde Firebase y se muestran en la interfaz. |
| Creación de publicación | Exitoso | Se envía título, ubicación e imagen a la base de datos. |
| Subida de imagen a Supabase | Exitoso | La imagen se almacena en el bucket `imagenes` y se guarda su URL pública. |
| Funcionamiento offline | Exitoso | Se consultan datos locales desde IndexedDB cuando no hay red. |
| Sincronización al recuperar conexión | Exitoso | Publicaciones pendientes se envían al volver la conectividad. |
| Instalación como PWA | Exitoso | La app puede instalarse y ejecutarse en modo standalone. |
| Despliegue en Firebase Hosting | Exitoso | Aplicación disponible en https://practicaawp.web.app |

---

## 7. Evidencias

### Evidencia 1
![Evidencia 1](public/src/images/ev.jfif)

### Evidencia 2
![Evidencia 2](public/src/images/ev2.jfif)

### Evidencia 3
![Evidencia 3](public/src/images/ev4.jfif)

### Evidencia 4
![Evidencia 4](public/src/images/ev5.jfif)

### Evidencia 5
![Evidencia 5](public/src/images/evidencia.jpg)

### Evidencia 6
![Evidencia 6](public/src/images/evidencia2.jpg)

---

## 8. Conclusión

La aplicación cumple con los objetivos de la Evaluación 2 AWP: se desarrolló una PWA instalable, con almacenamiento remoto en Firebase, carga de imágenes en Supabase, soporte offline mediante IndexedDB y Service Worker, y despliegue público en Firebase Hosting. El repositorio y la URL de producción permiten validar el funcionamiento del proyecto.