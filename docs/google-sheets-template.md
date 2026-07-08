# Google Sheets Template

Crea un Google Sheet demo con estas pestañas y columnas.

## Tickets
`ticket_id`, `created_at`, `updated_at`, `telegram_user_id`, `telegram_username`, `module`, `impact`, `priority`, `status`, `description`, `classification`, `recommended_support_level`, `ai_summary`, `last_sla_alert`, `sla_progress_percent`, `resolution_due_at`

## Knowledge_Base
`kb_id`, `module`, `title`, `problem_keywords`, `recommended_steps`, `support_level`

## Evidence_Log
`evidence_id`, `ticket_id`, `telegram_user_id`, `file_name`, `mime_type`, `drive_file_id`, `created_at`, `send_to_llm`, `index_in_rag`

## SLA_Alerts
`alert_id`, `ticket_id`, `threshold_reached`, `sla_progress_percent`, `priority`, `module`, `alert_message`, `alert_status`, `created_at`

## Health_Check_Log
`correlation_id`, `timestamp`, `overall_status`, `components_json`, `result_summary`

## Knowledge_Load_Log
`publication_id`, `processed_at`, `source_file_name`, `source_file_id`, `manifest_file_name`, `manifest_file_id`, `status`, `sections_indexed`, `vector_store`, `error_message`
