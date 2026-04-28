# projects-app

Una aplicación web inspirada en un clon de Notion, desarrollada con Vue 3, TypeScript y Tailwind CSS para gestionar y explorar proyectos de forma interactiva.

## Descripción general

Este proyecto es un clon de Notion enfocado en el aprendizaje de conceptos de Vue. Muestra una interfaz moderna de administración de proyectos con rutas, estado global y componentes reutilizables. Incluye vistas principales para listar proyectos, visualizar detalles individuales y controlar la navegación desde una barra lateral.

## Tecnologías

- Vue 3
- TypeScript
- Vite
- Tailwind CSS
- DaisyUI
- Pinia
- Vue Router
- Vitest

## Requisitos previos

- Node.js 18 o superior
- npm 10 o superior

## Guía de inicio rápido

Instala dependencias:

```sh
npm install
```

Inicia el servidor de desarrollo:

```sh
npm run dev
```

Construye el proyecto para producción:

```sh
npm run build
```

Ejecuta las pruebas unitarias:

```sh
npm run test:unit
```

## Conceptos aprendidos

- Slots: uso de slots en componentes Vue para crear plantillas flexibles y reutilizables.
- DaisyUI: integración de componentes de interfaz con Tailwind CSS mediante DaisyUI.
- Pinia: gestión del estado global y pruebas de stores con Pinia.
- Pinia testing: cobertura de pruebas unitarias en stores para garantizar el comportamiento esperado.

## Estructura del proyecto

- `src/`
  - `main.ts` → punto de entrada de la aplicación.
  - `App.vue` → componente raíz.
  - `modules/`
    - `common/` → componentes compartidos y utilidades.
    - `projects/` → vistas, layouts, store y componentes específicos de proyectos.
- `public/` → activos públicos.
- `tests/` → pruebas unitarias y mocks.
- `package.json` → scripts y dependencias.
- `vite.config.ts` → configuración de Vite.
- `tailwind.config.js` → configuración de Tailwind CSS.
- `vitest.config.ts` → configuración de pruebas.
