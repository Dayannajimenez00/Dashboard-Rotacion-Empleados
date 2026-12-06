# Dashboard interactivo de rotación de empleados – IBM HR Analytics

## 1. Descripción del proyecto

Este proyecto consiste en el desarrollo de un dashboard interactivo para analizar la rotación de empleados de una organización, utilizando el conjunto de datos **IBM HR Analytics Employee Attrition & Performance**. El dataset contiene información de 1.470 empleados y 35 variables relacionadas con sus características personales, laborales y salariales.

El objetivo principal es explorar los factores asociados con la permanencia y el retiro de los empleados, mediante indicadores estadísticos, filtros interactivos y visualizaciones que faciliten la interpretación de los resultados y apoyen la toma de decisiones en la gestión del talento humano.

La aplicación fue desarrollada en Python utilizando las librerías Pandas, Streamlit, Plotly y SciPy. Permite explorar información por departamento, edad e ingreso mensual, consultar indicadores de rotación, analizar la distribución de los ingresos y comparar los ingresos promedio de empleados que permanecen en la organización y aquellos que se retiran.

## 2. Acceso al dashboard

El dashboard se encuentra publicado en Streamlit Community Cloud y puede consultarse en el siguiente enlace:

https://dashboard-rotacion-empleados-rgk9fwtahenszx5ulcrfxb.streamlit.app/

## 3. Captura de pantalla del dashboard

La siguiente imagen permite observar la interfaz de la aplicación y sus principales indicadores y visualizaciones.

<img width="1911" height="1071" alt="image" src="https://github.com/user-attachments/assets/f8b5487b-2773-4d5a-b53d-52bfe5337b18" />


## 4. Principales hallazgos del análisis exploratorio

A partir del análisis del conjunto de datos se identificaron los siguientes hallazgos:

1. **Diferencias en los ingresos mensuales:** los empleados que permanecen en la organización presentan un ingreso mensual promedio aproximado de $6.832,74, mientras que los empleados que se retiran presentan un promedio de $4.787,09.

2. **Diferencias estadísticamente significativas:** mediante la prueba t de Welch se identificó una diferencia estadísticamente significativa entre los ingresos promedio de los empleados que permanecen y los que se retiran.

3. **Relación entre edad e ingresos:** se encontró una relación positiva entre la edad y el ingreso mensual, con un coeficiente de correlación de 0,4979. Esto indica que, en general, los empleados de mayor edad tienden a presentar ingresos más altos.

4. **Comportamiento de la rotación:** el análisis por departamento permite explorar las diferencias en la cantidad de empleados que permanecen y se retiran, identificando áreas que pueden requerir mayor atención en las estrategias de retención.

5. **Ingresos según el nivel del cargo:** las visualizaciones permiten observar cómo varían los ingresos mensuales según el nivel jerárquico y el departamento de los empleados.

**Nota:** Las diferencias y relaciones identificadas representan asociaciones observadas en los datos y no demuestran por sí solas relaciones de causa y efecto.

## 5. Tecnologías utilizadas

- Python: lenguaje de programación.
- Pandas: manipulación y análisis de datos.
- Streamlit: desarrollo del dashboard interactivo.
- Plotly: creación de gráficos interactivos.
- SciPy: aplicación de pruebas estadísticas.
- GitHub: almacenamiento y documentación del proyecto.
- Streamlit Community Cloud: publicación de la aplicación.

## 6. Estructura del proyecto

```text
Dashboard-Rotacion-Empleados/
│
├── app.py
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── requirements.txt
├── README.md
│
└── images/
    └── dashboard.png
```

## 7. Instrucciones de instalación y ejecución

Para ejecutar el proyecto localmente, sigue estos pasos:

**Paso 1. Clonar el repositorio**

```bash
git clone https://github.com/Dayannajimenez00/Dashboard-Rotacion-Empleados.git
```

**Paso 2. Ingresar a la carpeta del proyecto**

```bash
cd Dashboard-Rotacion-Empleados
```

**Paso 3. Crear un entorno virtual**

```bash
python -m venv venv
```

**Paso 4. Activar el entorno virtual**

En Windows:

```bash
venv\Scripts\activate
```

En Linux o macOS:

```bash
source venv/bin/activate
```

**Paso 5. Instalar las dependencias**

```bash
pip install -r requirements.txt
```

**Paso 6. Ejecutar la aplicación**

```bash
streamlit run app.py
```

**Paso 7. Abrir el dashboard**

Una vez ejecutado el comando anterior, Streamlit mostrará una dirección local en el navegador, normalmente:

```text
http://localhost:8501
```

## 8. Conclusiones

El desarrollo de este proyecto permitió transformar los datos de recursos humanos en información útil para comprender el comportamiento de la rotación de empleados. Mediante indicadores, visualizaciones y pruebas estadísticas fue posible identificar diferencias en los ingresos y explorar relaciones entre las características personales y laborales de los trabajadores.

El dashboard facilita la exploración de la información mediante filtros interactivos y presenta los resultados en un lenguaje comprensible para personas sin conocimientos especializados en análisis de datos. Finalmente, se destaca la importancia de utilizar los resultados como apoyo para evaluar las estrategias de retención y fortalecer la toma de decisiones en la gestión del talento humano.

