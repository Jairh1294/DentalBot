# 🦷 Clínica Dental: Asistente IA por WhatsApp

Flujo de [n8n](https://n8n.io) que convierte el WhatsApp de una clínica dental en una recepción virtual. **Sofía**, una asistente con IA, responde dudas con información oficial de la clínica, agenda y cancela citas, mantiene un CRM de pacientes, envía recordatorios automáticos y pasa la conversación a una persona cuando hace falta.

---

## ✨ Funcionalidades

- 💬 **Atención 24/7 por WhatsApp** con un tono cálido y respuestas breves, en el idioma del paciente.
- 📚 **Base de conocimiento (RAG):** responde sobre servicios, precios, seguros y cuidados usando solo documentos oficiales de la clínica. No inventa datos.
- 📅 **Gestión de citas en Google Calendar:** consulta disponibilidad, propone hasta 3 horarios, agenda, busca y cancela citas.
- 🗂️ **CRM en Google Sheets:** registra cada interacción y actualiza los datos del paciente (nombre, email, motivo, próxima cita, notas).
- 🙋 **Pase a humano:** ante emergencias, quejas, temas de facturación o si el paciente lo pide, pausa el bot y alerta a recepción por Telegram con nivel de urgencia.
- ⏰ **Recordatorios automáticos:** todos los días a las 10:00 envía un recordatorio por WhatsApp a los pacientes con cita al día siguiente.
- 🧠 **Memoria persistente por paciente** en Postgres (últimos 15 mensajes).
- 🎙️ Mensajes de audio o imagen se detectan y el agente avisa que no puede leerlos.

---

## 🏗️ Arquitectura

El archivo contiene **tres procesos independientes**:

### 1. Asistente de WhatsApp

```mermaid
flowchart LR
    A[WhatsApp Trigger] --> B[Normalizar mensaje]
    B --> C[Buscar paciente en CRM]
    C --> D[Registrar interacción en CRM]
    D --> E{¿Modo humano?}
    E -- Sí --> F[Reenviar a recepción<br/>Telegram]
    E -- No --> G[Agente Dental IA]
    G --> H[Enviar respuesta WhatsApp]
```

**Herramientas del agente:**

| Herramienta | Servicio | Función |
|-------------|----------|---------|
| `base_conocimiento` | Supabase (vectores) | Busca información oficial de la clínica |
| `consultar_agenda` | Google Calendar | Revisa horarios ocupados en un rango |
| `agendar_cita` | Google Calendar | Crea la cita tras la confirmación del paciente |
| `buscar_citas_paciente` | Google Calendar | Encuentra las citas del paciente (próximos 120 días) |
| `cancelar_cita` | Google Calendar | Elimina una cita por su ID |
| `actualizar_crm` | Google Sheets | Actualiza la ficha del paciente |
| `activar_modo_humano` | Google Sheets | Cambia `estado_bot` a `humano` |
| `notificar_recepcion` | Telegram | Alerta al equipo con motivo y urgencia |

### 2. Carga de la base de conocimiento (manual)

```mermaid
flowchart LR
    A[Disparador manual] --> B[Descargar documento de Drive]
    B --> C[Dividir en fragmentos<br/>1000 car. / 200 solapamiento]
    C --> D[Embeddings OpenAI]
    D --> E[Guardar en Supabase]
```

Ejecútalo cada vez que agregues o actualices un documento (lista de precios, FAQ, políticas, etc.).

### 3. Recordatorios diarios

```mermaid
flowchart LR
    A[Cada día 10:00] --> B[Citas de mañana]
    B --> C[Preparar recordatorios]
    C --> D[Enviar plantilla WhatsApp]
    D --> E[Registrar recordatorio en CRM]
```

Si el paciente responde confirmando, el agente lo registra como "Confirmó cita" en el CRM.

---

## 🛠️ Requisitos

| Servicio | Uso |
|----------|-----|
| **n8n** (cloud o self-hosted) | Orquestación |
| **WhatsApp Business Cloud API** (Meta) | Recepción y envío de mensajes |
| **OpenAI** | Modelo `gpt-4.1-mini` y embeddings `text-embedding-3-small` |
| **Supabase** | Base de conocimiento vectorial (pgvector) |
| **Postgres** | Memoria de conversación (puede ser el mismo Postgres de Supabase) |
| **Google Calendar** | Agenda de citas |
| **Google Sheets** | CRM de pacientes |
| **Google Drive** | Documentos de la base de conocimiento |
| **Telegram** | Alertas a recepción |

---

## 🚀 Instalación

### 1. Importa el flujo
En n8n: *Workflows → Import from File* → `bot-whatsapp-completo.json`.

### 2. Configura las credenciales
El archivo no incluye credenciales. Abre cada nodo y asigna la que corresponda: WhatsApp (API y Trigger), OpenAI, Supabase, Postgres, Google Calendar, Google Sheets, Google Drive y Telegram.

### 3. Reemplaza los marcadores

| Marcador | Qué poner |
|----------|-----------|
| `TU_ID_DE_GOOGLE_SHEET` | ID de la hoja del CRM (está en su URL) |
| `TU_ID_DE_CALENDARIO` | ID del calendario (Google Calendar → Configuración → Integrar calendario) |
| `TU_PHONE_NUMBER_ID` | Phone Number ID de Meta (WhatsApp → API Setup) |
| `TU_CHAT_ID_DE_TELEGRAM` | ID del chat o grupo de recepción |
| `TU_ID_DE_ARCHIVO_EN_DRIVE` | ID del documento a cargar en la base de conocimiento |
| `[NOMBRE DE LA CLÍNICA]`, `[CIUDAD]`, `[DIRECCIÓN COMPLETA]` | Datos reales, en el prompt del nodo *Agente Dental IA* |

También revisa en el prompt el horario y la duración de las citas.

### 4. Crea el CRM en Google Sheets

Pestaña **`Pacientes`** con estas columnas (en minúsculas, exactamente así):

| telefono | nombre | email | motivo_consulta | proxima_cita | notas | estado_bot | ultima_interaccion | ultimo_mensaje | ultimo_recordatorio |
|----------|--------|-------|-----------------|--------------|-------|------------|--------------------|----------------|---------------------|

### 5. Prepara Supabase

En el editor SQL de Supabase:

```sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

create function match_documents (
  query_embedding vector(1536),
  match_count int default null,
  filter jsonb default '{}'
) returns table (id bigint, content text, metadata jsonb, similarity float)
language plpgsql as $$
#variable_conflict use_column
begin
  return query
  select id, content, metadata,
         1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

La tabla de memoria del chat la crea n8n automáticamente en Postgres.

### 6. Crea la plantilla de WhatsApp

En Meta Business Manager, crea una plantilla llamada **`recordatorio_cita`** en idioma **Español (México)** con tres variables en el cuerpo. Ejemplo:

> Hola {{1}} 👋, te recordamos tu cita en [NOMBRE DE LA CLÍNICA] el {{2}} a las {{3}}. Responde a este mensaje para confirmar o si necesitas reprogramar.

`{{1}}` = nombre, `{{2}}` = fecha, `{{3}}` = hora. La plantilla debe estar **aprobada** antes de activar los recordatorios.

### 7. Carga la base de conocimiento
Ejecuta manualmente el proceso *Cargar documentos (manual)* con cada documento oficial de la clínica.

### 8. Configura el webhook y activa
Registra en Meta for Developers la URL del nodo *WhatsApp Trigger*, prueba con un número de prueba y activa el flujo.

---

## 🙋 Cómo funciona el pase a humano

1. El agente detecta un caso que requiere a una persona y cambia `estado_bot` a `humano` en el CRM.
2. Recepción recibe en Telegram una alerta con el nombre, teléfono, motivo, nivel de urgencia y un enlace directo a WhatsApp.
3. Mientras el paciente esté en modo humano, **sus mensajes se reenvían a Telegram** y el bot no responde.
4. Cuando el equipo termine, debe **cambiar manualmente `estado_bot` a `bot`** en la hoja para reactivar a Sofía.

Ante síntomas graves (dificultad para respirar o tragar, hinchazón que avanza rápido), el agente indica además llamar al 911 o acudir a urgencias.

---

## ⚠️ Consideraciones

- **Reprogramación:** se hace cancelando la cita actual y agendando una nueva; no hay una herramienta de edición directa.
- **Identificación de citas:** las citas se vinculan al paciente por el teléfono escrito en la descripción del evento (`Tel: ...`). Si alguien agenda manualmente en el calendario, debe respetar ese formato para que funcionen la búsqueda y los recordatorios.
- **Zona horaria:** el flujo usa `America/Mexico_City` y el offset fijo `-06:00`. Si la clínica está en otra zona, ajusta la configuración del flujo y el prompt.
- **Ventana de 24 horas:** las respuestas del bot funcionan porque el paciente escribió primero; los recordatorios usan plantilla precisamente para poder iniciar la conversación.
- **Costos:** cada mensaje consume tokens de OpenAI, y los mensajes de plantilla de WhatsApp tienen costo según las tarifas de Meta.

## 🔒 Privacidad

Este flujo procesa datos personales y de salud, que pasan por servicios de terceros (Meta, OpenAI, Google, Supabase, Telegram). Antes de usarlo en producción:
- Publica un aviso de privacidad y obtén el consentimiento de los pacientes conforme a la legislación aplicable (en México, la LFPDPPP).
- Limita el acceso a la hoja del CRM, el calendario y el grupo de Telegram.
- **Nunca subas credenciales, IDs reales ni datos de pacientes al repositorio.**

---

## 📄 Licencia

[MIT / la que elijas]
