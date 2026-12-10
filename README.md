# SUITRAB | Simulador de potencia — CPK Ingeniería R02

Aplicación web autónoma. No requiere Python, servidor, instalación de paquetes ni servicios externos. Incluye el logo, estilos, datos y JavaScript dentro de `index.html`.

## Publicación con GitHub Pages

1. Crear un repositorio, por ejemplo `suitrab-simulador-potencia`.
2. Descomprimir el ZIP y cargar `index.html`, `README.md` y `.nojekyll` directamente en la raíz de la rama `main`. No subir el ZIP como único archivo.
3. En el repositorio, entrar en **Settings → Pages**.
4. En **Build and deployment**, elegir **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guardar.
5. Abrir la URL que GitHub muestra en Pages una vez publicada la versión.

## Uso y alcance

- Ajustar potencia contratada y demanda máxima objetivo, en Pico y fuera de Pico.
- Comparar escenarios, optimizar la contratación y consultar el cálculo mensual.
- Exportar CSV o imprimir en PDF.
- R02: escala Y automática en el gráfico de demanda y campos numéricos con fondo blanco y texto oscuro.

Las proyecciones utilizan los doce períodos de consumo de diciembre de 2025 a noviembre de 2026 a tarifas de noviembre de 2026. Los ahorros son de potencia, antes de impuestos e inversión, sujetos a validación técnica y contractual. No se modificaron las fórmulas de R02.

## Confidencialidad

El HTML incorpora datos reales de Suitrab, incluidos consumos, demandas y números de liquidación. Si el repositorio o el sitio Pages es público, esos datos también serán accesibles. Confirmar autorización del cliente antes de publicar; no asumir que un repositorio privado hace privado el sitio Pages. Para revisión interna puede abrirse `index.html` localmente sin publicar.
