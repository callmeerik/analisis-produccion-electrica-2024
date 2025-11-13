# **⚡ Análisis de Producción Eléctrica Mundial Por Fuente 2024**

<img src="./dashboard/dashboard.png" />

##**📗 Descripción del Proyecto**

Este proyecto realiza un breve análisis sobre la produccción electrica mundial en el año 2024 por tipo de fuente de energía (renovable sy no renovables), utilizando datos abiertos de ***Our World In Data** 

El propósito es identificar las fuentes que predominan la generación eléctrica, la participación de las energías de fuente renovable y la tendencia en generación de la energía solar.

## **🎯 Pbjetivos**
 * Implementar un proceso ETL para poder extraer, transformar y cargar los datos de producción electrica.
 * Almacenar los datos transformados en una base de datos **NoSQL** (MongoDB)
 * Conectar Power BI con  MongoDB para desarrollar un dashboard
 * Responder las siguinetes preguntas:
    1. ¿Cuál es la producción total de electricidad a nivel mundial en 2024?
    2. ¿Qué porcentaje proviene de fuentes renovables?
    3. ¿Cuál ha sido la tasa de crecimiento anual de la energía solar entre 2014 y 2024?
    4. ¿Qué porcentaje corresponde a la fuente hidroeléctrica en 2024?
    5. ¿Qué fuente de energía tuvo la mayor producción global en 2024?
    5. ¿Qué países lideran la producción de energía renovable en 2024?

## **📃 Dataset**

* **Fuente:**: [Our World in Data](https://ourworldindata.org/grapher/electricity-production-by-source)
* **Variables Principales**
    * Año, país y codigo del país
    * Producción por fuente:
        * Biomasa
        * Eólica
        * Solar
        * Hidroeléctrica
        * Gas
        * Carbón
        * Otras
* **Formato:** CSV - API

## **⚙️ Proceso ETL**

🔷 **Extracción**
    
* Descarga del dataset mediante la API de Our World in Data

🔷 **Transformación**

* Limpieza de datos faltantes en la columna codigo
* Selección de datos pertenecientes solo a pais
* Cambio de nombres en columnas
* Estandarización en los nombres de las fuentes
* Transformación del formato del dataset de formato ancho a largo

🔷 **Carga**

* Inserción de datos a MongoDB con el siguiente formato
```json
 {
    _id: ObjectId('691162c1a598004645f90ff7'),
    pais: 'Afghanistan',
    codigo: 'AFG',
    anio: 2017,
    fuente: 'otra',
    produccion: 0
  },
  ```

## **📊 Análisis en Power BI**

Se desarrolló un dashboard interactivo conectado a MongoDB que permite visualizar:

* 📈 Producción total global (2024)
* 🌍 Distribución por fuente de energía
* ☀️ Tasa de crecimiento anual de la energía solar (2014–2024)
* 💧 Participación hidroeléctrica en 2024
* 🏭 Fuente con mayor producción global
*  Países líderes en producción renovable

### **🤝 Resultados Principales**

* La producción mundial de energía eléctrica alcanzó los 229.62 mil TWh en el 2024
* Solo el 32% de la energía total producida en el año 2024 provino de fuentes renovables como la energía solar, eólica o biomasa.
* Si bien el 32% de electricidad fue producida por fuentes renovables, de ese 32%, el 14% provino de fuentes hidroeléctricas.
* De las fuentes renovables para la producción de electricidad, las utilizada es la energía solar, teniendo una tasa de crecimiento en los últimos 10 años (2014-2024) de cerca del 27%.
* Las fuentes de energía no renovable siguen mandando en la matriz de generación energética, teniendo como líder al carbón con más de 10 mill TWh producidos a nivel mundial en el 2024.
* China, Estados Unidos y Canadá fueron los líderes en generación electrica utilizando fuentes renovables, China es el indiscutible campeón, con más de 30 mil TWh producidos.

## **🛠 Tecnologías Utilizadas**´

|       Herramienta      |     Etapara             |
|------------------------|--------------------------|
|🐍 Python               | ETL                     |
|📊 Power BI             | Almacenamiento de datos  |
|🍄 MongoDB              | Visualización y análisis  |
|📘 Our World in Data    | Fuente de datos            |

## **📂Estrucutra del Proyecto**

```
├── data/
│   ├── data_limpia.csv
├── notebooks/
│   └── etl.ipynb
├── dashboards/
│   │── AnalisisProduccionElectrica.pbix
│   │── dashboard.png
├── README.md
```
👨‍💻 **Autor**

Erik Carcelén

Proyecto de Análisis de Datos 2025

Email: erik.anndy@gmail.com