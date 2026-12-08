# 09c — Servicios AWS recientes (Athena + DuckDB, Amplify) y modelo de predicción de costos [P]

Análisis técnico-económico basado en documentación consultada vía **AWS MCP** para evaluar servicios recientes frente a la arquitectura base ([09b-infra-aws.md](09b-infra-aws.md)) y estructurar un estimador de costos predecible para el cliente.

---

## 1. Evaluación de servicios AWS recientes

```mermaid
flowchart LR
  PWA["Frontends por módulo (Market, Corralón, Obras, Gerencia)"] --> CF[CloudFront: 1 TB/mes y 10M req gratis]
  CF -->|Estáticos / SPA / PWA| S3F[(S3 por módulo/prefijo)]
  CF -->|/api/* HTTPS + JWT Cognito| API[ALB + ECS Fargate: Monolito Modular]
  API -->|Transacciones ACID| RDS[(RDS PostgreSQL + RLS)]
  RDS -->|Outbox / Archivado Parquet| S3[(S3 / S3 Tables Iceberg)]
  S3 -->|Consultas históricas o BI| DUCK{Motor analítico}
  DUCK -->|Volumen bajo/medio: costo casi cero| EMB[DuckDB embebido en Worker / Lambda]
  DUCK -->|Volumen alto o SQL serverless| ATH[Amazon Athena / Athena con DuckDB]
```

### A. Amazon Athena + DuckDB + S3 Tables
- **Qué aporta según AWS MCP**:
  - **Amazon Athena** consulta archivos en S3 sin servidores (`$5 USD / TB` escaneado, mínimo `10 MB` por consulta ≈ `$0.00005`), logrando `30%–90%` de ahorro con formato columnar **Parquet** y particionado por fecha/unidad.
  - **Amazon S3 Tables** administra tablas **Apache Iceberg** con compactación y mantenimiento automático, accesibles desde Athena, DuckDB o Spark.
  - **Amazon Athena powered by DuckDB (preview, dic 2026)**: motor DuckDB distribuido dentro de Athena (hasta `2x` más rápido y hasta `50x` menor costo en grandes volúmenes frente a Athena v3, con Apache Arrow / ADBC e Iceberg v3). *Restricción verificada*: el preview está disponible en `us-east-1`, `us-east-2`, `us-west-2`, `eu-west-1` y `ap-northeast-1` (no aún en `sa-east-1`).
  - **DuckDB embebido (alternativa local/worker)**: lee directamente `read_parquet('s3://...')` desde un worker ECS o Lambda sin pagar escaneo de Athena.
- **Encaje en este proyecto**:
  - **No reemplaza** a PostgreSQL para operación transaccional (cajas, stock, cuenta corriente, liquidación).
  - **Sí reemplaza** la necesidad de pagar una **réplica de lectura RDS** permanente para reportes históricos gerenciales, conciliaciones anuales y archivo frío de `AUDITORIA` / `OUTBOX_EVENTO` (que en escenario operación rondan `7,3 GB/año` de payload bruto según [05-capacidad.md](05-capacidad.md)).

### B. CloudFront + S3 (estándar elegido) vs. AWS Amplify Hosting
- **CloudFront + S3 (recomendado por defecto)**:
  - **Capa gratuita permanente** (no limitada a 12 meses): `1 TB/mes` de transferencia saliente, `10.000.000` de requests HTTP/HTTPS y `1.000` invalidaciones/mes gratis; además la transferencia desde S3 o ALB hacia CloudFront cuesta `$0`.
  - **Ideal para multi-frontend por módulo**: permite servir interfaces distintas por unidad (`/market/*`, `/corralon/*`, `/obras/*`, `/gerencia/*` o subdominios) desde S3 y rutear `/api/*` al ALB en la misma distribución (sin problemas de CORS).
  - **Costo en este proyecto**: con `10–100` usuarios concurrentes/cajas, el CDN queda prácticamente en `$0/mes` y el deploy se resuelve desde el mismo GitHub Actions OIDC (`s3 sync` + invalidación).
- **AWS Amplify Hosting (solo alternativa opcional)**:
  - Útil únicamente si algún módulo requiriera **SSR** o PR previews sin mantener el pipeline propio. Tras los primeros 12 meses de Free Tier pasa a `$0.15/GB` transfer, `$0.023/GB-mes` storage, `$0.01/min` build y `$0.30/1M` SSR requests (o plan fijo Basic/Pro).
  - Tampoco conviene mover el backend a Amplify: el monolito modular requiere transacciones ACID multi-unidad, RLS en PostgreSQL, SQS y la base Python de `facturita` (`zeep`/ARCA) en ECS Fargate.

---

## 2. Modelo de predicción de costos para el cliente

Para predecir el costo mensual antes de cotizar en [AWS Pricing Calculator](https://calculator.aws/), el estimador separa **base fija** (disponibilidad) de **variable por uso** (crecimiento del negocio). *Los valores unitarios de referencia abajo provienen de documentación pública AWS (`us-east-1`); las tarifas finales en `sa-east-1` u otra región elegida deben confirmarse con Pricing Calculator antes de firmar.*

### Fórmula mensual estimada (`USD/mes`)

$$\text{TCO}_{\text{mes}} = C_{\text{base\_fija}} + C_{\text{variable\_uso}} + C_{\text{impuestos\_y\_soporte}}$$

1. **Base fija de plataforma (`C_base_fija`)**:
   - **Cómputo (ECS Fargate)**: `(n_tareas_web + n_workers) × horas_mes × (vCPU × tarifa_vCPU + GB_RAM × tarifa_RAM)`. *(Ref. base histórica Fargate: `$0.0506/vCPU-h` y `$0.0127/GB-h`; menor con ARM64/Savings Plans/Spot en workers).*
   - **Base de datos (RDS PostgreSQL + RDS Proxy)**: instancia `Single-AZ` (piloto) o `Multi-AZ` (producción) × `730 h/mes` + almacenamiento GP3 (GB) + backups adicionales fuera de retención incluida. *(En instancias `T4g`/`T3`, vigilar créditos CPU extra: `$0.075/vCPU-h`).*
   - **Caché (ElastiCache Valkey)** + **Red (ALB / NAT Gateway)** + **Secretos (Secrets Manager)** + **Identidad (Cognito MAU)**.
2. **Variable por uso (`C_variable_uso`)**:
   - **Frontend (CloudFront + S3)**: `$0` dentro de `1 TB/mes` y `10M req/mes` + centavos por almacenamiento de builds estáticos en S3 (`~$0.023/GB-mes`).
   - **Adjuntos (S3 fotos/remitos)**: `GB_acumulados × ~$0.023/GB-mes` + transición a `S3 Infrequent Access` por Lifecycle luego de 60–90 días.
   - **Analítica gerencial**:
     - Con **DuckDB en worker existente**: `$0` de motor adicional (solo S3 Parquet).
     - Con **Athena**: `consultas_mes × max(GB_escaneados_por_consulta, 0.01 GB) × ($5 / 1024)`.
   - **Observabilidad (CloudWatch)**: ingestión de logs + retención acotada (ej. 30 días en CloudWatch, archivo largo en S3).

### Palancas de ahorro recomendadas por etapa
| Etapa | Decisión de costo | Ahorro / beneficio |
|---|---|---|
| **Piloto** | RDS `t4g` Single-AZ + Fargate mínimo (`0.25–0.5 vCPU`) + CloudFront + S3 (capa gratuita permanente) + DuckDB sobre S3 en lugar de réplica RDS | Evita costos fijos de Multi-AZ, CDN pago y réplicas antes de tener tráfico real |
| **Operación** | Multi-AZ en RDS + RDS Proxy + ARM64 (Graviton) en Fargate + Fargate Spot en workers SQS + Lifecycle S3 a IA | Alta disponibilidad en caja/corralón sin pagar capacidad ociosa |
| **Crecimiento** | Compute Savings Plans + Parquet particionado por `unit_id/mes` + Athena/DuckDB para históricos gerenciales | Mantiene el costo analítico lineal y bajo aunque crezcan los años de historia |
