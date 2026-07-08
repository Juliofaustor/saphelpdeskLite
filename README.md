# MVP SAP HelpDesk IA Light — Community Demo

Demo pública, segura y ligera de una mesa de ayuda SAP asistida por IA con n8n. El objetivo es mostrar una arquitectura viable para recibir solicitudes por Telegram, registrar tickets en Google Sheets, guardar evidencias en Google Drive privado y responder con una consulta RAG básica, sin conectarse a SAP real.

## Problema que resuelve

Los equipos de soporte SAP reciben incidencias por canales dispersos, con poca estructura, evidencias mezcladas y conocimiento difícil de reutilizar. Esta demo muestra cómo ordenar la captura, clasificar la prioridad y ofrecer una respuesta guiada sin exponer información sensible.

## Arquitectura

Telegram → WF00 Gateway → WF02 Orquestador → Google Sheets Tickets → WF04 RAG básico → Supabase Vector Store / OpenAI. Las evidencias van por WF03 a Google Drive privado y se registran en `Evidence_Log`; no se envían al LLM ni se indexan en RAG.

Ver más en [`docs/architecture.md`](docs/architecture.md) y el diagrama Mermaid en [`assets/architecture-diagram.mmd`](assets/architecture-diagram.mmd).

## Workflows incluidos

| Workflow | Propósito |
|---|---|
| `WF00_Telegram_Gateway_Light.json` | Entrada Telegram, menú y ruteo. |
| `WF01_RAG_Ingestion_Light.json` | Ingesta segura de documentos KB públicos/demo. |
| `WF02_Incident_Orchestrator_Light.json` | Captura guiada, clasificación IA Light y alta de ticket. |
| `WF03_Evidence_Storage_Light.json` | Almacenamiento privado de evidencia. |
| `WF04_RAG_Retrieve_Guided_Answer_Light.json` | Recuperación RAG básica y respuesta guiada. |
| `WF07_SLA_Monitor_Light.json` | Monitoreo SLA simplificado. |
| `WF11_Manual_RAG_Load_Light.json` | Carga manual de KB desde carpeta Drive. |
| `WF12_Health_Check_Light.json` | Health check básico de componentes. |

## Configuración rápida

1. Importa los JSON de `workflows/` en n8n.
2. Crea credenciales con nombres equivalentes a los placeholders de `.env.example`.
3. Crea un Google Sheet con las pestañas descritas en `docs/google-sheets-template.md`.
4. Crea carpetas de Google Drive para KB, evidencias y manifiestos.
5. Configura Supabase con una tabla/vector store de demostración.
6. Configura OpenAI para clasificación y respuestas RAG Light.
7. Actualiza los IDs de sub-workflows (`__WF01_WORKFLOW_ID__`, etc.) dentro de n8n.

## Telegram

Crea un bot con BotFather, configura la credencial en n8n y conecta el trigger de `WF00`. Usa comandos demo como `/incident` o `/rag error al contabilizar factura FI`.

## Google Sheets

Usa el placeholder `__GOOGLE_SHEET_ID__` hasta configurar tu hoja demo. Las pestañas requeridas son: `Tickets`, `Knowledge_Base`, `Evidence_Log`, `SLA_Alerts`, `Health_Check_Log` y `Knowledge_Load_Log`.

## Google Drive

Usa carpetas privadas para KB, evidencias y manifiestos. La evidencia se almacena y audita, pero no se envía al LLM ni se indexa.

## Supabase y OpenAI

Supabase se usa como vector store demo. OpenAI se usa con prompts públicos y minimalistas ubicados en `prompts/`.

## Ejecutar la demo

1. Activa `WF00` y `WF12`.
2. Envía `/incident` desde Telegram.
3. Responde módulo, impacto y descripción.
4. Adjunta un archivo como evidencia si aplica.
5. Consulta `/rag <pregunta>`.
6. Ejecuta manualmente `WF07` para simular alertas SLA.

## Limitaciones Light

No incluye conectores SAP, ServiceNow/Jira productivos, reglas SLA completas, prompts avanzados, datos reales, evidencias reales ni lógica comercial sensible.

## Roadmap comercial

* Integración SAP real vía APIs/BAPIs/OData.
* Microsoft Teams, WhatsApp, email corporativo y portales.
* ITSM: ServiceNow, Jira, Odoo, Zendesk.
* Gobierno de conocimiento y métricas ejecutivas.
* SLA avanzado, colas, asignación y escalamiento.

## CTA

¿Quieres conectar este MVP a SAP, Microsoft Teams, WhatsApp, correo corporativo, Odoo, ServiceNow, Jira o una mesa de ayuda real? Agenda un diagnóstico con Axion Consulting.
