# Game of Dreams (GOD)

Plataforma de orientación vocacional para estudiantes de bachillerato y universidad en Colombia. Reúne información, testimonios, proyectos y herramientas de orientación para ayudarles a explorar sus intereses y tomar decisiones sobre su futuro académico y profesional.

![React](https://img.shields.io/badge/React_19-30363D?style=flat-square&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-30363D?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-30363D?style=flat-square&logo=tailwindcss&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-30363D?style=flat-square&logo=firebase&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-30363D?style=flat-square&logo=flask&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-30363D?style=flat-square&logo=mysql&logoColor=white)

## Vista del proyecto

![Página de inicio de Game of Dreams](https://github.com/user-attachments/assets/138f667a-41fd-46d2-a060-80fd66b9070e)

## Repositorios del proyecto

| Componente | Repositorio | Stack |
| --- | --- | --- |
| Frontend | **GODPROYECTO** (este repositorio) | React, Vite, Tailwind CSS, Axios |
| Backend | [GODBACKEND](https://github.com/Juan-Lozano-M/GODBACKEND) | Python, Flask, SQLAlchemy, MySQL |

## Funcionalidades

- Registro, inicio de sesión con correo o Google y recuperación de contraseña mediante Firebase Authentication.
- Perfil del estudiante y gestión de intereses.
- Noticias, proyectos, testimonios y formulario de contacto.
- Chatbot Michael para consultas de orientación vocacional.
- Panel administrativo para gestión de contenido, moderación y estadísticas.
- Editor de noticias con Lexical e integración de imágenes a través del backend y Cloudinary.

## Arquitectura y tecnologías

El frontend es una aplicación SPA que consume una API REST de Flask. Firebase gestiona la autenticación, el backend valida la identidad y almacena los datos en MySQL. La comunicación se realiza con Axios, mediante un interceptor que adjunta el token de autenticación.

| Área | Tecnologías |
| --- | --- |
| Interfaz | React 19, Vite 6, React Router 7, Tailwind CSS 4 |
| Componentes | MUI, Heroicons, Lucide, Framer Motion |
| Contenido | Lexical, Cloudinary |
| Visualización | Recharts |
| Autenticación y API | Firebase Authentication, Axios |
| Despliegue | Netlify (frontend), Render (backend) |

## Instalación local

Requisitos: Node.js 20 o superior, npm y Git.

~~~bash
git clone https://github.com/Juan-Lozano-M/GODPROYECTO.git
cd GODPROYECTO
npm ci
npm run dev
~~~

Abre http://localhost:5173. Para ejecutar el proyecto completo, configura también el [backend de Game of Dreams](https://github.com/Juan-Lozano-M/GODBACKEND/blob/master/flask-backend/README.md).

### Configuración de servicios

- **Firebase:** en [src/firebaseConfig.js](src/firebaseConfig.js), configura un proyecto propio con Firebase Authentication y habilita los proveedores de correo/contraseña y Google.
- **API REST:** la instancia de Axios se define en [src/config/axiosConfig.js](src/config/axiosConfig.js). Actualmente apunta al backend en Render. Para desarrollo local, cambia el baseURL a http://127.0.0.1:5000.
- Mantén las credenciales privadas de Firebase Admin, Cloudinary y los demás servicios exclusivamente en el backend.

### Scripts

~~~bash
npm run dev      # Servidor de desarrollo
npm run build    # Compilación en dist/
npm run preview  # Previsualización del build
npm run lint     # Análisis estático con ESLint
~~~

El frontend no incluye un script de pruebas automatizadas configurado.

## Estructura

~~~text
src/
├── main.jsx               # Rutas de la aplicación
├── App.jsx                # Página de inicio pública
├── LoginMain.jsx          # Layout de autenticación
├── firebaseConfig.js      # Configuración de Firebase
├── config/axiosConfig.js  # Cliente HTTP e interceptores
├── guards/                # Acceso administrativo y recuperación
├── services/              # Consumo de endpoints
├── pages/                 # Vistas públicas, usuario y administración
└── components/
    ├── index/             # Componentes de la página de inicio
    ├── admin/             # Componentes del panel administrativo
    ├── inputs/            # Formularios y editor Lexical
    └── chatbot/           # Asistente Michael
~~~

## Rutas principales

| Ruta | Descripción |
| --- | --- |
| / | Página de inicio |
| /login, /register | Autenticación |
| /login/recoverpassword, /login/resetpassword | Recuperación de contraseña |
| /verify-email | Verificación de correo |
| /dashboard | Panel del usuario |
| /noticiasv, /noticiasv/:slug | Listado y detalle de noticias |
| /proyectosview, /testimonials, /contacto | Proyectos, testimonios y contacto |
| /home, /home/newscreate, /notices, /statics, /projects, /projects/create | Vistas administrativas |

## Autenticación

1. El estudiante inicia sesión en Firebase con correo/contraseña o Google.
2. El frontend envía el ID token de Firebase a /auth/login en el backend.
3. El backend responde con los datos del usuario y su rol; el cliente conserva el token y los datos de sesión en localStorage.
4. Axios adjunta Authorization: Bearer al consumir la API y redirige a /login cuando recibe un 401. El acceso a /home se controla con AdminRoute.

## Despliegue

Netlify compila el proyecto con Vite y utiliza [netlify.toml](netlify.toml) para redirigir las rutas SPA a index.html. El backend se despliega de forma independiente y debe estar configurado para aceptar el origen de la aplicación frontend.

## Asistente Michael

![Chatbot de orientación vocacional](https://github.com/user-attachments/assets/a42ba3f6-d621-4ee8-9247-d7995075cd10)

