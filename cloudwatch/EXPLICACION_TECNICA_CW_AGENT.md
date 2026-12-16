# Documentación Técnica: `amazon-cloudwatch-agent.json`

> **Nota técnica:** El formato JSON estándar utilizado por `amazon-cloudwatch-agent` no admite comentarios `#` ni `//` dentro del archivo ejecutable. Para garantizar la trazabilidad completa exigida en el repositorio sin comprometer la sintaxis del agente, este documento detalla línea por línea la lógica de cada bloque configurado en [`amazon-cloudwatch-agent.json`](./amazon-cloudwatch-agent.json).

## 1. Bloque `"agent"` (Control del Agente)
- `"metrics_collection_interval": 60`: Define el intervalo base de recolección de métricas del sistema operativo hacia AWS CloudWatch cada 60 segundos (resolución estándar Free Tier / optimización FinOps para evitar costos excesivos por métricas de alta resolución).
- `"run_as_user": "root"`: Ejecuta el demonio `cwagent` con privilegios suficientes para leer archivos de aplicación (`transactions.log`) y métricas de disco/memoria del kernel Linux sin errores de permisos.

## 2. Bloque `"logs"` (Centralización de Logs Transaccionales)
- `"file_path": "/home/ubuntu/clinica-observabilidad/app/transactions.log"`: Ruta absoluta del archivo de logs JSON estructurados generado por `tx_logger` en `app.py`.
- `"log_group_name": "/clinica/observabilidad/transactions"`: Nombre del Log Group en AWS CloudWatch Logs donde se centralizan las trazas del flujo de admisión y triaje (`/api/auth`, `/api/process`, `/api/confirm`).
- `"log_stream_name": "{instance_id}-triage-api"`: Identifica dinámicamente el stream mediante el ID de la instancia EC2, permitiendo escalar horizontalmente sin colisiones de logs.
- `"retention_in_days": 14`: **Control FinOps**: Configura rotación automática de logs a 14 días en CloudWatch Logs para evitar almacenamiento indefinido y costos crecientes innecesarios.
- `"timezone": "UTC"`: Alinea la lectura con el formato ISO-8601 UTC (`...Z`) emitido por `app.py`.

## 3. Bloque `"metrics"` (Métricas de Infraestructura en CloudWatch)
- `"namespace": "Clinica/Observabilidad/EC2"`: Aísla las métricas de sistema de esta arquitectura bajo un namespace específico del rubro Clínica.
- `"append_dimensions"`: Inyecta automáticamente `InstanceId` e `InstanceType` para correlacionar el consumo con la instancia `t2.small` etiquetada en FinOps.
- `"cpu"` (`cpu_usage_idle`, `cpu_usage_user`, `cpu_usage_system`, `totalcpu: true`): Complementa a Prometheus con telemetría nativa en AWS para detectar saturación de CPU al 100% como la del Post-Mortem.
- `"mem"` (`mem_used_percent`): Monitorea el consumo real de RAM en la instancia `t2.small` (2 GB) para prevenir degradaciones por *swap* o *OOM*.
- `"disk"` (`used_percent` en `/`): Vigila la ocupación del volumen EBS GP3 de 20 GB ante el crecimiento de `transactions.log` y la TSDB de Prometheus.
