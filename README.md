# 🐦 Twitter Clone

Clon de Twitter hecho con React y React Router: inicio de sesión, publicación de tweets y perfil de usuario, como aplicación de una sola página (SPA). Proyecto del Módulo 6 de mi formación en DEV.F Master Frontend Assisted with AI, desarrollado en junio de 2025 y resubido en este repositorio con la estructura reorganizada.

## ✨ Funcionalidades

- **Navegación entre páginas** con React Router: Inicio, Login, Perfil y página 404.
- **Ruta protegida:** el perfil redirige al login si no hay sesión activa.
- **Feed** con los tweets de todos los usuarios.
- **Perfil** con los tweets propios y cierre de sesión.
- **Estado con hooks** de React (`useState`, `useEffect`).
- **Persistencia en `localStorage`**, sin backend.

## 🔑 Usuarios de prueba

Al abrir la app por primera vez se cargan estos usuarios de demostración:

| Usuario   | Contraseña |
| --------- | ---------- |
| `yoss123` | `1234`     |
| `ana456`  | `abcd`     |
| `luis789` | `qwerty`   |

## 🛠️ Tecnologías

`React 19` `Vite` `React Router` `JavaScript` `CSS3`

## 💻 Ejecutar en local

Necesitas [Node.js](https://nodejs.org/) instalado.

```bash
git clone https://github.com/yo-0ss/twitter-clone.git
cd twitter-clone
npm install
npm run dev
```

La app se abre en `http://localhost:5173`.

## 📁 Estructura

```
src/
├── components/   # Header, ProtectRoute, Usuarios (datos iniciales)
├── pages/        # Home, Login, Profile, NotFound
├── styles/       # CSS por página
├── App.jsx       # Rutas
└── main.jsx
```

## ⚠️ Nota

Proyecto de práctica. El inicio de sesión es **simulado**: los usuarios y contraseñas viven en `localStorage` del navegador, sin backend ni cifrado, por lo que no debe usarse con datos reales.
