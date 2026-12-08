# 03 — Gestión de obras: propuesta a validar

El usuario propone aplicar una gestión por etapas comparables a sprints, seguimiento cada hora, presupuesto, recursos y posible biometría. No se confirmó que hoy se utilicen estos procesos. El cronograma de construcción respeta dependencias técnicas, hitos contractuales y ruta crítica; no se impone Scrum al trabajo físico.

## Ciclo de proyecto
```mermaid
flowchart TD
  A[Crear propuesta de obra] --> B[Fecha inicio de presupuesto y versiones]
  B --> C[Estimar plazo, alcance, ingresos y costos]
  C --> D[Revisión técnica y económica]
  D --> E{Aprobación?}
  E -->|No| B
  E -->|Sí| F[Congelar línea base y fecha final estimada]
  F --> G[Descomponer en etapas con dependencias]
  G --> H[Asignar responsable, personal y recursos]
  H --> I[Inicio autorizado de etapa]
  I --> J[Seguimiento horario configurable]
  J --> K[Registrar avance y bloqueos]
  K --> L{Desvío o cambio de alcance?}
  L -->|Sí| M[Solicitud de cambio con impacto]
  M --> N{Aprobado?}
  N -->|Sí| O[Nueva versión sin borrar línea base]
  N -->|No| P[Continuar plan o detener según riesgo]
  O & P --> Q[Revisar etapa]
  L -->|No| Q
  Q --> R{Entregable aceptado?}
  R -->|No| J
  R -->|Sí| S{Quedan etapas?}
  S -->|Sí| H
  S -->|No| T[Cierre técnico, económico y devolución de recursos]
```

Campos candidatos: identificador; cliente/contrato; fecha de inicio del presupuesto; fecha de aprobación; inicio previsto/real; fin estimado/real; plazo contractual; responsable; presupuesto versionado (material, mano de obra, equipos, subcontratos, indirectos y contingencia si aplican); ingreso contratado y cambios autorizados; hitos, dependencias, entregables, medidas de avance, centro de costo; asignaciones y evidencias. No todos son obligatorios hasta descubrir el flujo.

## Seguimiento horario
```mermaid
sequenceDiagram
  participant T as Planificador de tareas
  participant S as Sistema
  participant C as Responsable de etapa
  participant G as Jefe de obra
  T->>S: Tick durante turno activo
  S->>S: Crear solicitud única por etapa y franja
  S->>C: Solicitar avance, bloqueo y cambios de recursos
  alt Responde
    C->>S: Avance medible y novedades
    S->>S: Guardar hora declarada y hora de recepción
    S->>G: Mostrar avance y desviaciones
  else Sin respuesta
    S->>S: Marcar pendiente, no inventar avance
    S->>G: Aviso según regla y tolerancia acordada
  end
```
La cadencia inicial solicitada es 1 hora, configurable por obra/turno/etapa. Evitar pedir fuera de jornada, descansos o durante operaciones peligrosas; capturar por responsable, no exigir a cada operario; no penalizar automáticamente ausencia de respuesta. Si offline, captura local y sincronización posterior con sello de tiempo. Validar conectividad, canal, escalamiento y carga administrativa. Avance por cantidades verificables (metros, m³, unidades o hitos) cuando corresponda, no solo porcentaje subjetivo.

## Herramientas: asignación, uso y desasignación
```mermaid
stateDiagram-v2
  [*] --> Disponible
  Disponible --> Reservada: solicitud aprobada
  Reservada --> Disponible: cancelación
  Reservada --> EnTransito: salida confirmada
  EnTransito --> Asignada: recepción conforme
  EnTransito --> Incidencia: faltante o daño
  Asignada --> EnUso: inicio de uso
  EnUso --> Asignada: fin de uso
  Asignada --> EnTransito: devolución o traslado
  EnTransito --> Disponible: recepción en depósito
  Asignada --> Mantenimiento: revisión autorizada
  Disponible --> Mantenimiento: revisión
  Incidencia --> Mantenimiento: resolución
  Incidencia --> Disponible: resolución y verificación
  Mantenimiento --> Disponible: alta autorizada
  Mantenimiento --> Baja: baja aprobada
  Baja --> [*]
```
Asignación no equivale a uso efectivo: registrar períodos de uso/no uso, custodio, ubicación, condición y eventos; desasignar al devolver o trasladar. Identificación por QR/código de barras [P]. Herramienta individual no puede estar asignada simultáneamente a dos ubicaciones; validar préstamos de consumibles por cantidad. Excepciones auditadas, sin borrar historia.

## Asistencia y lector de huellas (opcional, no confirmado)
```mermaid
flowchart TD
  A[Ingreso o egreso de obra] --> B{Método autorizado}
  B -->|Alternativa no biométrica| C[Tarjeta, PIN o registro supervisado]
  B -->|Biometría validada| D[Lector local y comparación local]
  C & D --> E[Evento mínimo: ID, fecha, tipo, sede]
  E --> F[Cola local cifrada si no hay red]
  F --> G[Sincronización y deduplicación]
  G --> H[Revisión de incidencias por RRHH autorizado]
  H --> I[Asistencia y horas aprobadas]
  I --> K["Cruzar con categoría por oficio y plazo (semana, quincena, mes)"]
  K --> L[Descontar cuenta corriente de Neo Market y Corralón]
  L --> M[Pagar neto restante y dejar cuentas en 0]
  L --> J[Costos de mano de obra autorizados]
```
Antes de comprar: revisar base legal y proporcionalidad, información a trabajadores, alternativa no biométrica, retención y eliminación, derechos, acceso, contrato del proveedor y seguridad con asesor laboral/privacidad. No almacenar huellas crudas ni plantillas en plataforma central; priorizar verificación en dispositivo, solo evento mínimo. No confundir asistencia con tiempo productivo ni desempeño. No usar como único mecanismo de acceso de emergencia. Ver [AAIP](https://www.argentina.gob.ar/node/130907) y [datos personales](https://www.argentina.gob.ar/node/159936).

## Métricas y alertas propuestas
- Margen estimado = ingreso previsto - costo final estimado; margen real = ingreso reconocido - costo real reconocido, con criterio contable acordado. % margen = margen / ingreso si ingreso > 0.
- Costo final estimado = costo incurrido + costo estimado restante; separar costos comprometidos para evitar doble conteo.
- Desvío de plazo = fin estimado actualizado menos fin de línea base; avance físico ponderado por cantidades/hitos aprobados.
- Presupuesto original vs vigente vs comprometido vs ejecutado; certificados/cobros según corresponda; no confundir flujo de caja con rentabilidad.
- Herramientas asignadas, efectivamente utilizadas, pendientes de retorno y tiempo ocioso; información por obra, no rankings individuales automáticos.
- Alertas por bloqueos, faltantes, retrasos, diferencias y ausencia de reporte; reglas, umbrales y destinatarios pendientes.
