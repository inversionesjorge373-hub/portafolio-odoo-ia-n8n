# 👨‍💻 Jorge Luis Ponte Torrealba
**Systems Engineer | Odoo ERP Developer (Python ORM), Full-Stack (Astro / TypeScript) & AI Automation (n8n / RAG)**

🌐 **[Read in English](#english)** | **[Leer en Español](#espanol)** | 🚀 **Live Web Production:** [cableywireless.com](https://www.cableywireless.com) | 🔐 **B2B/PWA Repo:** [`odoo-b2b-portal-astro-pwa`](https://github.com/inversionesjorge373-hub/odoo-b2b-portal-astro-pwa)

---

<a id="english"></a>
## 🌎 English Portfolio

Welcome to my technical portfolio. Here I document production architectures spanning **Odoo 17 ERP backend engineering (Python ORM)**, **Full-Stack B2B/B2C web & PWA ecosystems**, and **Retrieval-Augmented Generation (RAG) AI Agents** deployed on **Linux VPS, Docker, and Cloudflare Zero Trust**.

### 🛠️ Core Tech Stack
- **Odoo ERP & Backend:** Odoo 17 (Sales, Inventory, Invoicing, Accounting, Odoo Studio), Python (Odoo ORM, `base.automation`, Server Actions), JSON-RPC API, XML, QWeb PDF Reports.
- **Full-Stack Web & Cloud Infrastructure:** TypeScript, Node.js, Astro (SSR & Static), Tailwind CSS, PWA (Service Workers), PostgreSQL (`pg`), PDFKit, Nginx, Docker & Docker Compose, Linux VPS, Cloudflare Zero Trust Tunnels.
- **AI Automation & Omnichannel:** n8n, LangChain, Vector Databases (**Qdrant** + OpenAI Embeddings), **OpenRouter** (`gpt-4o-mini`), Speech-to-Text (OpenAI Audio), Chatwoot REST API / Webhooks.
- **Security & Cryptography:** Native Node.js cryptography (`scrypt`, `AES-256-GCM` encryption at rest, anti-replay RFC 6238 TOTP 2FA), CSRF protection, Rate-Limiting, RBAC, fiscal validation, and automated `pg_dump` backups.

---

### 🚀 Featured Engineering Projects (EN)

#### 1. B2B/B2C Web Ecosystem & 2FA Technician PWA Integrated with Odoo ERP
🔗 **Dedicated Architecture & Code Repository:** [`odoo-b2b-portal-astro-pwa`](https://github.com/inversionesjorge373-hub/odoo-b2b-portal-astro-pwa) | 🌐 **Public Catalog:** [cableywireless.com/catalogo](https://www.cableywireless.com/catalogo)

- **The Challenge:** Expose real-time warehouse availability for 470+ items to public buyers while providing authorized field installers with an installable mobile/desktop CRM & quoting PWA using isolated multi-tier pricelists without exposing raw ERP costs or opening inbound VPS ports.
- **Technical Solution:**
  - **4-Container Docker Isolation & Zero Trust:** Static public catalog served by hardened **Nginx** (`web`), automated daily **Odoo JSON-RPC** sync worker (`sync`) with binary magic-byte image caching, dedicated **PostgreSQL 16** database (`tecnicos-db`), and **Astro SSR + Node.js 22** private portal (`portal-tecnicos`) routed via **Cloudflare Zero Trust Tunnel**.
  - **Zero-Dependency Native Cryptography (`node:crypto`):** Custom password hashing (`scrypt` + `timingSafeEqual`), **RFC 6238 TOTP 2FA** with PostgreSQL anti-replay step tracking, **AES-256-GCM** encryption at rest for 2FA seeds, proxy-aware CSRF validation, and brute-force rate limiting.
  - **Transactional Quoting, PDFKit & n8n Backups:** Race-condition-free annual quote sequences (`COT-YYYY-XXXX` via atomic PostgreSQL `UPSERT`), in-memory multipage A4 PDF engine (`PDFKit`), strict-network Android **PWA** (`Service Worker` with zero price caching), WhatsApp order dispatch, and daily verified `pg_dump` backups via **n8n** Webhooks.

#### 2. Omnichannel RAG AI Sales Agent with Voice & Anti-Hallucination Search
- **The Challenge:** Automate 24/7 customer sales inquiries regarding live stock, pricing, and hardware specs without LLM hallucinations.
- **Technical Solution:** **Chatwoot** Webhook pipeline in **n8n** with **OpenAI Audio** voice-note transcription, **Qdrant** vector search (`text-embedding-3-small`) mapping informal queries to exact Odoo SKUs (`default_code`), live **Odoo JSON-RPC** stock/pricing validation, **OpenRouter (`gpt-4o-mini:online`)** manufacturer spec verification, and automated human handoff upon purchase intent.

#### 3. Real-Time Multi-Currency Internal Sales Copilot
- **The Challenge:** Eliminate manual price-list and exchange-rate lookups for the internal sales team.
- **Technical Solution:** Conversational text/voice copilot that pulls live official exchange rates (`res.currency`) and special pricelist rules (`product.pricelist.item`) from **Odoo ERP + Qdrant**, computing 6 retail/wholesale/multi-currency tiers in JavaScript and delivering instant formatted quotes inside **Chatwoot**.

#### 4. Automated E-Commerce to Odoo ERP Pipeline (JSON-RPC)
- **The Challenge:** Remove manual web order entry and prevent duplicate customer records in Odoo.
- **Technical Solution:** **n8n** Webhook workflow that deduplicates customers (`res.partner`), creates quotations (`sale.order`) and order lines (`sale.order.line`), and executes direct **Odoo JSON-RPC** (`execute_kw`) calls to tag orders and trigger `action_confirm` autonomously.

#### 5. Automated Critical Stock Replenishment Alerts (Odoo ORM + QWeb PDF)
- **The Challenge:** Prevent stockouts on high-turnover items by detecting minimum-stock thresholds automatically.
- **Technical Solution:** Scheduled **Python ORM** server action on `stock.warehouse.orderpoint` that ranks critical items by urgency, builds a dynamic HTML summary, renders a custom **QWeb PDF** report (`_render_qweb_pdf` + Base64 `ir.attachment`), and emails procurement alerts to management *(see full Python script below)*.

#### 🛡️ Odoo 17 Business Rules Engine (15 Python ORM Automations)
Implemented 15 server-side rules (`base.automation` / Server Actions) across `sale.order`, `stock.picking`, `account.move`, `account.payment`, `product.template`, and `res.partner`: automated BCV exchange rate sync via n8n Webhooks, credit sales commission hold/release upon payment reconciliation, pending-delivery invoice blocking, strict serial-number enforcement with bulk QR transfer scanning, zero-stock sales prevention, and algorithmic Tax ID (RIF/ID) validation.

---

<a id="espanol"></a>
## 🇪🇸 Portafolio en Español

Bienvenido a mi portafolio técnico. Aquí documento arquitecturas reales de desarrollo Full-Stack B2B/B2C, automatización empresarial, integración de Inteligencia Artificial con bases de datos vectoriales (RAG) y desarrollo sobre el motor interno de **Odoo 17 ERP** desplegadas en producción sobre **Linux (VPS), Docker y Cloudflare Zero Trust**.

### 🛠️ Tech Stack Principal
- **ERP & Backend:** Odoo 17 ERP (Inventario, Facturación, Ventas, Finanzas, Odoo Studio), Python (Odoo ORM, `base.automation`, Server Actions), API JSON-RPC, XML, reportes QWeb PDF.
- **Full-Stack Web & Infraestructura Cloud:** TypeScript, Node.js, Astro (SSR & Static), Tailwind CSS, PWA (Service Workers), PostgreSQL (`pg`), PDFKit, Nginx, Docker & Docker Compose, Linux VPS y Cloudflare Zero Trust Tunnels.
- **Inteligencia Artificial & Omnicanalidad:** n8n, LangChain, Bases de Datos Vectoriales (**Qdrant** + OpenAI Embeddings), **OpenRouter** (`gpt-4o-mini`), transcripción de voz (OpenAI Audio) e integración REST / Webhooks con **Chatwoot**.
- **Ciberseguridad & Criptografía:** Criptografía nativa en Node.js (`scrypt`, cifrado en reposo `AES-256-GCM`, 2FA TOTP RFC 6238 *anti-replay*), protección CSRF, *Rate-Limiting*, RBAC, auditoría contable, trazabilidad por seriales y respaldos automatizados.

---

### 🚀 Proyectos Destacados (ES)

#### 1. Ecosistema Web B2B/B2C y Portal PWA de Técnicos (2FA) Integrado con Odoo ERP
🔗 **Repositorio Dedicado con Código Sanitizado:** [`odoo-b2b-portal-astro-pwa`](https://github.com/inversionesjorge373-hub/odoo-b2b-portal-astro-pwa) | 🌐 **Catálogo en Vivo:** [cableywireless.com/catalogo](https://www.cableywireless.com/catalogo)

- **El Reto:** Publicar el catálogo comercial actualizado (+470 equipos) para clientes finales y ofrecer en paralelo una App privada instalable (PWA) para técnicos con listas de precios diferenciadas, CRM de clientes, plantillas de mano de obra y emisión de PDFs sin exponer costos del ERP ni abrir puertos en el VPS.
- **La Solución Técnica:**
  - **Arquitectura de 4 Contenedores y Cloudflare Zero Trust:** Separación física en Docker entre la web estática con **Nginx** endurecido, sincronizador diario **JSON-RPC** contra Odoo (caché incremental de fotos por *magic bytes* y escritura atómica en volúmenes `:ro` separados), **PostgreSQL 16** y portal **Astro SSR (TypeScript)**.
  - **Criptografía Nativa sin Dependencias Externas:** Hash de contraseñas con `scrypt` y comparación en tiempo constante, segundo factor **TOTP (RFC 6238)** con bloqueo *anti-replay*, semillas 2FA cifradas en reposo con **AES-256-GCM**, validación CSRF tras proxy y *rate-limiting*.
  - **Correlativos Atómicos, PDFKit y Respaldos con n8n:** Numeración anual sin colisiones (`COT-YYYY-XXXX`), generación en memoria de presupuestos A4 multipágina (`PDFKit`) con montos en letras, modo **PWA** de red estricta (cero caché de precios) y respaldos diarios `pg_dump` verificados y enviados por Webhook local hacia **n8n**.

---

#### 2. Agente de IA Omnicanal para Ventas con RAG, Voz y Búsqueda Web Anti-Alucinación
**El Reto:** Automatizar la atención al cliente 24/7 respondiendo consultas de inventario, precios y especificaciones técnicas de equipos electrónicos sin inventar datos (alucinaciones).

**La Solución Técnica:**
- Recepción de mensajes desde **Chatwoot** vía Webhook en **n8n**, con detección automática de notas de voz y transcripción al español mediante **OpenAI Audio**.
- Arquitectura **RAG en Qdrant** (`text-embedding-3-small`) para traducir nombres informales o errores ortográficos del cliente a códigos exactos (`default_code`) del catálogo.
- Conexión en tiempo real a **Odoo ERP** para validar stock (`qty_available > 0`) y costos, sumada a una herramienta conectada a **OpenRouter (`gpt-4o-mini:online`)** que verifica fichas técnicas oficiales de fabricantes en la web.
- Escalamiento inteligente a asesores humanos en Chatwoot (apertura de conversación, nota privada, etiquetado `atencion-humana` y asignación automática) cuando se detecta intención de compra.

<img width="1908" height="944" alt="Agente IA Omnicanal RAG" src="https://github.com/user-attachments/assets/724a790b-3c5a-460e-9679-160fb7bfb67e" />

---

#### 3. Copiloto Interno de Ventas con Cálculo Multimoneda en Tiempo Real
**El Reto:** Acelerar el tiempo de respuesta del equipo humano de ventas al consultar disponibilidad de inventario, listas de precios especiales y tasas de cambio oficiales.

**La Solución Técnica:**
- Asistente conversacional interno para el equipo comercial que procesa consultas por texto o nota de voz.
- Extracción automática de la tasa cambiaria oficial (`res.currency`) directamente desde **Odoo ERP** antes de cada respuesta.
- Consulta combinada en **Qdrant** y **Odoo** (incluyendo validación de listas de precios especiales en `product.pricelist.item`).
- Post-procesamiento en **JavaScript** que calcula y formatea instantáneamente 6 esquemas de precios (detal, mayorista, divisas y moneda local) y los entrega en **Chatwoot**.

<img width="1911" height="942" alt="Copiloto Interno Multimoneda" src="https://github.com/user-attachments/assets/0e0a36bd-6ff6-49a0-9242-64517dc8624e" />

---

#### 4. Integración Automatizada de Ventas Online (E-Commerce a Odoo ERP)
**El Reto:** Eliminar el registro manual de pedidos web en el ERP y evitar la duplicación de fichas de clientes en la base de datos.

**La Solución Técnica:**
- Flujo automatizado en **n8n** que recibe órdenes de compra mediante Webhook y verifica en **Odoo** si el cliente ya existe por teléfono o nombre (`res.partner`), creándolo únicamente si es un registro nuevo.
- Creación secuencial de la cotización (`sale.order`) e inserción dinámica de las líneas de productos solicitados (`sale.order.line`).
- Ejecución de llamadas directas a la **API JSON-RPC de Odoo** (`execute_kw`) para asignar etiquetas personalizadas y ejecutar el método `action_confirm`, dejando la orden de venta confirmada sin intervención humana.

<img width="1902" height="943" alt="Integración E-Commerce a Odoo" src="https://github.com/user-attachments/assets/28edee2d-2a48-4438-9d13-4b6d98a1cef4" />

---

#### 5. Sistema Automatizado de Alertas de Reabastecimiento Crítico (Odoo ORM + Python)
**El Reto:** Prevenir quiebres de inventario en productos de alta rotación identificando automáticamente aquellos que alcanzan su stock mínimo o quedan agotados.

**La Solución Técnica:**
- Acción programada desarrollada en **Python** utilizando el **ORM de Odoo** sobre el modelo de reglas de abastecimiento (`stock.warehouse.orderpoint`).
- Filtrado y ordenamiento por nivel de urgencia, construcción dinámica de una tabla resumen en HTML/CSS y renderizado automático de un reporte adjunto en **PDF mediante QWeb** (`_render_qweb_pdf` y `ir.attachment` en Base64) enviado por correo electrónico a la gerencia.

```python
# Odoo Server Action / Cron Job (Python ORM + QWeb PDF)
# Modelo: Regla de inventario mínimo (stock.warehouse.orderpoint)
# Objetivo: Detectar productos críticos (Agotados o Stock <= Mínimo) y enviar alerta HTML + PDF por correo

reglas_all = env['stock.warehouse.orderpoint'].search([])
criticos = reglas_all.filtered(
    lambda r: r.product_id.active and r.product_id.type != 'service' and (
        r.product_min_qty > 0 and r.qty_on_hand <= r.product_min_qty
    )
).sorted(key=lambda r: (r.qty_on_hand > 0, -(r.product_max_qty - r.qty_on_hand)))

if criticos:
    filas_html = ""
    for r in criticos:
        por_pedir = r.product_max_qty - r.qty_on_hand
        estado = "AGOTADO" if r.qty_on_hand <= 0 else "STOCK BAJO"
        color_estado = "#dc2626" if r.qty_on_hand <= 0 else "#d97706"
        filas_html += f"""
        <tr>
            <td style="padding:8px; border:1px solid #ddd; text-align:center; color:{color_estado}; font-weight:bold;">{estado}</td>
            <td style="padding:8px; border:1px solid #ddd;"><b>{r.product_id.display_name}</b></td>
            <td style="padding:8px; border:1px solid #ddd; text-align:center;">{r.location_id.display_name}</td>
            <td style="padding:8px; border:1px solid #ddd; text-align:center; color:#dc2626;"><b>{r.qty_on_hand:g}</b></td>
            <td style="padding:8px; border:1px solid #ddd; text-align:center;">{r.product_min_qty:g}</td>
            <td style="padding:8px; border:1px solid #ddd; text-align:center;">{r.product_max_qty:g}</td>
            <td style="padding:8px; border:1px solid #ddd; text-align:center; background-color:#fef3c7;"><b>{por_pedir:g} {r.product_uom_name}</b></td>
        </tr>
        """

    cuerpo_correo = f"""
    <div style="font-family: Arial, sans-serif; color: #333;">
        <h2 style="color: #1e3a8a;">📦 Reporte Semanal de Reabastecimiento - ERP Odoo</h2>
        <p>A continuación se detallan los <b>{len(criticos)} productos</b> cuyo inventario actual se encuentra agotado o por debajo del stock mínimo calculado por rotación:</p>
        <table style="border-collapse: collapse; width: 100%; font-size: 13px;">
            <thead>
                <tr style="background-color: #1e3a8a; color: white;">
                    <th style="padding:8px; border:1px solid #ddd; color:white;">Estado</th>
                    <th style="padding:8px; border:1px solid #ddd; text-align:left; color:white;">Producto</th>
                    <th style="padding:8px; border:1px solid #ddd; color:white;">Ubicación</th>
                    <th style="padding:8px; border:1px solid #ddd; color:white;">Stock Actual</th>
                    <th style="padding:8px; border:1px solid #ddd; color:white;">Mínimo</th>
                    <th style="padding:8px; border:1px solid #ddd; color:white;">Máximo</th>
                    <th style="padding:8px; border:1px solid #ddd; color:white;">Cantidad a Pedir</th>
                </tr>
            </thead>
            <tbody>
                {filas_html}
            </tbody>
        </table>
        <p style="margin-top:15px; font-size:12px; color:#666;">Generado automáticamente por Odoo ERP - Control de Inventario.</p>
    </div>
    """

    reporte_xml_id = 'studio_customization.reporte_reabastecimiento_custom'
    pdf_content, _ = env['ir.actions.report']._render_qweb_pdf(reporte_xml_id, res_ids=criticos.ids)
    adjunto = env['ir.attachment'].create({
        'name': 'Reporte_Reabastecimiento_Critico.pdf',
        'type': 'binary',
        'datas': b64encode(pdf_content),
        'res_model': 'mail.mail',
        'mimetype': 'application/pdf',
    })

    valores_correo = {
        'subject': f'🚨 Alerta de Stock Crítico Semanal ({len(criticos)} productos por reponer)',
        'body_html': cuerpo_correo,
        'email_to': 'gerencia@empresa.com, compras@empresa.com',
        'auto_delete': False,
        'attachment_ids': [(6, 0, [adjunto.id])],
    }
    correo = env['mail.mail'].create(valores_correo)
    correo.send()
```

---

### 🛡️ Motor de Reglas de Negocio, Webhooks y Control Financiero en Odoo ERP (Python ORM)

Implementación de 15 reglas de automatización (`base.automation` / Server Actions) mediante ejecución de código Python para blindar la operación comercial, logística, multimoneda y contable del ERP:

![Reglas de Automatización en Odoo - Parte 1](./reglas_odoo_1.png)
![Reglas de Automatización en Odoo - Parte 2](./reglas_odoo_2.png)

- **Integración Multimoneda y Webhooks (`res.currency` / `sale.order`):**
  - **Recibir tasa BCV desde n8n:** Recepción automática de la tasa oficial mediante Webhook externo conectado a n8n para sincronizar el tipo de cambio.
  - **Actualizar tasa de cambio y precios automáticamente:** Recálculo dinámico en cotizaciones y actualización en vivo en la interfaz (`onchange`) al cambiar la lista de precios.
- **Blindaje Contable, Pagos y Comisiones (`account.move` / `account.payment`):**
  - **Retener y Liberar Comisión según Cobranza:** Lógica sobre asientos contables que retiene la comisión en facturas a crédito y la libera al confirmar el estado de pago.
  - **Bloquear factura si hay entregas pendientes:** Restricción contable que impide generar asientos de facturación sin entregas validadas.
  - **Prohibir a ventas registrar pagos:** Segregación de funciones para restringir el registro de cobros al área administrativa.
- **Trazabilidad de Inventario y Lectura QR (`product.template` / `stock.picking`):**
  - **Blindar Seriales por Categoría y Bloquear Validación sin Serial:** Exigencia automática de seriales por categoría y bloqueo de transferencias sin seriales registrados.
  - **Procesar QR Masivo en Albarán y Campo Responsable:** Lectura por lotes mediante códigos QR en transferencias y asignación automática de responsable al crear el registro.
- **Control Comercial y Validación Fiscal (`sale.order` / `res.partner`):**
  - **No vender sin inventario y Bloqueo directo en Orden de Venta:** Validación preventiva de stock disponible y control del cliente al crear o editar órdenes de venta.
  - **Validar formato de Cédula / RIF y datos obligatorios:** Verificación estricta de identificación fiscal en contactos y pedidos antes de avanzar de estado.
