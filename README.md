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

## 📌 Estado del proyecto
🚧 En construcción. El asistente básico funciona, pero se irán sumando nuevas fuentes y funcionalidades.  

## 💡 Posibles mejoras a futuro
- [ ] Incluir agenda de Google Calendar en el resumen diario.  
- [ ] Personalizar el horario de envío según el usuario.  
- [ ] Añadir recordatorios de hábitos (ejemplo: tomar agua, ejercicio).  
- [ ] Mejorar la presentación del mensaje en Telegram con emojis y formato Markdown.  
- [ ] Integrar más fuentes de información (ejemplo: precios del dólar, bolsa, tráfico). 

