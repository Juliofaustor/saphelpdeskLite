# Setup Guide

1. Importa todos los workflows JSON en n8n.
2. Crea credenciales Telegram, Google Sheets, Google Drive, OpenAI y Supabase.
3. Reemplaza placeholders por valores demo locales dentro de n8n, nunca en Git.
4. Crea el Google Sheet según `google-sheets-template.md`.
5. Crea carpetas Drive privadas para KB, evidencias y manifiestos.
6. Importa `data/sample_kb.csv` en `Knowledge_Base`.
7. Ejecuta `WF11` para cargar KB demo y `WF12` para validar salud.
