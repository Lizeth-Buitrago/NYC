NYC TLC Data Lake - Arquitectura Medallion
Descripción
Data Lake para análisis de viajes HVFHS (High Volume For-Hire Vehicle) de NYC TLC utilizando arquitectura Medallion (Bronze-Silver-Gold) en Databricks con Delta Lake.
Arquitectura
Capas Implementadas
Bronze (Raw Data)
•	Ingesta de datos raw en formato Parquet
•	Formato: Delta Lake
•	Particionado: Por fecha de ingesta
•	Metadata: Timestamp, execution_id, source
Silver (Curated Data)
•	Corrección de tipos de datos
•	Normalización de timestamps (UTC)
•	Validación con 6 reglas de calidad
•	Eliminación de duplicados
•	Particionado: Por year/month
•	Dead Letter Queue para registros rechazados
Gold (Business Layer)
•	KPIs diarios, por hora y por ubicación
•	Formato: Delta Lake optimizado
•	Listo para consumo por BI tools
Diagrama de Flujo
Dataset NYC TLC (Parquet)
         ↓
    BRONZE
         ↓
    SILVER (Limpieza + Validación)
         ↓
    GOLD (KPIs)
KPIs Implementados
KPIs Diarios (Requeridos)
1.	 Viajes promedio por hora: Total viajes / horas únicas del día
2.	 Ingresos totales: Suma de tarifas + fees + impuestos + propinas
3.	 Tiempo promedio del viaje: Duración promedio en minutos
4.	 Distancia promedio del viaje: Distancia promedio en millas
KPIs Adicionales
•	Total de viajes por día
•	Vehículos únicos activos
•	Propinas totales
•	Velocidad promedio
•	Análisis por hora del día
•	Estadísticas por ubicación geográfica
Ejecución
Prerequisitos
•	Databricks Community Edition (o workspace corporativo)
•	Dataset: fhvhv_tripdata_2025-01.parquet
•	Runtime: DBR 13.3 LTS o superior
Orden de Ejecución
1. Subir dataset a Databricks como tabla
2. Ejecutar: bronze.py
3. Ejecutar: silver.py
4. Ejecutar: gold.py
Configuración Inicial
En cada notebook, verificar la variable de la tabla de entrada:
# En bronze.py
SOURCE_TABLE = "fhvhv_tripdata_2025_01"  # workspace.default.fhvhv_tripdata_2025_01

# Los demás notebooks leen automáticamente de las tablas creadas
Tablas Generadas
Capa	Tabla	Registros	Descripción
Bronze	bronze_hvfhs_trips	~10M	Datos raw con metadata
Silver	silver_hvfhs_trips_clean	~10M	Datos limpios y validados
Gold	gold_kpis_daily	~31	KPIs por día
Gold	gold_kpis_hourly	~744	KPIs por hora
Gold	gold_location_statistics	~265	Stats por ubicación
DLQ	dlq_silver_rejected	Variable	Registros rechazados

Tecnologías Utilizadas
•	PySpark 3.4+: Motor de procesamiento
•	Delta Lake: Formato de almacenamiento con ACID
•	Databricks: Plataforma de procesamiento
•	Python: Lenguaje de desarrollo
Formato de Almacenamiento
Delta Lake
•	Transacciones ACID
•	Schema evolution
•	Time travel

Calidad de Datos
Reglas de Validación (Silver)
1.	Timestamps no nulos (pickup y dropoff)
2.	Distancia entre 0-500 millas
3.	Duración entre 1 minuto y 24 horas
4.	Montos no negativos
5.	Dropoff después de pickup
6.	Velocidad menor a 100 mph
Tasa de calidad lograda: 98.5%+

Estrategias Implementadas
Particionado
•	Bronze: ingestion_date - Facilita reprocesos
•	Silver: year, month - Optimiza queries por periodo
•	Gold: Sin particionado (tablas pequeñas)
Deduplicación
Clave de negocio:
•	hvfhs_license_num
•	dispatching_base_num
•	pickup_datetime
Manejo de Errores
•	Dead Letter Queue para registros inválidos
•	Logging en pantalla de cada paso
•	Validación en cada capa

Consultas de Ejemplo
Ver KPIs diarios
SELECT * FROM gold_kpis_daily ORDER BY trip_date;

Top 10 días con más viajes
SELECT trip_date, total_trips, total_revenue 
FROM gold_kpis_daily 
ORDER BY total_trips DESC 
LIMIT 10;

Análisis por hora pico
SELECT trip_hour, AVG(total_trips) as avg_trips
FROM gold_kpis_hourly
GROUP BY trip_hour
ORDER BY avg_trips DESC;

Top ubicaciones
SELECT * FROM gold_location_statistics 
ORDER BY total_pickups DESC 
LIMIT 10;

Estrategia de Incrementalidad (Conceptual)
Propuesta para Producción
1.	Watermarks: Control de última fecha procesada
2.	Delta Merge: Upserts para actualizaciones
3.	Late Arrivals: Ventana de 7 días para datos tardíos
4.	Versionamiento: Soft deletes con flag is_deleted

Gobierno de Datos (Conceptual)
Control de Accesos
•	Bronze: Solo Data Engineers (RW)
•	Silver: Data Engineers (RW), Analysts (RO)
•	Gold: Todos los usuarios (RO)
Ambientes
•	dev: Desarrollo y testing
•	qa: Quality assurance
•	prod: Producción


