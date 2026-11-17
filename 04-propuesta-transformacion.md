# 4. Propuesta de transformación digital de extremo a extremo

## 4.1 Resumen de la propuesta

**Conservas Almadraba del Sur** pasará de una gestión basada en papel, Excel y experiencia a una empresa conectada, en la que el dato fluye desde el pedido del cliente hasta la máquina y vuelve en forma de lote entregado y facturado. La IA se aplica en cuatro puntos concretos (calidad, mantenimiento, previsión de demanda y asistencia a las personas) apoyados en una base común: el MES y la pasarela IT/OT segura.

**Principios de diseño:**

1. **Empezar por problemas reales**, no por tecnología. Cada solución responde a un problema de la ficha (calidad, paradas, stock, trazabilidad).
2. **Primero el dato, después la IA.** Sin sensores, MES y datos limpios, los modelos no funcionan.
3. **La persona en el centro** (*human in the loop*): la IA propone y las personas deciden en los casos críticos (por ejemplo, la liberación de un lote).
4. **Seguridad desde el diseño:** separación de redes IT/OT.
5. **Escalar por fases**, con pilotos medibles antes de extender a toda la planta.

## 4.2 Cómo optimiza la IA los procesos de planta

| Proceso | Situación actual | Con la transformación | Tecnología |
| --- | --- | --- | --- |
| Fileteado y selección | Inspección visual manual, subjetiva y variable entre turnos | Cámaras con IA detectan defectos visibles y piezas fuera de calibre; las espinas internas requieren una modalidad adecuada y validada | Visión artificial (1) |
| Llenado y cierre | Muestreo manual del cierre y del nivel de llenado | Inspección en línea de defectos externos observables y del nivel; los controles validados de costura y hermeticidad siguen siendo necesarios | Visión artificial (1) |
| Mantenimiento | Se repara cuando la máquina falla | Alertas anticipadas y paradas programadas con repuesto disponible | IIoT + IA predictiva (2) |
| Frío y autoclaves | Consumo energético sin análisis fino | Detección de consumos anómalos y de pérdida de rendimiento | IIoT + IA predictiva (2) |
| Registro de producción | Partes en papel tecleados al día siguiente | Captura automática y OEE en tiempo real | MES (3) |
| Trazabilidad y APPCC | Búsqueda manual de lotes (horas) | Localización de lotes en minutos y curva de esterilización registrada por lote | MES (3) |

## 4.3 Cómo optimiza la IA los procesos de negocio

| Proceso | Situación actual | Con la transformación | Tecnología |
| --- | --- | --- | --- |
| Previsión y planificación | Excel y experiencia del responsable | Previsión por referencia y cliente con modelos de IA, revisada por la persona | ERP + IA (4) |
| Compras de materia prima y envases | Decisiones basadas en la última campaña | Compras ajustadas al plan y a la previsión, con alertas de stock | ERP + IA (4) |
| Gestión de pedidos | Correo y teléfono; tienda online aparte | CRM y tienda online integrados en el ERP | ERP (4) |
| Calidad y documentación | Redacción manual de informes y procedimientos | El copiloto prepara borradores que la persona revisa | IA generativa (5) |
| Atención comercial | Consultas respondidas manualmente | Resúmenes de pedidos, borradores de ofertas y respuestas a consultas | IA generativa (5) |
| Dirección | Datos dispersos en varios sistemas | Cuadro de mando único con datos de planta y de negocio | BI + IA (5) |

## 4.4 Impacto organizativo

La implantación no es solo tecnológica: cambia cómo trabaja la empresa.

| Área | Cambios en procesos y roles |
| --- | --- |
| **Producción** | Los operarios usan tabletas y lectores en lugar de partes en papel. Aparece el rol de *técnico de datos de planta*. |
| **Mantenimiento** | Pasa de reactivo a predictivo; el técnico trabaja con alertas y analiza tendencias. |
| **Calidad** | La persona deja de inspeccionar pieza a pieza y pasa a supervisar el sistema, revisar excepciones y mejorar el modelo. |
| **Compras y ventas** | Se trabaja con previsiones y escenarios; menos tareas manuales y más análisis. |
| **Informática (IT) y automatización (OT)** | Dos equipos que antes no hablaban se coordinan en un comité IT/OT, con responsabilidades claras y gestión conjunta de ciberseguridad. |
| **Dirección** | Decisiones basadas en indicadores comunes (OEE, rechazo, stock, servicio, energía). |
| **Personas** | Plan de formación en competencias digitales y en uso de IA; comunicación clara de que la IA complementa el trabajo y no lo sustituye. |

## 4.5 Hoja de ruta por fases

| Fase | Plazo | Contenido | Resultado esperado |
| --- | --- | --- | --- |
| **0. Base** | Meses 0–6 | Diagnóstico, red industrial segmentada, pasarela IT/OT y sensores en equipos críticos | Datos fiables de planta |
| **1. Piloto** | Meses 6–12 | MES en una línea y visión artificial en un punto de inspección | Primera mejora medible de calidad y trazabilidad |
| **2. Extensión** | Meses 12–24 | MES en toda la planta, mantenimiento predictivo y ERP en la nube con previsión de demanda | Planta y negocio conectados |
| **3. Consolidación** | Meses 24–36 | Copiloto generativo, BI avanzado, optimización energética y mejora continua de los modelos | Empresa gobernada por datos |

## 4.6 Ventajas de digitalizar de extremo a extremo

### Ventajas operativas

- **Calidad:** inspección completa y constante, y menos reclamaciones.
- **Disponibilidad:** menos paradas no planificadas y mejor uso de la capacidad (OEE).
- **Mermas:** el rendimiento de fileteado se mide y se corrige por turno y por lote de materia prima.
- **Trazabilidad y seguridad alimentaria:** respuesta en minutos ante una alerta, lo que protege al consumidor y limita el coste de una retirada.
- **Inventario y servicio:** menos stock inmovilizado y menos roturas.
- **Energía:** control y reducción del consumo por tonelada elaborada.
- **Productividad administrativa:** menos introducción manual de datos y menos errores.

### Ventajas competitivas

- **Cumplimiento de requisitos de clientes:** la gran distribución y la exportación exigen cada vez más datos y trazabilidad digital de proveedores. Contar con ellos facilita mantener y ganar contratos.
- **Calidad constante como valor de marca:** refuerza la línea premium.
- **Agilidad:** reaccionar rápido a cambios de demanda, de precio de la materia prima o de campaña de pesca.
- **Costes más bajos y estables**, lo que permite competir en marca blanca sin perder margen.
- **Nuevos servicios y productos:** por ejemplo, trazabilidad accesible al consumidor mediante un código QR en la lata, o ediciones limitadas según la disponibilidad de materia prima.
- **Largo plazo:** los datos acumulados y los modelos entrenados con ellos son un activo difícil de copiar. Cada campaña mejora las previsiones y la calidad, y la ventaja crece con el tiempo.

### Ventajas para el sector

Una empresa conservera que digitaliza su trazabilidad y su gestión de la sostenibilidad contribuye a la imagen de calidad de la conserva gaditana, favorece la adopción de buenas prácticas por parte de proveedores y empresas auxiliares, y ayuda a que el sector atraiga perfiles técnicos jóvenes.

## 4.7 Riesgos y medidas de mitigación

| Riesgo | Medida |
| --- | --- |
| Ciberataque a la planta | Segmentación IT/OT, DMZ, copias de seguridad, control de accesos y plan de respuesta |
| Datos de mala calidad que dan modelos poco fiables | Calibración de sensores, responsables de datos y validación humana en la fase piloto |
| Falsos rechazos o defectos que la visión no detecta | Validar el sistema por producto y condiciones de línea, medir falsos positivos y negativos, y mantener los controles de calidad y de hermeticidad establecidos |
| Rechazo del personal o miedo a perder el empleo | Formación, participación de los equipos desde el inicio y comunicación transparente |
| Inversión elevada | Pilotos con retorno medible, priorización por impacto y búsqueda de ayudas a la digitalización industrial |
| Dependencia de proveedores | Estándares abiertos (OPC UA, MQTT) y contratos que garanticen la propiedad de los datos |
| Cumplimiento normativo (RGPD, Reglamento europeo de IA, normativa alimentaria) | Revisión jurídica, inventario y clasificación de los sistemas de IA, cumplimiento de las obligaciones aplicables y supervisión humana |

## 4.8 Indicadores de seguimiento (KPI)

| Indicador | Ámbito |
| --- | --- |
| Tasa de defectos y de reclamaciones | Planta |
| Horas de parada no planificada | Planta |
| OEE por línea | Planta |
| Rendimiento de fileteado y mermas | Planta |
| kWh por tonelada elaborada | Planta |
| Tiempo de localización de lotes | Planta ↔ negocio |
| Error de previsión de demanda | Negocio |
| Rotación de stock y nivel de servicio | Negocio |
| Horas administrativas ahorradas | Negocio |
