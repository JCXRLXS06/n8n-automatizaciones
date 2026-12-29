# ⚙️ Automatizaciones con n8n

Plantillas sencillas para importar en n8n.

## Monitor web
Comprueba una web cada 5 minutos y sigue la rama de aviso si no responde con un 200.

1. En n8n: **Import from File** y elige `monitor-web.json`.
2. Cambia `https://example.com` por tu web.
3. Sustituye el nodo de aviso por email o Telegram.
