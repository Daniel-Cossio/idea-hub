---
  id: 002
  slug: 002-dcss-ui
  title: dcss-ui — Design System & UI Kit Web Minimalista
  status: done
  priority: high
  tags:
    - ui
    - design-system
    - css
    - vanilla-js
    - web-components
    - frontend
    - library
  target_stack:
    - HTML5
    - CSS3 Custom Properties
    - JavaScript Vanilla
    - ESM / Standalone CDN
  repo_path: /home/ubuntu/Documentos/git/dcss-ui
  app_url: 
  created_at: 2026-11-09 03:02:25.277434+00:00
  updated_at: 2026-11-13T01:50:35.236873+00:00
  telegram_root_msg_id: None
---

# dcss-ui: Design System & UI Kit Web Minimalista

## 1. Visión y Propósito
`dcss-ui` es una librería gráfica y sistema de diseño UI web minimalista, agnóstico de frameworks, diseñado con enfoque *zero-overhead* y *mobile-first*. Provee una base sólida de tokens de diseño CSS (modo oscuro nativo y modo claro), componentes visuales reutilizables (botones, tarjetas, formularios, tablas, badges) y utilidades interactivas en JavaScript Vanilla (modales, toasts, dropdowns, tabs, toggle de temas) sin dependencias pesadas.

Está pensada para ser consumida de forma híbrida:
1. **Standalone / CDN**: Un archivo `.css` y un `.js` minificados para incluir directamente mediante `<link>` y `<script>` en proyectos FastAPI/Jinja2, HTML estático o micro-apps.
2. **Módulo ESM / NPM**: Importable como paquete con tipado TypeScript para proyectos modernos.

## 2. Requerimientos Funcionales
- **Design Tokens & Temas**: Variables CSS semánticas para colores (fondo, superficie, bordes, primario, acentos, estados), tipografía, espaciado, radios de borde y elevaciones con sombras sutiles.
- **Modo Oscuro / Claro**: Dark mode profundo por defecto optimizado para paneles de control (estilo IdeaHub / X-Bookmarks), con switch reactivo que respeta `prefers-color-scheme` y persistencia en `localStorage`.
- **Componentes CSS Puros**:
  - Botones (`.dcss-btn` en variantes `primary`, `secondary`, `danger`, `ghost`, `outline`, con estados `loading` y tamaños `sm`, `md`, `lg`).
  - Tarjetas y Contenedores (`.dcss-card`, cabecera, cuerpo, pie de página, variante glassmorphism translúcida).
  - Formularios e Inputs (`.dcss-input`, select, textarea, checkbox accesible, switches tipo toggle, grupos de input con iconos).
  - Badges, Chips y Status Dots (`.dcss-badge`, indicadores de estado con pulso).
  - Tablas de Datos (`.dcss-table`, striped, hoverable, responsive con scroll horizontal suave).
  - Layout Utilities (`.dcss-container`, `.dcss-grid`, `.dcss-flex`, `.dcss-stack`).
- **Componentes Interactivos Vanilla JS**:
  - `dcss.toast({ message, type, duration, position })`: Notificaciones emergentes accesibles y auto-descartables.
  - `dcss.modal({ title, content, onConfirm, onCancel })` / Dialog API.
  - Dropdown Menus y Tooltips contextuales.
  - Tabs y acordeones colapsables accesibles con teclado.
  - Drawer / Sidebar colapsable responsivo para navegación móvil.
- **Showcase Interactivo**: Una página demo (`showcase/index.html` o `index.html`) que documenta cada componente, muestra su visualización interactiva y permite copiar los snippets de código con un click.

## 3. Arquitectura Técnica
- **Estructura del Proyecto**:
  ```
  dcss-ui/
  ├── src/
  │   ├── css/
  │   │   ├── tokens.css
  │   │   ├── reset.css
  │   │   ├── buttons.css
  │   │   ├── cards.css
  │   │   ├── forms.css
  │   │   ├── tables.css
  │   │   ├── badges.css
  │   │   ├── layout.css
  │   │   └── index.css
  │   ├── js/
  │   │   ├── theme.js
  │   │   ├── toast.js
  │   │   ├── modal.js
  │   │   ├── dropdown.js
  │   │   ├── tabs.js
  │   │   ├── drawer.js
  │   │   └── index.js
  ├── dist/
  │   ├── dcss.css
  │   ├── dcss.min.css
  │   ├── dcss.js
  │   └── dcss.min.js
  ├── showcase/
  │   ├── index.html
  │   └── app.js
  ├── tests/
  │   ├── test_tokens.test.js
  │   ├── test_toast.test.js
  │   └── test_modal.test.js
  ├── package.json
  ├── vite.config.js
  └── README.md
  ```

## 4. Hitos de Implementación (Milestones)
- **Hito 1**: Fundamentos de Diseño, Tokens CSS y Reset Base (modo oscuro por defecto, toggle a claro, paletas y tipografía).
- **Hito 2**: Catálogo de Componentes CSS (Botones, Tarjetas, Formularios, Badges, Tablas y Utilidades de Layout).
- **Hito 3**: Utilidades Interactivas Vanilla JS (Theme Manager, Toasts flotantes, Modales accesibles, Dropdowns, Tabs y Drawer).
- **Hito 4**: Build System Híbrido (Vite / Rollup bundling hacia `dist/`, ESM + Standalone IIFE/UMD) y Suite de Tests Automatizados.
- **Hito 5**: Showcase Interactivo Documentado (Demo en vivo con explorador de componentes, copia de snippets y validación visual responsive).
---

## 💬 Bitácora de Captura (Telegram Log)
[2026-11-09T03:02:25.277434+00:00] Captura inicial (text): Necesito crear mi propia libreria grafica para mis proyectos
[2026-11-13T01:50:35.236873+00:00] Completado: Repositorio dcss-ui creado en /home/ubuntu/Documentos/git/dcss-ui con los 5 hitos ejecutados y 121 tests pasando al 100%.