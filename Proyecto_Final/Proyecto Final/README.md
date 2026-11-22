# Proyecto Final · Sistema Agéntico Empresarial (Nexo)

Entrega final de **AI Automation Avanzado** (Coderhouse, cohorte 2026), dentro del proyecto integrador **NexoFlow**. Ensambla las pre-entregas M1 a M10 en un sistema asincrónico, idempotente y supervisado, y lo defiende ante un comité ejecutivo.

## Contenido

| Archivo | Qué es |
|---|---|
| `Pellizzari_Ain_ProyectoFinal_AI_Experto.pdf` | DMSA: resumen ejecutivo, arquitectura, auditoría con 3 JSON reales del supervisor y justificación financiera |
| `workflows/pf_manager.json` | Orquestador: webhook con acuse 202, traceId, control de duplicados, memoria, router y despacho por Slack |
| `workflows/pf_worker_ventas.json` | Agente comercial con RAG, supervisor, reintentos, aprobación humana y registro del lead después del veredicto |
| `workflows/supervisor_juez.json` | AI-as-a-Judge: Gemini 3.5 Flash con respaldo Claude Haiku 5.5, JSON Schema y validación por código |
| `workflows/worker_soporte.json` | Tickets con prioridad, alerta de urgentes y aviso de oportunidades comerciales |
| `workflows/buscar_en_manual.json` | Búsqueda en Pinecone con umbral de relevancia 0,70 |
| `workflows/pf_alertas_de_error.json` | Error Trigger → alerta en Slack #operaciones |
| `log_schema_v2.json` | Esquema JSON del log de auditoría |

## Qué cambió respecto del M9

- **Asincronía:** el canal externo llama a `POST /webhook/nexoflow-consulta` y recibe `202 {estado, traceId}` al instante; el procesamiento sigue en segundo plano.
- **Supervisor antes del CRM:** el agente solo valida los datos del lead; el registro en el CRM ocurre después del veredicto ACEPTADO o de la aprobación humana.
- **Idempotencia:** cada `requestId` queda en la Data table `solicitudes`; un reenvío responde `200 duplicado` y no genera tickets, leads ni mensajes nuevos.
- **Ramas de error:** workflow de alertas asignado a los 5 workflows y fila `SIN_JUEZ` cuando el supervisor no responde.
- **Despacho por canal:** `#ventas`, `#soporte` u `#operaciones` según el resultado.

## Cómo probarlo

```powershell
$body = @{ mensaje = "Hola, ¿cuánto sale el plan Inicial?"; email = "prueba@ejemplo.com"; requestId = "req-001" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "https://TU-INSTANCIA.app.n8n.cloud/webhook/nexoflow-consulta" -ContentType "application/json; charset=utf-8" -Body ([System.Text.Encoding]::UTF8.GetBytes($body))
```

Los `.json` no contienen API keys ni tokens: solo referencias a credenciales por nombre. Importá primero los sub-workflows y publicalos antes que el Manager.
