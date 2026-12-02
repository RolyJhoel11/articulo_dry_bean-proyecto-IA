# La huella morfológica de las semillas

Proyecto final de Inteligencia Artificial de Roly Joel Pampa Apaza, Carrera de Informática, Universidad Mayor de San Andrés. El estudio usa 16 medidas morfológicas de Dry Bean para identificar siete variedades, evaluar el rendimiento en 100 particiones y estudiar la reducción mediante PCA.

**Repositorio público en GitHub:** [pendiente de incorporar el enlace real].

| Ruta | Contenido |
|---|---|
| `notebooks/01_Investigacion_DryBean.ipynb` | Investigación completa, con resultados ejecutados. |
| `notebooks/02_Ajedrez_IA.ipynb` | N-Caballos y N-Reinas por recocido simulado. |
| `datos/dry-bean-original.zip` | Datos originales de UCI, incluido el Excel que lee el notebook. |
| `resultados/Resultados_DryBean.xlsx` | Particiones de referencia, 500 ajustes en 100 divisiones, métricas por clase, matrices de confusión, PCA, K-means y ajedrez. |
| `resultados/graficas/` | Figuras principales para consultar los resultados. |
| `articulo/` | Word, PDF y fuente LaTeX. Las tres versiones contienen los mismos resultados. |
| `AgroScan/` | Demostración opcional de los modelos preentrenados con casos reales de prueba. |

## Reproducir la investigación

En Colab, abre el notebook 01, sube `dry-bean-original.zip` al panel **Archivos** y ejecuta todas las celdas con CPU. La primera celda instala las versiones del estudio. Las cien divisiones tardan varios minutos porque ajustan cinco variantes por semilla. Se selecciona un hiperparámetro fijo por familia en una reserva de 2.708 semillas que integra todos los entrenamientos y queda fuera de todas las pruebas. El MLP conserva su arquitectura y usa un máximo de 300 épocas. Al finalizar se crea `drybean_ejecucion/Resultados_Investigacion.xlsx`. Las semillas 1000–1099 permiten reproducir esas divisiones.

En un equipo propio, instala las dependencias con `python -m pip install -r requirements.txt` desde la carpeta del proyecto, utilizando el entorno donde abrirás Jupyter o VS Code. La ejecución de referencia usó Python 3.12.14. El notebook busca el ZIP en la carpeta actual, en `datos/` o en `../datos/`. Para ejecutar **N-Caballos y N-Reinas**, abre el notebook 02. Los ejercicios de ajedrez son independientes del dataset.

## Artículo y prototipo

Para compilar `articulo/latex/Articulo_DryBean.tex` usa **XeLaTeX** con la fuente Liberation Serif instalada. Mantén la carpeta `figuras` junto al archivo fuente. La bibliografía está incluida en el propio `.tex`.

Abre `AgroScan/AgroScan_IA.html` en un navegador o ejecuta `AgroScan/03_AgroScan_Colab.ipynb`. Ambos formatos incluyen los modelos de la V3 (MLP con máximo de 110 épocas) y 140 semillas de la prueba 80/20. Los experimentos del notebook principal corresponden a la V4. Trabajan con medidas previamente extraídas.

## Fuente de los datos

Dry Bean se distribuye con licencia CC BY 4.0. Autoría de Murat Koklu e Ilker Ali Ozkan. [UCI Machine Learning Repository, DOI 10.24432/C50S4B](https://doi.org/10.24432/C50S4B)
