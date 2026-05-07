# Documentación Técnica de Monitorización de Contenedores (Hito 2)

Este proyecto implementa un stack de observabilidad completo para entornos contenerizados. El objetivo es pasar de la monitorización del hardware (Hito 1) a un análisis granular del ciclo de vida y consumo de recursos de cada contenedor Docker de forma individual.

## 1. Arquitectura y Componentes del Stack

La infraestructura se despliega mediante **Docker Compose**, utilizando una red bridge dedicada (`hito2_network`) para permitir la resolución de nombres DNS entre servicios.

*   **cAdvisor (Container Advisor):** Es un agente de código abierto que analiza el uso de recursos y el rendimiento de los contenedores. A diferencia de otros exportadores, se comunica directamente con el socket de Docker para leer los **Cgroups** del Kernel de Linux, abstrayendo la complejidad de las métricas de bajo nivel.
*   **Prometheus:** Actúa como el motor de almacenamiento de series temporales (TSDB). Se encarga de realizar el *scraping* periódico de cAdvisor y almacenar los datos para su consulta mediante PromQL.
*   **Grafana:** Es la capa de visualización. Permite consultar a Prometheus y representar los datos en paneles dinámicos, facilitando la detección de anomalías como el *OOM Kill* (falta de memoria) o saturación de CPU.

## 2. Lógica de Consultas y Métricas (PromQL)

Para este hito, se han diseñado consultas específicas que permiten diferenciar entre procesos de alta carga y procesos en reposo. Se utiliza el filtro `{name!=""}` para limpiar el ruido de procesos internos de Docker.

### A. Monitorización de CPU
**Consulta:** `sum(rate(container_cpu_usage_seconds_total{name!=""}[1m])) by (name) * 100`
*   **Explicación técnica:** La métrica original es un contador de segundos acumulados. Aplicamos la función `rate` para calcular el incremento de esos segundos en el último minuto. Al multiplicar por 100, obtenemos el porcentaje de uso de CPU relativo a un núcleo.

### B. Monitorización de Memoria (RAM)
**Consulta:** `container_memory_usage_bytes{name!=""}`
*   **Explicación técnica:** A diferencia de la CPU, esta es una métrica de tipo *Gauge* (sube y baja). Muestra el consumo total de memoria, incluyendo el caché. En entornos de producción, es vital vigilar esta métrica frente a los límites (limits) definidos en Docker.

### C. Análisis de Cargas de Trabajo (Workload)
Para validar el sistema, se han incluido dos contenedores de prueba:
1.  **`hito2_app_heavy` (Stress-ng):** Diseñado para consumir ciclos de CPU y RAM de forma intensiva.
2.  **`hito2_app_light` (Nginx):** Un contenedor en reposo que sirve como línea de base para comparar el consumo mínimo.

## 3. Configuración y Visualización en Grafana

La visualización profesional requiere transformar los datos crudos en información legible:

1.  **Origen de Datos (Data Source):** Se configura Prometheus utilizando la URL `http://prometheus:9090`. Es crucial entender que Grafana no usa `localhost` porque, desde su perspectiva dentro de la red de Docker, `localhost` se refiere a sí mismo.
2.  **Unidades de Medida:**
    *   Para CPU: Configurar el eje Y en **Percent (0-100)**.
    *   Para Memoria: Configurar en **Data (Metric) > Bytes (IEC)** para que Grafana convierta automáticamente los valores a MB o GB.
3.  **Refresco Automático:** Se recomienda un intervalo de refresco de 5 segundos para observar la reactividad del sistema ante cambios en la carga de trabajo.

## 4. Guía de Verificación (Checklist de Funcionamiento)

Para garantizar que el hito se ha completado con éxito, se deben seguir estos pasos de validación:

*   **Capa de Recolección:** Acceder a `http://localhost:8080` y comprobar que cAdvisor lista los contenedores activos.
*   **Capa de Ingesta:** En Prometheus (`http://localhost:9090/targets`), el estado del job debe ser **UP**. Si aparece **DOWN**, revisar que el nombre del servicio en `prometheus.yml` coincida con el del `docker-compose.yml`.
*   **Capa de Visualización:** El dashboard de Grafana debe mostrar líneas diferenciadas. Si todas las líneas se solapan o no aparecen, verificar que el filtro de la query coincida con los nombres de los contenedores desplegados.

## 5. Análisis de Consumo y Justificación de Recursos

Dentro del ecosistema desplegado para este Hito 2, se ha realizado un análisis comparativo para identificar qué carga de trabajo tiene un mayor impacto en la infraestructura.

### Identificación del Contenedor Crítico
Tras observar los paneles de Grafana y las métricas en tiempo real de Prometheus, el contenedor que consume más recursos de manera sostenida es: **`hito2_app_heavy`**.

### Justificación Técnica
El consumo elevado de este contenedor no es accidental, sino que responde a su configuración de diseño basada en los siguientes factores:

1.  **Carga de CPU Sintética:** El contenedor ejecuta la herramienta `stress-ng` con el parámetro `--cpu 2`. Esto fuerza al proceso a realizar cálculos constantes de punto flotante en dos núcleos, manteniendo el uso de CPU cerca del límite asignado en las gráficas de PromQL.
2.  **Reserva de Memoria Activa:** Mediante el parámetro `--vm-bytes 128M`, el proceso no solo solicita memoria, sino que escribe activamente en ella, lo que se refleja en la métrica `container_memory_usage_bytes` como un bloque constante y prioritario frente a otros servicios.
3.  **Comparativa con `hito2_app_light`:** Mientras que el contenedor de Nginx (`app_light`) permanece en un estado de *espera de eventos* (consumiendo <1% de CPU y pocos MB de RAM), `app_heavy` genera un flujo constante de datos hacia el Kernel, lo que permite validar que nuestro sistema de alertas y monitorización diferencia correctamente entre servicios críticos y servicios en reposo.

---

## Conceptos Clave para el Futuro

*   **DNS Interno de Docker:** Los contenedores se encuentran por el nombre del servicio definido en el YAML, no por su IP privada.
*   **Persistencia:** En este hito, si los contenedores se borran, los datos de Prometheus se pierden a menos que se mapee un volumen para la carpeta `/prometheus/data`.
*   **Cgroups:** Es la tecnología del Kernel que cAdvisor utiliza para "espiar" lo que consume cada contenedor sin interferir en su ejecución.
