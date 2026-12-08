# Ejemplo1

Aplicación web de bienvenida desarrollada con **Vue 3**, **Vite** y **Bootstrap 5** en JavaScript y HTML.

## Características principales

- **Página de bienvenida personalizada:** muestra el saludo principal para **Ángel** con título dinámico en barra de navegación, tarjeta central y pie de página.
- **Saludo según la hora del día:** calcula automáticamente *Buenos días*, *Buenas tardes* o *Buenas noches* mediante una propiedad computada en Vue.
- **Personalización reactiva:** incluye un campo de texto conectado con `v-model` para cambiar el nombre mostrado en tiempo real y un botón para restablecerlo a `Ángel`.
- **Detalles interactivos:** botón en `WelcomeCard.vue` que alterna una alerta informativa sobre la estructura del proyecto.
- **Diseño responsivo con Bootstrap 5:** utiliza componentes, utilidades, tarjetas, insignias y sistema de rejilla de Bootstrap (`bootstrap.min.css` y `bootstrap.bundle.min.js`).

## Tecnologías utilizadas

- [Vue 3](https://vuejs.org/) (`^3.5.13`) con `<script setup>` en JavaScript
- [Vite](https://vitejs.dev/) (`^5.4.11`) y `@vitejs/plugin-vue` (`^5.1.4`)
- [Bootstrap 5](https://getbootstrap.com/) (`^5.3.3`)

## Estructura del proyecto

```text
Ejemplo1/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js
    ├── App.vue
    └── components/
        └── WelcomeCard.vue
```

## Instalación y ejecución

1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
3. Compila para producción (opcional):
   ```bash
   npm run build
   ```
4. Previsualiza la compilación de producción (opcional):
   ```bash
   npm run preview
   ```
