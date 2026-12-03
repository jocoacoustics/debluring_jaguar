# MAQUETACION.md — contrato visual y de publicación · *Scytalopus robbinsi* 2026

## 1. Regla principal

La estética y composición madura de Pyrrhura v039 es el piso. Desde v1.5, la implementación se materializa además en plantillas normativas bajo `templates/`.

No se acepta una versión “parecida”. Si existe un componente canónico, se reutiliza.

## 2. Plantillas normativas

- `INFORME_BASE.html`
- `TABLA_BASE.html`
- `GRAFICO_BASE.html`
- `MAPA_BASE.html`

Una modificación aprobada del diseño debe actualizar primero la plantilla correspondiente y luego el renderer real.

## 3. Paleta canónica

- Rooibos / identidad: `#942F16`
- Dorado / acento: `#A88529`
- Calla Green: `#5F611E`
- Peridot: `#80973E`
- Imperial Blue: `#015486`
- Texto: `#252A28`
- Muted: `#66706B`
- Fondo editorial alterno: `#F7F5EF` / `#FAF7EF`
- Negativo: `#C0392B`
- Conflicto: `#6C5B7B`

No cambiar colores de identidad por conveniencia local.

## 4. Informe HTML

Debe reproducir la composición de `INFORME_BASE.html`:

- sidebar fijo 300 px en desktop;
- fondo sidebar `#fbfaf6`;
- buscador superior;
- TOC automático con sección activa;
- hero con logo, título Rooibos, autor e institución;
- borde inferior dorado;
- ancho editorial máximo 1180 px;
- tipografía Roboto + Garage Gothic/Roboto Condensed para títulos;
- `problem-grid`;
- `concept-box`;
- `kpi-grid`;
- embeds sin tarjetas, sombras o marcos decorativos;
- botón móvil del sidebar;
- botón volver arriba;
- responsive;
- mensaje de altura desde tablas.

## 5. Narrativa

El informe no es dashboard. Secuencia preferida:

`problema → pregunta → evidencia → interpretación → límite`.

Cada figura/mapa/tabla debe tener texto que explique qué pregunta responde y cómo se interpreta.

## 6. Geometría editorial

- gráficos, mapas y tablas = 100 % del ancho de la columna editorial;
- nunca full bleed fuera del texto;
- no usar scroll interno para esconder un gráfico mal dimensionado;
- gráficos Plotly: alto gobernado por iframe, no alturas rígidas innecesarias;
- mapas pueden usar ~82 vh;
- tabla comunica altura real al padre.

## 7. Gráficos Plotly

Derivar de `GRAFICO_BASE.html`.

Obligatorio:

- fondo blanco;
- sin tarjeta, borde ni sombra;
- título en banda propia;
- controles en banda propia;
- leyenda en banda propia;
- canvas independiente;
- grilla `#ECEAE4`;
- ejes humanos;
- hover blanco y legible;
- responsive;
- `displaylogo:false`;
- cero solapamientos título/leyenda/controles.

## 8. Serie temporal

### Composición

1. título;
2. controles punto/campaña/vista;
3. leyenda;
4. canvas.

### Orden

- puntos: **número total de eventos con validación humana descendente**; desempate por tasa P99 global y luego identificador natural;
- campañas: cronológicas.

### Señal

- score: Calla Green `#5F611E`;
- líneas y markers finos;
- corte entre grabaciones;
- no `connectgaps` entre audios;
- sin downsampling por defecto.

### Validación

- ★ dorada con borde Calla Green = positivo;
- × roja = negativo;

La leyenda usa el símbolo gráfico coloreado de Plotly y texto **sin prefijar ★/×/◆**, evitando símbolos duplicados o negros redundantes.

### Eje Y

Escala del score específica por punto:

`0 → 1.3 × máximo del score del punto`, calculado usando todas las campañas disponibles para ese punto.

Al cambiar de campaña dentro del mismo punto la escala no cambia. Al cambiar de punto sí puede cambiar. Es una decisión visual y no requiere acordeón matemático.

### Heatmap

Vista secundaria día×hora:

- colorbar visible;
- escala del score coherente con el punto seleccionado (`0 → 1.3 × máximo del punto`);
- no sustituye la serie completa.

## 9. Radar

- selector de punto;
- una campaña = una traza/color;
- color estable de `maps.campaign_palette`;
- radios 0–1;
- etiquetas de eje humanas;
- hover muestra valor normalizado + valor original/unidad;
- leyenda horizontal;
- no rellenar con opacidad excesiva;
- explicar que área ≠ calidad.

## 10. Tabla canónica

Derivar de `TABLA_BASE.html`.

### Funciones obligatorias

- búsqueda global;
- filtros por columna;
- orden por columna;
- selector 10/25/50/100;
- paginación;
- resize por drag;
- botón `Ajustar columnas` que alterna ancho expandido/compacto;
- indicador de página y filas.

### Scroll obligatorio

`.table-scroll` debe tener explícitamente:

- `overflow-x: scroll`;
- `overflow-y: scroll` o `auto` con altura contractual;
- scrollbar horizontal visible;
- scrollbar vertical visible cuando el contenido excede el viewport;
- `scrollbar-gutter: stable`.

No basta `overflow-x:auto`.

### Estética

- encabezado Calla Green;
- texto blanco;
- sticky header;
- filas alternas blanco / peridot pálido;
- bordes sutiles;
- sin tablas crudas de pandas en publicación.

### Altura

- 10 filas iniciales completas;
- herramientas y paginador fuera del scroll;
- 25/50/100 permiten scroll vertical del cuerpo;
- iframe comunica altura al padre.

## 11. Mapas base

Derivar de `MAPA_BASE.html` y de la arquitectura madura Pyrrhura.

Bases:

- Esri Imagen satelital — inicial;
- OSM;
- OpenTopoMap;
- Esri Topographic.

Overlays:

- transporte;
- hidrografía;
- límites;
- hillshade.

## 12. Mapa descriptivo

- una capa/estado por campaña;
- color estable por campaña;
- puntos observados por encima de cualquier capa;
- etiquetas `Identificador de puntos`, apagadas por defecto;
- ★/×/◆ en capas independientes;
- popup/hover rico;
- leyenda flotante, arrastrable y colapsable;
- leyenda incluye cada campaña y símbolos;
- nota explícita sobre semántica de color.

## 13. Mapa P99/Kriging

### Superficie

- vista inicial `Todas las campañas`, agregando por punto numerador/denominador de esfuerzo antes de interpolar;
- campañas individuales disponibles;
- Kriging por unidad para cada vista;
- soporte calculado antes;
- huecos fuera de soporte = alpha 0;
- no conectar unidades;
- escala global P99/1000 h;
- puntos observados encima y coloreados con la misma escala.

### Selector

Selector explícito de campaña. Al cambiar campaña:

- cambia raster;
- cambian puntos observados;
- colorbar permanece en la misma escala global;
- no se alteran bases cartográficas.

### Colorbar

Obligatoria y continua:

- gradiente horizontal con todos los stops de la paleta;
- mínimo a la izquierda;
- máximo a la derecha;
- unidad completa;
- nota de soporte/Kriging;
- no reemplazar por filas de cuadritos.

### Leyenda

Flotante, arrastrable, colapsable. Integra colorbar y símbolos de validación.

### Tooltip

Preferencia madura: una burbuja Leaflet compartida para punto/raster. Al menos no deben aparecer dos cajas simultáneas sobre la misma posición.

## 14. Matemática

- cada método visible tiene acordeón;
- `report.md` es fuente única;
- proteger TeX antes de Markdown;
- restaurar después;
- MathJax `tex-svg.js` como referencia madura;
- no publicar `$$`;
- no dejar comandos TeX visibles;
- ecuación muy larga puede usar scroll horizontal propio.

## 15. MODELO_DATOS.html

Debe respetar identidad Jocotoco y contener documentación real: sidebar, buscador, grano, lineage, SVG, diccionario, claves, joins, QA, caches y DDL.

## 16. GitHub

`github/index.html` = mismo informe local, no versión degradada. Las rutas pueden cambiar; la estética no.

## 17. QA visual automático

El notebook debe comprobar, como mínimo:

### Plantillas
- existen 4 plantillas;
- contienen tokens estructurales esperados.

### Informe
- `--identity:#942F16`;
- `--green:#5F611E`;
- `max-width:1180px`;
- sidebar/hero/search/TOC;
- acordeones;
- MathJax.

### Tabla
- `overflow-x:scroll`;
- `overflow-y`;
- sticky header;
- resize handle;
- `Ajustar columnas`;
- filtros;
- 10/25/50/100.

### Serie
- Calla Green;
- leyenda de validación sin símbolos textuales duplicados en los nombres;
- `scattergl`;
- escala por punto 1.3×max_punto registrada;
- controles externos;
- campañas/puntos ordenados.

### Radar
- trazas `punto × campaña` controladas desde la leyenda, sin selector de punto;
- solo la primera traza visible por defecto y las demás `legendonly`;
- rango radial 0–1 con cero real preservado;
- cada eje etiqueta su máximo global en unidad natural;
- hover con valor real y relativo;
- heatmap complementario con escala independiente por columna.

### Mapa
- Esri/OSM/OpenTopo/Topo;
- LayerControl;
- Identificador de puntos;
- colorbar continua;
- selector `Todas las campañas` + campañas individuales;
- capas independientes `Presencia confirmada`, `Ausencia en audios revisados` y `Conflicto de validación`;
- soporte;
- validaciones.

Fallo en cualquiera de estos rasgos contractuales = release bloqueado.


## Serie temporal · equivalencia visual obligatoria con Pyrrhura v039

La composición del gráfico por punto no puede rediseñarse libremente. Debe conservar la arquitectura madura de Pyrrhura v039:

- título en banda superior;
- controles `Punto · Campaña · Métrica · Vista` en banda independiente;
- leyenda horizontal fuera del canvas;
- lienzo blanco, Calla Green para la señal;
- puntos ordenados por número de validaciones descendente;
- campañas cronológicas;
- serie completa, con corte entre grabaciones;
- perfil basal del punto visible por defecto: mediana + banda P10–P90;
- perfiles equivalentes de unidad de manejo y paisaje disponibles desde leyenda (`legendonly`);
- vista de anomalía circadiana robusta;
- marcadores P99 rojos;
- ★/× añadidos como únicas modificaciones de contenido respecto al patrón de Pyrrhura;
- eje score por punto `[0, 1.3 × máximo del punto]`;
- no eliminar basal, circadiano, leyenda o escala comparable para “simplificar”.

El QA debe verificar estos elementos en el HTML hijo real de la serie, no solo en el índice/iframe padre.

## Mapa integrado · equivalencia visual obligatoria con Pyrrhura v039

La cartografía espacial debe reutilizar la arquitectura del mapa integrado v039:

- Esri World Imagery inicial; OSM, OpenTopoMap y Esri Topographic como bases;
- overlays contextuales contractuales;
- Fullscreen y LayerControl;
- selector `Todas las campañas` + campañas individuales;
- capas independientes `Presencia confirmada`, `Ausencia en audios revisados` y `Conflicto de validación`;
- selector `Ir a unidad de manejo` exclusivamente de navegación;
- selector `Superficie temática`, incluida opción `Ninguna superficie`;
- Kriging ordinario separado por campaña × unidad de manejo;
- dominio de soporte calculado antes de interpolar;
- fuera del soporte: transparencia;
- nunca interpolar entre unidades;
- puntos observados encima del raster y coloreados con la misma escala de la superficie activa;
- `Identificador de puntos` como capa independiente apagada por defecto, texto negro con halo blanco;
- colorbar continua real con mínimo/máximo y unidad;
- leyenda flotante, arrastrable y colapsable;
- un único tooltip nativo Leaflet compartido por punto/raster;
- tooltip con unidad, campaña, esfuerzo, tasa observada, P99, mejor score y validaciones;
- dominio mostrado como borde, sin cuadrícula/mallado interno visible.

Una versión que entregue un mapa estilísticamente inferior a la plantilla normativa o a v039 falla QA visual.



## Serie v2.0 · densidad vertical

- El título debe integrar `punto · unidad · campaña · modelo · n eventos` en una única línea informativa.
- Está prohibido mantener un subtítulo redundante debajo de los controles.
- El espacio liberado se entrega al canvas: controles y leyenda quedan compactos y el gráfico aumenta su altura útil.
- Para score, el eje Y es `[0, 1.3 × máximo del punto]`, común entre campañas del mismo punto.

## Radar/heatmap v2.0

- El radar usa leyenda Plotly como selector múltiple; no dropdown de punto.
- Solo la primera traza está visible por defecto; las demás quedan en `legendonly`.
- La normalización visual es `valor / máximo global de la variable`, preservando ceros reales.
- Cada etiqueta angular muestra variable + máximo global en unidad natural.
- Debe generarse heatmap comparativo con una escala independiente por columna (implementada normalizando cada columna por su máximo) y valores naturales visibles en texto/hover.

## Leyendas de mapas v2.0

- Swatches de campañas circulares.
- Dos columnas para campañas cuando sea viable.
- Interlineado y padding mínimos compatibles con legibilidad.
- Los estados humanos se nombran `Presencia confirmada`, `Ausencia en audios revisados`, `Conflicto de validación`.
- El mapa espacial ofrece selector de `Tasa P99`, `Presencia/ausencia`, `Comparación` y una colorbar continua semáforo en el modo P99/comparación.


## Contrato visual v2.1

### Radar
- ocupa el 100 % del ancho editorial; no reservar una columna lateral grande para la leyenda;
- leyenda multiselección horizontal, primera traza visible y restantes `legendonly`;
- seis ejes, incluido **Esfuerzo de validación**;
- cada eje muestra su máximo global y marcas 25/50/75/100 % rotuladas en la unidad natural;
- hover obligatorio: valor natural del eje, eventos validados, presencias, ausencias y conflictos.

### Heatmap
- prohibido `texttemplate` con valores dentro de celdas;
- hover conserva valor real y valor relativo;
- altura mayor y responsiva; sin espacio vertical muerto evitable;
- ancho = ancho del párrafo/informe.

### Tabla técnica
- visible directamente en el flujo del informe, no dentro de acordeón;
- barras horizontal y vertical, header sticky, filtros, orden, resize, auto-fit y paginación;
- enteros sin decimales; continuas 2 decimales por defecto, hasta 4 cuando la variable lo requiere.

### Serie · matriz día×hora
- leyenda propia dentro del HTML hijo;
- ★ Presencia validada y × Ausencia validada; en una misma celda ★ tiene prioridad y nunca se dibujan ambos símbolos;
- puntos del selector ordenados por **eventos validados** descendentes.

### Mapa integrado
- selector de campaña: `Todas las campañas` + campañas individuales;
- selector temático debe cambiar realmente las capas activas mediante referencias directas Leaflet;
- modo P99 = superficie P99 + puntos observados; modo validado = superficie presencia/ausencia validada + puntos que la sostienen; modo comparación = P99 + overlays de validación;
- overlays independientes y conmutables: ★ Presencia validada, × Ausencia validada en audios revisados, ◆ Conflicto;
- P99 usa escala semáforo por cuantiles para mejorar contraste, manteniendo valores crudos en hover;
- superficie validada usa rojo→amarillo→verde para 0→1 y no se interpreta como probabilidad.

### QA
Las auditorías visuales son advisory y no deben romper la última celda. Solo faltantes científicos/estructurales críticos bloquean release.


## v2.2 · reglas visuales nuevas
- Radar: ancho editorial completo, radio común 0–100 %, leyenda vertical a la derecha, trazas ordenadas por presencias validadas.
- Tabla: títulos/etiquetas de columnas legibles y orden inicial por presencias validadas.
- Serie: selector principal de punto; campaña informativa en título; matriz ★/× con leyenda propia.
- Mapa: estados y puntos mediante LayerControl nativo. Prohibidos contornos internos de soporte que parezcan fronteras ecológicas.
- Presencia/ausencia es mapa categórico sin raster continuo. La tasa de confirmación acústica tiene leyenda propia y debe declarar n mínimo.


---

## 26. Separación entre QA científico y QA visual · v2.3

El renderer no puede convertir un problema visual en una supuesta discrepancia científica.

- QA de datos/tiempo/modelo corre y se resuelve antes de publicar gráficos.
- QA visual se ejecuta sobre artefactos ya generados.
- Un warning visual no modifica ni reinterpreta datos.
- Un HTML faltante puede bloquear el **release**, pero nunca debe producir un mensaje de “datos inconsistentes”.
- Los mensajes de error deben identificar explícitamente su clase: datos, motor de auditoría, build o visual.
- La última celda no busca nombres históricos ni strings de versiones anteriores; valida capacidades y artefactos de la versión actual.


## 18. Presentación de QA con advertencias · v2.4

Los estados de control deben distinguir visualmente `PASS`, `PASS_WITH_WARNINGS` y `FAIL`. Un warning no debe ocupar el lenguaje visual de un fallo crítico. Los informes pueden mostrar el número de eventos sin match modelo exacto como nota de trazabilidad; no deben presentarlo como error de hora ni ocultarlo. La UI nunca inventa parejas IA↔humano para eliminar una advertencia.


## QA ejecutable de componentes

Cada componente interactivo que haya provocado un error de runtime debe tener una prueba mínima ejecutable con datos sintéticos.

Para series temporales:
- construir al menos dos puntos y dos campañas;
- incluir empates y diferencias en presencias/esfuerzo;
- verificar orden por presencias validadas;
- verificar elección de una sola campaña principal por punto;
- verificar ausencia de columnas auxiliares en artefactos públicos;
- ejecutar este test antes de empaquetar.

---

## 29. Cartografía SIG v2.6 · contrato visual vigente

Esta sección **supersede** el antiguo `Mapa integrado` con toolbar y cualquier regla que pida selector externo de campaña/superficie.

### Plantillas

- `MAPA_DESCRIPTIVO_BASE.html` = referencia exacta del mapa de diseño/validación.
- `MAPA_SUPERFICIE_BASE.html` = referencia exacta de P99 y confirmación acústica.
- `MAPA_BASE.html` documenta el contrato común.

### Bloque LayerControl

Bases arriba: 🛰️ Esri World Imagery, 🗺️ OpenStreetMap, ⛰️ OpenTopoMap, 🧭 Esri Topographic.

Mapa descriptivo: `Todas las campañas` + campañas individuales en el primer bloque. El maestro usa checks nativos Leaflet y nunca desaparece.

Mapas analíticos: título `Superficie · métrica` + `Todas las campañas` con mini gradiente + campañas individuales **sin swatch de campaña**. Selector exclusivo: una superficie a la vez.

Después: `Puntos observados`, ★ presencia, × ausencia, ◆ conflicto, IDs. Luego línea separadora. Debajo, solo aditamentos: 🛣️ Carreteras, 🏛️ División política y lugares, 🌊 Ríos e hidrografía.

### Colorbar

- control separado del LayerControl;
- compacta;
- arrastrable;
- colapsable;
- título cambia con campaña/vista;
- gradiente idéntico al usado por raster/puntos;
- P99 muestra límite Q95 como saturación visual;
- confirmación muestra 0–100 % y nota del mínimo de segmentos.

### Fullscreen

`⛶` se anexa al control de zoom inmediatamente debajo de `−`. Prohibido crear un control flotante separado.

### Prohibiciones

- `mapToolbar`, `campaignSel`, `themeSel`;
- hillshade como capa contractual;
- contornos de soporte internos;
- colores de campaña en el selector de superficies continuas;
- raster sintético en el producto real;
- punto coloreado con una escala distinta de su raster.


---

## 30. Cartografía y radar v2.7 · contrato visual bloqueante

Esta sección **supersede** cualquier descripción visual histórica incompatible.

### Mapa 1 · diseño/cobertura/curado/validación

Derivar de `MAPA_DESCRIPTIVO_BASE.html` sin reinterpretar su UX:

1. bases canónicas;
2. primer bloque: `Todas las campañas` + campañas;
3. `Todas las campañas`:
   - ✓ si todas están activas;
   - barra horizontal/estado `indeterminate` si hay selección parcial;
   - vacío si ninguna;
   - al cambiarlo, cambia **también visualmente** cada checkbox individual mediante `input.click()`;
4. overlays científicos: ★ presencia, × ausencia revisada, ◆ conflicto verdadero del mismo segmento, IDs;
5. línea separadora;
6. aditamentos: 🛣️ Carreteras, 🏛️ División política y lugares, 🌊 Ríos e hidrografía;
7. `⛶` pegado debajo de `−` en la misma barra de zoom.

No existe panel externo de campaña.

### Mapas P99 y confirmación

Derivar de `MAPA_SUPERFICIE_BASE.html`:

- `Superficie · <métrica>` y radios forman **un único bloque**;
- `Todas las campañas` conserva la mini barra de gradiente;
- campañas individuales: solo nombre, sin círculo/swatch de campaña;
- una superficie activa a la vez;
- raster y puntos observados se actualizan juntos;
- P99: punto y raster comparten exactamente `vmin`, `vmax`, normalización, paleta y colorbar;
- confirmación: 0–100 %, soporte mínimo explícito;
- colorbar flotante, arrastrable, colapsable;
- fullscreen igual al mapa 1;
- jamás contornos internos de soporte;
- fuera del soporte: transparente;
- ninguna botonera antigua.

### Orden de ejecución del HTML Folium

Los controles personalizados se instalan después de que Folium cree el objeto mapa. El contrato visual incluye funcionamiento, no solo presencia del HTML. Si un control aparece en el fuente pero no puede ejecutarse por orden JS, el artefacto falla QA de publicación.

### ◆ Conflicto

Texto recomendado en tooltip/leyenda: **“Conflicto en el mismo segmento”**. No usar ◆ cuando existan positivos y negativos en segmentos distintos.

### Radar

- región polar centrada y al máximo ancho disponible;
- leyenda en panel derecho externo al canvas Plotly;
- 2 columnas por defecto y 3 en pantallas anchas;
- mantener la primera traza activa por defecto;
- clic mostrar/ocultar y doble clic aislar;
- responsive: en móvil la leyenda pasa debajo.
