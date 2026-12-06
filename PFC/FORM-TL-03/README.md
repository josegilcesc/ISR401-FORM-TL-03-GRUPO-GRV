# FORM-TL-03 · Taller de casos de uso del PFC en herramienta CASE

Actividad formativa de Ingeniería de Requerimientos (ISR-401), , paralelo B, UTEQ.
Sistema modelado: **PVIA**, plataforma de ventas con módulo de recomendación para establecimientos de suministros eléctricos de Quevedo.

Grupo GRV:

- Gilces Carranza José Ignacio: diagrama de casos de uso en StarUML
- Robinson Espinoza Jeanpierre: especificación de tres casos de uso
- Vélez Vinces Jostin Gustavo: historias de usuario, integración en LaTeX, README y hoja del SGA

## Archivos

```
PFC/FORM-TL-03/
├── README.md           este archivo
├── main.tex            archivo principal del informe
├── referencias.bib     referencias en estilo IEEE
├── main.pdf            PDF compilado
├── secciones/
│   ├── modelo_uml.tex            descripción del modelo UML: actores y relaciones (Gilces)
│   ├── especificaciones_cu.tex   especificación de CU-01, CU-03 y CU-05 (Robinson)
│   └── historias_usuario.tex     dos historias de usuario (Vélez)
├── modelos/
│   └── casos-de-uso-pvia.mdj     fuente editable del diagrama en StarUML (Gilces)
└── figuras/
    ├── casos-de-uso-pvia.png     diagrama de casos de uso exportado desde StarUML
    ├── logo-uteq.png
    └── logo-fcc.png
```

`main.tex` incluye las secciones del informe con `\InputIfFileExists`. Mientras una sección no está en el repositorio, el PDF muestra «Sección en elaboración» y la compilación no falla.

El modelo `modelos/casos-de-uso-pvia.mdj` se abre con StarUML.

## Cómo compilar

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` + `bibtex` (TeX Live 2024 o posterior, o MiKTeX) |
| Archivo principal | `PFC/FORM-TL-03/main.tex` |
| Bibliografía | `PFC/FORM-TL-03/referencias.bib` con BibTeX, estilo `IEEEtran` |
| Paquetes | `inputenc`, `fontenc`, `lmodern`, `babel`, `geometry`, `graphicx`, `array`, `longtable`, `tabularx`, `booktabs`, `xcolor`, `colortbl`, `enumitem`, `fancyhdr`, `url`, `hyperref`; todos vienen en TeX Live completo, en MiKTeX y en Overleaf |

Desde la carpeta del repositorio clonado:

```bash
cd PFC/FORM-TL-03
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

Se compila dos veces al final para que se resuelvan las citas y las referencias cruzadas.

En Overleaf: subir el contenido de `PFC/FORM-TL-03/` (con sus carpetas), elegir *Compiler* = **pdfLaTeX** y *Main document* = **main.tex**, y pulsar **Recompilar**.
