# AGENTS.md

Proyecto: juego Pac-Man (vanilla JS + Canvas). El objetivo del repo es aprender **Spec-Driven Development** (ver `README.md`). Idioma del proyecto: **español** (README, UI, comentarios, specs).

## Ejecución y verificación

- No hay `package.json`, build, lint ni tests. Nada que instalar.
- Para ejecutar: abrir `src/index.html` en el navegador (o servir `src/` estáticamente). La verificación es manual.

## Estructura del código

- JS sin módulos: los archivos en `src/js/` se comunican por **globals** (`createGame`, `update`, `draw`), no con `import`/`export`.
- `src/index.html` carga los scripts en orden fijo: `maze.js` → `game.js` → `render.js` → `main.js`. Un archivo nuevo de JS requiere añadir su `<script>` y respetar el orden de dependencias.

## Workflow de specs

- Las skills `/spec` y `/spec-impl` viven en `.agents/skills/` (gestadas vía `skills-lock.json`, fuente: `Klerith/fernando-skills`). No editar los `SKILL.md` a mano; se sincronizan desde su fuente.
- `/spec` escribe specs en `specs/NN-slug.md` (numeración secuencial con dos dígitos, empezando en `01-`) y crea `specs/.spec-config.yml` si no existe.
- `/spec-impl` solo implementa specs cuyo estado sea `Approved`/`Aprobado`; crea la rama `spec-NN-slug`. Los commits por paso (`spec-NN-step-MM`) solo ocurren si `AutoCommitSteps: true` en `specs/.spec-config.yml`.
- Los specs se escriben en español, siguiendo `template.md` de la skill `/spec`.
