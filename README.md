# Análisis de Clientes y Tasa de Abandono en una Plataforma de Streaming
## Descripción
En este proyecto se realiza un análisis completo de una base de datos de clientes pertenecientes a una plataforma de streaming. El objetivo principal es entender el comportamiento de los usuarios, analizar su rentabilidad y detectar posibles factores que influyen en la cancelación del servicio (churn).  


Este trabajo busca simular un caso real de análisis de negocio en un modelo basado en suscripciones, donde la retención de clientes es un factor clave para la sostenibilidad del negocio.

Se ha tomado una base de datos procedente de Kaggle [(puede descargarla aquí)](https://www.kaggle.com/datasets/abdulwadood11220/netflix-customer-churn-dataset?) y a traves de técnicas de análisis de datos se ha elaborado un Dashboard interactivo.

## Estructura del proyecto
El repositorio se organiza de la siguiente manera: 
```
├── data/ # Datos crudos
├── results/ # Excel con datos procesados y Dashboard interactivo
├── README.md # Descripción del proyecto
```

## Instalación y requisitos
El análisis se ha realizado exclusivamente con [Microsoft Excel](https://www.microsoft.com/es-es/microsoft-365/excel), utilizando:

- Limpieza y transformación de datos.
- Creación de variables derivadas.
- Tablas dinámicas.
- Gráficos dinámicos.
- Segmentadores interactivos.
## Preparación y Transformación de los Datos
Antes de comenzar el análisis, fue necesario revisar y preparar la base de datos.
Durante esta fase se realizaron las siguientes acciones:

- Revisión de valores incoherentes en variables como edad y consumo.
- Verificación de la variable churned, codificada como 0 (cliente activo) y 1 (cliente que ha abandonado).
- Cálculo de ingresos anuales a partir de la cuota mensual.
- Creación de nuevas variables estratégicas como:	Segmentación por rangos de edad,
segmentación por nivel de consumo (bajo, medio y alto) y agrupación de clientes según nivel de actividad.

Estas transformaciones permitieron enriquecer el análisis y facilitar una interpretación más estructurada de los datos.
## Análisis descriptivo
El análisis se centró en responder a tres grandes preguntas:

1.	¿Quiénes son los clientes?
2.	¿Qué segmentos generan más ingresos?
3.	¿Qué factores están relacionados con el abandono?

**Indicadores generales**
> El análisis muestra que la tasa global de abandono es del 50,3%, lo que implica que aproximadamente la mitad de los clientes han cancelado el servicio. Este dato resulta relevante, ya que en un modelo de suscripción la retención es fundamental para la estabilidad financiera.

**Tipo de suscripción**
> Se observaron diferencias tanto en distribución de clientes como en tasas de abandono según el plan contratado. Esto sugiere que no todos los planes generan el mismo nivel de fidelización ni el mismo impacto en ingresos.

**Segmentación por edad y consumo**
> El estudio por rangos de edad permitió identificar qué grupos concentran mayor consumo y cuáles presentan mayores niveles de abandono.
El gráfico de dispersión entre edad y horas consumidas ayudó a visualizar la relación entre ambas variables y detectar patrones de comportamiento.

**Método de pago**
> Se identificaron diferencias en la tasa de abandono según el método de pago utilizado, lo que podría indicar distintos niveles de compromiso o facilidad de cancelación.

**Análisis geográfico**
> El análisis por región permitió comparar ingresos y comportamiento de los clientes en distintos mercados, lo que resulta útil desde una perspectiva estratégica.
## Resultados y conclusiones
A partir del análisis realizado, se ha elabordo un Dashboard de visualización interactivo donde se pueden destacar las siguientes conclusiones:
- La **tasa de abandono es elevada** y representa un área prioritaria de mejora.
- Existen **diferencias significativas en retención** según tipo de suscripción.
- Determinados **segmentos demográficos presentan mayor rentabilidad**.
- El **nivel de consumo** parece estar relacionado con la **permanencia** en la plataforma.
- La **segmentación es clave** para diseñar estrategias específicas de **fidelización**.
### Autor
Jesús Pérez - Alumno máster Data & Analytics.

GitHub: [@jesusperez4](https://github.com/jesusperez4)


