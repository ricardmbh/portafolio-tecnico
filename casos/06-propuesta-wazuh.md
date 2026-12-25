# Caso 06 — Propuesta SIEM/HIDS con Wazuh (Cybershield Analytics)

> **Propuesta — no desplegada.** Este caso documenta una propuesta técnica presentada en 2025.
> No hubo despliegue, ni agentes instalados, ni métricas reales de producción.

**Periodo:** 2025 — estudio fechado el **13/06/2025** · **Papel:** elaboré la propuesta completa
(diagnóstico, arquitectura, fases, costes y cumplimiento) · **Estado:** propuesta presentada en
un foro técnico interno ante la dirección técnica y la directiva de la empresa; no se desplegó
por falta de recursos

**Material:** presentación técnico-económica de 12 diapositivas.

## 1. Ficha rápida

| Campo | Valor |
|---|---|
| Proyecto | Propuesta de plataforma unificada de ciberseguridad (la presentación la llama «SIEM/EDR integrada») para la empresa y su grupo empresarial |
| Nombre en la presentación | Cybershield Analytics, basada en Wazuh y OpenSearch |
| Papel | Elaboración completa de la propuesta: diagnóstico, arquitectura, fases, costes y cumplimiento |
| Periodo | 2025 — estudio fechado el 13/06/2025 |
| Difusión | Presentada en un foro técnico interno ante la dirección técnica y la directiva de la empresa; no se desplegó por falta de recursos |
| Estado | Propuesta presentada; no desplegada |
| Material | Presentación de 12 diapositivas con diagnóstico, arquitectura, cumplimiento, costes y plan por fases |

## 2. Contexto y restricciones

- **Organización:** empresa de servicios telemáticos de un grupo empresarial con varias empresas
  en el grupo.
- **Situación de partida:** gestión de ciberseguridad inexistente o reactiva; monitoreo escaso
  de redes y servidores; equipos obsoletos y vulnerabilidades sin parchear; respuesta a
  incidentes manual y lenta; poca capacidad para detectar intrusiones o fugas de datos.
- **Restricciones:** presupuesto muy limitado (se descartan licencias comerciales), equipo
  reducido, infraestructura heredada y necesidad de justificar la inversión ante la dirección.
- **Marco normativo citado en la presentación:** protección de sistemas críticos y datos,
  responsabilidad sobre la gestión segura de redes y servicios, protección de datos personales y
  gestión de riesgos conforme a ISO/IEC 27001.
- **Objetivo:** pasar de una seguridad reactiva a una gestión proactiva, con monitoreo
  centralizado para la empresa y extensible al resto del grupo.

## 3. Problema

En una frase: **la organización no tenía visibilidad ni capacidad de detección temprana sobre
su infraestructura**, con riesgo de pérdida de datos sensibles, parálisis de servicios
telemáticos e incumplimiento de la normativa aplicable.

Detalles del diagnóstico:

- monitoreo limitado de redes y servidores;
- vulnerabilidades sin parchear por equipos obsoletos;
- respuesta a incidentes manual y lenta;
- baja capacidad de detectar intrusiones o fugas de datos.

## 4. Decisiones y alternativas

**Comparativa de costes de la presentación (diapositiva 9, estudio del 13/06/2025):** expresada
en **USD** y referida a **licencias y soporte de software, con soporte anual** (según mi
recuerdo de la comparativa); no incluye el hardware del clúster ni del NAS.

| Alternativa | Coste y motivo de descarte |
|---|---|
| **Splunk** | **200.000 USD anuales** en licencias y soporte. No asumible. |
| **QRadar** | **100.000 USD anuales** en licencias y soporte. No asumible. |
| **Wazuh / Cybershield Analytics (elegida)** | **0 USD** en licencias: es código abierto y no tiene coste de licencia (el gráfico muestra la categoría «Cybershield Analytics» a 0). Elegida por escalabilidad y control total. |
| **Plataforma comercial equivalente** | Licencias y soporte fuera del presupuesto disponible. |

Decisiones de diseño de la propuesta:

- **Filosofía:** código abierto + bajo coste + alta escalabilidad.
- **Arquitectura cliente-servidor:** los clientes (servidores y PCs) instalan el agente Wazuh,
  que envía los datos a los servidores Wazuh. El detalle está en la sección 5.
- **Enfoque de operación:** datos → inteligencia → acción («de la invisibilidad al control
  total»).
- **Capacidades:** detección de intrusiones en tiempo real, escaneo continuo de
  vulnerabilidades, dashboards centralizados del estado de seguridad del grupo, alertas
  automatizadas (correo/WhatsApp) y reportes automáticos para auditorías y cumplimiento normativo.
- **Cumplimiento como argumento de venta:** cada función se mapea a un requisito legal o norma
  (protección de sistemas críticos, seguridad de redes y servicios, protección de datos
  personales e ISO/IEC 27001).
- **Despliegue por fases** en lugar de un proyecto único: limita el riesgo, permite ajustar con
  cada etapa y empieza por lo más crítico (servidores y red) antes de las estaciones de trabajo.

## 5. Arquitectura propuesta

### 5.1 Flujo de datos y componentes

- **Flujo:** los servidores y PCs instalan el agente Wazuh, que envía los datos a los servidores
  Wazuh. La arquitectura mostrada en la diapositiva 5 es: **Agentes Wazuh (en servidores, PCs y
  redes) → Servidor Wazuh (correlación) → OpenSearch (almacenamiento/analítica) →
  Dashboards**.
- **Clúster de 3 nodos:** tres nodos idénticos, **128 GB de RAM** cada uno, red **10GbE** y
  **discos SSD/NVMe (no HDD)**. Cada nodo ejecuta Wazuh Indexer (OpenSearch) en modo
  multi-nodo; los tres son master-eligible, con quórum 2 de 3: el clúster tolera la caída de
  un nodo.
- **Por qué 128 GB por nodo:** frente a los mínimos de la documentación oficial (8 GB) y los
  16 GB recomendados para cargas moderadas, 128 GB dan margen para picos de ingesta y reglas
  de detección sin ahogar el heap de OpenSearch, y permiten ejecutar los tres roles en el mismo
  nodo. El cuello de botella pasa a ser almacenamiento y red.
- **EPS (eventos por segundo):** no se definió un objetivo de EPS en la propuesta; el
  dimensionamiento se hizo por número de nodos, 128 GB de RAM por nodo y red 10GbE. Será una
  métrica a fijar en un piloto.
- **Sistema operativo:** Ubuntu o Debian.
- **Retención:** hasta un año; **mínimo 3 meses**, en función de los recursos de almacenamiento
  disponibles.

### 5.2 Red, respaldo y alta disponibilidad

> **Origen del diseño de HA:** la propuesta original del 13/06/2025 no detallaba la alta
> disponibilidad. Este apartado la completa **adaptando** la arquitectura de referencia de la
> guía de Soban Malik [*Deploying a Multi-Node Distributed Wazuh Cluster (Wazuh 4.12.0)…*](https://sobanmalikk.medium.com/deploying-a-high-availability-wazuh-cluster-with-version-4-12-0-a-step-by-step-guide-46f9718c26af)
> (Medium, agosto de 2025; actualizada en octubre de 2026). Es una **ampliación documental de la
> propuesta, no un despliegue ni una configuración que yo haya probado**. La propia guía aclara
> que su laboratorio de 3 VMs no era HA y que no probó el failover.

- **Red 10GbE dedicada:** los tres servidores se comunican por 10GbE para el tráfico del clúster
  (puerto 9300/TCP) y las consultas del dashboard. El NAS también está en esa red para que los
  snapshots y las copias no compitan con el tráfico de monitorización.
- **Wazuh Server Cluster (managers):** un nodo **master** y al menos un **worker** en modo
  activo-activo. El master gestiona el registro de agentes y la configuración compartida
  (reglas, decoders, listas CDB) y la sincroniza con los workers; los workers procesan los
  eventos de los agentes. La comunicación interna del clúster va por el puerto **1516/TCP**.
- **Distribución adaptable a los 3 nodos:** los tres nodos ejecutan Wazuh Indexer; dos de ellos
  pueden ejecutar además Wazuh Manager (uno master y otro worker) y el Dashboard (puerto 443)
  se instala en uno o dos nodos, apuntando a todos los indexadores. La distribución exacta de
  roles se decide en el despliegue.
- **Balanceador de carga (NGINX o HAProxy en modo TCP):** reparte el tráfico de agentes
  (**1514/TCP**) entre los managers y envía la inscripción (**1515/TCP**) solo al master. Los
  agentes también pueden configurarse con una lista de servidores como alternativa de failover.
- **Indexer Cluster:** tres nodos Wazuh Indexer (OpenSearch), todos master-eligible y con
  quórum 2 de 3. Las alertas se envían con Filebeat a los indexadores por **9200/TCP**; es
  necesario **configurar réplicas** de shards, porque por defecto los índices no llevan réplicas
  y la pérdida de un nodo dejaría datos sin copia disponible.
- **NAS de respaldo:** con RAID propio, SSD y conectividad 10GbE. Se usa para snapshots
  periódicos del indexer de OpenSearch, copia de la configuración de Wazuh (`ossec.conf`,
  reglas, decoders) y, opcionalmente, retención de logs crudos a largo plazo.
- **Recuperación:** si un nodo falla por completo, se restaura el snapshot en un nodo nuevo y
  se reincorpora al clúster. El NAS es la capa de respaldo y recuperación ante desastres, no
  forma parte del clúster de cómputo ni de la alta disponibilidad.
- **Qué cubre y qué no la HA:** con 3 nodos de indexer y quórum 2/3, y managers activo-activo
  tras el balanceador, el clúster sigue procesando eventos si cae un nodo. **El master sigue
  siendo un punto único para la administración**: si cae, los workers continúan procesando y
  reenviando alertas, pero no hay nuevos registros de agentes, cambios de configuración ni API o
  dashboard hasta recuperarlo. El NAS aporta el respaldo, no la disponibilidad.
- **Versión:** la guía está escrita sobre Wazuh **4.12.0**; si se lleva a cabo el despliegue,
  conviene verificar la versión estable actual y la documentación oficial de instalación.

### 5.3 Alternativas de hardware (precios orientativos)

Los precios son orientativos y corresponden a barebones o equipos reacondicionados; el coste
final depende de RAM, SSD y proveedor. **Los nodos del clúster y el NAS usan SSD (no HDD)**:
NVMe en los nodos y SSD SATA/U.2 en las bahías del NAS.

Los importes en CHF y EUR se convierten a **USD con los tipos de cambio de referencia del
13/06/2025** (fecha del estudio): 1 USD = 0,81298 CHF (1 CHF ≈ 1,23 USD) y 1 EUR ≈ 1,1512 USD.
Son cifras aproximadas y redondeadas, sin comisiones ni impuestos.

| Componente | Opción | Detalles | Precio orientativo (USD, 13/06/2025) |
|---|---|---|---|
| **Nodos (recomendado)** | Minisforum MS-03-S336H (barebone) | Hasta 128 GB DDR5-7200 (2× SODIMM); 2× 10G SFP+ + 1× 10G RJ45 + 1× 2.5G RJ45; 3× M.2 SSD y soporte U.2 NVMe (hasta 15 TB por unidad); Intel Core Ultra 5/9 (vPro en algunos) | Desde ~1.087 USD c/u (CHF 884) + RAM/SSD |
| **Nodos (económico)** | ASRock DeskMini B860 (o X300, más antiguo y normalmente sin 10GbE nativo) | Hasta 128 GB DDR5 en 2× SO-DIMM; añadir SSD/NVMe y, si hace falta, NIC 10GbE | Desde ~160 USD c/u + RAM/SSD/NIC |
| **Nodos (1U reacondicionado)** | Supermicro E300-9D-8CN8TP | 1U de poca profundidad, 128 GB DDR4, 2× 10GbE + 2× 1GbE, M.2; más ruidoso | ~748–806 USD c/u (EUR 650–700) en segunda mano |
| **NAS** | Ugreen NASync DXP4800 GT | 2× 10GbE agregables, 4 bahías SATA (2 compatibles con U.2) para SSD, 2× M.2 NVMe, RAM hasta 64 GB (con ECC), CPU Ryzen Embedded R2514 | < 600 USD sin discos |
| **NAS (rack)** | QNAP TS-432XeU | 1U de poca profundidad, 10GbE SFP+ + 2× 2.5GbE, CPU ARM de 4 núcleos, contenedores Docker | Precio competitivo para la gama (no concretado) |

**No detallado en la propuesta:** alcance concreto del soporte anual de las soluciones
comerciales comparadas y EPS objetivo. Tampoco la presentación fijaba el número de nodos que
ejecutan Manager/Dashboard ni el modelo de HA: eso se completa, como ampliación documental, con
la arquitectura de referencia adaptada en la sección 5.2.

## 6. Plan de despliegue por fases (propuesto, no ejecutado)

| Fase | Alcance | Duración propuesta | Estado |
|---|---|---|---|
| 1 | Empresa: monitoreo de servidores críticos y red | 3 meses | Propuesta |
| 2 | Empresa: protección de estaciones de trabajo | 2 meses | Propuesta |
| 3 | Grupo: extensión al resto de empresas con gestión centralizada | 6 meses | Propuesta |

Beneficios esperados que recoge la presentación:

- **Centralización:** monitoreo unificado de todas las empresas del grupo.
- **Ahorro:** 0 en licencias frente a soluciones comerciales.
- **Escalabilidad:** crece con las necesidades de las empresas del grupo y del área telemática.
- **ROI estimado:** reducción del 70 % en costes por incidentes **[estimación de la propuesta,
  no medición]**.

## 7. Resultado y estado

- **Entregable:** presentación técnico-económica de 12 diapositivas con diagnóstico, encaje
  normativo, arquitectura, comparativa de costes y plan por fases.
- **Presentación:** se expuso en un foro técnico interno ante la dirección técnica y la
  directiva de la empresa.
- **Estado:** propuesta. No hay despliegue, ni agentes instalados, ni métricas reales. El archivo
  está fechado el 13/06/2025; no se desplegó por falta de recursos.
- **Valor como caso:** demuestra diagnóstico de riesgos, evaluación de alternativas con coste,
  diseño de una arquitectura redundante con respaldo, traducción de requisitos legales a
  capacidades técnicas y planificación por fases con criterio de prioridad.

## 8. Qué haría distinto / próximos pasos

1. **Arrancar con un piloto acotado** (unos pocos servidores y un segmento de red) y métricas de
   éxito definidas antes de vender el despliegue completo: tiempo de detección, cobertura de
   fuentes, alertas útiles frente a ruido.
2. **Cerrar el dimensionamiento** antes de pedir presupuesto: definir un EPS objetivo (eventos
   por segundo), el número de instancias de Manager/Dashboard y la retención concreta dentro
   del rango de 3 meses a 1 año según el almacenamiento disponible.
3. **Definir las fuentes de registro y el caso de uso de cada una** (autenticación, DNS, proxy,
   firewall, Windows/Linux) para evitar ingesta sin propósito.
4. **Separar la estimación de costes por partidas** (licencias, hardware, implantación y
   operación) y fecharla, para que la comparativa sea defendible ante dirección.
5. **Alinear cada indicador con la norma** desde el primer día (evidencias para auditoría, no
   solo cuadros de mando).
