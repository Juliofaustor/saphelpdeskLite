# Architecture

El MVP usa n8n como orquestador. `WF00` recibe mensajes Telegram y enruta a incidencia, evidencia o RAG. `WF02` normaliza la conversación, solicita módulo (`FI`, `MM`, `SD`, `ECP`, `ACCESS`, `CROSS`), impacto (`crítico`, `alto`, `medio`, `bajo`), clasifica con IA Light y registra en Sheets. `WF03` guarda evidencia privada sin enviarla al LLM. `WF04` consulta una KB demo en Supabase. `WF07` calcula SLA simplificado. `WF12` valida salud básica.

No existe lógica productiva SAP ni reglas SLA empresariales completas.
