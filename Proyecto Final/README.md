# Proyecto Final · Nexo, sistema agéntico empresarial

Entrega final de **AI Automation Avanzado** (Coderhouse, cohorte 2026), aprobada con **95%**. Ensambla las pre-entregas M1 a M10 en un sistema asincrónico, idempotente y supervisado, y lo defiende ante un comité ejecutivo. Esta es la **versión 2**, con la devolución aplicada.

## Qué hay en esta carpeta

| Archivo | Qué es |
|---|---|
| `Pellizzari_Ain_ProyectoFinal_AI_Experto.pdf` | DMSA v2: resumen ejecutivo, lámina de decisión, arquitectura, auditoría con JSON reales del supervisor, métricas del piloto, ROI y anexos (contratos, archivos y evidencias) |
| `Lamina_de_decision_Nexo.pdf` | Una página para la defensa oral: problema, solución, riesgo controlado, costo, beneficio y criterio de éxito |
| `workflows/pf_manager.json` | Orquestador: webhook con acuse 202, `traceId`, control de duplicados por `requestId`, memoria, router y despacho por Slack |
| `workflows/pf_worker_ventas.json` | Agente comercial con RAG, supervisor, reintentos, regla de decisión sensible, aprobación humana y registro del lead después de la validación |
| `workflows/supervisor_juez.json` | AI-as-a-Judge: Gemini 3.5 Flash con respaldo Claude Haiku 5.5, JSON Schema y validación por código |
| `workflows/worker_soporte.json` | Tickets con prioridad, alerta de urgentes y aviso de oportunidades comerciales |
| `workflows/buscar_en_manual.json` | Búsqueda en Pinecone con relevancia mínima 0,70 |
| `workflows/pf_alertas_de_error.json` | Error Trigger → alerta en Slack `#operaciones` |
| `log_schema_v2.json` | Esquema JSON del log de auditoría |

## Cómo funciona

1. Un sistema externo llama a `POST /webhook/nexoflow-consulta` con `mensaje`, `email` y `requestId`.
2. El Manager responde enseguida `202 {estado, traceId}`. Si el `requestId` ya llegó antes, responde `200 duplicado` y no procesa de nuevo.
3. El router deriva a Ventas, a Soporte o a una persona.
4. En Ventas, el agente responde solo con el manual y cita la fuente. Después:
   - el auditor puntúa la respuesta de 1 a 5;
   - con nota baja se corrige o pasa a revisión humana en Slack;
   - las decisiones sensibles (descuentos, reembolsos, cancelaciones, contratos) siempre las aprueba una persona;
   - el lead se registra en el CRM recién después de la validación.
5. La respuesta validada sale por Slack (`#ventas`, `#soporte` u `#operaciones`) y queda registrada con su `traceId`.
6. Si cualquier workflow falla, llega una alerta a `#operaciones`.

## Cambios de la versión 2

- Escalamiento obligatorio de las decisiones comerciales sensibles, aunque el auditor ponga 5.
- Un caso real con nota baja de punta a punta: RECHAZADO 2/5 → cola humana → respuesta editada.
- Horas ahorradas netas (41,7 h por mes, ya descontada la supervisión humana) y los indicadores financieros separados uno por uno.
- Explicación de por qué Soporte no pasa por el auditor y qué controles lo reemplazan.
- Tabla de identificadores, contratos de entrada y salida, métricas para el piloto y anexo de evidencias.

## Cómo probarlo

```powershell
$body = @{ mensaje = "Hola, ¿cuánto sale el plan Inicial?"; email = "prueba@ejemplo.com"; requestId = "req-001" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "https://TU-INSTANCIA.app.n8n.cloud/webhook/nexoflow-consulta" -ContentType "application/json; charset=utf-8" -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

Usá un `requestId` nuevo en cada prueba: si se repite, el sistema lo trata como duplicado aunque cambie el texto.

Los `.json` no contienen API keys ni tokens, solo referencias a credenciales por nombre. Importá y publicá primero los sub-workflows y al final el Manager.
