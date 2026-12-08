# 06 — Seguridad, autonomía y continuidad operativa

La autonomía significa operación cotidiana, recuperación y mantenimiento rutinario sin depender de David como único operador. No significa ausencia de soporte o incidentes. El cliente designa responsable operativo y suplente, y proveedor de soporte TI capacitado; definir quién recibe alertas y atiende incidentes.

## Controles candidatos
- Propiedad del cliente: cuenta AWS, facturación, repositorios, DNS, certificados, accesos, backups y documentación; acceso del consultor por rol temporal y revocable. Nada ligado a cuentas personales. Acuerdo de titularidad/licencias.
- Autenticación individual, MFA privilegiado, menor privilegio, autorización por unidad y recurso, sesiones, rotación y revocación; no credenciales en Git. Gestión de secretos, TLS, cifrado en reposo, red privada, protección de adjuntos; URLs temporales y permisos por recurso. Auditoría de actor, acción, unidad, antes/después según sensibilidad, fecha y motivo; acceso y retención restringidos. No incluir huellas, contraseñas ni datos sensibles en logs.
- Seguridad de código: revisión, pruebas de permisos y aislamiento, dependencias fijadas, análisis de secretos y vulnerabilidades, inventario de componentes, actualizaciones probadas, ambientes separados, datos sintéticos en pruebas. Definir gestión de incidentes y notificación legal aplicable.
- Backups automatizados, versionados/cifrados, copia aislada con acceso restringido, prueba periódica de restauración en entorno separado. Para RDS evaluar backups automáticos y recuperación a punto en el tiempo; Multi-AZ según SLA (no reemplaza backups). En local probar recuperación tras pérdida de disco y energía.
- Observabilidad: health checks, métricas CPU/memoria/DB, latencia, errores, lag de sincronización, cola muerta, disco, backups y costo. Alertas accionables a personal designado, no solo al desarrollador. Runbooks y tablero de estado.
- CI/CD: PR + revisión, lint, unitarias, integración, contrato, permisos, migraciones y pruebas de humo; staging; aprobación de producción, artefactos versionados, despliegues reproducibles (IaC), rollback y migraciones compatibles. GitHub Actions con OIDC a AWS si se adopta, sin claves de larga vida. No instalar pipeline real hasta elegir stack.

## Flujo de incidente
```mermaid
flowchart TD
  A[Alerta o reporte de usuario] --> B[Responsable operativo y runbook]
  B --> C{Incidente conocido?}
  C -->|Sí| D[Aplicar procedimiento autorizado]
  C -->|No| E[Escalar a soporte TI]
  D & E --> F{Servicio recuperado?}
  F -->|No| G[Contingencia o restauración aprobada]
  F -->|Sí| H[Verificar integridad y conciliación]
  G --> H
  H --> I[Registrar incidente y causa]
  I --> J[Mejora preventiva o escalamiento especializado]
```

## Criterios de entrega autónoma
1. Manual por rol, inventario y diagramas de infraestructura, repositorio y datos, procedimientos de alta/baja, conciliación y soporte.
2. Responsable y suplente pueden reiniciar/revisar servicio, consultar alertas, gestionar permisos, exportar información y ejecutar contingencia sin el autor; soporte TI demuestra restauración real en entorno aislado.
3. Simulación de desconexión y recuperación con registros sin pérdida ni duplicados; recuperación de backup y conciliación; control de accesos cruzados probado; incidentes abiertos con severidad acordada.
4. Transferir acceso y rotar secretos; entregar facturación cloud, presupuesto, calendario de parches, backups y contacto de escalamiento. Cliente controla licencias, hardware y dominio.
5. Acordar período de garantía y severidades/horarios de soporte, mantenimiento preventivo y evolutivo aparte. No prometer disponibilidad 24/7 sin contrato y responsables. Salida: exportación de datos en formatos documentados, IaC, procedimiento de migración y recuperación.

Referencia: [estándares de diseño](04c-estandares-diseno.md), [AWS Well-Architected Reliability](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html), [RDS](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/concepts.html).
