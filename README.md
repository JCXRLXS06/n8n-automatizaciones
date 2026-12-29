# ⚙️ Automatizaciones con n8n

Tres flujos listos para importar, con avisos por Telegram.

| Flujo | Qué hace |
|---|---|
| [Monitor de webs](workflows/01-monitor-webs.json) | Revisa varias webs cada 5 minutos y avisa solo cuando caen o se recuperan |
| [Avisos de errores](workflows/02-avisos-de-errores.json) | Te avisa cuando falla otro workflow |
| [Formulario de contacto](workflows/03-formulario-contacto.json) | Recibe un POST, valida los datos y los reenvía |

```mermaid
flowchart LR
  A[Cada 5 min] --> B[Lista de webs] --> C[Petición HTTP] --> D{¿Cambió el estado?} -->|Sí| E[Telegram]
```

## Puesta en marcha
1. En n8n: **Import from File** y elige el JSON.
2. Crea una credencial de Telegram (token de [@BotFather](https://t.me/BotFather)) y cambia `TU_CHAT_ID`.
3. Activa el workflow. Para los errores, selecciónalo en **Settings → Error workflow** de los demás.

## Probar el formulario
```bash
curl -X POST https://TU_N8N/webhook/contacto \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Ana","email":"ana@example.com","mensaje":"Hola"}'
```
