<div align="center"><img alt="rcfdtools" src="../../file/graph/R.TSIG.svg" height="46px"></div>

# Análisis hidro-climatológico ERA5 Land Monthly
Keywords:  `era5` `ssr` `u10` `v10`

Desde la plataforma [Copernicus](https://www.copernicus.eu/en) del [ECMWF](https://www.ecmwf.int/) y para el límite continental de Colombia en Suramérica: descargue las variables u10, v10 y ssr para el rango de años 1950 a 2024. Cargue y visualice todas las variables en un mapa. Para el límite geográfico definido y para cada variable, obtenga estadísticos zonales mes a mes y genere gráficos detallados agregados mensuales, anuales y decadales pada cada Departamento.  

<div align="center"><img src="graph/ERA5.jpg" alt="rcfdtools" width="60%" border="0" /></div>


## Objetivos

Al finalizar esta actividad, el estudiante:

* Elabora mapas y planos
* Descarga datos hidro-climatológicos de re-análisis a partir de datos satelitales ERA5


## Requerimientos

Archivos, actividades previas, lecturas y herramientas requeridas para el desarrollo de esta actividad:

<div align="center">

| Requerimiento                                                                                                        | Descripción                                                                                                         |
|:---------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------|
| [:toolbox:Herramienta](https://qgis.org/)                                                                            | QGIS 3.44 o superior                                                                                                |
| [:zap:qgis_basemaps.py](https://github.com/rcfdtools/R.HydroTools/blob/main/file/src/qgis_basemaps.py)               | Script en Python para inclusión de mapas base XYZ en QGIS por [opengeos](https://github.com/opengeos/qgis-basemaps) |
| [:zap:qgis_netcdf_stat.py](https://github.com/rcfdtools/R.HydroTools/blob/main/file/src/qgis_netcdf_stat.py)         | Script Python para análisis estadístico de radiación solar                                                          |
| [:zap:python_era5_spi_spei.py](https://github.com/rcfdtools/R.HydroTools/blob/main/file/src/python_era5_spi_spei.py) | Script Python para estimación de índices SPI & SPEI                                                                 |
| [:man_technologist:Cuenta de usuario _ECMWF Copernicus_](https://cds.climate.copernicus.eu/user/login)               | Cuenta de usuario requerida para descarga de datos satelitales hidro-climatológicos mundiales ERA5                  |  
| [:round_pushpin:IGAC_Departamento.shp](../../file/data/IGAC/IGAC_Departamento_20251023.zip)                          | Municipios de Colombia obtenidos de https://www.colombiaenmapas.gov.co/                                             |
| [:round_pushpin:ERA5 Land Colombia (NetCDF)](../../file/data/ERA5/)                                                  | Datos satelitales hidro-climatológicos mundiales ERA5 de [Copernicus](https://www.copernicus.eu/en)                 |

</div>


## 0. ¿Qué es ERA5?

ERA5 (ECMWF Re-Analysis) es el reanálisis climático y atmosférico de quinta generación desarrollado por el ECMWF (Centro Europeo de Predicción a Medio Plazo). Combina modelos físicos con millones de observaciones globales (satélites, estaciones, aviones y boyas) para reconstruir el estado de la atmósfera hora tras hora desde 1940 hasta la actualidad.

Características principales

* Cobertura temporal: desde enero de 1940 hasta el presente
* Resolución espacial: aproximadamente 31 km en la atmósfera global y 9 km en su versión de superficie llamada ERA5-Land
* Frecuencia: datos disponibles con resolución horaria
* Acceso: totalmente gratuito a través del portal Climate Data Store del programa Copernicus

Para qué se utiliza

* Estudios climáticos: analizar tendencias de temperatura, olas de calor y eventos meteorológicos extremos
* Energías renovables: evaluar recursos de energía eólica y solar en proyectos históricos
* Inteligencia artificial: entrenar modelos meteorológicos modernos de machine learning (como GraphCast o Pangu-Weather)
* Validación: verificar pronósticos y modelos meteorológicos locales o regionales


## 1. Obtención de límites geográficos

1. Desde el portal https://www.colombiaenmapas.gov.co, descargue la capa de Departamentos de Colombia, guarde como [/file/data/IGAC/IGAC_Departamento.zip](../../file/data/IGAC/IGAC_Departamento_20251023.zip) y descomprima en la carpeta _/shp_.

<div align="center"><img src="graph/Chrome_ColombiaEnMapasDepartamentos.jpg" alt="R.SIGE" width="100%" border="0" /></div>

2. En un proyecto nuevo de QGIS, cargue la capa de _/shp/IGAC_Departamento.shp_ y excluya San Andrés con la expresión: `"DeNombre" <  > 'San Andrés Providencia y Santa Catalina'`, elimine los campos geométricos `Shape_Area` y `Shape_Leng`. Rotúle con el nombre del Departamento, guarde el mapa como _/map/ERA5.qgz_ y verifique que el CRS sea 9377.

> Para mejorar la visualización de los datos, agregue el mapa XYZ de Google Maps desde la url https://mt1.google.com/vt/lyrs=m&x={x}&y={y}&z={z}

<div align="center"><img src="graph/QGIS_AddLayer.jpg" alt="R.SIGE" width="100%" border="0" /></div>

3. Exporte la capa filtrada de Departamentos como [/shp/ColombiaDptoContinental.shp](../../file/shp/ColombiaDptoContinental.zip). Con el calculador de campo, calcular el área geodésica en un campo numérico real de 20 de longitud y 10 decimales de precisión con el nombre `AGm2`. 

<div align="center"><img src="graph/QGIS_SaveVectorAs.jpg" alt="R.SIGE" width="100%" border="0" /></div>

4. Disuelva la capa _/shp/ColombiaDptoContinental.shp_ para obtener el límite continental de Colombia, nombre como [/shp/ColombiaContinental.shp](../../file/shp/ColombiaContinental.zip).

<div align="center"><img src="graph/QGIS_Dissolve.jpg" alt="R.SIGE" width="100%" border="0" /></div>

5. Para la capa _/shp/ColombiaContinental.shp_, cree campos numéricos reales con 10 de precisión y calcule los límites geográficos continentales de Colombia.

* North = `y_max(transform($geometry, layer_property(@layer, 'crs'),'EPSG:4326'))`
* South = `y_min(transform($geometry, layer_property(@layer, 'crs'),'EPSG:4326'))`
* East = `x_max(transform($geometry, layer_property(@layer, 'crs'),'EPSG:4326'))`
* West = `x_min(transform($geometry, layer_property(@layer, 'crs'),'EPSG:4326'))`

<div align="center"><img src="graph/QGIS_FieldCalculator.jpg" alt="R.SIGE" width="100%" border="0" /></div>


## 2. Descarga de datos climatológicos ERA5 Land (10km)

Descargar los datos de radiación y velocidad del viento en sus componentes norte y este desde https://cds.climate.copernicus.eu/ para el rango 1950 a 2024 (correspondientes a 900 meses).

Límites

* North: 12.5
* South: -4.3
* East: -66.8
* West: -79.1

Variables climatológicas

| Variable [^1]                                                                                     |       Unidades        | Descripción                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|---------------------------------------------------------------------------------------------------|:---------------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Surface net solar radiation (**ssr**)<br><sub>Radiación solar de onda corta</sub>                 |         J m-2         | Amount of solar radiation (also known as shortwave radiation) reaching the surface of the Earth (both direct and diffuse) minus the amount reflected by the Earth's surface (which is governed by the albedo).Radiation from the Sun (solar, or shortwave, radiation) is partly reflected back to space by clouds and particles in the atmosphere (aerosols) and some of it is absorbed. The rest is incident on the Earth's surface, where some of it is reflected. The difference between downward and reflected solar radiation is the surface net solar radiation. This variable is accumulated from the beginning of the forecast time to the end of the forecast step. The units are joules per square metre (J m-2). To convert to watts per square metre (W m-2), the accumulated values should be divided by the accumulation period expressed in seconds. The ECMWF convention for vertical fluxes is positive downwards                                                                                                                                       |
| 10m u-component of wind (**u10**)<br><sub>Componente este del viento a 10 metros</sub>            |         m s-1         | Eastward component of the 10m wind. It is the horizontal speed of air moving towards the east, at a height of ten metres above the surface of the Earth, in metres per second. Care should be taken when comparing this variable with observations, because wind observations vary on small space and time scales and are affected by the local terrain, vegetation and buildings that are represented only on average in the ECMWF Integrated Forecasting System. This variable can be combined with the V component of 10m wind to give the speed and direction of the horizontal 10m wind                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 10m v-component of wind (**v10**)<br><sub>Componente norte del viento a 10 metros</sub>           |         m s-1         | Northward component of the 10m wind. It is the horizontal speed of air moving towards the north, at a height of ten metres above the surface of the Earth, in metres per second. Care should be taken when comparing this variable with observations, because wind observations vary on small space and time scales and are affected by the local terrain, vegetation and buildings that are represented only on average in the ECMWF Integrated Forecasting System. This variable can be combined with the U component of 10m wind to give the speed and direction of the horizontal 10m wind                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

1. En https://cds.climate.copernicus.eu/, seleccione la opción _Datasets_

<div align="center"><img src="graph/Chrome_Copernicus1.jpg" alt="R.SIGE" width="100%" border="0" /></div>

2. En la ventana de búsqueda ingrese _ERA5-Land monthly averaged data from 1950 to present_

<div align="center"><img src="graph/Chrome_Copernicus2.jpg" alt="R.SIGE" width="100%" border="0" /></div>

3. De clic en la pestaña _Download data_ y seleccione:

* Product type: Monthly average reanalysis.
* Variable: Surface net solar radiation, 10m u-component of wind, 10m v-component of wind.
* Year: 1950 to 2024.
* Month: January to December.
* Hour: 00:00.
* Sub-region extraction: North 12.5, South -4.3, West -79.1, East -66.8.
* Format: Zipped NetCDF-3 (experimental)

<div align="center"><img src="graph/Chrome_Copernicus3.jpg" alt="R.SIGE" width="100%" border="0" /></div>
<div align="center"><img src="graph/Chrome_Copernicus4.jpg" alt="R.SIGE" width="100%" border="0" /></div>
<div align="center"><img src="graph/Chrome_Copernicus5.jpg" alt="R.SIGE" width="100%" border="0" /></div>
<div align="center"><img src="graph/Chrome_Copernicus5a.jpg" alt="R.SIGE" width="100%" border="0" /></div>
<div align="center"><img src="graph/Chrome_Copernicus5b.jpg" alt="R.SIGE" width="100%" border="0" /></div>

4. Para solicitar los datos, de clic en el botón _Login/Register to submit request_ o _Submit Form_ si previamente ya había ingresado con su cuenta de usuario de Copernicus.

<div align="center"><img src="graph/Chrome_Copernicus6.jpg" alt="R.SIGE" width="100%" border="0" /></div>

Automáticamente, será redirigido a la ventana de solicitudes donde será necesario esperar hasta que sea completada la segmentación de descarga de datos solicitada. Una vez termine el proceso de extracción de datos aparecerá el botón de descarga. Descargue, guarde y renombre el dataset como [/data/ERA5/ERA5_land_monthly_climatological_var_010dd_ssr_uv10_Colombia.nc](../../file/data/ERA5/)

<div align="center"><img src="graph/Chrome_Copernicus7.jpg" alt="R.SIGE" width="100%" border="0" /></div>


## 3. Análisis de potencial energético solar usando ERA5 Land Monthly


### 3.1. Visualización y procesamiento

1. Desde el archivo _/data/ERA5/ERA5_land_monthly_climatological_var_010dd_ssr_uv10_Colombia.nc_, cargue la variable _ssr_ correspondiente a Radiación solar de onda corta. En el panel _Layers_, de clic en el símbolo de interrogación y defina el CRS 4326. 

<div align="center"><img src="graph/QGIS_AddLayer1.jpg" alt="R.SIGE" width="100%" border="0" /></div>

2. Exporte en formato GeoTiff y con el CRS 9377, el mapa _ssr_ y guarde cómo [/grid/ERA5_land_monthly_climatological_var_010dd_ssr_Colombia.tif](../../file/grid/ERA5_land_monthly_climatological_var_010dd_ssr_Colombia.zip). Una vez terminado, remueva de _Layers_ el mapa _ssr_ proveniente del archivo _.nc_.

<div align="center"><img src="graph/QGIS_SaveRasterLayerAs.jpg" alt="R.SIGE" width="100%" border="0" /></div>

3. En la consola de Python, cargue el script [/src/qgis_netcdf_stat.py](https://github.com/rcfdtools/R.HydroTools/blob/main/file/src/qgis_netcdf_stat.py). Verifique y ajuste las rutas de ubicación de los archivos descargados.

> 🔥Para la correcta ejecución del script, es necesario crear la carpeta _/temp/stat_ y la carpeta /table.

Rutas

* raster_path = 'D:/R.TSIG/file/grid/ERA5_land_monthly_climatological_var_010dd_ssr_Colombia.tif'
* polygon_path = 'D:/R.TSIG/file/shp/ColombiaDptoContinental.shp'
* output_path = 'D:/R.TSIG/file/temp/stat/'

<div align="center"><img src="graph/QGIS_PythonConsole.jpg" alt="R.SIGE" width="100%" border="0" /></div>

4. Ejecute el script y espere hasta que sean evaluadas las 900 bandas correspondientes a 75 años de datos. El análisis estadístico es realizado para cada uno de los Departamentos de Colombia. Luego de finalizada la ejecución, obtendrá el archivo [/table/SSR_stat.csv](../../file/table/SSR_stat.csv) con los estadísticos zonales de cada instante de tiempo.

<div align="center"><img src="graph/QGIS_PythonConsole1.jpg" alt="R.SIGE" width="100%" border="0" /></div>

5. Desde el menú _Layer / Add Layer / Add Delimited Text Layer..._, cargue al proyecto el archivo de resultados estadísticos que contiene 28800 registros correspondientes a 900 bandas multiplicadas por 32 polígonos continentales de Departamentos.

<div align="center"><img src="graph/QGIS_AddDelimitedTextLayer.jpg" alt="R.SIGE" width="100%" border="0" /></div>

Podrá observar los siguientes campos de atributos:

| Campo      | Tipo    | Descripción                                                                                                                                 |
|:-----------|:--------|:--------------------------------------------------------------------------------------------------------------------------------------------|
| DeCodigo   | Integer | Código de Departamento                                                                                                                      |
| DeNombre   | Text    | Nombre de Departamento                                                                                                                      |
| DeArea     | Double  | Area planar del Departamento en km²                                                                                                         |
| DeNorma    | Text    | Norma nacional de reconocimiento de límites geográficos del Departamento                                                                    |
| AGm2       | Double  | Area geográfica del Departamento en m² calculada a partir del CRS 9377 (campo numérico real de 20 de longitud y 10 decimales de precisión)  |
| SSR_count  | Integer | Conteo de pixeles evaluado en la estadística zonal por Departamento y por mes                                                               |
| SSR_mean   | Double  | Promedio zonal de valores de radiación solar en J/m² por Departamento y por mes                                                             |
| SSR_stdev  | Double  | Desviación estándar zonal de valores de radiación solar en J/m² por Departamento y por mes                                                  |
| Band       | Integer | Número de banda, p . ej., 1 corresponde a 1950/01/01                                                                                        |
| Date       | Date    | Fecha correspondiente al número de banda                                                                                                    |
| Decade     | Integer | Década correspondiente a la fecha de la banda                                                                                               |
| Year       | Integer | Año correspondiente a la fecha de la banda                                                                                                  |
| Month      | Integer | Mes correspondiente a la fecha de la banda                                                                                                  |
| MonthDays  | Integer | Días en el mes correspondientes a cada banda                                                                                                |
| MonthSecs  | Integer | Segundos en el mes correspondientes a cada banda                                                                                            |
| SSR_Wattm2 | Double  | Potencia de energía solar o irradiancia por Departamento en Watt/m² y para cada mes. Se obtiene de: `SSR_mean / MonthSecs`                  |
| SSR_GWatt  | Double  | Potencia solar total sobre toda la superficie del Departamento en Giga Watt para cada mes. Se obtiene de: `SSR_Wattm2 * AGm2 / 1e9`         |

<div align="center"><img src="graph/QGIS_AddDelimitedTextLayer1.jpg" alt="R.SIGE" width="100%" border="0" /></div>


### 3.2. Análisis de resultados

1. Utilizando la herramienta _Vector analysis / Statistics by categories_, obtenga sumatoria de la radiación solar de cada año. En los campos categóricos incluya `DeCodigo`, `DeNombre`, `Decade`, `Year` y utilice `SSR_mean` como el campo numérico para el cálculo estadístico. Guarde el archivo de resultados como [/table/SSR_stat_year.csv](../../file/table/SSR_stat_year.csv). 

> Obtendrá 2400 registros correspondientes a dividir 28800 entre 12 meses. El campo `sum` contendrá la sumatoria de los valores mensuales de cada año y cada Departamento. Automáticamente, será cargado el archivo de resultados al proyecto, remuévalo para luego cargarlo como un archivo de texto delimitado.

<div align="center"><img src="graph/QGIS_StatisticsByCategories.jpg" alt="R.SIGE" width="100%" border="0" /></div>

2. Desde el menú _Layer / Add Layer / Add Delimited Text Layer..._, cargue al proyecto el archivo de resultados estadísticos _/table/SSR_stat_year.csv_.

<div align="center"><img src="graph/QGIS_AddDelimitedTextLayer2.jpg" alt="R.SIGE" width="100%" border="0" /></div>

3. A partir del archivo _/table/SSR_stat_year.csv_ adicionado y con la misma herramienta _Statistics by categories_, obtenga el promedio total multianual de la radiación solar por Departamento. Guarde el archivo de resultados como [/table/SSR_stat_depto.csv](../../file/table/SSR_stat_depto.csv).

> Obtendrá 32 registros correspondientes a dividir 2400 entre 75 años. El campo `mean` contendrá el promedio de los valores totales anuales de cada Departamento. Al ordenar ascendentemente los valores de la columna mean, podrá observar que el Departamento con menor promedio radiación sola es Chocó con 127150449.8 J/m² y el de mayor promedio es Atlántico con 193637963.5 J/m² seguido de La Guajira con 191980068.9 J/m².

<div align="center"><img src="graph/QGIS_StatisticsByCategories1.jpg" alt="R.SIGE" width="100%" border="0" /></div>

Opcionalmente, puede cargar la tabla de resultados _SSR_stat_depto.csv_ como una tabla virtual para ordenar ascendentemente los resultados a través de SQL.

```
SELECT * 
FROM SSR_stat_depto 
ORDER BY mean ASC;
```
<div align="center"><img src="graph/QGIS_VirtualLayer.jpg" alt="R.SIGE" width="80%" border="0" /></div>

4. Utilizando el complemento _Data Plotly_, cree un gráfico de barras que represente los valores medios anuales obtenidos por Departamento.

<div align="center"><img src="graph/QGIS_DataPlotly.jpg" alt="R.SIGE" width="100%" border="0" /></div>

5. En la tabla _/table/SSR_stat_year.csv_, filtre los registros 75 registros anuales correspondientes al Departamento del Atlántico y grafique por dispersión la serie de valores anuales contenida en el campo `sum` cada año. 

<div align="center"><img src="graph/QGIS_DataPlotly1.jpg" alt="R.SIGE" width="100%" border="0" /></div>


## 4. Índice Estandarizado de Precipitación (SPI)

El Índice Estandarizado de Precipitación (SPI) es un indicador climático que mide qué tan seca o húmeda ha sido la lluvia en un lugar durante un período determinado, en comparación con el registro histórico de esa misma zona. Creado por McKee, Doesken y Kleist en 1993, muestra cuántas desviaciones estándar se aleja la precipitación acumulada de su valor normal. Como está normalizado, permite comparar regiones con climas muy distintos y analizar tanto sequías como episodios muy lluviosos.

**¿Cómo se interpreta?**

* Valores cercanos a 0 (entre -1 y +1): Condiciones normales.
* Valores negativos (por debajo de -1): Déficit de lluvia o sequía. Por ejemplo, un SPI de -2.3 significa que la lluvia estuvo 2.3 desviaciones estándar por debajo del promedio.
* Valores positivos (por encima de +1): Exceso de lluvia o períodos más húmedos de lo habitual.

**Escalas temporales más comunes**

Se calcula sumando la lluvia en ventanas de tiempo distintas (como 1, 3, 6, 12, 24 o 48 meses) según el recurso que interese evaluar:

* Corto plazo (1 a 3 meses): Refleja la humedad del suelo y la sequía agrícola.
* Mediano y largo plazo (6 meses o más): Se relaciona con los caudales de los ríos, los embalses y el agua subterránea.

**¿Cómo se calcula?**

Para calcular el SPI en un sitio específico, se sigue este proceso estadístico:

1. Reunir datos históricos: se toma una serie larga de precipitaciones mensuales (idealmente de al menos 20 a 30 años, aunque se prefieren 50 años o más).
2. Elegir la escala temporal: se acumula la lluvia según la ventana deseada (por ejemplo, totales móviles de 3 o 12 meses).
3. Ajustar a una distribución de probabilidad: como la lluvia no sigue una curva normal simple (puede haber muchos meses con poca lluvia y algunos muy lluviosos), los datos acumulados se ajustan a una distribución como la gamma o la Pearson Tipo III.
4. Transformar a una normal estándar: esa probabilidad acumulada se convierte en una distribución normal estándar con media 0 y varianza 1. Ese valor resultante es el SPI.

> Una limitación del SPI es que solo usa datos de lluvia y no incluye la temperatura ni la evapotranspiración. Cuando importa cuánto se evapora el agua con el calor, suele usarse un índice relacionado llamado SPEI.

✏️ Utilizando el script [qgis_netcdfstat.py](https://github.com/rcfdtools/R.HydroTools/blob/main/file/src/python_era5_spi_spei.py) y para las [Subzonas Hidrográficas (SZH) del IDEAM](https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/Zonificaci-n-Hidrogr-fica-Colombia/5kjg-nuda), calcule los valores del Índice Estandarizado de Precipitación (SPI) y determine cúales son la subzonas con el mayor y menor potencial hídrico para embalsamiento y producción de energía hidroeléctrica. Considere escalas temporales de 6 o más meses. Archivos .nc con índices calculados en [ERA5](https://github.com/rcfdtools/R.TSIG/tree/main/file/data/ERA5).


## 5. Índice Estandarizado de Precipitación y Evapotranspiración (SPEI)

El Índice Estandarizado de Precipitación y Evapotranspiración (SPEI) (por sus siglas en inglés, Standardized Precipitation Evapotranspiration Index) es un índice climático y multiescalar utilizado en hidrología para detectar, monitorear y analizar la severidad de las sequías. A diferencia de índices tradicionales como el SPI, que solo consideran la lluvia, el SPEI evalúa el balance hídrico climático calculando la diferencia entre el aporte de agua (precipitación) y la demanda atmosférica (evapotranspiración potencial).

**Características principales**

* Sensibilidad a la temperatura: Al incluir la evapotranspiración potencial (ETP), captura el impacto del calentamiento global y las altas temperaturas sobre la pérdida de agua del suelo y la vegetación.
* Carácter multiescalar: Puede calcularse en diferentes ventanas de tiempo (desde 1 hasta 48 meses) para evaluar distintos tipos de sequía: Corto plazo (1 a 3 meses): Refleja la humedad del suelo y permite identificar sequías meteorológicas y agrícolas. Largo plazo (12 meses o más): Se relaciona con el caudal de los ríos, el almacenamiento en embalses y la recarga de acuíferos (sequía hidrológica).
* Estandarización: Sus valores se expresan en desviaciones estándar respecto al promedio histórico de una región, lo que permite comparar la severidad de la sequía entre diferentes climas y épocas del año.

**Interpretación de valores**

Un valor de 0 representa condiciones normales (sin anomalía respecto al promedio histórico). Los valores negativos indican déficit hídrico y los positivos indican superávit.

✏️ Utilizando el script [qgis_netcdfstat.py](https://github.com/rcfdtools/R.HydroTools/blob/main/file/src/python_era5_spi_spei.py) y para las [Subzonas Hidrográficas (SZH) del IDEAM](https://www.datos.gov.co/Ambiente-y-Desarrollo-Sostenible/Zonificaci-n-Hidrogr-fica-Colombia/5kjg-nuda), calcule los valores del Índice Estandarizado de Precipitación y Evotranspiración (SPEI) y determine cúales son la subzonas con el mayor y menor potencial hídrico para embalsamiento y producción de energía hidroeléctrica. Considere escalas temporales de 6 o más meses. Archivos .nc con índices calculados en [ERA5](https://github.com/rcfdtools/R.TSIG/tree/main/file/data/ERA5).


## Referencias

* https://data.europa.eu/data/datasets/d08cd288-a2c5-4c8d-a621-eedc33fab449?locale=es
* https://www.ecmwf.int/en/forecasts/dataset/ecmwf-reanalysis-v5
* [ERA5: How to calculate wind speed and wind direction from u and v components of the wind?](https://confluence.ecmwf.int/pages/viewpage.action?pageId=133262398)
* https://gmd.copernicus.org/articles/17/7083/2024/
* https://pypi.org/project/climate-indices/
* https://pyet.readthedocs.io/en/latest/
* https://www.nature.com/articles/s41597-025-04896-y
* https://drought.emergency.copernicus.eu/data/factsheets/factsheet_spi.pdf


##

_R.TSIG es de uso libre para fines académicos, conoce nuestra licencia, cláusulas, condiciones de uso y como referenciar los contenidos publicados en este repositorio, dando [clic aquí](../../LICENSE.md)._

_¡Encontraste útil este repositorio!, apoya su difusión marcando este repositorio con una ⭐ o síguenos dando clic en el botón Follow de [rcfdtools](https://github.com/rcfdtools) en GitHub._


| [:house: Inicio](../../README.md) | [:beginner: Ayuda / Colabora](https://github.com/rcfdtools/R.TSIG/discussions/1) |
|-----------------------------------|----------------------------------------------------------------------------------|

[^1]: https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-land-monthly-means?tab=overview