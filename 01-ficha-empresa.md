# 1. Ficha de la empresa

> **Nota:** la empresa es **ficticia**. Está inspirada en el tejido conservero del litoral gaditano; todos los datos son inventados para poder diseñar el proyecto.

## 1.1 Datos generales

| Campo | Descripción |
| --- | --- |
| **Nombre** | Conservas Almadraba del Sur, S.L. |
| **Sector** | Industria agroalimentaria · Elaboración de conservas de pescado (CNAE 10.20) |
| **Ubicación** | Barbate (Cádiz, Andalucía) |
| **Fundación** | 1987, empresa familiar de tercera generación |
| **Tamaño** | Mediana empresa: 140 personas (110 fijas + hasta 30 temporales en campaña de atún) |
| **Facturación anual** | 22 M€ (dato ficticio) |
| **Instalaciones** | 1 planta de producción de 9.000 m², 2 cámaras de frío y 1 almacén logístico |
| **Sistemas y certificaciones** | Plan/sistema APPCC, certificación IFS Food y trazabilidad por lote |

## 1.2 Productos

- **Línea tradicional:** atún claro, melva y caballa en aceite de oliva, en lata.
- **Línea premium/gourmet:** ventresca y bonito del norte en tarro de vidrio.
- **Línea marca blanca:** conservas para cadenas de supermercados.

## 1.3 Clientes y mercados

- **Gran distribución** (≈ 55 % de las ventas): supermercados nacionales, en marca propia y marca blanca.
- **Canal HORECA** (≈ 20 %): hoteles, restaurantes y catering.
- **Exportación** (≈ 15 %): Italia, Francia y Portugal.
- **Tienda online B2C** (≈ 10 %): producto gourmet y packs regalo.

## 1.4 Procesos clave

1. Compra y recepción de materia prima (pescado fresco y congelado).
2. Almacenamiento en frío y descongelado.
3. Cocción y enfriado.
4. Limpieza y fileteado (en gran parte manual).
5. Llenado, adición de aceite y cierre de la lata.
6. Esterilización en autoclave.
7. Etiquetado, paletizado y almacén.
8. Expedición, facturación y atención al cliente.
9. Soporte: calidad/APPCC, mantenimiento, compras, finanzas y RR. HH.

## 1.5 Estructura IT/OT actual (punto de partida)

| Ámbito | Situación actual |
| --- | --- |
| **OT (planta)** | PLCs de distintos fabricantes sin conectar entre sí. SCADA básico solo en los autoclaves. Control de calidad visual y en papel. Sensores aislados en cámaras de frío. |
| **IT (negocio)** | ERP antiguo e instalado en servidor propio, con muchos procesos en hojas de Excel. Pedidos por correo electrónico y teléfono. Tienda online independiente del ERP. |
| **Frontera IT/OT** | No existe. Los datos de planta se pasan a mano (partes de producción en papel que se teclean al día siguiente). |

## 1.6 Problemas detectados

- **Calidad:** la inspección visual depende de la persona y de su cansancio; algún lote defectuoso llega a salir de planta.
- **Paradas no planificadas:** el mantenimiento es reactivo; cuando falla una envasadora o un compresor de frío, se para la línea.
- **Rendimiento y mermas:** el rendimiento del fileteado varía mucho según la materia prima y el turno, y no se mide en tiempo real.
- **Trazabilidad lenta:** ante una incidencia, localizar los lotes afectados lleva horas en lugar de minutos.
- **Planificación:** la producción y las compras se deciden con Excel y experiencia, lo que genera exceso de stock de unas referencias y roturas de otras.
- **Energía:** autoclaves y cámaras de frío concentran un gran consumo sin monitorización fina.
- **Información dispersa:** ventas, producción y calidad no se ven en un mismo cuadro de mando.

## 1.7 Objetivos de la transformación (objetivos de diseño de ejemplo)

| Objetivo | Meta ilustrativa a 3 años |
| --- | --- |
| Reducir el rechazo de clientes por defectos de calidad | −50 % |
| Reducir las paradas no planificadas | −30 % |
| Tiempo de localización de lotes ante incidencia | de horas a menos de 15 minutos |
| Reducir el exceso de stock de producto terminado | −20 % |
| Reducir el consumo energético por tonelada elaborada | −10 % |

> Las metas son hipótesis de trabajo para la empresa ficticia, no datos medidos.
