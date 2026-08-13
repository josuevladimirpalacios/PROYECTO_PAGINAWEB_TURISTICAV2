# 🌋 Portal Turístico de El Salvador

Sitio web estático multi-página que presenta los principales destinos turísticos, la gastronomía típica y un formulario de contacto del país. Desarrollado únicamente con **HTML5 semántico** y **CSS3 puro** (Grid, Flexbox, variables CSS y media queries), sin frameworks ni empaquetadores.

---

## 👥 Integrantes

| N.º | Nombre completo | Carnet / Matrícula |
|-----|-----------------|--------------------|
| 1   | _(Nombre del integrante 1)_ | _(Colocar carnet)_ |
| 2   | _(Nombre del integrante 2)_ | _(Colocar carnet)_ |
| 3   | _(Nombre del integrante 3)_ | _(Colocar carnet)_ |
| 4   | _(Nombre del integrante 4)_ | _(Colocar carnet)_ |

---

## 📝 Descripción del tema

El portal tiene como objetivo mostrar **El Salvador** como destino turístico. Incluye:

- **Inicio (`index.html`):** banner de bienvenida (hero) y 3 tarjetas destacadas: Cultura, Playas y Volcanes.
- **Destinos (`destinos.html`):** catálogo de 4 destinos imperdibles: Ruta de las Flores, Surf City (El Tunco), Volcán de Santa Ana y Suchitoto.
- **Gastronomía (`gastronomia.html`):** 4 platillos típicos con sus ingredientes y la mejor hora para degustarlos.
- **Contacto (`contacto.html`):** formulario estilizado y datos de contacto con un contenedor visual tipo mapa.

Todas las páginas comparten el mismo `<header>` con navegación funcional y el mismo `<footer>` con enlaces rápidos, redes sociales ficticias y derechos reservados.

---

## 📂 Estructura del proyecto

```
portal-proyecto/
├── index.html
├── destinos.html
├── gastronomia.html
├── contacto.html
├── css/
│   └── estilos.css
└── README.md
```

---

## 🚀 Cómo abrir el sitio web localmente

No se necesita ningún servidor ni instalación de dependencias:

1. Descarga o clona la carpeta `portal-proyecto` en tu computadora.
2. Abre la carpeta con el explorador de archivos.
3. Haz **doble clic sobre el archivo `index.html`** (o clic derecho → *Abrir con* → tu navegador favorito: Chrome, Edge, Firefox, etc.).
4. Navega entre las páginas usando el menú superior (Inicio, Destinos, Gastronomía, Contacto).

> 💡 **Opcional:** si usas Visual Studio Code, puedes instalar la extensión *Live Server* y hacer clic derecho sobre `index.html` → *"Open with Live Server"*.

---

## 🛠️ Tecnologías utilizadas

- **HTML5 semántico:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
- **CSS3 puro:** CSS Grid, Flexbox, variables en `:root`, transiciones, hover effects y diseño *Mobile-First* con `@media` queries.
- **Google Fonts:** tipografía *Poppins*.
- **Imágenes:** fotografía gratuita de Pexels (enlazada por URL, no requiere descarga).

---

## 🎨 Paleta de colores

| Color           | Valor      | Uso                     |
|-----------------|------------|-------------------------|
| Azul El Salvador| `#0047AB`  | Botones, enlaces, acentos |
| Azul Marino     | `#002B66`  | Títulos, footer, overlays  |
| Dorado / Arena  | `#D4AF37`  | Badges, detalles, botones CTA |
| Fondo Claro     | `#F4F6F9`  | Fondo general del sitio  |
| Blanco          | `#FFFFFF`  | Tarjetas, header, texto  |

---

## 📌 Notas

- El formulario de contacto es estático (no envía datos reales); está listo para conectarse a un backend en el futuro.
- Las redes sociales y el teléfono son ficticios, como se solicitó.
- Proyecto académico. Hecho con ❤️ en El Salvador 🇸🇻
