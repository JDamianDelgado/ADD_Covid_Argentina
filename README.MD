# Análisis demográfico del COVID-19 en Argentina

Análisis exploratorio de datos (EDA) sobre la distribución por edad de los casos confirmados de COVID-19 registrados en un dataset del Ministerio de Salud de Argentina.

El proyecto utiliza Python para explorar la calidad de los datos, limpiar los registros, unificar las unidades de edad y visualizar la distribución de casos por grupo etario.

## Objetivo

Analizar la distribución de los casos confirmados según la edad e identificar los grupos etarios con mayor cantidad de registros en la versión del dataset utilizada.

## Preguntas de investigación

1. ¿Cuál es la edad media de los casos confirmados?
2. ¿Cómo se distribuyen las edades?
3. ¿Qué grupo etario concentra más casos registrados?
4. ¿Qué porcentaje del total analizado representa cada grupo?
5. ¿Qué patrones se observan en la distribución por edad?

## Herramientas

| Herramienta      | Uso en el proyecto                                         |
| ---------------- | ---------------------------------------------------------- |
| Python           | Procesamiento y análisis de datos                          |
| Pandas           | Exploración, filtrado, limpieza y agrupación               |
| NumPy            | Conversión de las edades expresadas en meses a años        |
| Matplotlib       | Creación y personalización de gráficos                     |
| Seaborn          | Visualización de la distribución de edades                 |
| Jupyter Notebook | Presentación del código, los resultados y las conclusiones |

## Datos utilizados

**Fuente original:** Ministerio de Salud de Argentina, según la documentación del análisis.

**Sitio de descarga utilizado:** Kaggle, publicación del usuario `simonlozada`.

**Archivo:** `Covid19Casos.csv`.

**Enlace al dataset:** [Coronavirus in Argentina — Kaggle](https://www.kaggle.com/datasets/simonlozada/coronavirus-in-argentina).

**Fecha de corte o período cubierto:** no especificado en la documentación disponible del análisis.

Las cifras presentadas corresponden al archivo utilizado en este proyecto. No deben interpretarse como totales actualizados de toda la pandemia.

Se seleccionaron las siguientes variables:

| Variable                | Descripción                          |
| ----------------------- | ------------------------------------ |
| `edad`                  | Valor numérico de la edad registrada |
| `edad_años_meses`       | Unidad de la edad: años o meses      |
| `clasificacion_resumen` | Clasificación del caso               |

La exploración inicial identificó estas clasificaciones:

| Clasificación  | Registros |
| -------------- | --------: |
| Confirmados    | 5.012.752 |
| Descartados    | 9.620.388 |
| Sospechosos    | 1.705.649 |
| Sin clasificar |       441 |

Para responder las preguntas de investigación se utilizaron exclusivamente los registros clasificados como **Confirmado**.

## Metodología

1. **Exploración inicial:** revisión de dimensiones, tipos de datos, valores nulos, estadísticas descriptivas y clasificaciones.
2. **Selección de casos:** filtrado de los registros confirmados.
3. **Limpieza:** conservación de edades no nulas y no negativas, expresadas en años entre 0 y 120, o en meses entre 0 y 11.
4. **Unificación de unidades:** conversión de meses a años mediante la división por 12, creando la variable `edad_anios`.
5. **Análisis descriptivo:** cálculo de media, mediana, cuartiles y desviación estándar.
6. **Agrupación y visualización:** construcción de grupos etarios, cálculo de frecuencias y porcentajes, y elaboración de gráficos.

El límite de 120 años se adoptó como criterio provisional de validación. El procesamiento se realizó sobre copias de los datos, sin modificar el archivo original.

### Resultados de la limpieza

| Motivo de exclusión reportado | Registros |
| ----------------------------- | --------: |
| Edades negativas              |         4 |
| Edades superiores a 120 años  |       237 |
| Edades nulas                  |     1.164 |
| **Total excluido**            | **1.405** |

De los **5.012.752 casos confirmados iniciales**, se conservaron **5.011.347 registros** para el análisis por edad.

### Grupos etarios

Se definieron ocho grupos: **0–17, 18–29, 30–39, 40–49, 50–59, 60–69, 70–79 y 80 años o más**.

Los porcentajes se calcularon sobre los 5.011.347 registros conservados después de la limpieza.

## Principales resultados

| Indicador                                           |  Resultado |
| --------------------------------------------------- | ---------: |
| Casos confirmados incluidos en el análisis por edad |  5.011.347 |
| Edad media                                          | 39,78 años |
| Mediana                                             |    38 años |
| Primer cuartil (25 %)                               |    27 años |
| Tercer cuartil (75 %)                               |    51 años |
| Desviación estándar aproximada                      | 17,51 años |
| Grupo con mayor cantidad de registros               | 18–29 años |
| Registros del grupo de 18–29 años                   |  1.171.964 |
| Participación del grupo de 18–29 años               |    23,39 % |
| Participación conjunta de los grupos de 18–39 años  |    46,16 % |

El grupo de **18 a 29 años** presenta la mayor frecuencia absoluta de casos registrados. En conjunto, las personas de **18 a 39 años** representan el **46,16 %** de los registros analizados.

La media de **39,78 años** y la mediana de **38 años** resumen la tendencia central de las edades. El 50 % central de los registros se encuentra entre **27 y 51 años**.

## Visualizaciones

El notebook incluye:

- **Histograma:** muestra la distribución de edades de los casos confirmados.
- **Gráfico de barras:** compara la cantidad de registros por grupo etario.
- **Diagrama de caja:** resume la mediana, la dispersión y los valores alejados del centro de la distribución. Un valor señalado por este gráfico no implica, por sí solo, un error de registro.

## Cómo ejecutar el análisis

### 1. Clonar el repositorio

```bash
git clone https://github.com/JDamianDelgado/ADD_Covid_Argentina.git
cd ADD_Covid_Argentina
```

### 2. Crear y activar un entorno virtual

```bash
python -m venv .venv
```

En Windows, desde PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

En Linux o macOS:

```bash
source .venv/bin/activate
```

### 3. Instalar las dependencias

```bash
python -m pip install pandas numpy matplotlib seaborn notebook
```

### 4. Preparar el archivo de datos

Si el CSV no está incluido en el repositorio, descargarlo desde [Coronavirus in Argentina en Kaggle](https://www.kaggle.com/datasets/simonlozada/coronavirus-in-argentina) y extraerlo si se descarga comprimido.

Para reproducir las cifras de este proyecto se necesita la misma versión utilizada en el análisis; su fecha de corte aún no está documentada.

Colocar `Covid19Casos.csv` en la misma carpeta que `analisis_covid19_Arg.ipynb`, ya que el notebook utiliza esta ruta relativa:

```python
df = pd.read_csv("Covid19Casos.csv")
```

### 5. Ejecutar el notebook

```bash
python -m notebook
```

Abrir `analisis_covid19_Arg.ipynb` y ejecutar las celdas en orden, desde el inicio. También puede abrirse en VS Code seleccionando el entorno virtual como kernel.

El archivo contiene millones de registros, por lo que la carga y el procesamiento pueden requerir una cantidad considerable de memoria RAM. Utilizar otra versión del dataset puede producir resultados distintos.

## Limitaciones

- Los resultados describen casos registrados en el archivo analizado; no representan todas las infecciones ocurridas en Argentina.
- No se calcularon tasas por población ni ajustes por la estructura etaria. Una mayor cantidad de registros no permite concluir que un grupo tenga mayor riesgo individual de infección.
- Los grupos etarios tienen amplitudes diferentes. Sus cantidades y porcentajes no equivalen a una comparación por año de edad.
- No se verificó si una misma persona puede aparecer en más de un registro. Los conteos se interpretan como registros de casos, no como personas únicas.
- El análisis depende de la calidad de las edades registradas y de los criterios de limpieza aplicados.
- La fecha de corte y la versión del dataset deben documentarse para delimitar el alcance temporal y facilitar la reproducción exacta de los resultados.

## Conclusión

En los datos analizados, los casos confirmados se concentran principalmente entre los **18 y los 39 años**, y el grupo de **18 a 29 años** reúne la mayor cantidad de registros.

Estos hallazgos describen la distribución por edad de los casos incluidos en el estudio. Para evaluar diferencias de riesgo entre grupos sería necesario incorporar información poblacional y un alcance temporal definido.

## Posibles líneas de investigación

- Comparación de los casos por sexo.
- Distribución geográfica de los registros.
- Evolución temporal de los casos confirmados.
- Análisis de fallecimientos por grupo etario.
- Cálculo de tasas por edad utilizando denominadores poblacionales del mismo período.

## Autor

[JDamianDelgado](https://github.com/JDamianDelgado)
