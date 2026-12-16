# AGENTS.md

## Proyecto (verificado)
- Portfolio web interactivo de Franco (Data Analyst Junior, en formación). SPA estática sin dependencias ni build: HTML + CSS embebido en `index.html` + JS modular en `js/`.
- Entrypoint: `index.html`. JS: `js/data.js` (contenido), `js/render.js` (componentes), `js/router.js` (hash routing), `js/app.js` (bootstrap: tema, sidebar, modal).
- Paleta: fondo `#0B1424`, panel `#14243A`, turquesa `#36D6C5`, azul `#3887FF`, texto `#F1F5F9/#A8B8CD`. Glassmorphism sutil.

## Cómo ejecutar / verificar
- Abrir en navegador: desde PowerShell en esta carpeta, `start .\index.html`. (Los módulos ES se cargan vía `file://`; si tu navegador los bloquea, sirve la carpeta con cualquier servidor estático, p. ej. `python -m http.server`.)
- Verificación manual: las 6 secciones por hash (`#/dashboard`, `#/sobre-mi`, `#/tecnologias`, `#/proyectos`, `#/formacion`, `#/contacto`); sidebar contraíble con tooltips; menú móvil que se cierra al navegar; toggle claro/oscuro persistido (`localStorage`); modal de proyecto; responsive.

## Reglas de contenido (no romper)
- NO inventar experiencia, clientes, empresas, certificaciones, proyectos, resultados ni niveles/porcentajes de dominio. Franco está en formación (Upgrade Hub).
- Formación confirmada: Data Analytics & IA (inicio 23-sep-2026, en curso) e IA Booster (1 mes, finalizado). Sin fechas fin no confirmadas.
- `js/data.js` es la única fuente editable: textos, tecnologías, formación, proyectos y enlaces. Enlaces vacíos `""` = "Disponible pronto" (sin links falsos).
- Proyectos: si `projects` está vacío se muestra el estado "Proyectos en desarrollo". Al añadir proyectos reales, su ficha abre en modal (problema, objetivo, tecnologías, proceso, resultados, repo).
- Mantener UI/textos en español.
