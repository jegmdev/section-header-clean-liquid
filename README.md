# ⚙️ section-header-clean.liquid (Header Limpio con Off-Canvas y CTA Desktop)

Este componente es una sección de **Header (Encabezado)** dinámico para Shopify, diseñado con un enfoque en la simplicidad y la navegación centrada. Utiliza una estructura de tres columnas en escritorio (**Logo | Menú Principal | CTA**) y una arquitectura **Off-Canvas** para el menú móvil.

---

## ✨ Características Clave

* **Diseño Limpio 3 Columnas:** En escritorio, la estructura sigue el formato **Logo - Menú Centrado - Botón CTA a la derecha**.
* **Menú Off-Canvas (Móvil):** El menú principal se transforma en un **menú lateral deslizante** (`Off-Canvas`) al hacer clic en el ícono de hamburguesa, mejorando la usabilidad en pantallas pequeñas.
* **Optimización Móvil (v7):** El **botón de CTA ("COMPRAR AHORA") se oculta automáticamente en dispositivos móviles** (`@media screen and (max-width: 900px)`), priorizando la limpieza del encabezado y el acceso rápido al menú y al logo.
* **Personalización Completa de Estilos:** Todos los colores (fondo, texto, hover, CTA) y el tamaño del logo/fuente del menú son controlables desde el *Schema* (editor de temas).
* **JavaScript Integrado:** La lógica para abrir/cerrar el menú *Off-Canvas* se maneja en un bloque de `<script>` en el mismo archivo Liquid, incluyendo soporte para cierre con la tecla `ESC` y detección en el Editor de Shopify.

---

## 🚀 Estructura y Funcionamiento

El código combina **Liquid** para el contenido y los ajustes, **CSS** para el diseño *responsive* y el estilo *Off-Canvas*, y **JavaScript** para la interactividad del menú móvil.

### 1. Liquid (HTML y Schema)

* **Estructura Principal:** El contenedor (`.header-container`) usa Flexbox para alinear los tres elementos (Toggle Móvil, Logo, Menú, CTA).
* **Navegación:** Utiliza un `link_list` (`{% assign menu = section.settings.menu %}`) para poblar tanto el menú de escritorio (`.header-nav`) como el menú móvil (`.off-canvas-nav`).
* **Botón CTA:** El CTA (`.header-cta-button`) es opcional y se configura con **texto, enlace y colores** desde el *Schema*.

### 2. Estilos (CSS)

| Estilo/Clase | Descripción |
| :--- | :--- |
| **`.header-clean-{{ section.id }}`** | Aplica las **Variables CSS** definidas en el *Schema* (color de fondo, texto, hover, CTA). |
| **`.header-nav`** | Contiene el menú de escritorio, centrado. Se oculta en móvil. |
| **`.header-cta-column`** | Columna derecha que contiene el botón CTA. **Se oculta usando `display: none` en la media query de móvil.** |
| **`@media screen...`** | Reordena los elementos en móvil: **Toggle (1) | Logo (2)**, ocultando el menú de escritorio y el CTA. |
| **`.off-canvas-menu`** | Menú lateral que se desliza desde la izquierda (`left: -100%`). |

### 3. JavaScript (`initMobileMenu`)

La función `window.initMobileMenu(sectionId)` es responsable de la interactividad móvil:

1.  **Apertura:** Añade las clases `is-active` al menú (`#OffCanvasMenu-`) y al *overlay* (`#OffCanvasOverlay-`).
2.  **Cierre:** Remueve las clases `is-active`.
3.  **Usabilidad:** Detiene el *scroll* del cuerpo (`document.body.style.overflow = 'hidden'`) al abrir el menú y añade el *listener* para cerrar con la tecla **`Escape`**.

---

## ⚙️ Ajustes del Schema (Editor de Temas)

| Ajuste | Descripción |
| :--- | :--- |
| **Menú Principal** (`menu`) | Permite seleccionar la lista de enlaces de navegación. |
| **Ancho Máximo del Logo** (`logo_max_width`) | Controla el tamaño de la imagen del logo. |
| **Color de Hover** (`link_hover_color`) | Color que se aplica a los enlaces del menú al pasar el ratón. |
| **Texto/Enlace/Fondo del CTA** | Configuración completa del botón CTA que **solo es visible en escritorio**. |

---

## ⚠️ Instalación

1.  Copia el contenido del Liquid.
2.  Crea un nuevo archivo en la carpeta **`sections/`** de tu tema, llamado `section-header-clean.liquid`.
3.  Pega el contenido.
4.  La sección estará disponible en la interfaz del editor de Shopify para ser añadida.