# 05 — Viabilidad, rendimiento y costos

## Lo que sabemos y lo que no
Viabilidad conceptual alta para módulos transaccionales comunes, integración y reportes. La viabilidad de cada integración, biometría y continuidad offline depende del relevamiento; no hay volúmenes, dispositivos, usuarios, SLA, facturas o mediciones de red confirmados. No cotizar AWS ni comprar hardware aún. La siguiente tabla es simulación de dimensionamiento, no pronóstico del cliente.

| Escenario ilustrativo | Usuarios simultáneos | Eventos/día | Adjuntos/día de 1 MB | Eventos/año (365 días) | Adjuntos/año aproximado |
|---|---:|---:|---:|---:|---:|
| Piloto | 10 | 2.000 | 50 | 730.000 | 18,25 GB |
| Operación | 40 | 10.000 | 200 | 3.650.000 | 73 GB |
| Crecimiento | 100 | 50.000 | 1.000 | 18.250.000 | 365 GB |

Evento de ejemplo: 2 KB incluyendo payload, no índices/WAL/backups. En escenario operación: 7,3 GB/año de payload bruto; adjuntos dominan almacenamiento. No equiparar eventos con ventas; medir multiplicador por operación. GB decimales. Promedio no es pico: eventos/s = eventos/día / segundos operativos; aplicar ráfagas medidas, concurrencia, reintentos y consultas. Seguimiento horario: solicitudes/día = etapas activas x horas de turno (si una solicitud por etapa); ej. 20 etapas x 8 h = 160 solicitudes, más respuestas y notificaciones. No almacenar video de vigilancia por defecto.

## Hipótesis de ensayo (no dimensionamiento final)
- Piloto en ambiente de pruebas: app 1–2 vCPU / 2–4 GiB; DB 2 vCPU / 4–8 GiB; medir CPU, memoria, latencia, conexiones, disco/IOPS, workers y colas; ajustar. No implica que una instancia concreta alcance el objetivo ni que sea la opción más económica.
- Servidor local si se requiere: punto de partida de prueba 4 núcleos, 8–16 GB RAM, SSD, UPS y backup externo; verificar dispositivos, SO soportado, ciclos de energía, repuestos y autonomía. No recomendar compra sin medición.
- Candidatos de escala: pool de conexiones, índices y optimización, más instancias de app stateless, colas, partición/archivado por necesidad, aumentar capacidad DB, luego réplicas. Aplicar límites y contrapresión, no escalado ilimitado.

## Ensayos de aceptación técnicos (objetivos a pactar)
Carga con datos sintéticos representativos y pico medido + margen acordado. Propuesta inicial: p95 < 500 ms para API simple (excluye autorización fiscal externa), p95 < 2 s para consultas usuales, tasa error < 1% sin contar validaciones de negocio; medir desde cliente y separar tiempos externos. Reporte pesado asíncrono. Simular cierre simultáneo, importación, fotos, duplicados, pérdida de red, reinicio de servidor, caída DB y restauración. No fijar SLA contractual antes del piloto. Definir SLO, RPO/RTO por unidad y costo; medirlos y firmarlos.

## Costos: modelo para AWS Pricing Calculator / MCP
TCO mensual = cómputo + DB + almacenamiento + I/O + snapshots/retención + transferencia + balanceador/entrada + red/NAT/IP + colas + logs + identidad + seguridad + soporte + licencias + impuestos aplicables + operación humana. Comparar con local: amortización hardware/UPS + reemplazos + electricidad + Internet + respaldo externo + soporte + tiempo de indisponibilidad. Híbrido combina ambos y añade complejidad de sincronización. Separar dev/test/prod; limitar entornos de prueba, alertas de presupuesto y etiquetas. Free Tier/créditos no son garantía de costo cero ni plan de producción. Presupuestos AWS no garantizan corte automático; probar alertas y cuotas.

Recoger región, disponibilidad, usuarios activos/concurrentes, transacciones pico, solicitudes por venta, tamaño histórico, adjuntos/retención, red e interrupciones, carga de consultas y costo de caída. Comparar tres arquitecturas y escenarios base/pico/crecimiento a 12 y 36 meses. No estimar dólares sin esos datos y precios regionales verificados. Consultar [AWS Calculator](https://calculator.aws/), [RDS](https://aws.amazon.com/rds/pricing/), [Fargate](https://aws.amazon.com/fargate/pricing/). Ver [preguntas MCP](09-aws-mcp.md).
