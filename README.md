# 🦷 Telegram Dental Bot — n8n

Bot de Telegram con IA para gestión de citas en clínicas dentales. Acepta texto y mensajes de voz, gestiona citas con Google Calendar y Sheets, e incluye guardrails de entrada y salida.

---

## Arquitectura

```
Telegram (paciente)
        │
        ▼
  Telegram Trigger
        │
        ▼
  Solo Chats Privados (filtro)
        │
        ▼
  Switch: ¿texto o audio?
   │                  │
   ▼                  ▼
Preparar          Obtener Audio
 Datos            Telegram
                      │
                      ▼
                  Whisper STT
                      │
                      ▼
               Preparar Datos
                      │
  ┌───────────────────┘
  ▼
Guardrails (NSFW check)
  │               │
  ▼               ▼
Sofia          Rechazo
(GPT-4o)       mensaje
  │
  ▼
Guardrails salida (PII/secrets/URLs)
  │
  ▼
Telegram → respuesta al paciente
```

---

## Funcionalidades

- **Solo chats privados**: ignora grupos y canales
- **Voz y texto**: transcripción automática de audios OGG con Whisper (español)
- **Guardrails de entrada**: bloquea contenido NSFW (umbral 0.7) con respuesta automática de rechazo
- **Guardrails de salida**: sanitiza PII, claves secretas y URLs antes de enviar al paciente
- **Memoria conversacional**: ventana de 10 turnos por `chat_id`
- **Sofia (GPT-4o)**: recepcionista virtual de la clínica con acceso a herramientas
- **Herramientas del agente**:
  - Ver disponibilidad en Google Calendar
  - Crear, actualizar y eliminar citas en Calendar
  - Buscar y registrar pacientes en Sheets
  - Buscar, guardar y actualizar citas en Sheets
  - Escalar a humano vía Gmail

---

## Flujo de una conversación

```
Paciente: "Quiero una cita para limpieza el martes a las 10"

1. Telegram Trigger → recibe mensaje
2. Filtro: solo privado
3. Switch: es texto → Preparar Datos
4. Guardrails: ✓ NSFW OK → pasa a Sofia
5. Sofia detecta intención: AGENDAR
   → Ver Disponibilidad Calendar (martes 10:00-10:45)
   → Confirma hueco libre
   → Crear Cita Calendar → id: "abc123..."
   → Buscar Paciente (por chat_id/teléfono)
   → Guardar Cita Sheets (Event_ID_Google: "abc123...")
6. Sofia genera respuesta de confirmación
7. Guardrails salida: ✓ sin PII → pasa
8. Telegram: "¡Cita confirmada! Limpieza dental el martes..."
```

---

## Stack tecnológico

| Componente | Tecnología |
|------------|------------|
| Automatización | n8n (self-hosted) |
| Mensajería | Telegram Bot API |
| LLM agente | GPT-4o (OpenAI) |
| LLM guardrails | GPT-4.1 (OpenAI) |
| STT | Whisper (OpenAI) |
| Calendario | Google Calendar API |
| Base de datos | Google Sheets |
| Escalado | Gmail |
| Guardrails | n8n Guardrails v2 |

---

## Prerequisitos

- n8n v1.x (self-hosted)
- Bot de Telegram creado con [@BotFather](https://t.me/BotFather)
- Cuenta OpenAI (GPT-4o + GPT-4.1 + Whisper)
- Google Cloud OAuth2: Calendar + Sheets + Gmail

### Estructura Google Sheets

**Hoja `Pacientes`**

| ID | Nombre | Telefono | Email | Fecha_nacimiento | Notas | Fecha_registro |
|----|--------|----------|-------|-----------------|-------|----------------|

**Hoja `Citas`**

| ID | Event_ID_Google | Paciente_Nombre | Paciente_Telefono | Fecha_Cita | Hora_Cita | Tipo_Cita | Estado | Notas | Recordatorio_24h | Recordatorio_1h | Fecha_creacion |
|----|----------------|-----------------|-------------------|-----------|-----------|-----------|--------|-------|-----------------|----------------|----------------|

---

## Instalación

1. Clona el repositorio
2. Importa `TelegramBot.json` en n8n
3. Reconecta las credenciales:
   - **Telegram account** — token de tu bot
   - **OpenAI account** — API key (para GPT-4o, GPT-4.1 y Whisper)
   - **Google Calendar account** — OAuth2
   - **Google Sheets account** — OAuth2
   - **Gmail account** — OAuth2
4. Actualiza en el nodo `Recepcionista Virtual` (System Message):
   - Nombre de la clínica
   - Horario de atención
   - Zona horaria
   - Email de contacto para escalado
5. Actualiza los nodos de Google Calendar y Sheets con tu email y IDs
6. Activa el workflow

---

## Personalización del agente

Edita el **System Message** del nodo `Recepcionista Virtual`:

```
# IDENTIDAD Y ROL
Eres **[NOMBRE]**, la asistente virtual de recepción de la **[CLÍNICA]**.

## Horario de Atención
| Día | Horario |
...

## Zona horaria: [TU_ZONA]
```

---

## Servicios disponibles (por defecto)

| Servicio | Duración |
|----------|----------|
| Primera visita / Revisión | 30 min |
| Limpieza dental | 45 min |
| Empaste | 30 min |
| Extracción simple | 30 min |
| Extracción compleja | 60 min |
| Endodoncia | 90 min |
| Blanqueamiento | 90 min |
| Ortodoncia (consulta) | 45 min |
| Implante (consulta) | 60 min |
| Urgencia | 30 min |

---

## Gotchas

- La sesión de memoria usa el `chat_id` como clave — cada conversación privada tiene su propio contexto
- `Guardrails de salida` lee desde `$json.guardrailsInput`, no desde `$json.output`
- El webhook de Telegram se activa automáticamente al encender el workflow
- El modelo `gpt-4.1` se usa en los Guardrails de entrada; `gpt-4o` en el agente principal

---

## Screenshot

> Haz una captura de pantalla del workflow en n8n y añádela como `docs/workflow.png`

---

## Licencia

MIT
