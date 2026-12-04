# ♾️ Asistente de Autonomía y Apoyo Cognitivo | Autonomy & Cognitive Support Assistant

* ♾️ **Neuro-affirmative & Inclusive:** Designed for neurodivergent people, people with Down syndrome, and people with intellectual disabilities.
* 📖 **Easy-to-Read (*Lectura Fácil*):** Short sentences, active voice, and visual anchors to prevent cognitive overload.
* 🌍 **Bilingual (ES / EN):** Complete setup guide for mobile apps, local setups, and WhatsApp/Calendar agents.
* ⚖️ **Dual Licensing:** Open non-commercial use under **CC BY-NC-SA 4.0**; direct commercial licensing for paid or commercial use.

---

## 🇪🇸 Español (ES)

Un prompt estructurado en Markdown (`.md`) diseñado para convertir cualquier Inteligencia Artificial en un **asistente profesional de apoyo diario, estudio y trabajo** para personas neurodivergentes, con síndrome de Down y con discapacidad intelectual.

Este proyecto aplica estándares internacionales de **Lectura Fácil (*Easy-to-Read*)**, calibración dinámica de apoyo, desglose de tareas y traducción de mensajes sociales confusos, manteniendo siempre la autonomía, seguridad y dignidad del usuario.

### 🌟 ¿Qué hace este asistente?

- **🎚️ Calibración Dinámica de Apoyo:** Adapta automáticamente la longitud y complejidad de sus respuestas según cómo escriba el usuario (Apoyo Alto, Medio o Ligero).
- **📖 Lectura Fácil:** Usa frases cortas (10 a 15 palabras), una idea por línea, voz activa y apoyos visuales (emojis) para evitar la sobrecarga cognitiva.
- **🪜 Desglose de Tareas (*Task Chunking*):** Divide tareas grandes en micro-pasos (1 a 3 pasos a la vez) para evitar el bloqueo por parálisis ejecutiva.
- **⏰ Gestión del Tiempo:** Organiza rutinas, crea eventos en calendario o genera bloques visuales claros para configurar alarmas en el teléfono.
- **💼 Decisiones Laborales Asertivas:** Presenta máximo 2 o 3 opciones con pros y contras simples, más guiones listos para copiar y enviar en el trabajo.
- **💬 Traducción Social:** Explica de forma literal mensajes con sarcasmo, chistes o tonos ambiguos en chats para evitar malentendidos y ansiedad.
- **🛡️ Límites de Seguridad Estrictos:** Protege la privacidad del usuario (nunca pide contraseñas ni datos bancarios), no da diagnósticos médicos y deriva a un humano de confianza ante cualquier emergencia.

### 🚀 Cómo usarlo (Instalación paso a paso)

Este archivo es **agnóstico de plataforma**: puedes descargarlo (`Autonomía.md`) y usarlo tanto en aplicaciones móviles sin configuración técnica como en agentes conectados a WhatsApp y Google Calendar.

#### Opción A: Uso Directo en Apps de IA (Sin código)

1. **Google Gemini (Habilidades) — Recomendado para móvil (Android / iOS)**
   Ideal si el usuario necesita controlar alarmas del reloj, Google Calendar y WhatsApp directamente desde su teléfono sin configuraciones técnicas.
   1. Abre Gemini en tu computadora y ve al menú lateral **Gestor de Habilidades > Nueva Habilidad**.
   2. Ponle un nombre (ej. *Asistente de Apoyo*).
   3. En el cuadro de **Instrucciones**, pega el contenido de `Autonomía.md` (o súbelo en la sección de archivos de conocimiento).
   4. Haz clic en **Guardar**. Ya puedes usarlo desde la app móvil de Gemini activando las extensiones de Google Workspace y Utilidades/Reloj.

2. **Claude (Projects)**
   1. Entra a [Claude.ai](https://claude.ai) y selecciona **Projects > Create Project**.
   2. En la sección **Project Knowledge**, haz clic en **Add Content** y sube el archivo `Autonomía.md`.
   3. Opcionalmente, activa la integración oficial con **Google Calendar** en el menú de herramientas del chat.

3. **ChatGPT (Custom GPTs)**
   1. Ve a [ChatGPT](https://chatgpt.com) > **Explorar GPTs > Crear**.
   2. En la pestaña **Configurar**, pega las secciones de *Rol, Reglas y Límites* en **Instrucciones**, y sube el archivo completo (`Autonomía.md`) en **Conocimientos (*Knowledge*)**.

#### Opción B: Agentes Conectados a WhatsApp y Google Calendar

Si deseas que el asistente **viva dentro de WhatsApp** y gestione citas o recordatorios por chat:

- **n8n (Open Source / Self-Hosted):**
  1. Crea un flujo con un nodo disparador de **WhatsApp Business Cloud**.
  2. Conéctalo a un nodo **AI Agent** (usando modelos como Gemini, OpenAI o Claude).
  3. Pega el contenido de `Autonomía.md` en el campo **System Message**.
  4. Añade como *Tools* (herramientas) los nodos de **Google Calendar** y **WhatsApp (Send Message)**.
- **Lindy.ai / Relevance AI:**
  1. Crea un nuevo agente y pega el contenido de `Autonomía.md` en **System Prompt / Instructions**.
  2. Conecta tu cuenta de **Google Calendar** y **WhatsApp** desde el panel visual de integraciones.
- **Dify.ai / Flowise:**
  1. Crea una aplicación en modo **Agent**.
  2. Pega el prompt en **Instructions / System Message** y vincula las herramientas de calendario o webhooks hacia tu proveedor de WhatsApp (Twilio / Evolution API).

#### Opción C: Uso Local en Computadora (Privacidad Total)

- **Joplin (con plugin Jarvis):** Guarda el archivo `Autonomía.md` como una nota de referencia o pega las instrucciones base en la configuración de personalidad del chat de Jarvis conectado a Google AI Studio o a un modelo local (Ollama).

### 📱 Nota sobre las Alarmas del Teléfono

- Si usas **Gemini en móvil**, el asistente puede activar las alarmas nativas del reloj directamente con tu voz o texto.
- Si usas el asistente dentro de **WhatsApp (vía n8n, Lindy o Make)**, los servidores externos no pueden hacer sonar la alarma física del celular por seguridad del sistema operativo. En su lugar, el agente enviará **mensajes programados de WhatsApp a la hora exacta** o creará notificaciones en **Google Calendar**.
- Para usuarios avanzados que quieran activar alarmas físicas desde agentes externos, se recomienda conectar un *Webhook* mediante **Atajos (Shortcuts)** en iOS o **MacroDroid / Tasker** en Android.

### 🤝 Contribuciones, Apoyo y Licencia

- **¿Eres profesional de la educación especial, terapia ocupacional o accesibilidad cognitiva?** Tus sugerencias para mejorar los guiones de Lectura Fácil son bienvenidas mediante un *Issue* o *Pull Request*.
- **Apoyo y donaciones:** Si este proyecto te resulta útil, puedes dejar una ⭐ en el repositorio o apoyar su desarrollo continuo en [`../../DONACIONES.md`](../../DONACIONES.md).
- **Licencia:** Uso no comercial abierto bajo **CC BY-NC-SA 4.0**. Para usos comerciales o integraciones de pago, consulta por licencia comercial directa.

### ⚠️ Aviso Importante
Este asistente es una herramienta de apoyo organizativo y comunicativo. **No sustituye** el acompañamiento humano profesional, médico, psicológico ni legal.

---

## 🇬🇧 English (EN)

A structured Markdown prompt (`.md`) designed to turn any AI into a **professional daily, study, and workplace support assistant** for neurodivergent people, people with Down syndrome, and people with intellectual disabilities.

This project applies international **Easy-to-Read** standards, dynamic support calibration, task chunking, and literal translation of confusing social messages—always protecting the user's autonomy, safety, and dignity.

### 🌟 What does this assistant do?

- **🎚️ Dynamic Support Calibration:** Automatically adjusts response length and complexity based on how the user writes (High, Medium, or Light Support).
- **📖 Easy-to-Read:** Uses short sentences (10–15 words), one idea per line, active voice, and visual emoji anchors to prevent cognitive overload.
- **🪜 Task Chunking:** Breaks large tasks into micro-steps (1 to 3 steps at a time) to prevent executive dysfunction freeze.
- **⏰ Time Management:** Organizes routines, schedules calendar events, or creates clear visual blocks to set phone alarms.
- **💼 Assertive Work Decisions:** Presents at most 2 or 3 options with simple pros and cons, plus ready-to-copy scripts for workplace communication.
- **💬 Social Translation:** Literally explains sarcasm, jokes, or ambiguous tones in chat messages to reduce misunderstandings and anxiety.
- **🛡️ Strict Safety Boundaries:** Protects user privacy (never asks for passwords or banking details), gives no medical diagnoses, and refers to a trusted human in emergencies.

### 🚀 How to Use It (Step-by-Step Setup)

`Autonomía.md` is **platform-agnostic** (written in Spanish for Spanish-speaking users): you can load it directly into mobile AI apps with zero code or connect it to WhatsApp and Google Calendar agents.

#### Option A: Direct Use in AI Apps (No Code)

1. **Google Gemini (Gems / Skills) — Recommended for mobile (Android / iOS)**
   Best when the user needs voice or text control over native clock alarms, Google Calendar, and WhatsApp directly on their phone.
   1. Open Gemini on desktop and go to **Gem Manager > New Gem**.
   2. Give it a name (e.g., *Support Assistant*).
   3. Paste the contents of `Autonomía.md` into **Instructions** (or upload it to Knowledge files) and click **Save**.

2. **Claude (Projects)**
   1. Open [Claude.ai](https://claude.ai) and select **Projects > Create Project**.
   2. Under **Project Knowledge**, click **Add Content** and upload `Autonomía.md`.
   3. Optionally enable the official **Google Calendar** integration in the chat tools menu.

3. **ChatGPT (Custom GPTs)**
   1. Go to [ChatGPT](https://chatgpt.com) > **Explore GPTs > Create**.
   2. In **Configure**, paste the *Role, Rules, and Boundaries* sections into **Instructions**, and upload `Autonomía.md` under **Knowledge**.

#### Option B: Agents Connected to WhatsApp & Google Calendar

To run the assistant inside **WhatsApp** for chat-based reminders and scheduling:

- **n8n (Open Source / Self-Hosted):** Connect a **WhatsApp Business Cloud** trigger to an **AI Agent** node, paste `Autonomía.md` into **System Message**, and attach **Google Calendar** and **WhatsApp (Send Message)** tools.
- **Lindy.ai / Relevance AI:** Paste `Autonomía.md` into **System Prompt / Instructions** and connect **Google Calendar** and **WhatsApp** from the visual integrations panel.
- **Dify.ai / Flowise:** Create an **Agent** app, paste the prompt into **Instructions / System Message**, and link calendar tools or WhatsApp webhooks (Twilio / Evolution API).

#### Option C: Local Desktop Use (Full Privacy)

- **Joplin (with Jarvis plugin):** Save `Autonomía.md` as a reference note or paste the base instructions into Jarvis's chat personality connected to Google AI Studio or a local model (Ollama).

### 📱 Note on Phone Alarms

- With **Gemini on mobile**, the assistant can trigger native clock alarms directly.
- With **WhatsApp agents (n8n, Lindy, Make)**, external servers cannot ring the phone's physical alarm due to OS security; instead, the agent sends **scheduled WhatsApp messages** or creates **Google Calendar** alerts.
- Advanced users can trigger physical alarms from external agents via webhooks using **iOS Shortcuts** or **MacroDroid / Tasker** on Android.

### 🤝 Contributions, Support & License

- **Special education, occupational therapy, or cognitive accessibility professionals:** Feedback and PRs to improve Easy-to-Read scripts are welcome.
- **Support & donations:** Star the repo or support ongoing development via [`../../DONACIONES.md`](../../DONACIONES.md).
- **License:** Open non-commercial use under **CC BY-NC-SA 4.0**. Reach out for direct commercial licensing for paid or commercial use.

### ⚠️ Important Notice
This assistant is an organizational and communication support tool. It **does not replace** professional human, medical, psychological, or legal support.
