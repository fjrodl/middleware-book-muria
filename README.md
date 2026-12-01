# Web del libro - Middleware para Robótica e Inteligencia Artificial

Asignatura: **Middleware para el Diseño de Software en Robots** — Máster Universitario en Robótica e Inteligencia Artificial, Universidad de León.

Sitio estático (una sola página) para presentar los tres volúmenes del libro y sus diapositivas,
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
│   ├── book_cover_vol2.png       Portada del Volumen II
│   ├── book_cover_vol3.png       Portada del Volumen III
│   └── slides/                   Miniaturas de cada capítulo, práctica y apéndice
└── pdf/
    ├── fundamentos.pdf           Volumen I (Fundamentos y Abstracciones)
    ├── vol2-tecnologias.pdf      Volumen II (Arquitecturas y Tecnologías)
    ├── vol3-ingenieria.pdf       Volumen III (Ingeniería y Prácticas)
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
privado compila los tres volúmenes, regenera todas las diapositivas, renderiza
las miniaturas y hace commit/push en este repositorio público. El Volumen II
incluye las arquitecturas y tecnologías (ROS 1, ROS 2, YARP, OROCOS, NAOqi,
RoboComp, SmartSoft, GenoM, ROCK, XBot2/mc_rtc/ESROCOS, DORA, MAGPIE, OpenRR,
Copper-rs, Zenoh/iceoryx2, Hiroz, eCAL, GXF, LeRobot, MRDS, ASEBA/Fawkes/Finroc,
URBI/ArmarX/CRAM, CLARAty/CARMEN/PEIS/MissionLab y CoSy/CAST/Soar/ACT-R/OpenCog).
El Volumen III incluye herramientas, configuración, integración, comparación,
evaluación, 8 prácticas de laboratorio y los apéndices A–D.

## Actualización manual

- **Libro:** sustituye `pdf/fundamentos.pdf`, `pdf/vol2-tecnologias.pdf` y
  `pdf/vol3-ingenieria.pdf` por las nuevas compilaciones.
- **Diapositivas:** sustituye los PDF de `pdf/slides/` y regenera las miniaturas en `img/slides/`
  (primera página de cada mazo, en PNG).
- **Portada:** sustituye `img/book_cover_fundamentos.png`, `img/book_cover_vol2.png` y
  `img/book_cover_vol3.png` por las nuevas portadas renderizadas.

## Licencia

El contenido del libro se distribuye bajo **CC BY-NC-ND 4.0**.
