
> **Principio Rector (Modelo en Cascada):**
> 1. **Capacidades Empresariales (*El Qué*):** Lo que toda organización necesita resolver para existir, operar y cumplir la ley, independientemente de su tamaño o tecnología.
> 2. **Sistemas de Software (*El Con Qué*):** Aplicaciones (SaaS, COTS o desarrollos a medida) diseñadas para materializar y automatizar una o varias capacidades.
> 3. **Arquitecturas, Patrones y Tecnologías (*El Cómo*):** Los cimientos técnicos, estilos arquitectónicos y estándares mediante los cuales se construyen y escalan esos sistemas.

```
[ 1. CAPACIDADES EMPRESARIALES GLOBALES ]  <-- Define la necesidad del negocio
                   │
                   ▼ (Se materializan en)
[ 2. SISTEMAS DE SOFTWARE EMPRESARIALES ]   <-- Agrupan capacidades en productos
                   │
                   ▼ (Se construyen con)
[ 3. ARQUITECTURAS, PATRONES Y TECNOLOGÍA ] <-- Resuelven escala, resiliencia y datos
```

---

## 1. Capacidades Empresariales Globales

Una **capacidad empresarial** representa *qué* hace una empresa para generar valor y sostenerse. Una microempresa puede resolverlas con hojas de cálculo y banca en línea; una corporación multinacional las resuelve con ecosistemas distribuidos.

### A. Capacidades Core de Ingresos y Clientes (Front-Office)
* **CAP-01 | Gestión de Oportunidades y Ventas:** Captación de prospectos (*leads*), seguimiento de embudos comerciales, cotizaciones (CPQ) y cierre de contratos.
* **CAP-02 | Marketing y Adquisición:** Segmentación de audiencia, automatización de campañas, atribución y análisis de conversión.
* **CAP-03 | Comercio y Toma de Pedidos:** Catálogo de productos/servicios, gestión de carritos, fijación dinámica de precios y captura de órdenes (B2B/B2C).
* **CAP-04 | Atención y Soporte Postventa:** Gestión de tickets, acuerdos de nivel de servicio (SLA), base de conocimiento y retención.

### B. Capacidades Financieras y Transaccionales
* **CAP-05 | Contabilidad y Libro Mayor (General Ledger):** Registro de asientos contables, conciliación bancaria, cierre fiscal y estados financieros.
* **CAP-06 | Facturación y Cuentas por Cobrar/Pagar (AR/AP):** Emisión de facturas electrónicas, gestión de suscripciones recurrentes, recaudos y pagos a proveedores.
* **CAP-07 | Procesamiento de Pagos y Tesorería:** Autorización de medios de pago, liquidación (settlement), prevención de fraude en transacciones y gestión de liquidez/divisas.
* **CAP-08 | Planificación y Análisis Financiero (FP&A):** Presupuestación, proyecciones financieras (forecasting) y control de costos.

### C. Capacidades Operativas y Cadena de Suministro (Back-Office)
* **CAP-09 | Abastecimiento y Compras (Procurement):** Selección de proveedores, órdenes de compra, licitaciones y control de gasto.
* **CAP-10 | Gestión de Inventarios y Almacenes:** Control de existencias en tiempo real, trazabilidad de lotes, recepción, *picking*, *packing* y despacho.
* **CAP-11 | Logística y Transporte:** Planificación de rutas, gestión de flotas, seguimiento de envíos y logística inversa (devoluciones).
* **CAP-12 | Manufactura y Ciclo de Producto:** Diseño de ingeniería, listas de materiales (BOM), planificación de producción (MRP) y control de calidad en planta.

### D. Capacidades de Talento y Organización
* **CAP-13 | Ciclo de Vida del Empleado:** Reclutamiento, contratación, *onboarding*, gestión del desempeño y desvinculación.
* **CAP-14 | Nómina, Tiempo y Compensaciones:** Cálculo salarial, deducciones legales, seguridad social, control de asistencia y beneficios.
* **CAP-15 | Aprendizaje y Desarrollo:** Capacitación corporativa, certificaciones internas y gestión del conocimiento.

### E. Capacidades Transversales de Gobierno, Datos y Seguridad
* **CAP-16 | Identidad, Autenticación y Control de Acceso:** Verificación de quién es el usuario/servicio (AuthN) y qué tiene permitido hacer (AuthZ).
* **CAP-17 | Gobierno, Riesgo y Cumplimiento (GRC):** Auditoría, cumplimiento normativo (GDPR, PCI-DSS, SOX), gestión de contratos legales y ciberseguridad.
* **CAP-18 | Datos, Analítica e Inteligencia de Negocio:** Consolidación de datos maestros, reportería ejecutiva, analítica predictiva e IA.
* **CAP-19 | Operación Tecnológica y Soporte Interno:** Gestión de activos de TI, incidentes internos, cambios de infraestructura y observabilidad.

---

## 2. Sistemas de Software Empresariales (Catálogo y Trazabilidad)

Los sistemas de software agrupan estas capacidades según afinidad funcional. En empresas pequeñas, un **ERP** o una suite todo-en-uno cubre múltiples dominios; en grandes organizaciones, se desacoplan en sistemas especializados (*Best-of-Breed*).

| Sigla | Sistema de Software | Capacidades que Materializa | Ejemplos de Mercado |
| :--- | :--- | :--- | :--- |
| **ERP** | *Enterprise Resource Planning* | **CAP-05, CAP-06, CAP-08, CAP-09, CAP-10** (Núcleo financiero, contable, compras e inventario base). | SAP S/4HANA, Oracle NetSuite, Microsoft Dynamics 365, Odoo. |
| **CRM** | *Customer Relationship Management* | **CAP-01, CAP-02, CAP-04** (Ventas, pipeline comercial, marketing y servicio al cliente). | Salesforce, HubSpot, Microsoft Dynamics CRM, Zoho. |
| **OMS / E-Comm** | *Order Management & Commerce* | **CAP-03, CAP-10** (Catálogo digital, carrito, orquestación de pedidos omnicanal y reserva de stock). | Shopify Plus, VTEX, SAP Commerce, commercetools. |
| **PSP / Billing** | *Payment Service Provider & Billing* | **CAP-06, CAP-07** (Pasarela de pagos, tokenización, suscripciones y motor de facturación). | Stripe, Adyen, Chargebee, Zuora, Mercado Pago. |
| **WMS / TMS** | *Warehouse & Transportation Mgmt* | **CAP-10, CAP-11** (Operación física de bodegas de alta rotación y optimización de rutas/transporte). | Manhattan Associates, Blue Yonder, SAP EWM. |
| **PLM / MES** | *Product Lifecycle & Mfg Execution* | **CAP-12** (Ingeniería de producto, control de piso de fábrica, IoT industrial y calidad). | Siemens Teamcenter, Dassault ENOVIA, Rockwell Plex. |
| **HCM / HRIS** | *Human Capital Management* | **CAP-13, CAP-14, CAP-15** (Gestión integral de talento, nómina, tiempos y capacitación). | Workday, SAP SuccessFactors, BambooHR, ADP. |
| **IAM / CIAM** | *Identity & Access Management* | **CAP-16** (SSO, federación de identidades, MFA, gestión de roles y permisos para empleados y clientes). | Microsoft Entra ID, Okta / Auth0, Keycloak, Ping Identity. |
| **ITSM / ITAM** | *IT Service & Asset Management* | **CAP-19** (Mesa de ayuda interna, gestión de incidentes/cambios TI e inventario de hardware/licencias). | ServiceNow, Jira Service Management, BMC Helix. |
| **GRC / CLM** | *Governance, Risk & Contract Mgmt* | **CAP-17** (Gestión del ciclo de vida de contratos, auditorías, matrices de riesgo y cumplimiento). | DocuSign CLM, Ironclad, Archer, OneTrust. |
| **MDM / DWH** | *Master Data Mgmt & Data Warehouse* | **CAP-18** (Unificación de entidad única de cliente/producto, analítica, BI y pipelines de datos). | Snowflake, Databricks, Informatica MDM, Power BI. |

---

## 3. Top 3 Arquitecturas por Sistema y Referentes de la Industria

En este nivel se detalla **cómo se construyen** estos sistemas internamente para soportar sus requisitos no funcionales (consistencia financiera, baja latencia en pagos, concurrencia en inventarios, etc.).

### 3.1. ERP (Núcleo Financiero, Contable e Inventarios)
* **Top 3 Arquitecturas y Patrones:**
  1. **Monolito Modular con Núcleo Transaccional ACID:** Garantiza integridad referencial estricta y transacciones atómicas en el libro mayor; se modulariza internamente por dominios contables/logísticos.
![[erp_modular_monolith_acid.svg|700]]
  2. **Event Sourcing + CQRS (en módulos de inventario y saldos):** Almacena cada movimiento contable o de stock como un evento inmutable para auditoría completa y reconstrucción histórica.
  ![[erp_event_sourcing_cqrs.svg|693]]
  3. **Arquitectura Hexagonal (Ports & Adapters):** Aísla las reglas fiscales y contables de cada país (localizaciones tributarias) del núcleo de negocio.
![[erp_hexagonal_tax_localization.svg|700]]
* **Empresa Referente:** **SAP (S/4HANA)** — Evolucionó su núcleo hacia un modelo de datos en memoria columnar con separación clara entre el *Digital Core* transaccional y extensiones desacopladas mediante eventos en SAP BTP.

### 3.2. CRM (Ventas, Clientes y Atención)
* **Top 3 Arquitecturas y Patrones:**
  1. **Arquitectura Multi-Tenant basada en Metadatos:** Permite que miles de empresas compartan la misma infraestructura física mientras personalizan sus propios objetos, campos y flujos sin desplegar código nuevo.
![[crm_multitenant_metadata.svg|700]]
  2. **Event-Driven Architecture (EDA) orientada a flujos (Workflows):** Dispara automatizaciones asíncronas (correos, asignaciones, alertas) ante cambios de estado en un *lead* o caso.
![[crm_event_driven_workflows.svg|700]]
  3. **CQRS con Motores de Búsqueda Indexada:** Separa la escritura transaccional de las consultas complejas y búsquedas de texto completo sobre millones de registros de clientes.
![[crm_cqrs_search_index.svg|700]]
* **Empresa Referente:** **Salesforce** — Pionero de la arquitectura *Multi-Tenant* orientada por metadatos (*Force.com*), complementada con un bus de eventos empresariales (*Salesforce Event Bus*) para integraciones en tiempo real.

### 3.3. PSP / Pasarelas de Pago y Facturación
* **Top 3 Arquitecturas y Patrones:**
  1. **Arquitectura Basada en Máquinas de Estado Finitas (State Machines) + Idempotencia:** Modela cada pago (`Created -> Authorized -> Captured -> Settled`) garantizando que reintentos por fallos de red nunca cobren dos veces.
https://medium.com/@shadovector/payment-gateway-architecture-e8207f1afafa
![[psp_state_machine_idempotency.svg|700]]

  3. **Saga Pattern (Orquestada) + Transactional Outbox:** Coordina pasos distribuidos entre bóveda de tarjetas, motor antifraude, redes bancarias y libro contable sin bloqueos distribuidos (2PC).
![[psp_saga_outbox.png|700]]

  3. **Cell-Based Architecture (Arquitectura Celular):** Aísla particiones de tráfico de pagos en celdas independientes para limitar el radio de impacto (*blast radius*) ante caídas regionales.
![[psp_cell_based_architecture.svg|700]]
* **Empresa Referente:** **Stripe** — Referente mundial en diseño de APIs idempotentes, uso de máquinas de estado inmutables para transacciones financieras y aislamiento de fallos mediante arquitectura orientada a celdas y colas persistentes.

### 3.4. OMS / E-Commerce de Alta Escala
* **Top 3 Arquitecturas y Patrones:**
  1. **Microservicios MACH (Microservices, API-first, Cloud-native, Headless):** Desacopla totalmente la experiencia visual (*frontend*) de los motores de catálogo, carrito, precios y órdenes.
https://machalliance.org/mach-principles
https://www.mastercard.com/es/es/news-and-trends/Insights/2023/an-intro-to-mach-architecture.html
![[oms_mach_microservices.svg|700]]
  3. **CQRS + Caché Distribuida Multinivel:** Soporta picos masivos de lectura (catálogo y precios en *Black Friday*) separándolos de las escrituras críticas de reserva de inventario.
![[oms_cqrs_multilevel_cache.svg|700]]
  4. **Saga Coreografiada sobre Streaming de Eventos:** Comunica confirmación de pedido, descuento de stock, facturación y notificación logística mediante tópicos de eventos.
![[oms_choreographed_saga_event_stream.svg|700]]
* **Empresa Referente:** **commercetools / Amazon** — Amazon popularizó los microservicios desacoplados con bases de datos independientes por dominio para escalar el carrito y el procesamiento de órdenes de forma autónoma.

### 3.5. IAM / CIAM (Identidad y Control de Acceso)
* **Top 3 Arquitecturas y Patrones:**
  1. **Arquitectura Zero Trust con Federación Estándar (OIDC / OAuth 2.0 / SAML):** Emite tokens criptográficos de corta duración (JWT) verificables sin estado (*stateless*) en el borde (API Gateway).
![[iam_zero_trust_federation.svg|700]]
  2. **Arquitectura Replicada Multi-Región Active-Active:** Replica grafos de identidad y políticas de acceso globalmente para autenticar usuarios en milisegundos desde cualquier continente.
![[iam_active_active_multi_region.svg|700]]
  3. **Policy-Based Access Control (PBAC / ReBAC - Zanzibar):** Separa la lógica de autorización del código de negocio mediante grafos de relaciones y evaluación centralizada de políticas.
![[iam_rebac_zanzibar_authorization.svg|700]]
* **Empresa Referente:** **Okta / Auth0 (y Google Zanzibar)** — Auth0 implementa pipelines extensibles de autenticación sobre infraestructura multi-región activa-activa; Google definió el estándar moderno de autorización granular a escala global con su arquitectura *Zanzibar*.

### 3.6. WMS / TMS (Almacenes y Logística)
* **Top 3 Arquitecturas y Patrones:**
  1. **Event-Driven Architecture en Tiempo Real (IoT / Edge):** Procesa lecturas de escáneres RF, sensores RFID y GPS de flotas como flujos continuos de eventos de baja latencia.
![[wms_realtime_event_driven_iot 1.svg|700]]
  2. **Arquitectura Híbrida Edge-Cloud (Offline-First):** Permite que los centros de distribución sigan operando localmente si cae la conectividad hacia la nube central, sincronizando estados posteriormente.
![[wms_hybrid_edge_cloud_offline_first 1.svg|700]]
  3. **Arquitectura Basada en Actores / Modelos Espaciales:** Representa ubicaciones físicas (pasillos, estanterías, vehículos) como entidades concurrentes con estado propio.
![[wms_actor_spatial_model 1.svg|700]]
* **Empresa Referente:** **Mercado Libre (Mercado Envíos)** — Opera una red logística de alta velocidad basada en streaming de eventos (Kafka), microservicios geoespaciales y procesamiento en tiempo real para ruteo y clasificación en centros de distribución.

### 3.7. HCM / HRIS (Talento y Nómina)
* **Top 3 Arquitecturas y Patrones:**
  1. **Arquitectura Orientada a Objetos en Memoria con Versionado Temporal (Effective-Dated):** Permite consultar y calcular estados históricos o futuros (ej. un aumento salarial que entra en vigor el próximo mes) sin sobrescribir datos.
![[hcm_effective_dated_object_model 1.svg|700]]
  2. **Batch Processing Paralelo / Distributed Compute:** Ejecuta el cálculo masivo de nómina de cientos de miles de empleados mediante particionamiento paralelo y reglas fiscales configurables.
![[hcm_parallel_payroll_batch 1.svg|700]]
  3. **Domain-Driven Design (DDD) con Motores de Reglas (BPM/DMN):** Separa el núcleo de datos del empleado de los complejos flujos de aprobación y leyes laborales por jurisdicción.
![[hcm_ddd_bpm_dmn_rules 1.svg|700]]
* **Empresa Referente:** **Workday** — Construyó su plataforma sobre un modelo de datos en memoria orientado a objetos con gestión nativa de fechas efectivas (*effective dating*) y motores de procesos de negocio configurables.

### 3.8. ITSM / Operación Empresarial
* **Top 3 Arquitecturas y Patrones:**
  1. **Arquitectura Orientada a Grafos (CMDB - Configuration Management Database):** Modela activos de TI y sus dependencias como un grafo para analizar el impacto de un incidente en cascada.
![[itsm_graph_cmdb_impact 1.svg|700]]
  2. **Workflow Engine Architecture (Orquestación de Procesos):** Motor central de estados y colas de trabajo que enruta incidentes, aprobaciones y cambios según reglas SLA.
![[itsm_workflow_engine_sla 1.svg|700]]
  3. **Plugin / App-Platform Architecture:** Núcleo extensible donde módulos de incidentes, cambios y activos comparten una misma base de datos relacional y motor de flujos.
![[itsm_plugin_app_platform 1.svg|700]]
* **Empresa Referente:** **ServiceNow** — Referente absoluto en plataformas de flujos de trabajo empresariales construidas sobre una CMDB relacional/grafo unificada.

### 3.9. MDM / Data Warehouse y Analítica
* **Top 3 Arquitecturas y Patrones:**
  1. **Arquitectura Lakehouse (Medallion: Bronze, Silver, Gold):** Combina el bajo costo del almacenamiento de objetos con transacciones ACID (Delta Lake / Apache Iceberg) para ingesta cruda, limpieza y consumo analítico.
![[mdm_dwh_lakehouse_medallion 1.svg|700]]
  2. **Data Mesh (Malla de Datos Descentralizada):** Trata los datos como productos gobernados por cada dominio empresarial (Ventas, Pagos, Logística) en lugar de un único equipo monolítico de ETL.
![[mdm_dwh_data_mesh 1.svg|700]]
  3. **Separación de Cómputo y Almacenamiento:** Permite escalar clústeres de consulta analítica de forma elástica e independiente del volumen de datos almacenados.
![[mdm_dwh_compute_storage_separation 1.svg|700]]
* **Empresa Referente:** **Snowflake / Netflix** — Snowflake popularizó la separación elástica entre almacenamiento y cómputo en la nube, mientras que Netflix es referente en arquitecturas *Lakehouse* basadas en Apache Iceberg a escala de petabytes.

---

## Resumen Ejecutivo para Diseño de Sistemas

Cuando diseñes o evalúes cualquier plataforma empresarial, sigue siempre este orden de decisión:

1. **Identifica la Capacidad:** ¿Qué problema de negocio estamos resolviendo? (Ej. *CAP-07: Procesamiento de Pagos*).
2. **Selecciona o Delimita el Sistema:** ¿Lo compramos (SaaS), lo integramos o lo construimos? (Ej. *PSP + Ledger interno*).
3. **Aplica la Arquitectura Adecuada a sus Restricciones:** No uses microservicios ni Kafka por moda; úsalos si la capacidad exige desacoplamiento organizacional, procesamiento de flujos en tiempo real o aislamiento de fallos (Ej. *State Machine + Outbox Pattern* para pagos; *Monolito Modular ACID* para contabilidad).