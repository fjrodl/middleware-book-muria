# Web del libro - Middleware para Robótica e Inteligencia Artificial

Asignatura: **Middleware para el Diseño de Software en Robots** — Máster Universitario en Robótica e Inteligencia Artificial, Universidad de León.

Sitio estático (una sola página) para presentar los dos volúmenes del libro y sus diapositivas,
pensado para publicarse con **GitHub Pages**.

## Contenido

```
middleware-book-muria/
├── index.html                    Página principal (portada, descripción, diapositivas, cómo citar)
├── styles.css                    Hoja de estilos (paleta rojo/dorado ULE)
├── .nojekyll                     Evita el procesado Jekyll de GitHub Pages
├── img/
│   ├── ule.png                   Logotipo de la Universidad de León
│   ├── book_cover_fundamentos.png Portada del Volumen I
│   ├── book_cover_practicas.png   Portada del Volumen II
│   └── slides/                   Miniaturas de cada capítulo, práctica y apéndice
└── pdf/
    ├── fundamentos.pdf           Volumen I (Fundamentos y Abstracciones)
    ├── practicas.pdf             Volumen II (Implementación y Prácticas)
    └── slides/                   Diapositivas por capítulo, práctica y apéndice
```

## Publicación en GitHub Pages

Sitio publicado automáticamente en:

**https://fjrodl.github.io/middleware-book-muria/**

El despliegue lo ejecuta `.github/workflows/deploy.yml` en cada push a `main`
(flujo «Pages artifact» de GitHub Actions). No se recompila LaTeX: los PDFs
versionados en `pdf/` se publican tal cual.

Para habilitar Pages en un repositorio nuevo: *Settings → Pages → Source:
GitHub Actions* (o vía API con `build_type=workflow`). El archivo `.nojekyll`
garantiza que los ficheros se sirvan tal cual.

## Actualización automática

Los PDFs, portadas y miniaturas se actualizan desde el repositorio privado
`fjrodl/middleware-book-and-agents` mediante el workflow
`.github/workflows/publish-public.yml`. Cada push a la rama `main` del repo
privado compila los dos volúmenes, regenera todas las diapositivas, renderiza
las miniaturas y hace commit/push en este repositorio público. El Volumen II
incluye los capítulos de MRDS, GenoM/GenoM3, ROCK, eCAL, GXF y la ampliación de frameworks
reactivos, cognitivos, industrial/cloud, aprendizaje y control en tiempo real.

## Actualización manual

- **Libro:** sustituye `pdf/fundamentos.pdf` y `pdf/practicas.pdf` por las nuevas compilaciones.
- **Diapositivas:** sustituye los PDF de `pdf/slides/` y regenera las miniaturas en `img/slides/`
  (primera página de cada mazo, en PNG).
- **Portada:** sustituye `img/book_cover_*.png` por las nuevas portadas renderizadas.

## Licencia

El contenido del libro se distribuye bajo **CC BY-NC-ND 4.0**.
