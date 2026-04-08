Para completar el **Proyecto 2 (Monitor de Cripto-Activos y Anomalías)** de forma colaborativa en un plazo de **4 semanas**, aquí tienes un calendario de actividades estructurado por roles. Este plan asegura que las dependencias entre el Ingeniero (DE), el Científico (DS) y el Analista (DA) estén sincronizadas.

---
### **Semana 1: Cimientos e Ingesta (Foco: Data Engineer)**

En esta etapa, el Ingeniero prepara el terreno para que los demás puedan trabajar con datos limpios.

- **Lunes - Miércoles (DE):** Configuración del entorno en Databricks y conexión a la API de CoinGecko. Implementación de la ingesta incremental hacia la capa **Bronze** (datos crudos).
    
- **Jueves (DE):** Creación de la capa **Silver**. Limpieza inicial (formateo de fechas, eliminación de nulos).
    
- **Viernes (Equipo):** Reunión de alineación. El DA define qué métricas de ROI necesita y el DS valida si la frecuencia de los datos es suficiente para el modelo de anomalías.
    

### **Semana 2: Análisis Exploratorio y Modelado (Foco: Data Scientist)**

Con los datos en la capa Silver, el Científico empieza a experimentar mientras el Ingeniero refina la arquitectura.

- **Lunes - Martes (DS):** Análisis Exploratorio de Datos (EDA) en notebooks de Databricks para identificar patrones y _outliers_ históricos.
    
- **Miércoles - Jueves (DS):** Configuración de **MLflow** para el registro de experimentos. Entrenamiento del modelo inicial de detección de anomalías (XGBoost o Prophet).
    
- **Lunes - Viernes (DE):** Implementación de **Unity Catalog** para gestionar los permisos de acceso y asegurar que las tablas Silver sean accesibles para el DS y el DA.
    
- **Viernes (DA):** Inicio de la redacción de consultas SQL en Databricks SQL para calcular la volatilidad histórica.
    

### **Semana 3: Transformación y Métricas (Foco: Data Analyst)**

El Analista toma el protagonismo para convertir los datos procesados en información de negocio.

- **Lunes - Miércoles (DA):** Creación de la capa **Gold**. Desarrollo de las métricas finales: Retorno de Inversión (ROI), Drawdown máximo y Volatilidad relativa.
    
- **Jueves (DS):** Ajuste fino del modelo de anomalías basándose en los resultados de la capa Gold. El modelo ahora debe emitir una "señal" de alerta.
    
- **Viernes (DE):** Automatización de los pipelines (Workflows) para que el proceso E2E (Ingesta -> Modelo -> Gold) se ejecute de forma programada.
    

### **Semana 4: Visualización y Cierre (Colaboración Total)**

Integración final de las predicciones del modelo en las herramientas de visualización.

- **Lunes - Martes (DA):** Diseño del **Dashboard final** en Databricks SQL o Power BI. Debe incluir una sección específica para las "Alertas de Anomalías" generadas por el DS.
    
- **Miércoles (DS):** Documentación del modelo y registro de la versión final en el Model Registry de MLflow.
    
- **Jueves (Equipo):** Pruebas de estrés del pipeline. Verificación de que los datos se actualizan correctamente y las alertas se disparan.
    
- **Viernes (Entrega):** Presentación del proyecto. Demostración de cómo el monitor detecta un movimiento inusual en el mercado y cómo el dashboard lo visualiza para la toma de decisiones.
    

---

### **Hitos Clave del Calendario**

1. **Fin de Semana 1:** Datos disponibles en la capa Silver (Dependencia crítica para DS y DA).
    
2. **Fin de Semana 2:** Primer modelo registrado en MLflow (Dependencia para el Dashboard del DA).
    
3. **Fin de Semana 3:** Pipeline automatizado y orquestado (Estabilidad del sistema).
    

Este flujo aprovecha al máximo las capacidades de **Databricks**, como el uso de notebooks compartidos y el OneLake de **Microsoft Fabric** si deciden usarlo para la visualización final en Power BI.