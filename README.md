🎓 Educación Superior y Desarrollo Económico
Análisis de matriculación, PBI per cápita y natalidad (1990–2021)

Proyecto Final – Data Science II (Coderhouse)
Autora: Catalina Siches

📘 Descripción General

Este proyecto analiza cómo factores demográficos, económicos, temporales y geográficos influyen en las matriculaciones de educación superior entre los años 1990 y 2021, abarcando más de 180 países y los 6 continentes.

Se construyó un dataset propio combinando fuentes oficiales (World Bank + UNESCO), se desarrolló un EDA completo, se generaron nuevas variables (como nacimientos estimados 19 años antes), y finalmente se entrenaron varios modelos de Machine Learning para predecir la tasa de matriculación futura.

📊 Fuentes de Datos
🌍 Continentes y Países

Kaggle – Countries by Continent
(Para asignar continente de forma estandarizada)
https://www.kaggle.com/datasets/hserdaraltan/countries-by-continent

📈 Indicadores Económicos y Demográficos

World Bank API

PBI per cápita (NY.GDP.PCAP.CD)

Tasa Matriculación Terciario (SE.TER.ENRR)

Tasa de natalidad (SP.DYN.CBRT.IN)

Población total (SP.POP.TOTL)
https://datahelpdesk.worldbank.org/knowledgebase/topics/125589-developer-information

🎓 Datos Educativos

UNESCO API – Tasa bruta de matriculación terciario
https://pypi.org/project/unesco-reader/

🧾 Diccionario de Datos
Columna	Descripción
Continente	Continente al que pertenece el país
Pais	Nombre del país
Año	Año de referencia del PBI y matriculación
PIB_PC_USD	Producto Bruto Interno per cápita (USD)
Porcentaje_Matricula	Tasa bruta de matrícula en educación superior
Año_Natalidad	Año correspondiente a 19 años previos
Tasa_Natalidad	Nacimientos por cada 1.000 habitantes
Nacimientos	Nacimientos estimados (Tasa × Población / 1000)
PBI_Log / Nacimientos_Log	Transformaciones logarítmicas para estabilizar outliers
🎯 Objetivo del Proyecto

El objetivo es predecir la tasa de matriculación en educación superior utilizando:

PBI per cápita

Natalidad histórica (19 años antes)

Nacimientos estimados

Año

Continente

País

Esto permite anticipar la demanda educativa, planificar recursos y entender qué factores explican mejor la matriculación a nivel global.

💼 Contexto Comercial

La educación superior tiene un rol clave en el crecimiento económico.
Conocer qué variables afectan la matriculación ayuda a:

Planificar infraestructura y financiamiento

Diseñar políticas educativas

Detectar regiones vulnerables

Anticipar tendencias demográficas

🧠 Problema a Resolver

En un mundo donde:

La tasa de natalidad disminuye globalmente

El PBI fluctúa según ciclos económicos

La demanda educativa crece

Es necesario entender qué factor (económico o demográfico) impacta más en quién accede a la educación superior.

💡 Hipótesis de Trabajo

📉 Menor natalidad no necesariamente implica menor porcentaje de matriculación, ya que la métrica es relativa al grupo etario.

💵 Mayor PBI per cápita → Mayor capacidad de los jóvenes para continuar estudios.

🌍 Las diferencias por continente son significativas.

⚙️ Metodología
1️⃣ Recolección de Datos

Llamadas a APIs del World Bank y UNESCO

Integración del dataset de países por continente

Obtención del PBI per cápita anterior (t-1)

2️⃣ Limpieza & Unificación

Homogeneización nombres de países

Merge por código ISO

Lags temporales y creación de nuevas variables

Eliminación de duplicados y valores inconsistentes

3️⃣ Feature Engineering

Cálculo de nacimientos estimados

Transformaciones logarítmicas para reducir outliers

One-Hot Encoding para continentes

Codificación ordinal para países

4️⃣ EDA (Análisis Exploratorio)

Mapas de calor

Mapas mundiales

Boxplots & scatterplots

Comparaciones entre continentes

5️⃣ Modelado Predictivo

Se entrenaron y compararon varios modelos:

Modelo	R²	RMSE	MAE	Tiempo
Random Forest	0.946	6.28	3.80	133 s
Linear Regression	0.61	17+	—	—
CatBoost Base	0.957	5.64	3.72	1.3 s
CatBoost GridSearch	0.971	4.60	3.06	368 s
CatBoost RandomSearch	0.961	5.36	3.35	112 s
6️⃣ Interpretabilidad

Importancia de features

Comparación entre modelos

SHAP values (para CatBoost)

🏁 Conclusiones Principales

CatBoost + RandomSearch logra el mejor balance entre precisión, eficiencia y escalabilidad.

Para este dataset global:
🥇 Tasa de Natalidad y Nacimientos Estimados → son las variables más relevantes.
🥈 El PBI per cápita logarítmico también tiene un impacto fuerte.
🥉 Pais y Año aportan contexto estructural importante.

La relación demografía–matriculación se mantiene estable, pero las diferencias por continente son significativas.

🔮 Próximos Pasos

Incorporar datos más recientes a medida que estén disponibles

Agregar variables como:

Inversión en educación

Educación pública vs. privada

Egresos de secundaria

Migración estudiantil

Crear modelos por región o clusters de países

Desarrollar una herramienta interactiva de predicción

🧩 Tecnologías Utilizadas

Python: pandas, numpy, matplotlib/plotly, scikit-learn

CatBoost

Google Colab

APIs del World Bank y UNESCO

GitHub

👩‍💻 Autora

Catalina Siches
Proyecto Final – Data Science II
Coderhouse — Comisión 74260
