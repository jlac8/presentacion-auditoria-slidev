# Presentación: Auditoría de Sistemas

Presentación construida con [Slidev](https://sli.dev/) sobre el proceso de auditoría de sistemas, áreas evaluadas, herramientas y la visión del auditor del futuro.

**Autora:** Tamy Chacón — [linkedin.com/in/tamychacon](https://www.linkedin.com/in/tamychacon)

## Características

- Tema `apple-basic` con estilos personalizados
- Sin animaciones por clic — la barra espaciadora avanza directamente a la siguiente diapositiva
- Logos oficiales de las Big Four (Deloitte, EY, KPMG, PwC) y de las herramientas (Python, Alteryx, SQL, Power BI, Wireshark, Azure, SAP, Qualys, Grafana, HashiCorp Vault)
- Diagramas Mermaid para el proceso y la arquitectura

## Requisitos

- Node.js 18 o superior
- npm o pnpm

## Instalación

```bash
npm install
```

## Ejecutar en modo desarrollo

```bash
npm run dev
```

Abrirá la presentación en `http://localhost:3030`.

## Foto de perfil

> [!IMPORTANT]
> La diapositiva "Mi perfil" espera un archivo en `public/tamy.jpg`.
>
> No puedo descargar tu foto directamente desde LinkedIn (la plataforma bloquea el acceso automatizado). Para agregarla:
>
> 1. Abre tu perfil: <https://www.linkedin.com/in/tamychacon>
> 2. Clic derecho sobre tu foto → **Guardar imagen como…**
> 3. Guárdala como `public/tamy.jpg`
>
> Si no agregas la foto, se mostrará automáticamente un placeholder elegante con tus iniciales "TC".

Ver `public/README.md` para más detalles.

## Atajos de teclado

| Tecla | Acción |
|-------|--------|
| `Espacio` / `→` | Siguiente diapositiva |
| `←` | Diapositiva anterior |
| `o` | Vista de overview |
| `d` | Modo oscuro |
| `f` | Pantalla completa |
| `g` | Ir a diapositiva específica |

## Exportar

**Exportar a PDF:**

```bash
npm run export-pdf
```

**Build estático (HTML):**

```bash
npm run build
```

Los archivos quedarán en `dist/`.

## Estructura

```
.
├── package.json       # Dependencias y scripts npm
├── slides.md          # Contenido principal de la presentación
├── style.css          # Estilos globales personalizados
├── public/            # Imágenes y assets (foto de perfil)
│   └── README.md
├── .gitignore
└── README.md
```

## Personalización

- **Contenido:** edita `slides.md`. Cada diapositiva está separada por `---`.
- **Estilos globales:** edita `style.css`.
- **Estilos por diapositiva:** cada diapositiva tiene su bloque `<style>` propio que solo aplica a esa sección.
- **Tema:** definido en el frontmatter de `slides.md` (`theme: apple-basic`). También están instalados `default` y `seriph`.

## Recursos

- [Documentación de Slidev](https://sli.dev/)
- [Sintaxis Markdown de Slidev](https://sli.dev/guide/syntax.html)
- [Galería de temas](https://sli.dev/themes/gallery.html)
- [Iconos Carbon](https://carbondesignsystem.com/elements/icons/library/) (usados como `<carbon:nombre />`)
