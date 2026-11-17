# 2. Listado de tecnologías de digitalización

## 2.1 Conceptos previos

**Digitalización en planta (OT, *Operational Technology*).** Es la que afecta a los procesos productivos: máquinas, sensores, autómatas (PLC), sistemas SCADA y MES. Su objetivo es producir mejor: más calidad, menos paradas, menos mermas y trazabilidad.

**Digitalización en negocio (IT, *Information Technology*).** Es la que afecta a la gestión: ERP, CRM, compras, finanzas, ventas, logística, análisis de datos y atención al cliente. Su objetivo es decidir mejor y vender mejor.

**Digitalización de extremo a extremo.** Conecta ambas capas para que el dato fluya desde el pedido del cliente hasta la máquina y vuelva como entrega y facturación, sin teclear datos a mano.

**Papel de la IA.** En planta, la IA «ve» (visión artificial), «escucha» las máquinas (mantenimiento predictivo) y optimiza parámetros de proceso. En negocio, la IA predice (demanda, precios, stock), automatiza tareas de oficina y asiste a las personas (IA generativa).

## 2.2 Resumen de las 5 tecnologías seleccionadas

| Nº | Tecnología | Ámbito | Proceso donde se aplica | Problema que resuelve |
| --- | --- | --- | --- | --- |
| 1 | Visión artificial con IA | **Planta (OT)** | Fileteado, llenado y cierre de latas | Defectos de calidad e inspección visual subjetiva |
| 2 | IIoT + mantenimiento predictivo con IA | **Planta (OT)** | Envasadoras, autoclaves y compresores de frío | Paradas no planificadas y consumo energético |
| 3 | MES con trazabilidad digital de lote | **Planta ↔ negocio** (puente) | Toda la línea, de la recepción a la expedición | Partes en papel y trazabilidad lenta |
| 4 | ERP en la nube con previsión de demanda mediante IA | **Negocio (IT)** | Ventas, compras y planificación de la producción | Exceso de stock, roturas y planificación con Excel |
| 5 | Copiloto de IA generativa + analítica BI | **Negocio (IT)** | Calidad/APPCC, atención comercial y dirección | Información dispersa y tareas administrativas repetitivas |

**Reparto:** 2 tecnologías de planta, 2 de negocio y 1 de integración que une ambos mundos (el MES).

## 2.3 Descripción y justificación de cada tecnología

### Tecnología 1. Visión artificial con IA (planta)

- **Qué es:** cámaras industriales en línea y modelos de aprendizaje profundo que detectan defectos en imágenes.
- **Dónde se aplica:**
  - Tras el fileteado: detecta defectos visibles, piel y piezas fuera de calibre. La detección de espinas internas requeriría una modalidad adecuada (por ejemplo, rayos X) y una validación específica.
  - En el cierre: comprueba defectos externos observables del cierre y el nivel de llenado; la imagen por sí sola no certifica la hermeticidad.
  - En el etiquetado: verifica la etiqueta, el lote y la fecha impresa.
- **Cómo mejora el proceso:** puede inspeccionar todas las unidades a velocidad de línea para los defectos y condiciones que se hayan validado. Los rechazos automáticos se limitan a esos criterios; los casos dudosos se revisan. La integridad del cierre se confirma con los controles de costura y pruebas de hermeticidad establecidos por calidad.
- **Relación IT/OT:** es una tecnología OT que genera datos de calidad que suben al MES y al sistema de análisis (IT).
- **Indicadores:** tasa de defectos detectados, reclamaciones de clientes y porcentaje de falsos rechazos.

### Tecnología 2. IIoT y mantenimiento predictivo con IA (planta)

- **Qué es:** sensores de vibración, temperatura, presión y consumo eléctrico conectados mediante una pasarela industrial (OPC UA / MQTT), junto con modelos de aprendizaje automático que aprenden el comportamiento normal de cada máquina y alertan de desviaciones.
- **Dónde se aplica:** envasadoras, cierradoras, bombas, autoclaves y compresores de las cámaras de frío.
- **Cómo mejora el proceso:** pasa de reparar cuando falla a intervenir cuando hay indicios de fallo, con la parada programada en el momento menos perjudicial. Además permite detectar consumos anómalos de energía.
- **Relación IT/OT:** los sensores y las alertas pertenecen a OT; la orden de trabajo de mantenimiento y la compra de repuestos se generan en el ERP (IT).
- **Indicadores:** horas de parada no planificada, MTBF/MTTR y kWh por tonelada elaborada.

### Tecnología 3. MES con trazabilidad digital de lote (puente planta–negocio)

- **Qué es:** un sistema de ejecución de la fabricación (*Manufacturing Execution System*) que registra en tiempo real qué se produce, con qué materia prima, en qué máquina, con qué parámetros y quién lo hace. Se apoya en lectores de códigos QR y de datos en cada puesto.
- **Dónde se aplica:** a lo largo de toda la línea, desde la entrada del pescado hasta la expedición, incluida la curva de esterilización de cada autoclave.
- **Cómo mejora el proceso:** elimina los partes de papel, calcula la producción y la eficiencia (OEE) en directo, y permite localizar en minutos todos los lotes afectados por una incidencia, lo que exige la normativa alimentaria.
- **Relación IT/OT:** es el punto de unión. Recibe las órdenes de fabricación del ERP y le devuelve producción real, consumos y mermas.
- **Indicadores:** OEE, tiempo de respuesta ante una alerta alimentaria y porcentaje de datos capturados de forma automática.

### Tecnología 4. ERP en la nube con previsión de demanda mediante IA (negocio)

- **Qué es:** un ERP moderno que sustituye al sistema antiguo y se integra con CRM y tienda online. Incorpora un módulo de IA que predice la demanda de cada referencia usando el histórico de ventas, la estacionalidad, las promociones y la campaña de pesca.
- **Dónde se aplica:** planificación de ventas y operaciones, compras de materia prima y envases, y gestión de stock.
- **Cómo mejora el proceso:** ajusta el plan de producción a la demanda esperada, reduce el exceso de stock y las roturas, y mejora el momento y el volumen de compra del pescado.
- **Relación IT/OT:** el plan de producción pasa del ERP al MES, y el MES devuelve la producción real para actualizar el stock.
- **Indicadores:** error de previsión (MAPE), rotación de stock y nivel de servicio (pedidos servidos a tiempo y completos).

### Tecnología 5. Copiloto de IA generativa y analítica BI (negocio)

- **Qué es:** una plataforma de datos con cuadros de mando (BI) y un asistente de IA generativa que trabaja sobre los documentos y datos de la empresa.
- **Dónde se aplica:**
  - Calidad: ayuda a redactar y mantener documentación APPCC, informes de auditoría y análisis de reclamaciones.
  - Comercial: responde a consultas de clientes, redacta ofertas y resume pedidos recibidos por correo.
  - Dirección: permite preguntar en lenguaje natural «¿cuál fue el rendimiento por turno esta semana?».
- **Cómo mejora el proceso:** reduce el tiempo dedicado a tareas administrativas repetitivas y pone la información de planta y de negocio en un único cuadro de mando.
- **Relación IT/OT:** consume los datos que llegan desde planta a través de la pasarela IT/OT y los pone al servicio de la gestión.
- **Indicadores:** horas administrativas ahorradas, tiempo de respuesta comercial y uso real del cuadro de mando.

## 2.4 Infraestructura común necesaria

Para que las cinco tecnologías funcionen juntas hacen falta tres elementos transversales, que se incluyen en el diagrama del siguiente apartado:

1. **Pasarela IT/OT** con protocolos estándar (OPC UA y MQTT).
2. **Segmentación de red y ciberseguridad industrial** (zona desmilitarizada o DMZ entre OT e IT, siguiendo las recomendaciones de la serie IEC 62443).
3. **Gobierno del dato:** responsables, calidad del dato y cumplimiento del RGPD y del Reglamento europeo de IA.
