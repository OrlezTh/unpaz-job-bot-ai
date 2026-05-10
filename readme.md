# 🤖 LinkedIn Job Scraper & AI Filter

Bot de automatización que extrae ofertas laborales de LinkedIn, las evalúa con IA y manda las mejores directo a Telegram — sin abrir el navegador.

---

## ¿Qué hace?

Muchas ofertas de trabajo en LinkedIn no valen la pena. Este bot las filtra automáticamente:

1. **Scraping automático** de ofertas desde LinkedIn usando PhantomBuster
2. **Evaluación con GPT-4o-mini** — puntúa del 1 al 10 qué tan bien encaja cada oferta con el perfil buscado
3. **Notificación instantánea por Telegram** con el puntaje, empresa, puesto y link directo

El resultado: solo ves las ofertas que ya pasaron un filtro inteligente.

---

## Flujo del bot


PhantomBuster          Make.com                    Telegram
(LinkedIn scraper) ──► Parse JSON ──► Por cada oferta ──► GPT-4o-mini ──► Mensaje con score


| Paso | Herramienta | Qué hace |
|------|-------------|----------|
| 1 | PhantomBuster | Extrae ofertas nuevas de LinkedIn |
| 2 | Make.com (JSON parser) | Convierte el output a datos utilizables |
| 3 | Make.com (Iterator) | Procesa cada oferta individualmente |
| 4 | OpenAI GPT-4o-mini | Evalúa la oferta del 1 al 10 según el perfil |
| 5 | Telegram Bot | Manda notificación con score y link |

---

## Ejemplo de notificación


🚀 Oportunidad Detectada

🔹 Puesto: Backend Developer – Python
🔹 Empresa: Acme Tech
🔹 Score IA: 8/10 — Perfil muy alineado. Requiere Python y automatizaciones,
   experiencia con APIs REST. Sería una buena postulación.

🔗 Ver oferta → linkedin.com/jobs/...




## Tecnologías usadas

- **Make.com** — orquestación del flujo completo (no-code / low-code)
- **PhantomBuster** — scraping de LinkedIn sin bloqueos
- **OpenAI API** — GPT-4o-mini para evaluar y puntuar cada oferta
- **Telegram Bot API** — notificaciones en tiempo real

---

## Cómo replicarlo

### Requisitos previos

- Cuenta en [Make.com](https://make.com) (plan gratuito alcanza para empezar)
- Cuenta en [PhantomBuster](https://phantombuster.com) con el Phantom "LinkedIn Job Scraper" configurado
- API Key de [OpenAI](https://platform.openai.com)
- Bot de Telegram creado con [@BotFather](https://t.me/BotFather)

### Pasos

**1. Configurar PhantomBuster**
- Crear un Phantom de tipo "LinkedIn Job Search Scraper"
- Configurar las búsquedas que te interesan (palabras clave, ubicación, etc.)
- Anotar el `Phantom ID` — lo vas a necesitar en Make

**2. Crear el bot de Telegram**
- Hablar con @BotFather en Telegram → `/newbot`
- Guardar el token que te da
- Obtener tu `chat_id` hablándole al bot y consultando `https://api.telegram.org/bot<TOKEN>/getUpdates`

**3. Importar el escenario en Make.com**
- En Make.com → Scenarios → `Import Blueprint`
- Subir el archivo `make_blueprint.json` de este repo
- Reemplazar los dos valores marcados:
  - `REPLACE_WITH_PHANTOM_ID` → tu Phantom ID de PhantomBuster
  - `REPLACE_WITH_CHAT_ID` → tu chat ID de Telegram

**4. Conectar las integraciones**
- En cada módulo, conectar tu cuenta de PhantomBuster, OpenAI y Telegram Bot

**5. Personalizar el prompt de IA** (opcional)

En el módulo de OpenAI, el system prompt define el perfil que busca el candidato. Modificarlo según tus tecnologías y experiencia:


Eres un reclutador experto en IT. Evalúa si la oferta
se ajusta a un desarrollador con experiencia en [tus tecnologías].
Puntúa del 1 al 10 y explicá brevemente por qué.


**6. Activar y programar**
- Activar el escenario en Make.com
- Programarlo para que corra cada X horas (ej: cada 6 horas)

---

## Estructura del repo


unpaz-job-bot-ai/
├── make_blueprint.json    ← importar en Make.com
└── README.md


---

## Por qué lo construí

Buscar trabajo manualmente en LinkedIn es lento y repetitivo. La mayoría de las ofertas que aparecen no son relevantes. Este bot automatiza el filtrado y me avisa solo cuando aparece algo que vale la pena revisar.

---

## Posibles mejoras

- [ ] Filtrar por score mínimo antes de notificar (ej: solo si score ≥ 7)
- [ ] Guardar ofertas en Google Sheets para historial
- [ ] Agregar segundo bot para ofertas en otros portales (GetOnBoard, Bumeran)
- [ ] Notificar también por WhatsApp via Twilio

---

## Autor

**OrlezTh** — [github.com/OrlezTh](https://github.com/OrlezTh)
