# Panel de inicio de sesión con aprobación por Telegram

Este proyecto crea un panel web simple para iniciar sesión y después recibir una aprobación vía un bot de Telegram.

## Cómo usar

1. Copia `.env.example` a `.env` y configura tu `TELEGRAM_BOT_TOKEN` y `TELEGRAM_ADMIN_CHAT_IDS` (puedes indicar varios IDs separados por comas, ej. `8322918095,6701403953`). También se soporta `TELEGRAM_ADMIN_CHAT_ID` (singular) por compatibilidad con configuraciones antiguas.
2. Ejecuta `npm install`.
3. Inicia el servidor con `npm start`.
4. Visita `http://localhost:3000`.

## Flujo de inicio de sesión

- El usuario completa el formulario de usuario y clave en la web.
- El servidor envía un mensaje al chat de administrador de Telegram con botones `Yes` y `No`.
- El administrador aprueba o rechaza la solicitud desde Telegram.
- El estado se actualiza en la página web y muestra si la verificación se completó o fue denegada.

## Notas

- Este ejemplo guarda solicitudes en memoria; al reiniciar el servidor se pierden.
- Usa este proyecto como base y agrega una base de datos o controles adicionales si lo deseas.
