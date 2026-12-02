# Nexo · Sistema de agentes de IA supervisado para pymes (n8n)

**Nexo** es un equipo digital de atención comercial y soporte para **NexoFlow**, una agencia ficticia de automatización con IA para pymes. Recibe consultas por webhook, chat, correo o Telegram (voz o texto) y confirma la recepción en menos de un segundo. Responde solo con el manual oficial, citando la fuente, y califica a los interesados. Antes de que una respuesta llegue al cliente o de que un lead entre al CRM, la evalúa un **auditor de IA independiente**. Las decisiones comerciales sensibles siempre las aprueba una persona.

Lo construí módulo a módulo durante el curso **AI Automation Avanzado** (Coderhouse, cohorte 2026). El proyecto final se aprobó con **95%**.

📄 **Documento principal:** [DMSA v2 del proyecto final](Proyecto%20Final/Pellizzari_Ain_ProyectoFinal_AI_Experto.pdf) · [Lámina de decisión (1 página)](Proyecto%20Final/Lamina_de_decision_Nexo.pdf)

---

## Resultados

| | Antes (manual) | Con Nexo |
|---|---|---|
| Primera respuesta | 2 a 4 horas | Acuse en menos de 1 s, respuesta completa en unos 13 s |
| Trabajo por mes (173 consultas) | 44,6 h | **41,7 h netas liberadas** (ya descontadas 2,9 h de supervisión) |
| Costo mensual | USD 312,08 de trabajo manual | **USD 51,95** en total (IA USD 3,63 · n8n USD 28 · supervisión USD 20,32) |
| Calidad | Sin control | 100% de las respuestas generadas auditadas · 88% de concordancia del auditor con la revisión humana · 6 de 6 en la prueba de equidad |
| Duplicados | Frecuentes | 0: idempotencia por `requestId` y CRM por email |

ROI operativo mensual: **501%** (beneficio neto ÷ costo total). Detalle y supuestos en la sección 4 de la DMSA.

---

## Arquitectura

```
Canal externo ──POST──▶ [PF - Manager]
                          ├─ traceId + ¿requestId ya recibido? ──▶ 200 duplicado
                          ├─ 202 recibido (al instante) y sigue en segundo plano
                          ├─ Memoria de largo plazo (Airtable)
                          └─ Router de intención
                               ├─ Worker Ventas ── agente + RAG (Pinecone, cita fuentes / "No sé")
                               │      └─ Supervisor Juez (Gemini + respaldo Haiku, rúbrica 1-5)
                               │           ├─ ACEPTADO ──▶ ¿decisión sensible? ── sí ──▶ persona en Slack
                               │           ├─ CORREGIR ──▶ reintenta con la crítica (máx. 3 intentos)
                               │           └─ RECHAZADO / sin Juez ──▶ persona en Slack (Aprobar / Editar)
                               │      └─ CRM de leads (solo después de la validación)
                               ├─ Worker Soporte ── ticket + prioridad (plantilla fija, urgentes a una persona)
                               └─ Escalamiento humano
                          └─ Despacho por Slack (#ventas · #soporte · #operaciones) + log con traceId
PF - Alertas de Error ──▶ #operaciones ante cualquier falla
```

## Qué demuestra este proyecto

- **Orquestación multi-agente** Manager-Worker con contratos de entrada y salida.
- **RAG con citas verificables** y "No sé" cuando el dato no está, con umbral calibrado.
- **AI-as-a-Judge** con JSON Schema, validación por código, modelo de respaldo y human-in-the-loop.
- **Diseño de grado producción:** asincronía (202), idempotencia, ramas de error, alertas y trazabilidad de punta a punta.
- **Gobernanza y FinOps:** separación de entornos, límites de gasto, log JSON validado contra un esquema, prueba de equidad y ROI con supuestos visibles.
- **Comunicación ejecutiva:** documentación para un comité, con una lámina de decisión y métricas para el piloto.

---

## Historial de checkpoints

| Módulo | Carpeta | Qué se agregó |
|---|---|---|
| M1 · Agente base | [`Modulo 1/`](Modulo%201/) | Chat Trigger, AI Agent (máx. 7 iteraciones), System Prompt modular, Google Sheets con upsert por email, memoria y log de observabilidad en Slack. |
| M2 · Multi-agente | [`Modulo 2/`](Modulo%202/) | Patrón Manager-Worker: un Router de intención deriva a Ventas y Soporte con un contrato de datos fijo, y escala a un humano ante errores o pedidos fuera de alcance. |
| M3 · Memoria | [`Modulo 3/`](Modulo%203/) | Memoria persistente en Airtable: nombre, estado del caso y resumen consolidado cada 5 mensajes, entre delimitadores contra prompt injection. |
| M4 · Integraciones | [`Modulo 4/`](Modulo%204/) | Canal de correo: Gmail → filtro anti auto-reply → agente → validación → HubSpot (Look up antes de crear) → borrador para revisión humana → aviso en Slack. |
| M5 · RAG | [`Modulo 5/`](Modulo%205/) | Manual parseado con LlamaParse e indexado en Pinecone con embeddings de Gemini. Top-K 4 y Minimum Score 0,70 calibrado; cita obligatoria. Validación ciega: 5/5. |
| M6 · Voz | [`Modulo 6/`](Modulo%206/) | Telegram multimodal: Whisper (Groq) → control de calidad del audio → agente con RAG → respuesta hablada con ElevenLabs. El audio no se almacena. 7/7 pruebas. |
| M7 · Diseño vertical | [`Modulo 7/`](Modulo%207/) | Informe de consultoría: Sales Ops y Customer Success, red de 6 agentes con contratos JSON, mapa de permisos, KPIs y semáforo de riesgo con HITL. |
| M8 · QA | [`Modulo 8/`](Modulo%208/) | Supervisor AI-as-a-Judge con 3 rutas. Prueba A/B Sonnet 5.5 vs Haiku 5.5 (100% vs 80% de precisión). |
| M9 · Gobernanza | [`Modulo 9/`](Modulo%209/) | `traceId` en todos los workflows, log JSON enmascarado y validado, entornos separados con límite de gasto, KPIs, TCO, riesgos, equidad y revisión mensual. |
| M10 · Propuesta comercial | [`Modulo 10/`](Modulo%2010/) | Brochure en lenguaje de negocio: business case, roadmap de autonomía en 4 fases, pricing híbrido con success fee, liquidación y plan a 30 días. |
| **Proyecto Final** | [`Proyecto Final/`](Proyecto%20Final/) | **Ensamble asincrónico e idempotente:** webhook con acuse 202, control de duplicados, supervisor obligatorio antes del CRM, escalamiento de decisiones sensibles, despacho a Slack, alertas y SIN_JUEZ. DMSA v2 para el comité. **Aprobado con 95%.** |

---

## Guardrails

| Riesgo | Control |
|---|---|
| Datos inventados | RAG con umbral calibrado, cita obligatoria, "No sé" literal y un Juez que verifica contra los fragmentos de ese turno |
| Compromisos comerciales indebidos | Descuentos, reembolsos, cancelaciones y contratos siempre pasan por una persona |
| Prompt injection | Delimitadores en memoria y mensajes, regla de seguridad en el Juez y router que escala lo sospechoso |
| Duplicados | `requestId` en una tabla de solicitudes, upsert por email en el CRM y Look up antes de crear en HubSpot |
| Bucles y costo descontrolado | Máximo de iteraciones y de reintentos, límite de gasto por entorno con aviso al 80% |
| Caídas de APIs externas | Modelo de respaldo, timeout, fila SIN_JUEZ y workflow de alertas en Slack |
| Acciones irreversibles | Mínimo privilegio: ningún workflow borra registros; los correos quedan como borrador |
| Datos personales | Emails enmascarados en los logs, la voz no se guarda y las keys solo viven en las credenciales de n8n |

## Stack

n8n Cloud · Claude Sonnet 5.5 y Haiku 5.5 (Anthropic) · Gemini 3.5 Flash y embeddings · Pinecone · LlamaParse · Airtable · Google Sheets · Gmail · HubSpot · Slack · Telegram · Whisper (Groq) · ElevenLabs.

Todo corre en planes gratuitos o de prueba, salvo Anthropic, que tiene límite de gasto por entorno.

## Cómo usar este repositorio

1. Entrá a la carpeta que te interese y leé su README. Si querés ver el sistema completo, empezá por `Proyecto Final/`.
2. En n8n, andá a **Create workflow → ··· → Import from File** con cada `.json`.
3. Creá tus propias credenciales: los `.json` no contienen API keys ni tokens, solo referencias por nombre.
4. Publicá primero los sub-workflows (Workers, búsqueda en el manual, Juez y alertas) y al final el Manager.

---

**Autora:** Ain Pellizzari · AI Automation Avanzado (Coderhouse, cohorte 2026)
