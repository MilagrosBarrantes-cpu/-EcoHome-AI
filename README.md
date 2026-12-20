# EcoHome IA

¿Cuánta energía consumirán los electrodomésticos de una vivienda durante los próximos diez minutos? EcoHome IA compara seis modelos de regresión con una regla sencilla que repite la última lectura. El análisis separa el inicio de un pico de consumo de los minutos en los que ese pico continúa.

![Pronóstico frente al registro real y error por modelo](resultados_ecohome/comparacion.png)

## Ejecución en Google Colab

1. Descarga `EcoHome_IA.ipynb` y ábrelo en [Google Colab](https://colab.research.google.com/) mediante **Archivo → Subir cuaderno**.
2. Con el entorno de CPU, elige **Entorno de ejecución → Ejecutar todas**. El cuaderno intenta descargar los datos originales de UCI. Si solicita un archivo, elige `EcoHome_GitHub.zip` o `energydata_complete.csv` de la carpeta `datos`. Al terminar la carga aparecerá “Datos listos. 19 735 filas y 29 columnas”.
3. Revisa la selección en la sección 5 y la prueba en la 6. En la sección 8 cambia `fecha_ejemplo` por `2016-05-06 07:30` y luego por `2016-05-06 07:40`. Ejecuta la celda de la demostración después de cada cambio.
4. La sección 10 crea `EcoHome_resultados.zip`. Para descargarlo, marca la casilla de descarga y vuelve a ejecutar la última celda.

También se puede ejecutar el cuaderno en Jupyter con un entorno de Python 3.12. En la raíz del proyecto ejecuta `python -m pip install -r requirements.txt` dentro de ese entorno. Las versiones de las bibliotecas pueden influir en los resultados. El cuaderno entrena el modelo a partir del CSV. Si falta cloudpickle, el cuaderno usa pickle y para volver a abrir el modelo es necesario ejecutar antes la definición de la función `variables` de la sección 3. El archivo serializado se incluye para reproducibilidad y solo debe abrirse si se confía en su origen y se cuenta con las versiones de la ejecución.

## Datos y diseño

- **Fuente primaria.** Candanedo, L. (2017). [Appliances Energy Prediction](https://doi.org/10.24432/C5VC8G). UCI Machine Learning Repository. El archivo original se redistribuye sin cambios con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Las variables derivadas, los pronósticos y los gráficos son producto del análisis.
- **Estudio original.** Candanedo, L. M., Feldheim, V. y Deramaix, D. (2017). [Data driven prediction models of energy use of appliances in a low-energy house](https://doi.org/10.1016/j.enbuild.2017.01.083). *Energy and Buildings, 140*, 81–97.
- **Cobertura.** 19 735 registros de una vivienda en Bélgica, del 11 de enero al 27 de mayo de 2016. La variable `Appliances` mide los Wh de los electrodomésticos en cada intervalo. La iluminación se mide por separado.
- **Pronóstico.** Para cada instante se emplean solo las lecturas previas y el calendario de la hora a pronosticar. Se necesitan 144 lecturas de historia para disponer de la misma hora del día anterior. Cada diez minutos se incorpora la lectura recién observada.
- **División temporal.** Los 19 591 ejemplos se dividen en 13 434 de entrenamiento, 3 024 de validación desde el 15 de abril y 3 133 de prueba desde el 6 de mayo. La búsqueda de 25 configuraciones usa cuatro pliegues crecientes dentro del entrenamiento. El preprocesamiento se ajusta en cada pliegue.
- **Selección.** Se elige el menor RMSE de validación antes de consultar la prueba. La semilla es 42.

## Resultados

| Método | RMSE de validación (Wh) | RMSE de prueba (Wh) |
|---|---:|---:|
| Persistencia | 68,53 | 67,46 |
| Regresión lineal múltiple | 62,27 | 61,01 |
| Vecinos más cercanos | 66,34 | 64,48 |
| Árbol de decisión | 60,55 | 62,36 |
| Random Forest | 58,85 | **60,35** |
| Red neuronal | 60,87 | 61,84 |
| Potenciación de árboles por histogramas (HGB) | **58,47** | 61,08 |

HGB se eligió en validación y redujo el RMSE de prueba en un 9,47 % frente a la persistencia. Random Forest tuvo el menor RMSE de prueba. Se mantuvo la selección original para preservar la independencia de esa evaluación. El porcentaje mide una reducción del error de pronóstico. El ahorro eléctrico requeriría una evaluación adicional.

![Cobertura de los avisos al iniciar y continuar un pico](resultados_ecohome/alertas.png)

El umbral de 210 Wh es el percentil 90 del entrenamiento. HGB emitió 289 avisos, de los cuales 189 fueron acertados y 100 falsos. Detectó 15 de 78 inicios y 174 de 180 continuaciones. Su mayor utilidad en esta vivienda fue detectar cuándo el consumo seguiría alto. Para aplicarlo en Puno se necesitarían datos locales con consentimiento, protección de las rutinas de los hogares y una nueva validación.

## Archivos del análisis

- [Cuaderno ejecutado](EcoHome_IA.ipynb) y [datos originales](datos/energydata_complete.csv).
- [Configuración y versiones](resultados_ecohome/ejecucion.json), con la huella SHA-256 del CSV.
- [Validación](resultados_ecohome/09_validacion.csv) y [prueba](resultados_ecohome/11_prueba.csv), con R², MSE, RMSE, MAE y MAPE.
- [Predicciones de prueba](resultados_ecohome/12_predicciones_prueba.csv), [diagnósticos](resultados_ecohome/13_diagnosticos.csv), [importancia](resultados_ecohome/16_importancia.csv) y [fases de los picos](resultados_ecohome/19_fases_pico.csv).
- La carpeta `resultados_ecohome` incluye también las figuras, las tablas de apoyo y el modelo exportado.
