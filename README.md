# Dashboard de Ventas - Power BI

## Vista previa

> Guarda la captura del dashboard dentro de una carpeta llamada `assets` con el nombre `dashboard-preview.png` para que GitHub pueda mostrarla correctamente.

![Vista previa del dashboard](assets/dashboard-preview.png)

## Descripción del proyecto

Este proyecto consiste en un dashboard desarrollado en **Power BI** para analizar información comercial relacionada con ventas, productos, clientes, países y ciudades. El reporte permite visualizar el comportamiento de las ventas por periodo, identificar los productos con mayor desempeño, analizar las ciudades con mayores ingresos y revisar la distribución geográfica de las ventas mediante un mapa interactivo.

El dashboard fue diseñado con una paleta visual en tonos rosa/magenta y una estructura enfocada en facilitar la lectura de indicadores clave, gráficos comparativos y filtros dinámicos.

## Objetivo

Crear un tablero interactivo que permita analizar las ventas de manera visual y sencilla, apoyando la toma de decisiones a partir de indicadores como ventas totales, países con ventas, productos más vendidos, ciudades con mayor participación y comportamiento de ventas por año.

## Herramientas utilizadas

- **Power BI Desktop**
- **Power Query** para limpieza y transformación de datos
- **DAX** para creación de medidas
- **Excel** y **CSV** como fuentes de datos
- **GitHub** para documentación del proyecto

## Fuentes de datos

El proyecto considera dos archivos de datos:

### 1. `Superstore Dataset.xlsx`

Archivo de Excel utilizado como base de datos de ventas. La información no se encontraba completamente ordenada, por lo que fue trabajada dentro de Power BI mediante Power Query.

Contiene principalmente:

- Órdenes de venta
- Fechas de pedido y envío
- Clientes
- Segmentos
- País, ciudad, estado y región
- Categorías y subcategorías de producto
- Ventas, cantidad y utilidad
- Devoluciones

Estructura identificada:

- Hoja `Orders`: aproximadamente 5,899 registros
- Hoja `Returns`: aproximadamente 800 registros

### 2. `Detalle Por Cliente.csv`

Archivo CSV con información más ordenada a nivel de cliente, pedido, producto y categoría.

Columnas principales:

- `OrderID`
- `OrderDate`
- `ContactName`
- `CompanyName`
- `ProductName`
- `CategoryName`
- `Suma de Total Price`

Resumen del archivo:

- 2,155 registros
- 830 órdenes
- 89 clientes
- 77 productos
- 8 categorías
- Periodo de análisis: 1996 a 1998

## Limpieza y transformación de datos

Durante el desarrollo del dashboard se realizaron transformaciones en Power BI para preparar la información antes de construir las visualizaciones.

Algunas transformaciones aplicadas o consideradas fueron:

- Conversión de campos de fecha a formato de fecha.
- Limpieza de campos monetarios para permitir cálculos numéricos.
- Organización de columnas por cliente, producto, categoría y fecha.
- Validación de campos geográficos como país y ciudad.
- Configuración de categorías de datos para utilizar mapas.
- Creación de medidas para ventas totales y conteos principales.
- Uso de filtros para analizar información por país.

## Visualizaciones del dashboard

El dashboard incluye las siguientes visualizaciones:

### Indicador de países

Muestra la cantidad de países considerados dentro del análisis o dentro del filtro seleccionado.

### Filtro por país

Permite analizar la información según el campo `ShipCountry`. En la captura de ejemplo, el dashboard se encuentra filtrado por **Brazil**.

### Gráfico de líneas: ventas por año

Visualiza la evolución de las ventas a través de los meses, permitiendo comparar el comportamiento entre diferentes años.

Esta visualización ayuda a responder preguntas como:

- ¿En qué meses se generaron más ventas?
- ¿Qué año tuvo mejor desempeño?
- ¿Existen picos o caídas importantes en las ventas?

### Mapa de ventas por ciudad

Muestra la distribución geográfica de las ventas por ciudad. En la captura se observan ciudades de Brasil como:

- Rio de Janeiro
- São Paulo
- Campinas
- Resende

El mapa permite identificar dónde se concentran las ventas y facilita el análisis territorial.

### Tabla de país y ciudad

Presenta una vista resumida de las ciudades relacionadas con el país seleccionado.

### Medidor de total de ventas

Muestra el valor total de ventas para el contexto seleccionado. En la captura filtrada por Brazil se observa un total aproximado de **$106.93 mil**.

### Top 5 ventas por producto

Gráfico de barras horizontales que muestra los productos con mayores ventas. En la vista mostrada destacan productos como:

- Côte de Blaye
- Camembert Pierrot
- Gnocchi di nonna Alice
- Raclette Courdavault
- Ipoh Coffee

### Top ventas por ciudades

Gráfico de barras que muestra las ciudades con mayor volumen de ventas dentro del filtro seleccionado. En la captura destacan principalmente:

- Rio de Janeiro
- São Paulo
- Campinas
- Resende

## Medidas DAX sugeridas

Algunas medidas utilizadas o sugeridas para construir el dashboard son:

```DAX
Total de Ventas = SUM('Detalle Por Cliente'[Suma de Total Price])
```

```DAX
Total de Clientes = DISTINCTCOUNT('Detalle Por Cliente'[CompanyName])
```

```DAX
Total de Productos = DISTINCTCOUNT('Detalle Por Cliente'[ProductName])
```

```DAX
Total de Órdenes = DISTINCTCOUNT('Detalle Por Cliente'[OrderID])
```

```DAX
Total de Categorías = DISTINCTCOUNT('Detalle Por Cliente'[CategoryName])
```

> Nota: Los nombres de las tablas y columnas pueden variar dependiendo de cómo fueron importados y renombrados dentro de Power BI.

## Diseño del dashboard

El diseño del dashboard se trabajó con una estructura visual clara:

- Barra lateral izquierda en color magenta.
- Encabezado superior con el nombre del dashboard.
- Filtro principal por país.
- Visualizaciones organizadas en bloques.
- Gráficos con colores consistentes.
- Uso de títulos descriptivos para facilitar la interpretación.

La intención del diseño es mantener una apariencia limpia, ordenada y fácil de entender para usuarios principiantes o intermedios.

## Estructura sugerida del repositorio

```text
Dashboard-PowerBI/
│
├── README.md
├── dashboard.pbix
│
├── data/
│   ├── Superstore Dataset.xlsx
│   └── Detalle Por Cliente.csv
│
└── assets/
    └── dashboard-preview.png
```

## Cómo abrir el proyecto

1. Descargar o clonar este repositorio.
2. Abrir el archivo `.pbix` en Power BI Desktop.
3. Verificar que las rutas de los archivos de datos sean correctas.
4. En caso necesario, actualizar la ubicación de las fuentes desde **Transformar datos > Configuración de origen de datos**.
5. Actualizar el modelo de datos.
6. Explorar el dashboard usando los filtros disponibles.

## Posibles mejoras futuras

- Agregar más tarjetas KPI, como total de clientes, total de órdenes y total de productos.
- Mejorar el encabezado para hacerlo más compacto.
- Agregar segmentadores por año, categoría y cliente.
- Incorporar tooltips personalizados en el mapa y en los gráficos de barras.
- Crear una página adicional con análisis detallado por cliente.
- Publicar el dashboard en Power BI Service.
- Agregar una sección de insights automáticos o conclusiones del análisis.

## Conclusiones

Este dashboard permite analizar de forma visual las ventas por país, ciudad, producto y año. La combinación de gráficos de líneas, barras, mapa y medidor facilita la comprensión del comportamiento comercial y permite detectar rápidamente los productos y ubicaciones con mayor participación en las ventas.

El proyecto también representa una práctica útil para aprender el flujo completo de trabajo en Power BI: importar datos, transformarlos, crear medidas, diseñar visualizaciones y documentar el resultado en GitHub.

## Autor

Elaborado por: **[Tu nombre]**

## Estado del proyecto

Proyecto en desarrollo y mejora visual.
