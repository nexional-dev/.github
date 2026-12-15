<div align="center">

<a href="https://nexional.com/?ref=github-org-readme">
  <img src="https://raw.githubusercontent.com/nexional-dev/.github/main/profile/banner.webp" alt="Nexional: agentes de IA que atienden, venden y automatizan" width="100%">
</a>

### Agentes de IA, automatización y comunicación multicanal para empresas.

Bandeja unificada de WhatsApp, Instagram, Messenger, Telegram, email, webchat y voz.<br>
CRM, reservas, presupuestos, marketing y flujos en el mismo sitio, con agentes de IA trabajando encima.<br>
**API REST**, **servidor MCP** y **webhooks firmados** en todos los planes, también en Free.

[Web](https://nexional.com/?ref=github-org-readme) •
[Panel](https://app.nexional.com) •
[OpenAPI](https://api.nexional.com/v1/openapi.json) •
[Contacto](mailto:hola@nexional.com)

</div>

```bash
# 1. ¿Qué contactos ve esta key?
curl https://api.nexional.com/v1/contacts?limit=5 \
  -H "Authorization: Bearer $NEXIONAL_API_KEY"

# 2. Responde en una conversación de la Bandeja (por el canal por el que entró).
curl -X POST https://api.nexional.com/v1/conversations/CONVERSATION_ID/messages \
  -H "Authorization: Bearer $NEXIONAL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "text": "¡Hola! Te confirmamos la cita para mañana a las 10:00." }'
```

Base URL `https://api.nexional.com/v1`, key en `Authorization: Bearer` o `X-API-Key`. La empresa sale siempre de la key, nunca de la petición.

[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1-275fba)](https://api.nexional.com/v1/openapi.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-3abedc)](#mcp-para-tus-agentes)
[![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1%20%2B%20PKCE-275fba)](#mcp-para-tus-agentes)
[![nexional.com](https://img.shields.io/badge/web-nexional.com-555)](https://nexional.com/?ref=github-org-readme)

## Qué puedes hacer con la API

| Área | Endpoints | Hace |
|---|---|---|
| **Contactos** | `GET/POST /contacts` · `GET/PATCH /contacts/{id}` | Alta y edición con concurrencia optimista; filtros por etiqueta, estado e interés |
| **Bandeja** | `/conversations` · `/conversations/{id}/messages` | Conversaciones de todos los canales en un mismo formato; responder respeta la ventana de 24 h |
| **Reservas** | `/reservations` · `/reservations/availability` · `/reservations/{id}/cancel` | Disponibilidad real, crear y cancelar citas, servicios y recursos |
| **CRM** | `/crm/opportunities` · `/crm/pipelines` · `/crm/opportunities/{id}/move` | Oportunidades, embudos y etapas |
| **Presupuestos** | `/quotes` · `/quotes/templates` | Presupuestos calculados desde plantillas (se crean, nunca se envían solos) |
| **Marketing** | `/marketing/posts` · `/marketing/metrics` | Borradores para Instagram, Facebook, LinkedIn, Threads y TikTok que se aprueban en el Panel |
| **Flujos** | `/workflows` · `/workflows/{id}/runs` | Lanza flujos manuales y sigue sus ejecuciones |
| **Más** | `/leads` · `/incidents` · `/kb/documents` · `/connections` · `/stats/modules` | Leads cualificados, incidencias, base de conocimiento, estado de canales y métricas |

> [!TIP]
> Las claves `nxk_test_...` son gratis, no consumen cuota y leen de una **empresa de demo** con datos ficticios. Las escrituras se validan y responden como de verdad, pero nada se guarda ni se envía: puedes probarlo todo sin miedo.

## MCP para tus agentes

Nexional expone un servidor [MCP](https://modelcontextprotocol.io) en `https://mcp.nexional.com/mcp` (Streamable HTTP), con OAuth 2.1 (descubrimiento, registro dinámico y PKCE) o con API key. Conéctalo a Claude, Cursor o cualquier cliente MCP y tu agente podrá consultar la Bandeja, el CRM o las reservas de tu empresa.

Las lecturas son directas. Las acciones (borradores de publicaciones, flujos…) llegan como **propuestas** que una persona aprueba en el Panel: tu agente sugiere, tu equipo decide.

## Webhooks

Recibe eventos en tu servidor en cuanto pasan, firmados con HMAC-SHA256 en la cabecera `Nexional-Signature` y con reintentos automáticos:

`contact.created` · `contact.updated` · `message.received` · `reservation.created` · `reservation.updated` · `reservation.confirmed` · `reservation.cancelled` · `reservation.no_show` · `incident.created` · `incident.closed` · `lead.qualified`

## Scopes

Cada key lleva solo los permisos que necesita, y nunca más que los de la persona que la creó. Si esa persona pierde el acceso, la key deja de funcionar.

<details>
<summary><strong>Ver todos los scopes</strong></summary>

<br>

| Lectura | Escritura |
|---|---|
| `contacts:read` · `inbox:read` · `crm:read` · `reservations:read` · `quotes:read` · `marketing:read` · `leads:read` · `incidents:read` · `kb:read` · `integrations:read` · `connections:read` · `stats:read` · `phone:read` · `web:read` | `contacts:write` · `inbox:write` · `crm:write` · `reservations:write` · `quotes:write` · `marketing:write` · `workflows:run` · `workflows:write` |

</details>

## Empieza

1. [Crea tu cuenta](https://app.nexional.com) y ve a **Empresa → Desarrolladores**.
2. Genera una key de prueba (`nxk_test_...`) y `export NEXIONAL_API_KEY=nxk_test_...`
3. Pega cualquiera de los snippets de arriba.

Cuando lo tengas, cambia a una key `nxk_live_...` y estarás trabajando con los datos reales de tu empresa.

Errores con formato estable `{"detail": {"code", "message", "request_id"}}` · límite por minuto con `429` + `Retry-After` · peticiones mensuales según plan.

<div align="center">

<br>

[<kbd> <br> Empieza gratis ➜ <br> </kbd>](https://app.nexional.com)
&nbsp;&nbsp;
[<kbd> <br> Conoce Nexional ➜ <br> </kbd>](https://nexional.com/?ref=github-org-readme)

<br>

<sub>Hecho en España 🇪🇸 · <a href="mailto:hola@nexional.com">hola@nexional.com</a></sub>

</div>
