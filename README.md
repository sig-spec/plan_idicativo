# Plan Indicativo 2024–2027 · Guaviare

Dashboard interactivo (HTML + Chart.js, sin backend) para explorar la evaluación
2024–2025 del Plan Indicativo del Plan de Desarrollo Territorial de la
Gobernación del Guaviare, Colombia.

**Ver el dashboard en vivo:** una vez publicado con GitHub Pages, quedará en
`https://<tu-usuario>.github.io/<nombre-del-repo>/`

## Qué muestra

- **Panorama general** — indicadores en seguimiento, cumplimiento físico
  promedio 2024/2025, presupuesto total programado y metas rezagadas.
- **Estado de avance** — semáforo (cumplida / en progreso / rezagada / sin
  dato) y cumplimiento por sector de inversión.
- **Cumplimiento por dependencia responsable** — ranking de Secretarías.
- **Programación financiera 2024–2027** — fuentes de financiación por año
  (recursos propios, SGP, regalías, cofinanciación, crédito, otros).
- **Articulación con los ODS** — metas vinculadas a cada Objetivo de
  Desarrollo Sostenible.
- **Comparativo 2024 vs. 2025** — evolución del avance físico por sector y
  conteo de metas que mejoraron, se mantuvieron o retrocedieron.
- **Cumplimiento por línea estratégica** — comparación fija entre las cuatro
  líneas del Plan de Desarrollo Territorial.
- **Presupuesto vs. avance físico** — dispersión que cruza inversión
  programada por meta contra su porcentaje de avance, para identificar
  metas de bajo costo/buen desempeño y metas de alta inversión rezagadas.
- **Presupuesto por dependencia** — inversión total 2024–2027 a cargo de
  cada Secretaría.
- **Buscador de indicadores** — filtro de texto en vivo sobre las 468 metas
  de producto (producto, programa, dependencia, sector).
- **Metas que requieren atención y metas destacadas** — las 12 metas con
  menor % de avance y una muestra de las de mejor desempeño.

Todo el dashboard responde al filtro superior de **línea estratégica**
(excepto la sección de comparación fija entre líneas, que siempre muestra
las cuatro para dar contexto).

## Estructura del repositorio

```
.
├── index.html              # Dashboard (autónomo, sin dependencias de servidor)
├── data/
│   ├── plan_indicativo_2024_2027.xlsx   # Fuente original (Plan Indicativo)
│   └── payload.json                     # Datos agregados que consume index.html
└── scripts/
    └── build_data.py        # Script en Python que genera data/payload.json
                              # a partir del Excel fuente
```

`index.html` no necesita servidor ni build step: es un archivo HTML con
Chart.js cargado desde CDN y los datos agregados incrustados directamente
en el `<script>` final. Se puede abrir localmente con doble clic o
publicarse tal cual con GitHub Pages.

## Cómo publicarlo con GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube el contenido de esta carpeta
   (o haz `git init`, `git add .`, `git commit`, y conecta el remoto).
2. En GitHub, ve a **Settings → Pages**.
3. En "Source", selecciona la rama `main` (o `master`) y la carpeta `/root`.
4. Guarda. En un par de minutos el dashboard queda disponible en
   `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## Cómo regenerar los datos

Si el Excel fuente cambia (nueva evaluación, nuevo trimestre, etc.):

```bash
pip install pandas openpyxl
python scripts/build_data.py
```

Esto genera un nuevo `payload.json`. Luego hay que volver a incrustarlo en
`index.html`: busca la línea

```js
const PAYLOAD = { ... };
```

dentro de `index.html` y reemplaza el objeto por el contenido de
`data/payload.json`.

## Nota de calidad de datos

- Los promedios de cumplimiento excluyen indicadores sin dato reportado en
  el año correspondiente.
- Para evitar que valores atípicos distorsionen los promedios (algunos
  indicadores superan el 1000% de la meta anual por errores de digitación o
  metas mal escaladas en la fuente), los promedios agregados limitan la
  sobre-ejecución a 100%. Las tablas de "metas destacadas" sí muestran el
  valor real reportado.
- Las cifras de presupuesto están en millones de pesos colombianos (COP) y
  corresponden a la programación indicativa, no a la ejecución
  presupuestal certificada.

**Fuente:** Plan Indicativo 2024–2027, evaluación 2024–2025 · 468
indicadores de producto · Gobernación del Guaviare, Colombia.
