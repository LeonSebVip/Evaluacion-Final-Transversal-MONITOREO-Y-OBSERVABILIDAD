# Evaluación Final Transversal (ADY1103) — Consultoría Integral en Monitoreo y Observabilidad

## Rubro Asignado: **Clínica / Sector Salud** (`sector: "2"`)

**Estudiante / Consultor:** Leonardo Vivanco (`leo.vivanco@duocuc.cl`)  
**Asignatura:** Monitoreo y Observabilidad (`ADY1103`) — Duoc UC  
**Entorno Cloud:** AWS Academy Learner Lab (`us-east-1` / Cuenta `654486934123`)  

---

## Declaración de Uso de Inteligencia Artificial

En cumplimiento con los requisitos de transparencia académica de la evaluación, se declara la utilización de herramientas de Inteligencia Artificial Generativa como asistente técnico durante la ejecución del laboratorio:

- **Herramienta utilizada:** Antigravity (asistente agéntico de IA basado en modelo Gemini 4 Hydrogen).
- **Propósito específico:**
  1. Apoyo en la automatización y despliegue de la infraestructura en AWS (`aws-cli`: instancia EC2 `t2.small`, Security Group, etiquetado FinOps, CloudWatch Log Group, Metric Filters, Dashboard unificado, Alarma operativa y tópico SNS).
  2. Diseño, estructuración y documentación línea por línea de los archivos de configuración (`docker-compose.yml`, `prometheus.yml`, `consultas_promql.txt`, `amazon-cloudwatch-agent.json` y provisioning de Grafana).
  3. Redacción asistida y revisión matemática de la proyección FinOps, el presente informe técnico (`README.md`) y la presentación ejecutiva de defensa.
- **Prompts principales utilizados:**
  - *"ayudame a realizar la siguiente evaluación, te adjunto el encargo en cuestión (el cual tengo asignado el area de Clínica), los archivos que se deben ocupar para la evaluación que se encontraban en el GitHub correspondiente para la evaluación y te adjunto mi .pem para ingresar a mi laboratorio de AWS..."*
  - *"1. te entrego el aws-cli para que administres los recursos AWS... 2. envía las notificaciones de la alarma al correo leo.vivanco@duocuc.cl 3. ya cree el repositorio vacío..."*

> **Nota de verificación:** Toda la telemetría, métricas, disparos de alarma y capturas presentadas en este repositorio corresponden a ejecuciones reales verificadas sobre el laboratorio AWS EC2 (`i-0db294223c9f9cad1`) y AWS CloudWatch.

---

## 1. Introducción

La institución analizada corresponde a una **Clínica del Sector Salud**, cuya operación crítica depende de su plataforma digital de **admisión, evaluación inicial (triaje) y agendamiento de consultas médicas**. Este sistema articula el flujo de pacientes hacia especialidades de alta demanda como **Cardiología, Pediatría y Medicina General**, conectando el registro clínico con la asignación en tiempo real de médicos en turno.

En el sector salud, la disponibilidad y latencia de los sistemas transaccionales no solo impactan la facturación por prestaciones médicas, sino que constituyen un **factor de riesgo clínico directo y de cumplimiento normativo** frente a la autoridad sanitaria. Por ello, pasar de una operación reactiva ("ceguera técnica") a una plataforma de **observabilidad integral híbrida (Open Source + AWS Cloud)** es una inversión estratégica indispensable para garantizar la continuidad asistencial y la sostenibilidad financiera (FinOps).

---

## 2. Planteamiento del Problema

### 2.1 Análisis del Post-Mortem del Incidente Crítico

De acuerdo con el documento **PostMortem Clínica / Sector Salud**, durante un período de alta afluencia de pacientes los servidores principales del sistema de admisión y agendamiento colapsaron sin que existieran paneles de monitoreo en tiempo real ni alarmas preventivas configuradas.

**Consecuencias operativas y de negocio registradas:**
- El módulo de evaluación inicial (triaje) dejó de responder y la creación de nuevas consultas médicas falló masivamente.
- Se imposibilitó la derivación oportuna de pacientes hacia **Cardiología, Pediatría y Medicina General**, manteniendo ociosos a los especialistas en turno.
- Se generó una alta tasa de reclamos, grave riesgo clínico en urgencias y exposición a sanciones de la autoridad reguladora de salud.

**Impacto Financiero (FinOps) del incidente:**
- **Duración total de la caída:** `57 minutos`
- **Pérdida calculada por minuto de indisponibilidad:** `$950 USD / min` (consultas privadas no facturadas + capacidad médica ociosa pagada)
- **Impacto matemático directo de operación:** `57 min × $950 USD/min = $54.150 USD`
- **Pérdida Total oficial consignada en el Post-Mortem:** **`$64.150 USD`** (incluyendo `$10.000 USD` asociados a multas regulatorias, conciliación y daño reputacional).

### 2.2 Correlación con el Comportamiento Anómalo Simulado (`app.py` — Sector 2)

Al ejecutar el simulador transaccional configurado para el rubro **Clínica** (`POST /seed_finops` con `{"sector": "2"}`) junto al generador de carga concurrente (`load_generator.py`) y activar el incidente **SEV-1** (`POST /simulate_downtime`), se reprodujo el patrón de fallo completo:

1. **Agotamiento de persistencia y encolamiento:** La saturación del pool de conexiones a base de datos (`db_connection_pool_active`) escaló de `~10%` hasta **`97.3%–100%`**, disparando `ConnectionError` y *deadlocks* en la base maestra, mientras el rezago de la cola Kafka (`kafka_consumer_group_lag`) acumuló **`> 1.530` mensajes** pendientes en menos de 90 segundos.
2. **Degradación severa de latencia:** La latencia P95 en los tres endpoints del flujo (`/api/auth`, `/api/process`, `/api/confirm`) saltó de `~0.65 s` a **`9.61 s – 9.73 s`**.
3. **Colapso total de disponibilidad:** La tasa de errores HTTP `500/503` alcanzó el **`100%`**, desplomando la tasa de éxito de registro de triajes (`triage_paciente`) a **`0.00%`** e inhabilitando la disponibilidad efectiva de médicos en turno.

### 2.3 Acuerdos e Indicadores de Nivel de Servicio (SLA / SLO / SLI) Afectados

La siguiente tabla formaliza los acuerdos de servicio definidos para el rubro Clínica, vinculando los síntomas del Post-Mortem con los umbrales de semaforización y alerta implementados:

| Dimensión | SLI (Indicador Medido) | SLA / SLO Objetivo | Estado Preventivo (Amarillo) | Estado Crítico SEV-1 (Rojo) | Valor Observado en Incidente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Negocio (Triajes)** | Tasa de éxito en registro `triage_paciente` | **≥ 99.85%** | `< 99.85%` | `< 95.0%` (Post-Mortem `< 99.85%`) | **0.00%** (100% fallos) |
| **Negocio (Urgencias)** | Tiempo de espera de pacientes (`PatientWaitTimeSecs`) | **≤ 15 min** | `15 – 30 min` | `> 30 min` (fuera de norma) | Hasta `45 min` / bloqueo total |
| **Aplicación (Latencia)** | Latencia Percentil 95 (`P95`) por endpoint | **< 0.80 s** | `≥ 0.80 s` | `≥ 2.50 s` | **9.61 s – 9.73 s** |
| **Aplicación (Errores)** | Tasa de errores HTTP `5xx` por endpoint | **< 0.15%** | `≥ 0.15%` | `≥ 20.0%` | **100.0%** |
| **Infraestructura (CPU)** | Uso de CPU en instancia EC2 (`node_cpu_seconds_total`) | **< 75%** | `≥ 75%` | `≥ 90%` (Post-Mortem `100%`) | `10.7%` (simulador IO-bound) / `100%` en Post-Mortem |
| **Infraestructura (DB)** | Saturación Pool Conexiones (`db_connection_pool_active`) | **< 70%** | `≥ 70%` | `≥ 90%` | **97.3% – 100%** |
| **Logs Centralizados** | Eventos `CRITICAL` en `transactions.log` (`status >= 500 && latency >= 2500ms`) | **0 eventos/min** | `1 – 2 eventos/min` | **≥ 3 eventos/min** (Dispara Alarma SNS) | **11 a 42 eventos/min** |

---

## 3. Objetivos de la Observabilidad

1. **Eliminar la ceguera técnica (MTTD < 2 minutos):** Pasar de una detección tardía de 57 minutos a un monitoreo continuo cada `5 segundos` en Prometheus/Grafana y evaluación cada `60 segundos` en CloudWatch.
2. **Integrar los tres pilares de observabilidad (Infraestructura, Aplicación/Negocio y Costos):** Correlacionar saturación física (`CPU`, `RAM`, `DB Pool`, `Kafka Lag`) con impacto asistencial (`Triajes/min`, `Espera`, `Médicos`) y costo financiero en tiempo real (`$950 USD/min`).
3. **Automatizar la trazabilidad punta a punta y el alertamiento temprano:** Centralizar logs JSON estructurados en AWS CloudWatch Logs, transformarlos en métricas personalizadas y disparar notificaciones inmediatas vía **Amazon SNS** al equipo de soporte.
4. **Gobernanza FinOps:** Estandarizar el etiquetado (*tagging*) en el 100% de los recursos AWS y auditar anomalías de gasto por servicio, ambiente y región.

---

## 4. Desarrollo de la Solución

### 4.1 Arquitectura Integral Propuesta

Se diseñó una arquitectura **híbrida** que combina herramientas Open Source de alta granularidad (**Prometheus + Node Exporter + Grafana** en Docker sobre EC2 `t2.small`) con servicios gestionados de nube (**AWS CloudWatch Agent, CloudWatch Logs, Metric Filters, Alarmas y Amazon SNS**), autenticada de manera segura mediante el rol IAM `LabInstanceProfile` (`LabRole`).

```mermaid
flowchart LR
    subgraph EC2["AWS EC2 t2.small (Ubuntu 24.04) - Tags FinOps"]
        LOAD["Generador de Carga<br/>(load_generator.py)"] -->|HTTP POST| API["API Clínica Flask<br/>(app.py - sector 2 :5000)"]
        API -->|"/metrics (5s)"| PROM["Prometheus TSDB<br/>(Retención 15d / 2GB :9090)"]
        NE["Node Exporter<br/>(:9100 CPU/RAM/Disco)"] -->|"/metrics (5s)"| PROM
        API -->|"JSON Logs"| LOG["transactions.log"]
        LOG -->|"Tail en tiempo real"| CWA["Amazon CloudWatch Agent"]
        API -->|"boto3 FinOps"| CWB["CloudWatch Metrics<br/>EFT/FinOpsLab/Billing"]
        PROM --> GRAF["Grafana OSS (:3000)<br/>3 Dashboards + Semaforización"]
    end

    subgraph AWS["Servicios Gestionados AWS (us-east-1)"]
        CWA -->|"Ingesta (retención 14d)"| CWLOGS["CloudWatch Log Group<br/>/clinica/observabilidad/transactions"]
        CWA -->|"Métricas Host"| CWEC2["CloudWatch Metrics<br/>Clinica/Observabilidad/EC2"]
        CWLOGS -->|"Metric Filters"| CWM["Métricas Personalizadas<br/>ClinicaSev1CriticalErrors"]
        CWM -->|"Umbral >= 3 en 1 min"| ALARM["CloudWatch Alarm<br/>Clinica-SEV1-Triaje-Critico"]
        ALARM -->|"Notificación Automática"| SNS["Amazon SNS Topic<br/>Clinica-EFT-Alertas-SRE"]
        SNS -->|"Email"| MAIL["Soporte SRE<br/>leo.vivanco@duocuc.cl"]
        CWB --> GRAF
        CWB --> CWDASH["CloudWatch Dashboard Unificado"]
        CWLOGS --> CWDASH
        CWEC2 --> CWDASH
        CWM --> CWDASH
    end
```

---

### 4.2 Métricas de Infraestructura y Consultas PromQL

El despliegue orquestado en [`infraestructura/docker-compose.yml`](infraestructura/docker-compose.yml) y [`prometheus/prometheus.yml`](prometheus/prometheus.yml) (ambos comentados línea por línea) configura un ciclo de recolección de **5 segundos** (`scrape_timeout: 4s`) sobre tres targets activos (`clinica-api-transaccional`, `ec2-node-exporter` y `prometheus`), con rotación de datos fijada en `--storage.tsdb.retention.time=15d` y `--storage.tsdb.retention.size=2GB`.

![Targets Activos en Prometheus](evidencias/promql/00_prometheus_targets.png)

En [`prometheus/consultas_promql.txt`](prometheus/consultas_promql.txt) se construyeron **6 consultas PromQL optimizadas** orientadas al aislamiento de fallos críticos (evitando alta cardinalidad y divisiones por cero con `sum by`, `rate()`, `histogram_quantile()` y `clamp_min()`):

1. **Tasa de Errores HTTP 5xx por Endpoint (%):**
   ```promql
   sum by (endpoint) (rate(http_requests_total{status_code=~"5.."}[1m])) / clamp_min(sum by (endpoint) (rate(http_requests_total[1m])), 1e-9) * 100
   ```
   ![Tasa de Errores 5xx por Endpoint](evidencias/promql/01_tasa_errores_5xx.png)

2. **Latencia Percentil 95 (P95) por Endpoint (segundos):**
   ```promql
   histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[1m])))
   ```
   ![Latencia P95 por Endpoint](evidencias/promql/02_latencia_p95_endpoint.png)

3. **Uso Total de CPU de la Instancia EC2 (%):**
   ```promql
   100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)
   ```
   ![Uso de CPU EC2](evidencias/promql/03_uso_cpu_ec2.png)

4. **Saturación del Pool de Conexiones a Base de Datos (%):**
   ```promql
   avg_over_time(db_connection_pool_active[1m])
   ```
   ![Saturación DB Pool](evidencias/promql/04_saturacion_db_pool.png)

5. **SLA de Disponibilidad de Registro de Triajes (%):**
   ```promql
   sum(rate(business_transactions_total{tx_type="triage_paciente",state="success"}[1m])) / clamp_min(sum(rate(business_transactions_total{tx_type="triage_paciente"}[1m])), 1e-9) * 100
   ```
   ![SLA Triajes Clínica](evidencias/promql/05_sla_triajes_clinica.png)

---

### 4.3 Instrumentación, Logs Centralizados y Dashboard Unificado AWS CloudWatch

El simulador [`app/app.py`](app/app.py) emite cada transacción de admisión/triaje en formato JSON estructurado hacia `transactions.log` (incluyendo `timestamp`, `client_id`, `transaction_id`, `endpoint`, `business_data.especialidad`, `medico_id`, `status_code`, `message` y `latency_ms`).

Mediante [`cloudwatch/amazon-cloudwatch-agent.json`](cloudwatch/amazon-cloudwatch-agent.json) (documentado parámetro a parámetro en [`cloudwatch/EXPLICACION_TECNICA_CW_AGENT.md`](cloudwatch/EXPLICACION_TECNICA_CW_AGENT.md)), el agente de CloudWatch ingiere en tiempo real:
- Logs hacia el Log Group **`/clinica/observabilidad/transactions`** (con retención de **14 días**).
- Métricas de sistema EC2 hacia el namespace **`Clinica/Observabilidad/EC2`** (`cpu_usage_user`, `cpu_usage_system`, `mem_used_percent`, `disk_used_percent`).

Sobre el Log Group se definieron **3 Metric Filters** en el namespace **`Clinica/Observabilidad/LogMetrics`**:
- `ClinicaSev1CriticalErrors`: `{ $.status_code >= 500 && $.latency_ms >= 2500 }` (aisla fallos críticos SEV-1 de base de datos/deadlocks con degradación severa).
- `ClinicaHttp5xxErrors`: `{ $.status_code >= 500 }`.
- `ClinicaHighLatencyCount`: `{ $.latency_ms >= 2500 }`.

Estos flujos convergen en el **Dashboard Unificado de AWS CloudWatch** ([`cloudwatch/cloudwatch-dashboard.json`](cloudwatch/cloudwatch-dashboard.json)), integrando métricas de logs, estado de alarma, infraestructura EC2, FinOps y consultas de *CloudWatch Logs Insights*:

![CloudWatch Métricas Personalizadas de Logs y Alarma](evidencias/cloudwatch/cw_logmetrics_alarma.png)

![CloudWatch Infraestructura EC2](evidencias/cloudwatch/cw_ec2_infraestructura.png)

---

### 4.4 Alarmas Operativas y Notificación Automatizada (Amazon SNS)

Se configuró la alarma operativa **`Clinica-SEV1-Triaje-Critico`** vinculada a la métrica personalizada `ClinicaSev1CriticalErrors`:
- **Condición de disparo:** `Sum >= 3` errores críticos en `1 período de 60 segundos` (`TreatMissingData: notBreaching`).
- **Acción automatizada:** Publicación en el tópico SNS **`Clinica-EFT-Alertas-SRE`** (`arn:aws:sns:us-east-1:654486934123:Clinica-EFT-Alertas-SRE`) suscrito al correo **`leo.vivanco@duocuc.cl`**.

Durante la simulación del incidente SEV-1, el filtro de logs contabilizó **`11.0`** eventos críticos en el minuto `19:27 UTC` (superando el umbral de `3.0`), provocando la transición **`OK -> ALARM`** a las `19:28:36 UTC` (`16:28:36 -03:00`) y ejecutando exitosamente el envío del correo de alerta al equipo de soporte (evidencia completa en [`evidencias/alarmas_sns/registro_alarma_sns.json`](evidencias/alarmas_sns/registro_alarma_sns.json)):

![Evidencia Alarma CloudWatch y Notificación SNS](evidencias/alarmas_sns/alerta_cloudwatch_sns.png)

> *(Si deseas complementar con la captura visual directa de la bandeja de entrada de `leo.vivanco@duocuc.cl`, puedes añadir `evidencias/alarmas_sns/alerta_correo.png`.)*

---

### 4.5 Estrategia FinOps: Etiquetado (Tagging) y Análisis Costo-Beneficio

#### A. Taxonomía de Etiquetado Aplicada al 100% de Recursos AWS

Se aplicó un esquema estandarizado de 7 etiquetas FinOps sobre **todos** los recursos desplegados (instancia EC2, volumen EBS, interfaz de red ENI, Security Group, CloudWatch Log Group, Alarma CloudWatch y tópico SNS), auditado en [`evidencias/cloudwatch/finops_tags_audit.json`](evidencias/cloudwatch/finops_tags_audit.json):

| Recurso AWS | Identificador / ARN | `Project` | `Environment` | `CostCenter` | `BusinessUnit` | `Owner` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **EC2 Instance (`t2.small`)** | `i-0db294223c9f9cad1` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |
| **EBS Volume (`20GB gp3`)** | `vol-0b5423d1a34bb7d39` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |
| **Network Interface (ENI)** | `eni-09e3c3919474a76e9` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |
| **Security Group** | `sg-06072301b6f736669` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |
| **CloudWatch Log Group** | `/clinica/observabilidad/transactions` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |
| **CloudWatch Alarm** | `Clinica-SEV1-Triaje-Critico` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |
| **Amazon SNS Topic** | `Clinica-EFT-Alertas-SRE` | `Clinica-Observabilidad-EFT` | `Production` | `CC-SALUD-TI-001` | `Clinica-Admision-Triaje` | `leo.vivanco@duocuc.cl` |

#### B. Análisis de Dimensiones de Costo (`EFT/FinOpsLab/Billing`)

La inyección de datos históricos FinOps para el sector **Clínica** (`188/188` lotes cargados en `EFT/FinOpsLab/Billing`) reveló dos palancas directas de optimización financiera:
1. **Dimensión Región (`us-east-1` vs `sa-east-1`):** Los servicios de la Clínica (`AmazonS3` y `AmazonEC2`) en `sa-east-1` (São Paulo) presentan un **+30% de sobrecosto** horario frente a `us-east-1` (por ejemplo, `S3 Prod` promedio `$8.63/h` en `sa-east-1` vs `$6.95/h` en `us-east-1`). Consolidar cargas no sensibles a latencia en `us-east-1` reduce inmediatamente el gasto operativo.
2. **Dimensión Ambiente (`Production` vs `Development`):** El monitoreo de `AmazonCloudWatch` en `Development` permite detectar picos anómalos de consumo de logs/métricas fuera de producción y aplicar políticas de retención acotada (`14 días` en logs y `15 días / 2 GB` en Prometheus).

![CloudWatch FinOps 14 Días](evidencias/cloudwatch/cw_finops_14dias.png)

#### C. Proyección Financiera y Relación Costo-Beneficio (ROI)

| Componente de Observabilidad (AWS `us-east-1`) | Especificación / Uso Mensual | Costo Mensual Estimado (USD) |
| :--- | :--- | :---: |
| **Amazon EC2 (`t2.small` On-Demand)** | 2 vCPU, 2 GB RAM × 730 h (`$0.023/h`) | `$16.79` |
| **Amazon EBS (`gp3` 20 GB)** | Almacenamiento SO + TSDB Prometheus (`$0.08/GB`) | `$1.60` |
| **Stack Open Source (Prometheus + Grafana + Node Exporter)** | Contenedores Docker (sin costo de licenciamiento) | `$0.00` |
| **AWS CloudWatch Logs + Retención 14d** | Ingesta estimada ~2 GB/mes (`$0.50/GB`) + almacenamiento | `$1.50` |
| **Métricas Personalizadas CloudWatch** | 5 métricas personalizadas (`EC2` + `LogMetrics`) × `$0.30` | `$1.50` |
| **CloudWatch Dashboard Unificado** | 1 dashboard personalizado (dentro de primeros 3 gratis / `$3.00` fuera de capa gratuita) | `$0.00 – $3.00` |
| **Alarma CloudWatch + Amazon SNS Email** | 1 alarma estándar (`$0.10`) + notificaciones email (`<1000` gratis) | `$0.10` |
| **TOTAL INVERSIÓN MENSUAL OBSERVABILIDAD** | **Costo operativo completo 24/7** | **`$21.49 – $24.49 USD / mes`** |

**Demostración Matemática Costo / Beneficio frente al Post-Mortem:**
- **Inversión anual en observabilidad:** `$24.49 USD/mes × 12 = $293.88 USD / año`.
- **Pérdida de 1 solo minuto de caída (Post-Mortem):** `$950.00 USD / min`.
- **Punto de equilibrio (*Payback*):** Evitar **1 solo minuto** de indisponibilidad (`$950 USD`) financia **`38.8 meses` (> 3 años)** completos de la plataforma de observabilidad.
- **Impacto frente al incidente completo (`$64.150 USD` en 57 min):** El costo mensual (`$24.49 USD`) equivale apenas al **0.038%** de la pérdida sufrida. Si la alerta temprana (`MTTD < 2 min`) contiene una futura falla en `5 minutos` (`$4.750 USD`) en lugar de `57 minutos` (`$64.150 USD`), la Clínica ahorra **`$59.400 USD` en un único evento** (retorno neto superior a **200x** respecto al costo anual de la solución).

---

### 4.6 Evidencias Dinámicas — Los 3 Dashboards de Grafana en Tiempo Real

Cada tablero implementado en [`infraestructura/grafana/provisioning/dashboards/json/`](infraestructura/grafana/provisioning/dashboards/json/) cumple con al menos 5 paneles heterogéneos (`Gauge`, `Stat`, `Bar Gauge`, `Pie/Donut Chart`, `Time Series`), unidades explícitas, lenguaje adaptado a su audiencia y semaforización dinámica basada en SLA:

#### 1. Dashboard de Infraestructura (Audiencia Técnica SRE)
Monitorea estado del sistema (`OPERATIVO` -> `CAIDO SEV-1`), uso de CPU/RAM/Disco EC2, saturación del Pool DB (`97.3%`), latencia P95 por endpoint (`9.7s`), tasa de errores 5xx (`100%`) y rezago Kafka (`1.53K`):

![Dashboard Infraestructura en Vivo](evidencias/dashboards_dinamicos/infraestructura.gif)

#### 2. Dashboard de Negocio (Audiencia Gerencial / Dirección Clínica)
Traduce la telemetría técnica al idioma asistencial: SLA de registro de triajes (`Meta >= 99.85%` cayendo a `0.00%`), tiempo de espera de pacientes (min), especialistas activos en turno (cayendo a `0` por ociosidad forzada), balance de atenciones exitosas vs fallidas y tasa de triajes por minuto:

![Dashboard Negocio en Vivo](evidencias/dashboards_dinamicos/negocio.gif)

#### 3. Dashboard de Costos y Pérdidas FinOps (Audiencia Financiera / CFO)
Integra en un mismo tablero el impacto financiero en vivo del incidente (`$950 USD/min` y pérdida acumulada en USD desde Prometheus) junto con el consumo real de servicios AWS desde CloudWatch (`EFT/FinOpsLab/Billing`: `AmazonS3`, `AmazonEC2`, `AmazonCloudWatch` en `us-east-1` y `sa-east-1`):

![Dashboard FinOps en Vivo](evidencias/dashboards_dinamicos/costos_finops.gif)

---

## 5. Conclusiones

La implementación de esta arquitectura híbrida de observabilidad resuelve de raíz la ceguera técnica documentada en el Post-Mortem de la Clínica. A diferencia de un monitoreo tradicional aislado, la correlación simultánea entre **infraestructura** (`Prometheus + Node Exporter`), **trazabilidad transaccional de logs y alertas inmediatas** (`CloudWatch Logs + Metric Filters + SNS`) y **gobernanza financiera** (`FinOps Tagging + EFT/FinOpsLab/Billing`) permite:

1. **Detección preventiva y aislamiento inmediato:** Antes de que el uso de CPU o la saturación del pool de base de datos provoque una caída total de 57 minutos, el equipo SRE identifica en segundos cuál endpoint (`/api/auth`, `/api/process`, `/api/confirm`) está degradando su latencia P95 y recibe una alerta automatizada por correo en menos de 2 minutos.
2. **Protección asistencial y continuidad clínica:** Los tableros ejecutivos permiten a la jefatura médica tomar decisiones operativas tempranas (planes de contingencia en triaje y derivación de Cardiología, Pediatría y Medicina General) evitando tiempos de espera fuera de norma y multas sanitarias.
3. **Rentabilidad financiera indiscutible:** Con una inversión operativa acotada (~`$24.49 USD/mes`), la institución protege un flujo cuyo costo por minuto de interrupción asciende a `$950 USD`, transformando la observabilidad en un seguro operativo altamente rentable.

---

## 6. Estructura del Repositorio

```text
├── README.md                                  # Informe técnico ejecutivo (este documento)
├── app/
│   ├── app.py                                 # API Flask instrumentada (Prometheus + Logs + FinOps)
│   ├── load_generator.py                      # Generador de carga concurrente
│   └── requirements.txt                       # Dependencias Python
├── infraestructura/
│   ├── docker-compose.yml                     # Stack Docker comentado (Node Exporter, Prometheus, Grafana)
│   └── grafana/provisioning/
│       ├── datasources/datasource.yml         # DataSources Prometheus + AWS CloudWatch (IAM Role)
│       └── dashboards/
│           ├── dashboards.yml                 # Provisioning automático de tableros
│           └── json/
│               ├── infraestructura.json         # Dashboard Técnico SRE
│               ├── negocio.json                 # Dashboard Ejecutivo Clínica
│               └── costos_finops.json           # Dashboard Financiero FinOps + Pérdidas
├── prometheus/
│   ├── prometheus.yml                         # Configuración de targets y retención (comentado)
│   └── consultas_promql.txt                   # 6 consultas PromQL optimizadas y comentadas
├── cloudwatch/
│   ├── amazon-cloudwatch-agent.json           # Configuración agente CloudWatch (logs + métricas EC2)
│   ├── EXPLICACION_TECNICA_CW_AGENT.md        # Documentación línea por línea del agente JSON
│   └── cloudwatch-dashboard.json              # Definición del Dashboard Unificado CloudWatch
└── evidencias/
    ├── dashboards_dinamicos/
    │   ├── infraestructura.gif                # Simulación SEV-1 en vivo - Infraestructura
    │   ├── negocio.gif                        # Simulación SEV-1 en vivo - Negocio Clínica
    │   └── costos_finops.gif                  # Simulación SEV-1 en vivo - FinOps y Pérdidas
    ├── promql/                                # Capturas de Targets y consultas PromQL en Prometheus
    ├── cloudwatch/                            # Gráficas oficiales CloudWatch y auditoría de Tags FinOps
    └── alarmas_sns/                           # Registro JSON y evidencia visual del disparo CloudWatch -> SNS
```
