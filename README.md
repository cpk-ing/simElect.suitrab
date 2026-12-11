# CPK Ingeniería | SUITRAB — Simulador integral de energía R09

Abrir `index.html` en Chrome o Edge. No necesita dependencias, instalaciones ni conexión.

## Publicación en GitHub Pages
1. Subir `index.html` y `README.md` a la raíz del repositorio.
2. Settings → Pages → Deploy from a branch → main → / (root) → Save.
3. El HTML incluye datos históricos reales del cliente. Confirmar autorización antes de publicar en un sitio abierto.

## Modelo
12 meses: diciembre 2025–noviembre 2026. Tarifas constantes de noviembre 2026, antes de impuestos, inversión y otros cargos. Inicio con contrato vigente y sin mejoras. El ahorro contractual se calcula manteniendo el uso histórico. La mejora operativa adicional separa picos de kW, reducción uniforme de kWh y corrección del factor de potencia sobre el consumo restante. No se duplican ahorros de reactiva.

Reactiva: límite Q/E de 0,329 observado en las facturas; cantidad de exceso de enero 2026 estimada con las lecturas de los medidores. El objetivo de cos φ representa una hipótesis de corrección, no una garantía ni un dimensionamiento eléctrico. La factibilidad de todas las mejoras y las condiciones contractuales se deben validar en planta y con EDEN.

El simulador conserva el modelo de potencia R05: tope mensual para reducción, escalado proporcional para aumento, recargo conservador de 50% al exceso de potencia. Validación interna al cargar, detalle mensual y exportación CSV.


## R07 · Claridad de escenarios
- Se identifican por separado la situación histórica, el cambio contractual sin mejoras y el escenario final.
- Cada barra muestra su propio cargo mensual por exceso de potencia.
- El escenario final presenta un indicador explícito de cargos por exceso y meses con excesos.
- El ahorro operativo se desglosa en gestión de potencia, eficiencia energética y corrección del coseno φ.
- Motor de cálculo de R06 conservado; prueba adicional para contrato y demanda 167/188 kW.

## R08 · Diseño compacto
- Se reducen márgenes y altura de controles, indicadores y tarjetas de comparación sin cambiar el motor ni los datos.
- Se mantienen los controles, las advertencias, los gráficos, el detalle mensual y la exportación.
- Para actualizar un repositorio existente, reemplazar el index.html anterior; no crear una subcarpeta.

## R09 · Panel económico compacto
- Se compacta el panel 04 y los dos focos de ahorro; el desglose de operación se mantiene en la tabla de detalle.
- Se prioriza el gráfico de comparación mensual, con barras más altas y mayor ancho en escritorio.
- El motor, los datos y la comprobación del escenario final sin excesos permanecen sin cambios.

- Se reduce la altura de la primera fila de indicadores: se mantienen los cuatro totales y sus importes exactos.
