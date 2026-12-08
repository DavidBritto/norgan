# 08 — Roadmap, entrega continua y contratación

Separar el ciclo de obras de los sprints de desarrollo. Sprints de software candidatos de dos semanas con demo, retrospectiva y backlog priorizado; releases productivos solo tras aceptación y preparación operativa. No prometer duración total: estimar al cerrar Sprint 0 y actualizar con evidencia.

```mermaid
flowchart TD
  A[Sprint 0: relevamiento 4 a 8 semanas] --> B[Gate: alcance y criterios aprobados]
  B --> C[Sprint de base: identidad, dominios y CI]
  C --> D[Piloto elegido por impacto y viabilidad]
  D --> E[Demo y pruebas con operador]
  E --> F{Aceptado?}
  F -->|No| G[Corregir y volver a demostrar] --> E
  F -->|Sí| H[Entrega, acta y pago pactado]
  H --> I[Módulos siguientes e integraciones]
  I --> J[Panel consolidado y conciliación]
  J --> K[Pruebas de carga, seguridad y recuperación]
  K --> L[Capacitación, transferencia y salida]
  L --> M[Soporte preventivo y ampliaciones contratadas]
```

| Hito comercial candidato | Entrega verificable | Condición para pago |
|---|---|---|
| H0 inicio | Orden de trabajo, acceso y plan de descubrimiento | Anticipo o pago de inicio acordado antes de trabajar |
| H1 relevamiento | Diagnóstico, TO-BE, prioridades, TCO y riesgos | Acta de aceptación del relevamiento remunerado |
| H2 plataforma base | Identidad, permisos, auditoría, despliegue de prueba | Demostración y pruebas de aislamiento |
| H3 piloto | Flujo de extremo a extremo de unidad elegida | UAT, conciliación y aceptación de casos de excepción |
| H4 módulos sucesivos | Uno o varios incrementos por unidad | Pago por cada alcance pactado y aceptado |
| H5 gerencia | Reportes consolidados y métricas validadas | Totales conciliados y roles aprobados |
| H6 transición | Seguridad, restauración, manuales, titularidad y capacitación | Prueba de autonomía y acta de entrega |

No se fijan importes, porcentajes ni fechas absolutas. Pactar calendario, moneda, impuestos, plazo de revisión y pago, gastos cloud/hardware directos al cliente, garantía, licencias, entregables, responsabilidades, criterios de aceptación, cambios y resolución de controversias. No condicionar todo el pago a una entrega final de varios meses. Evitar trabajo indefinido por solicitudes verbales; cambios pasan a backlog y estimación aprobada. Los servicios de investigación tienen valor aunque se decida no construir.

## Definition of Ready / Done
Ready: problema y usuario claros; alcance, datos y permisos disponibles; dependencias/riesgos y aceptación acordados. Done: código revisado, pruebas funcionales y de seguridad, documentación, migraciones/rollback, métricas y logs, demo con datos no sensibles, aprobación de responsable y despliegue según etapa. Un sprint puede no ser release. Registrar defectos, bloquear los críticos y acordar correcciones; no confundir demo con producción lista.

## Prioridad piloto [V]
Candidato: transferencia de herramientas o despacho del corralón, si se confirma la fricción y los responsables están disponibles. Alternativa: integración de solo lectura del Market para resultados rápidos. Selección por impacto medible, acceso a datos, complejidad, riesgo, capacidad de validar y reutilización; no imponer el piloto antes del relevamiento. Empezar a mostrar reporte gerencial parcial desde primer flujo con datos conciliados; no esperar a completar todo.
