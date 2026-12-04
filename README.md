# telecom-analysis
## Objetivo del proyecto:
El objetivo de la empresa es identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.
## Data sets utilizados:
plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).
## Etapas del análisis realizadas:
1. Carga y exploración de los 3 datasets a utilizar.
2. Identificación de problemas de calidad de los datos.
3. Limpieza básica de datos.
4. Summary statistics de uso por usuario.
5. Visualización de distribuciones (uso y clientes) outliers.
6. Segmentación de clientes.
7. Insight ejecutivo para stakeholders
8. Carga a notebook y README a GitHub.
## Como ejecutar el notebook:
Abrir en Google colab.

## Guía de reproducción:
ConnectaTel, telecomunicaciones es un empresa lider en servicio de telefonía.
El objetivo de este proyecto para la empresa es identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.
## Data sets utilizados:
plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).
## Herramientas y librerías necesarias para reproducir el proyecto: 
- Jupyter Notebook
- Pythin: pandas, numpy, seaborn, matplotlib
## Ejecución del proyecto:
1.- Clonar el repositorio: git clone <url>
2.- Intalar las dependencias: pip install python pandas numpy matplotlib seaborn.
3.- Abrir el notebook con Jupyter: jupyternotebook.
4.- Ejecutar las celdas en orden, desde el inicio hasta el final.
## Resultados esperados:
-Problemas detectados en los datos (valores nulos, valores, duplicados, tipos de datos incorrectos, valores atípicos de formato).
-Segmentos por edad (Distribución de las edades, rangos con mayor y menor frecuencia, distribución de las edades por grupo de uso).
-Segmentos por nivel de uso (cantidad de mensajes, cantidad de llamadas, duración de llamadas por minutos, oportunidades).
-Sugerencia y recomendaciones.
