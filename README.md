# Next.js Starter Structure

Este proyecto es una **estructura base en Next.js** diseñada para iniciar aplicaciones web modernas de forma rápida y organizada.

Incluye una configuración inicial lista para desarrollo con buenas prácticas en estructura de carpetas y componentes reutilizables.

---

##  Estructura del proyecto

```bash
app/
 ├── layout.tsx        # Layout principal
 ├── page.tsx          # Página principal
 ├── globals.css       # Estilos globales

components/
 ├── navbar/           # Componente de navegación
 ├── ActiveLink/       # Link activo reutilizable

public/                # Archivos estáticos
```

---

## Tecnologías utilizadas

* Next.js (App Router)
* React
* CSS Modules
* (Opcional) Tailwind CSS

---

## ▶Instalación y ejecución

Clona el repositorio e instala las dependencias:

```bash
npm install
```

Ejecuta el servidor de desarrollo:

```bash
npm run dev
```

Abre en tu navegador:

```
http://localhost:3000
```

---

##  Desarrollo

Puedes empezar editando:

```bash
app/page.tsx
```

Los cambios se reflejan automáticamente en el navegador.

---

##  Componentes

El proyecto incluye componentes reutilizables como:

* **Navbar**: barra de navegación principal
* **ActiveLink**: manejo de rutas activas

Esto permite escalar fácilmente la aplicación.

---

##  Objetivo

Este proyecto sirve como:

* Base para proyectos en Next.js
* Plantilla para prácticas o aprendizaje
* Punto de partida para aplicaciones más complejas

---

##  Despliegue

Puedes desplegar fácilmente en plataformas como:

* Vercel (recomendado)
* Netlify

---

##  Recursos

* https://nextjs.org/docs
* https://react.dev

---

## Autor

Desarrollado como parte de aprendizaje en desarrollo web full stack.
