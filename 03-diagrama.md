# 3. Diagrama Mermaid: estructura IT/OT y papel de la IA

## 3.1 Arquitectura IT/OT con las tecnologías de IA

Los bloques de color **naranja** son las tecnologías de IA. Las flechas indican el flujo principal de datos.

```mermaid
flowchart TB
    subgraph IT["IT · NEGOCIO (oficinas y nube)"]
        direction TB
        CRM["CRM y tienda online<br/>pedidos de clientes"]
        ERP["ERP en la nube<br/>ventas, compras, stock, finanzas"]
        IA_DEM["IA 4 · Previsión de demanda<br/>y planificación"]
        DATA["Plataforma de datos y BI<br/>cuadros de mando"]
        IA_GEN["IA 5 · Copiloto generativo<br/>calidad, comercial y dirección"]
        CRM -->|"pedidos y previsiones"| ERP
        ERP -->|"histórico de ventas y stock"| IA_DEM
        IA_DEM -->|"plan de producción y de compras"| ERP
        ERP <-->|"datos maestros y transacciones"| DATA
        DATA -->|"datos y documentos"| IA_GEN
    end

    GW["PASARELA IT/OT<br/>OPC UA + MQTT<br/>DMZ industrial y ciberseguridad"]

    subgraph OT["OT · PLANTA (Barbate)"]
        direction TB
        subgraph LINEA["Flujo de producción"]
            direction LR
            P1["Recepción y<br/>cámaras de frío"] --> P2["Descongelado<br/>y cocción"] --> P3["Limpieza y<br/>fileteado"] --> P4["Llenado y<br/>cierre de latas"] --> P5["Esterilización<br/>en autoclave"] --> P6["Etiquetado y<br/>paletizado"]
        end
        SENS["Sensores IIoT, cámaras<br/>y lectores de códigos"]
        PLC["PLCs, variadores<br/>y actuadores"]
        SCADA["SCADA<br/>supervisión de línea"]
        MES["MES 3 · Órdenes de fabricación<br/>y trazabilidad de lote"]
        IA_VIS["IA 1 · Visión artificial<br/>inspección de calidad"]
        IA_MP["IA 2 · Mantenimiento predictivo<br/>y eficiencia energética"]
        LINEA -->|"señales y estados"| SENS
        SENS --> PLC
        PLC --> SCADA
        SCADA --> MES
        SENS -->|"imágenes"| IA_VIS
        IA_VIS -->|"orden de rechazo"| PLC
        IA_VIS -->|"datos de calidad"| MES
        SENS -->|"vibración, temperatura, consumo"| IA_MP
        IA_MP -->|"alertas de avería"| SCADA
    end

    ERP -->|"órdenes de fabricación y stock"| GW
    GW -->|"órdenes al MES"| MES
    MES -->|"producción real, lotes y mermas"| GW
    GW -->|"datos de planta"| DATA
    IA_MP -->|"orden de trabajo de mantenimiento"| GW
    GW -->|"entrada en ERP"| ERP

    classDef ia fill:#ffe0b3,stroke:#e67e22,stroke-width:2px,color:#000;
    classDef puente fill:#d6eaf8,stroke:#2e86c1,stroke-width:2px,color:#000;
    class IA_DEM,IA_GEN,IA_VIS,IA_MP ia;
    class GW,MES puente;
```

## 3.2 Flujo de extremo a extremo: del pedido a la entrega

El segundo diagrama muestra cómo el dato recorre toda la empresa y dónde interviene cada tecnología.

```mermaid
flowchart LR
    A["Pedido o previsión<br/>del cliente"] --> B["Previsión de demanda<br/>(IA 4)"]
    B --> C["Plan de producción<br/>y compras (ERP)"]
    C --> D["Orden de fabricación<br/>(MES 3)"]
    D --> E["Fabricación en planta<br/>(IIoT y mantenimiento<br/>predictivo, IA 2)"]
    E --> F["Inspección de calidad<br/>(visión artificial, IA 1)"]
    F --> G["Lote trazable<br/>(MES 3)"]
    G --> H["Expedición<br/>y facturación (ERP)"]
    H --> I["Cliente final"]
    I -->|"reclamaciones y opiniones"| J["Copiloto generativo<br/>y BI (IA 5)"]
    J -->|"mejoras y nuevas previsiones"| B

    classDef ia fill:#ffe0b3,stroke:#e67e22,stroke-width:2px,color:#000;
    class B,E,F,J ia;
```

## 3.3 Cómo leer el diagrama y relación IT/OT

- **Capa OT (planta):** la línea de producción genera señales que recogen los sensores y los PLC. El SCADA supervisa la línea y el MES gestiona las órdenes y la trazabilidad. Aquí actúan la visión artificial (IA 1) y el mantenimiento predictivo (IA 2), que **reaccionan en tiempo real**: rechazar una lata o avisar de una avería no puede esperar a la nube.
- **Capa IT (negocio):** el CRM y el ERP gestionan pedidos, compras, stock y finanzas. La plataforma de datos y la IA de previsión y generativa (IA 4 y 5) **ayudan a decidir** con horizontes de horas, días o meses.
- **Frontera IT/OT:** la pasarela con OPC UA y MQTT y la DMZ industrial es el único camino autorizado entre ambos mundos. Se separa para proteger la planta de ciberataques (un fallo de seguridad en la oficina no debe parar una autoclave) y para controlar qué datos suben y qué órdenes bajan.
- **Dirección de los flujos:**
  - *Hacia abajo (IT → OT):* órdenes de fabricación, recetas, stock disponible y calendario de producción.
  - *Hacia arriba (OT → IT):* producción real, lotes, mermas, paradas, calidad y consumos.
- **Resultado:** el ciclo se cierra sin teclear datos a mano, y la dirección ve en un mismo cuadro de mando lo que ocurre desde el pedido hasta la lata en el palé.
