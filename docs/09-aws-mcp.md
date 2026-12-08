# 09 — Consultas pendientes para AWS Agent Toolkit / MCP

AWS anunció disponibilidad general de AWS MCP Server en mayo de 2026. Catálogo abierto: [awslabs/mcp](https://github.com/awslabs/mcp), [AWS MCP GA](https://aws.amazon.com/about-aws/whats-new/2026/05/aws-mcp-server/), [catálogo](https://awslabs.github.io/mcp/servers). No se invocó MCP ni se accedió a una cuenta AWS. No hay recursos creados ni precios confirmados. Confirmar versión, región, cuotas y disponibilidad al ejecutar.

## Prompt para el agente (después del relevamiento)
Actuá como arquitecto AWS y FinOps. Leé los documentos de este repositorio y los datos anonimizados del Sprint 0. Separá hechos, supuestos y decisiones pendientes. Utilizá documentación oficial y precios vigentes vía AWS MCP/Agent Toolkit; devolvé fuente, región, fecha, moneda y fórmula para cada costo. No crees recursos, no modifiques IAM y no ejecutes acciones de escritura sin autorización explícita. No inventes métricas ni use datos personales. Si no hay datos suficientes, pedí variables concretas y ofrecé escenarios claramente hipotéticos.

1. Comparar ECS/Fargate + RDS PostgreSQL vs EC2 administrado por equipo vs serverless y despliegue local/híbrido. Estimar TCO 12/36 meses, base y pico, incluyendo red, logs, backups, identidad, soporte e impuestos separados. Verificar planes gratuitos sin asumir cobertura.
2. Comparar regiones disponibles (latencia medida desde sedes, precio, residencia/transferencia de datos y disponibilidad de servicios); proponer pruebas de red y no elegir por cercanía geográfica solamente.
3. Estimar RDS capacidad, almacenamiento, conexiones, IOPS, backup/PITR y Multi-AZ según SLO; diferenciar HA de recuperación y restaurar prueba. Comparar estrategias de crecimiento y costos.
4. Diseñar identidad por unidad/rol, IAM mínimo, VPC, TLS, KMS, secretos, CloudTrail/CloudWatch, acceso al edge, protección de objetos y auditoría de aplicación. Identificar responsabilidad compartida.
5. Evaluar SQS, EventBridge y sincronización offline, límites, DLQ, orden y deduplicación; IoT Greengrass/IoT Core solo si dispositivos y necesidad medidos lo justifican. Verificar compatibilidad de lector (SDK/protocolo, no almacenar biometría central).
6. Proponer IaC (Terraform o alternativa justificada), CI/CD con GitHub OIDC, rollback y ambientes. Elaborar threat model y revisión Well-Architected (seis pilares). Proponer pruebas de carga/recuperación y costos de observabilidad.
7. Entregar ADR comparativo, diagrama actualizado, hoja de costos y recomendaciones con supuestos verificables. Utilizar acceso solo lectura y credenciales temporales; API MCP no requerido para consulta documental. Billing/Cost MCP para costos reales solo con permiso del propietario, Pricing MCP o Calculator para estimaciones.

## Registro de decisiones a resolver
Región; topología; cómputo; base de datos/HA; identidad; sincronización; almacenamiento/retención; alertas y costos; IaC; hardware; privacidad y cumplimiento; responsabilidad operativa; SLAs. Todos pendientes de evidencia y aprobación. Fuentes: [Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html), [Pricing Calculator](https://calculator.aws/), [Billing MCP](https://aws.amazon.com/about-aws/whats-new/2025/08/aws-billing-cost-management-mcp-server/).
