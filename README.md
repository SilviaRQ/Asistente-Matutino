# ☀️ Asistente Matutino Automatizado con n8n

Este proyecto crea un asistente matutino que envía un resumen diario personalizado a través de **Telegram**, combinando varias fuentes de información.

## 🚀 Descripción

Cada mañana, el asistente envía:
- 📅 La fecha y hora actual.
- 🌤️ El clima del día en tu ciudad.
- 📌 Recordatorios personalizados.

Todo esto llega automáticamente a tu Telegram gracias a un workflow en n8n.

## ⚙️ Tecnologías utilizadas
- [n8n](https://n8n.io/) como motor de automatización.
- Bot de Telegram.
- APIs externas: clima, noticias, calendario.

## 📂 Estructura del repositorio
- `/workflows`: contiene los `.json` exportados de n8n para importar directamente.
- `/docs`: capturas de pantalla y diagramas del flujo.
- `README.md`: documentación del proyecto.

