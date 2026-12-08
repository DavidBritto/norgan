# Plataforma integral de gestión empresarial

**Estado:** predescubrimiento · **Versión:** 0.1 · **Visibilidad recomendada:** privada.

Este repositorio documenta un proyecto de consultoría e ingeniería para Neo Market, corralón, hormigonera y obras. No contiene software productivo ni datos reales. No se presume que las unidades sean sociedades o CUIT diferentes. No representa un presupuesto, contratación ni alcance aprobado.

## Convenciones
- **[I] Identificado:** necesidad o situación mencionada por el interlocutor, no verificada en campo.
- **[P] Propuesta:** funcionalidad o decisión técnica candidata; incluye ideas nuevas solicitadas para obras.
- **[V] Validar:** dato o decisión desconocida. No se infiere su respuesta.

## Documentación
| Archivo | Contenido |
|---|---|
| [01 alcance](docs/01-alcance.md) | Inventario de necesidades, fronteras y permisos |
| [02 flujos operativos](docs/02-flujos.md) | Mermaid por entidad, transferencias, facturación y gerencia |
| [03 obras](docs/03-obras.md) | Presupuestos, fases, avance horario, herramientas, asistencia opcional |
| [04 arquitectura](docs/04-arquitectura.md) | Diseño modular, datos, integración, nube/híbrido |
| [05 capacidad y costos](docs/05-capacidad.md) | Escenarios reproducibles, carga, costos y selección de infraestructura |
| [06 seguridad y autonomía](docs/06-operacion.md) | Seguridad, respaldo, recuperación, soporte y entrega |
| [07 relevamiento](docs/07-descubrimiento.md) | Plan de 4–8 semanas, cuestionarios y evidencia |
| [08 roadmap y contratación](docs/08-roadmap.md) | Sprints, aceptación, entregas y pagos |
| [09 consultas AWS MCP](docs/09-aws-mcp.md) | Preguntas para agente AWS, fuentes y criterios |
| [Backlog inicial](backlog/backlog.md) | Épicas, prioridades candidatas y dependencias |
| [ADR](docs/10-adr.md) | Decisiones pendientes y registro |

## Mapa global de referencia
```mermaid
flowchart TD
  subgraph OP[Operación independiente por unidad]
    M[Neo Market]
    C[Corralón]
    H[Hormigonera]
    O[Obras y construcción]
  end
  CA[Cajero o administrativo autorizado] --> M & C & H
  CO[Administrativo y responsable de obra] --> O
  M & C & H & O --> X[Adaptadores de datos o módulos propios]
  X --> V[Validación y conciliación por unidad]
  V --> R[Modelo consolidado de lectura]
  R --> G[Gerencia: reportes y alertas]
  G --> D[Decisiones y autorizaciones según rol]
  D -.-> OP
  A[Identidad, auditoría y seguridad] -.-> X & R
  B[Respaldo, monitoreo y recuperación] -.-> X & R
```

Los flujos son diseños candidatos. Los sistemas actuales son fuente de verdad hasta que se acuerde y pruebe una migración. No se habilitan operaciones cruzadas ni facturación automática sin validación.

## Cómo publicar
Crear un repositorio privado vacío llamado `gestion-empresarial-core` en GitHub, sin README generado. Desde esta carpeta:

```bash
git init -b main
git add .
git commit -m "docs: alcance inicial y arquitectura candidata"
git remote add origin https://github.com/TU_USUARIO/gestion-empresarial-core.git
git push -u origin main
```

O, con GitHub CLI instalada y autenticada: `gh repo create gestion-empresarial-core --private --source=. --remote=origin --push` después del commit inicial, en lugar de los dos comandos de remote y push. No usar un repositorio público: contiene diseño comercial preliminar. Los diagramas Mermaid están embebidos en Markdown para renderizado nativo de GitHub. No incorporar credenciales, datos de empleados, clientes ni presupuestos reales.
