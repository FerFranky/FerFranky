<p align="center">
  <a href="https://ferfranky.github.io/" target="_blank" rel="noopener noreferrer">
    <img src="assets/banner.svg" alt="Fernando Olmos Lovera — AI Agents &amp; Automation, Senior Software Engineer, Full Stack &amp; Back-End (PHP / Laravel), Technical Lead" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://ferfranky.github.io/" target="_blank" rel="noopener noreferrer"><img src="assets/btn-portfolio.svg" alt="Portafolio — ferfranky.github.io" height="32" /></a>&nbsp;
  <a href="https://www.linkedin.com/in/fernando-olmos-lovera-09547b183/" target="_blank" rel="noopener noreferrer"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="32" /></a>&nbsp;
  <a href="mailto:fol9602@gmail.com" target="_blank" rel="noopener noreferrer"><img src="assets/btn-email.svg" alt="Email — fol9602@gmail.com" height="32" /></a>&nbsp;
  <img src="assets/btn-status.svg" alt="Disponible — Remoto e híbrido" height="32" />
</p>

---

## Sobre mí

> **AI Agents & Automation · Senior Software Engineer · Full Stack & Back-End (PHP / Laravel) · Technical Lead · Software Architecture**

Ingeniero en Sistemas Computacionales con **más de 7 años de experiencia** diseñando plataformas web de alta concurrencia, sistemas **SaaS multi-tenant**, aplicaciones móviles y flujos de ingeniería **AI-First** respaldados por pruebas automatizadas.

<table>
  <tr>
    <td width="50%" valign="top">
      <b>⚡ Alta concurrencia y arquitectura</b><br/><br/>
      En <b>EnviaFlores.com</b> migré reglas del carrito y backend de ventas de CakePHP a <b>Laravel + FrankenPHP + Octane</b>, optimicé MySQL, caché selectivo en Redis y eventos <b>Kafka</b> (<b>3–4 s → 600–800 ms</b>), e impulsé propuestas arquitectónicas clave para escalabilidad.
    </td>
    <td width="50%" valign="top">
      <b>🤖 Cultura AI-First y testing</b><br/><br/>
      Promoví la adopción de <b>TDD</b>, pruebas de carga (<b>Locust</b>) y flujos con agentes (<b>Groq, Codex, Claude, Antigravity</b>). Diseño orquestadores propios (<b>Orbi Code Agents</b>) y productos con LLMs en producción y beta (<b>Radar Mazahua</b>, <b>Orbi CV</b>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>🌐 SaaS multi-tenant y desarrollo móvil</b><br/><br/>
      Implementé cerca del <b>90 %</b> de una plataforma <b>ISP multi-tenant</b> (en beta, con tenants aislados y Cloudflare), aporté al <b>POS multi-tenant</b> y desarrollé su base móvil en React Native, además de <b>Aurora Trading Mobile</b>.
    </td>
    <td width="50%" valign="top">
      <b>👥 Liderazgo técnico e investigación</b><br/><br/>
      Lideré a <b>3 desarrolladores</b> en <b>Panamotors Trucks</b> (ERP en React + <b>Incognitrade</b> en Vue.js y app móvil Ionic/React Native) y soy coautor de una <a href="https://rcs.cic.ipn.mx/2019_148_7/Clasificador%20de%20plantas%20medicinales%20por%20medio%20de%20Deep%20Learning.pdf" target="_blank" rel="noopener noreferrer">publicación científica en Deep Learning (CNN, 2019)</a>.
    </td>
  </tr>
</table>

```yaml
# profile.yml
roles:      [AI Agents & Automation, Senior Software Engineer, Full Stack / Back-End, Tech Lead]
modalidad:  Remoto e híbrido · Estado de México
core:       [PHP 8, Laravel, FrankenPHP, Octane, MySQL, PostgreSQL, Redis, Kafka]
web_mobile: [Vue.js, Inertia, React, React Native, Expo, TypeScript]
ai_agents:  [Groq, OpenAI Codex, Claude, Antigravity, Orbi Code Agents]
calidad:    [TDD, PHPUnit, Playwright, Locust, Sentry, Grafana, Docker]
```

## 📊 En números

<table>
  <tr>
    <td align="center" width="20%"><h2>7+</h2><sub>años construyendo<br/>software en producción</sub></td>
    <td align="center" width="20%"><h2>3–4s → 600ms</h2><sub>optimización de procesos<br/>en EnviaFlores</sub></td>
    <td align="center" width="20%"><h2>~90 %</h2><sub>implementación end-to-end<br/>de plataforma ISP</sub></td>
    <td align="center" width="20%"><h2>3</h2><sub>desarrolladores liderados<br/>en Panamotors Trucks</sub></td>
    <td align="center" width="20%"><h2>3 etapas</h2><sub>orquestación de agentes<br/>en Orbi Code Agents</sub></td>
  </tr>
</table>

---

## 🤖 Cómo trabajo con IA (cultura AI-First)

Integro agentes de IA como un **flujo de ingeniería estructurado, reproducible y verificable**, donde el análisis, la implementación y la validación están desacoplados y cada entrega conserva evidencia de pruebas.

<p align="center">
  <img src="assets/ai-workflow.svg" alt="Flujo AI-First en 3 etapas desacopladas: Issue de GitHub → Canonizador (Groq) → Implementador (OpenAI Codex) → Validador independiente (Antigravity / Claude) → Entrega verificada" width="100%" />
</p>

| Frente | Cómo lo aplico |
|---|---|
| **Orbi Code Agents (CLI propio)** | Orquestador local reutilizable en 3 etapas desacopladas (`CanonicalIssue.json` → `ImplementationResult.json` → `PASS / FAIL / NEEDS-HUMAN`). Lee el `AGENTS.md` del repositorio objetivo, trabaja en entornos aislados y guarda evidencia de cada ejecución. |
| **Flujo AI-First en EnviaFlores** | Impulsé la adopción de un flujo donde agentes con **Groq** verifican y estructuran incidencias, **Codex** implementa cambios y agentes validadores revisan el código y ejecutan pruebas; además de **Claude** para pruebas de humo HTTP y escenarios de carga en **Locust**. |
| **Adaptación multi-agente de herramientas** | Adapté la herramienta de producción de videos animados (originalmente para Claude) para operar también con **Codex** y **Antigravity** en Windows, con estilos personalizados y renderizado por partes. |
| **IA integrada en productos reales** | **Radar Mazahua** (redacción asistida con Groq + publicación con Muse), **Orbi CV** (agente conversacional ATS por WhatsApp y Telegram) y Copilot con límites de tokens y guardrails en **ISP**. |

---

## 🛠️ Stack técnico

<table>
  <tr>
    <td width="50%" valign="top">
      <b>⚙️ Back-End y Eventos</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=php,laravel,py,django,flask,java,nodejs&perline=7&theme=dark" alt="PHP, Laravel, Python, Django, Flask, Java, Node.js" /><br/><br/>
      <sub><code>FrankenPHP</code> <code>Octane</code> <code>CakePHP</code> <code>REST APIs</code> <code>Microservicios</code></sub>
    </td>
    <td width="50%" valign="top">
      <b>🎨 Front-End y Móvil</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=ts,js,vue,react,angular,tailwind,godot&perline=7&theme=dark" alt="TypeScript, JavaScript, Vue.js, React, Angular, Tailwind, Godot" /><br/><br/>
      <sub><code>Inertia</code> <code>React Native</code> <code>Expo</code> <code>Ionic</code> <code>GDScript</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>🗄️ Datos, Infraestructura y Observabilidad</b><br/><br/>
      <img src="https://skillicons.dev/icons?i=mysql,postgres,redis,kafka,docker,cloudflare,grafana,sentry&perline=8&theme=dark" alt="MySQL, PostgreSQL, Redis, Kafka, Docker, Cloudflare, Grafana, Sentry" /><br/><br/>
      <sub><code>Git</code> <code>GitHub Actions</code> <code>Keycloak</code> <code>Spatie Multitenancy</code></sub>
    </td>
    <td width="50%" valign="top">
      <b>🤖 IA, Agentes y Calidad</b><br/><br/>
      <b>Agentes y LLMs:</b><br/>
      <sub><code>Groq</code> <code>OpenAI Codex</code> <code>Claude</code> <code>Antigravity</code> <code>Orbi Code Agents</code></sub><br/><br/>
      <b>Testing y QA:</b><br/>
      <sub><code>TDD</code> <code>PHPUnit</code> <code>Playwright</code> <code>Locust</code> <code>Smoke HTTP</code></sub>
    </td>
  </tr>
</table>

---

## 🧩 Proyectos destacados

> Varios sistemas empresariales y de equipo viven en repositorios privados (`CodeWave-Innovations` y repositorios propios). Con gusto muestro arquitectura, código y demos en vivo durante una entrevista.

### 🌐 ISP multi-tenant · Plataforma operativa y comercial SaaS (Beta)
`PHP 8.3+` `Laravel 13` `Vue 3` `Inertia` `Spatie Multitenancy` `PostgreSQL` `Redis` `Python` `Playwright` `Cloudflare`

Proyecto de `CodeWave-Innovations/ISP` actualmente en beta. **Implementé aproximadamente el 90 % del proyecto**, desde la definición de arquitectura hasta la puesta en marcha operativa, incluyendo el aprovisionamiento de tenants y la configuración con **Cloudflare**.

<p align="center">
  <img src="assets/isp-dashboard.jpg" alt="ISP multi-tenant: panel operativo con datos sintéticos de demostración" width="49%" />
  <img src="assets/isp-secondary.jpg" alt="ISP multi-tenant: módulo comercial y operación con datos ficticios" width="49%" />
  <br><sub>Capturas reales del entorno local de demostración con datos 100 % sintéticos (sin información real de clientes).</sub>
</p>

- **Aislamiento multi-tenant estricto:** resolución por dominio con Spatie Multitenancy, base de datos PostgreSQL dedicada por ISP, sesiones/caché/archivos privados separados y postura *fail-closed* sin contexto de tenant.
- **Operación de punta a punta:** ficha 360 de abonados, planes, contratos, facturación y cartera, mini POS, inventario, soporte con tickets/visitas, órdenes de instalación y servicio ejecutor en Python.
- **Seguridad y calidad:** acceso administrativo verificado con MFA, Copilot con límites de peticiones/tokens y guardrails, pruebas automatizadas con PHPUnit y Playwright E2E en CI.

---

### ⚡ EnviaFlores · Rendimiento, migración y cultura AI-First
<img align="right" width="330" src="assets/cover-enviaflores.svg" alt="Optimización en EnviaFlores: de 3-4 segundos a 600-800 milisegundos" />

**EnviaFlores.com · Laravel, FrankenPHP, Octane, MySQL, Redis, Kafka, Locust**

- **Contexto:** preparación de la plataforma de comercio electrónico de alta concurrencia rumbo al **14 de febrero**, migrando flujos críticos desde CakePHP a microservicios en Laravel.
- **Qué construí e impulsé:**
  - Migración y optimización de reglas del **carrito** (validación de disponibilidad por ciudad en México) sobre **Laravel + FrankenPHP + Octane**.
  - Optimización de consultas e índices **MySQL**, caché selectivo en **Redis** y comandos asíncronos con **Kafka** (procesamiento de archivos y eventos de Meta Pixel).
  - **Adopción de cultura de testing** (TDD, unit/feature tests, humo HTTP y carga en **Locust**), **adopción de cultura AI-First** (Groq, Codex, Claude) y propuestas arquitectónicas clave para escalabilidad y robustez.
- **Resultado:** procesos específicos optimizados de **3–4 s a 600–800 ms** y diagnósticos ágiles en producción con **Sentry** y **Grafana**.

<br clear="right" />

---

### 📱 Plataformas móviles y punto de venta en equipo

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/cover-pos.svg" alt="POS multi-tenant y base móvil en React Native" />
      <h3>🧾 POS multi-tenant · CodeWave Innovations</h3>
      <p>Plataforma de punto de venta dockerizada con API en Laravel, PostgreSQL, Redis, panel web y app móvil.</p>
      <ul>
        <li>Participé en el proceso de ingeniería y aporté directamente a la <b>implementación multi-tenant</b>.</li>
        <li>Desarrollé la <b>base de la aplicación móvil en React Native / Expo</b> (autenticación, PIN de caja, carrito, pagos, inventario, clientes y reportes).</li>
      </ul>
      <sub><code>Laravel</code> <code>PostgreSQL</code> <code>React Native</code> <code>Expo</code> <code>Docker</code></sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/cover-aurora-mobile.svg" alt="Aurora Trading Mobile en React Native y TypeScript" />
      <h3>📈 Aurora Trading · App móvil (En desarrollo)</h3>
      <p>Aplicación móvil nativa para la plataforma Aurora Trading, construida con <b>React Native, Expo y TypeScript</b>.</p>
      <ul>
        <li>Arquitectura de pantallas móviles (Mercados, Trade, Alertas, Cuenta), puente WebView para gráficos y controles táctiles.</li>
        <li>Watchlist optimizada con <code>FlashList</code>, alertas de precio, gestión de riesgo y seguridad biométrica con <code>SecureStore</code>.</li>
      </ul>
      <sub><code>React Native</code> <code>Expo</code> <code>TypeScript</code> <code>Biometrics</code></sub>
    </td>
  </tr>
</table>

---

### 🎬 Estudio de videos animados con agentes · Fork para Codex y Antigravity
`JavaScript` `Node.js` `Python` `FFmpeg` `Playwright` `Codex` `Antigravity`

Fork privado (<a href="https://github.com/FerFranky/videos-animados-2d-app" target="_blank" rel="noopener noreferrer">`videos-animados-2d-app`</a>) que adapta una herramienta originalmente diseñada para Claude, permitiéndole operar también con **Codex** y **Antigravity** en Windows, con generación por partes, recuperación de tomas de IA y nuevos estilos visuales (incluido terror).

<p align="center">
  <img src="assets/estudio-terror-bosque.jpg" width="24%" alt="Fotograma real: estilo de terror en bosque nocturno" />
  <img src="assets/estudio-oficina-ia.jpg" width="24%" alt="Fotograma real: escena de oficina nocturna sobre IA" />
  <img src="assets/estudio-diagrama-ramas.jpg" width="24%" alt="Fotograma real: diagrama animado de rutas" />
  <img src="assets/estudio-narrador-ciudad.jpg" width="24%" alt="Fotograma real: narrador frente a ciudad nocturna" />
  <br><sub>Fotogramas reales extraídos de videos producidos localmente con la herramienta.</sub>
</p>

---

### 🌍 Productos en vivo, apps en Google Play y arquitectura

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://radarmazahua.com/" target="_blank" rel="noopener noreferrer"><img src="assets/radar-mazahua.jpg" alt="Radar Mazahua en producción" /></a>
      <h3>📰 <a href="https://radarmazahua.com/" target="_blank" rel="noopener noreferrer">Radar Mazahua</a> · En producción</h3>
      <p>Plataforma regional de noticias en <b>monolito modular Laravel</b>. Ingiere fuentes RSS, redacta notas asistidas con <b>Groq</b> y automatiza la publicación con el agente <b>Muse</b>.</p>
      <sub><code>Laravel</code> <code>Groq</code> <code>RSS</code> <code>Muse</code> <code>Docker</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://cv.orbi-space.com/" target="_blank" rel="noopener noreferrer"><img src="assets/orbi-cv.jpg" alt="Orbi CV en beta" /></a>
      <h3>📄 <a href="https://cv.orbi-space.com/" target="_blank" rel="noopener noreferrer">Orbi CV</a> · En beta</h3>
      <p>Micro-SaaS con <b>arquitectura hexagonal estricta (PHP 8.3+)</b>. Recopila la trayectoria del usuario por <b>WhatsApp y Telegram</b> (texto o notas de voz) y genera CVs optimizados para filtros ATS con <b>Groq</b> y pagos con Mercado Pago.</p>
      <sub><code>PHP 8.3</code> <code>Hexagonal</code> <code>Groq</code> <code>WhatsApp/Telegram</code> <code>Mercado Pago</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://play.google.com/store/apps/details?id=com.ferfranky.foodballgo" target="_blank" rel="noopener noreferrer"><img src="assets/foodball-site.jpg" alt="Foodball Go — videojuego publicado en Google Play" /></a>
      <h3>⚽ <a href="https://play.google.com/store/apps/details?id=com.ferfranky.foodballgo" target="_blank" rel="noopener noreferrer">Foodball Go</a> · Google Play</h3>
      <p>Videojuego arcade de fútbol desarrollado en <b>Godot 4</b> con asistencia de agentes de IA. <b>Publicado en <a href="https://play.google.com/store/apps/details?id=com.ferfranky.foodballgo" target="_blank" rel="noopener noreferrer">Google Play</a></b> y recibiendo actualizaciones activas (<a href="https://ferfranky.github.io/foodball-go-site/" target="_blank" rel="noopener noreferrer">sitio oficial ↗</a>).</p>
      <sub><code>Godot 4</code> <code>GDScript</code> <code>Android</code> <code>AI-Assisted</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://play.google.com/store/apps/details?id=com.ferfrankydev.geotracex" target="_blank" rel="noopener noreferrer"><img src="assets/geotracex-feature.png" alt="GeoTraceX — app Android en Google Play" /></a>
      <h3>📍 <a href="https://play.google.com/store/apps/details?id=com.ferfrankydev.geotracex" target="_blank" rel="noopener noreferrer">GeoTraceX</a> · Google Play</h3>
      <p>App Android publicada en Google Play para medir terrenos en campo mediante GPS. Dibuja el plano interactivo, registra coordenadas y calcula <b>área y perímetro en tiempo real</b>.</p>
      <sub><code>React Native</code> <code>Expo</code> <code>GPS</code> <code>Android</code></sub>
    </td>
  </tr>
</table>

### 🚀 Orbi Pilot · App de escritorio para Windows (Código abierto)
`Python` `Tkinter` `SQLite` `PyInstaller` `Inno Setup`

Lanzador de proyectos con doble click: abre PowerShell en la carpeta del proyecto con la **terminal de IA que elijas** (Claude Code, Codex, Gemini, Copilot, Aider, Qwen o Antigravity) en modo normal o acceso completo. Incluye modo claro/oscuro, búsqueda en vivo e instalador propio. <a href="https://github.com/FerFranky/orbi-pilot" target="_blank" rel="noopener noreferrer">Código ↗</a> · <a href="https://github.com/FerFranky/orbi-pilot/releases/latest" target="_blank" rel="noopener noreferrer">Descargar instalador ↗</a> *(sin firma comercial, SmartScreen puede avisar)*

<p align="center">
  <a href="https://github.com/FerFranky/orbi-pilot" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/FerFranky/orbi-pilot/main/docs/screenshot-dark.png" alt="Orbi Pilot: lista de proyectos con terminal de IA por proyecto" width="70%" /></a>
</p>

- **⚙️ Orbi Code Agents** *(privado)* · CLI reutilizable para canonizar, implementar con Codex y validar incidencias de GitHub en entornos aislados con evidencia.
- **🧱 <a href="https://github.com/FerFranky/clean-architecture-example" target="_blank" rel="noopener noreferrer">Clean Architecture Example</a>** *(público)* · Ejemplo en Laravel con casos de uso, interfaces, repositorios e inyección de dependencias.

---

## 🧭 Trayectoria

<p align="center">
  <img src="assets/career-timeline.svg" alt="Trayectoria profesional de Fernando Olmos Lovera: 2019 a 2026" width="100%" />
</p>

- **EnviaFlores.com** · Desarrollador Full Stack · *Jul 2024 – Nov 2026* — Migración de carrito y backend de ventas de alta concurrencia (CakePHP → Laravel + FrankenPHP + Octane), optimización **3–4 s → 600–800 ms** (MySQL, Redis, Kafka), cultura de testing (TDD, Locust, Sentry/Grafana), cultura AI-First (Groq, Codex, Claude) y propuestas arquitectónicas clave.
- **Afirma Solutions** · Desarrollador Full Stack · *Sep 2023 – Jul 2024* — Liderazgo backend de plataforma de cursos en microservicios PHP/Laravel, integración de Zoom, MySQL, PostgreSQL, Keycloak y Docker.
- **Panamotors Trucks** · Líder Técnico · *Feb 2021 – Sep 2023* — Liderazgo de 3 desarrolladores, ERP automotriz en React; en el proyecto externo **Incognitrade** desarrollé la plataforma de cursos/panel en Vue.js y lideré su app móvil en dos versiones (Ionic/Angular y React Native, distribución fuera de tiendas); integraciones con Conekta, Stripe, Mercado Pago y PayPal.
- **Kasu** · Desarrollador Laravel · *May 2020 – Abr 2022* — Aplicaciones financieras y APIs internas.
- **Independiente** · Desarrollador de Software · *Feb 2019 – May 2020* — Soluciones a medida en PHP y Java y sistemas de punto de venta.

---

## 🎓 Formación, certificaciones y publicación científica

- **Ingeniería en Sistemas Computacionales** · Tecnológico de Estudios Superiores de Jocotitlán (2014 – 2018) · Especialidad en Redes de Computadoras y Sistemas Distribuidos.
- 📄 **Publicación científica (2019):** Coautor de <a href="https://rcs.cic.ipn.mx/2019_148_7/Clasificador%20de%20plantas%20medicinales%20por%20medio%20de%20Deep%20Learning.pdf" target="_blank" rel="noopener noreferrer">*"Clasificador de plantas medicinales por medio de Deep Learning"*</a>, *Research in Computing Science*, 148(7), pp. 65–78, 2019 — clasificación de imágenes con redes neuronales convolucionales (CNN).
- **Certificaciones verificadas (Google / Coursera / Credly, 2026):**
  - <a href="https://www.credly.com/go/XhqW9sI8" target="_blank" rel="noopener noreferrer">Google AI Fundamentals — Badge Credly ↗</a> · <a href="https://coursera.org/verify/AG55MJLBY2KK" target="_blank" rel="noopener noreferrer">Certificado Coursera ↗</a>
  - <a href="https://coursera.org/verify/RYTLR2YIPVD4" target="_blank" rel="noopener noreferrer">Google AI for Research and Insights ↗</a> · <a href="https://coursera.org/verify/BH32BXGX9D8V" target="_blank" rel="noopener noreferrer">Google AI for Brainstorming and Planning ↗</a>
  - <a href="https://coursera.org/verify/0W949XOCIDCJ" target="_blank" rel="noopener noreferrer">Google AI for Writing and Communicating ↗</a> · <a href="https://coursera.org/verify/KDX4NUAV2NAU" target="_blank" rel="noopener noreferrer">Google AI for Content Creation ↗</a>
- **Formación complementaria adicional:** Google AI for App Building y Google AI for Data Analysis (Coursera, 2026) · Introduction to GitHub Copilot (Microsoft Learn) · Angular: From Zero to Expert (Udemy, 2024) · Fundamentos de Arquitectura de Software (Platzi, 2022).

---

<details>
<summary><b>🇺🇸 In English · Executive Summary</b></summary>

<br/>

**AI Agents & Automation · Senior Software Engineer · Full Stack & Back-End (PHP / Laravel) · Technical Lead** with **7+ years** building high-concurrency e-commerce backends, multi-tenant SaaS platforms, mobile apps, and AI-First engineering workflows.

- **EnviaFlores.com (Jul 2024 – Nov 2026):** Contributed from inception to production in migrating the high-concurrency sales backend and cart rules from CakePHP to Laravel microservices (FrankenPHP + Octane) ahead of Valentine's Day. Optimized MySQL queries/indexes, introduced selective Redis caching and Kafka async events — **reducing specific processes from 3–4 s to 600–800 ms**. Championed **testing culture** (TDD, Locust load testing, HTTP smoke tests), **AI-First engineering** (Groq, Codex, Claude), and key architectural proposals for scalability.
- **Multi-Tenant SaaS & Mobile:** Built **~90 %** of a multi-tenant **ISP platform** (beta — Laravel 13, Vue 3, Spatie Multitenancy, PostgreSQL, Redis, Cloudflare, Playwright E2E), contributed to a multi-tenant **POS** and its React Native base, and am developing the **Aurora Trading** mobile app in React Native / TypeScript.
- **Leadership & Earlier Work:** Led a team of 3 developers at **Panamotors Trucks** (React automotive ERP + Incognitrade Vue.js course platform and Ionic/React Native mobile apps) and led Laravel microservices backend with Zoom & Keycloak at **Afirma Solutions (Sep 2023 – Jul 2024)**.
- **AI Products & Research:** Creator of **Orbi Code Agents** (3-stage CLI orchestrator), **Radar Mazahua** (production), **Orbi CV** (beta, hexagonal PHP 8.3), **Foodball Go** & **GeoTraceX** (Google Play), and co-author of a <a href="https://rcs.cic.ipn.mx/2019_148_7/Clasificador%20de%20plantas%20medicinales%20por%20medio%20de%20Deep%20Learning.pdf" target="_blank" rel="noopener noreferrer">**2019 Deep Learning CNN paper**</a> (*Research in Computing Science*, 148(7), pp. 65–78).

</details>

<div align="center">

### 📫 ¿Platicamos?

**Disponible para oportunidades remotas e híbridas** como Senior Software Engineer, AI Agents / Automation Engineer, Back-End / Full Stack o Technical Lead.

<p align="center">
  <a href="https://ferfranky.github.io/" target="_blank" rel="noopener noreferrer"><img src="assets/btn-portfolio.svg" alt="Explorar Portafolio Interactivo" height="32" /></a>&nbsp;
  <a href="https://www.linkedin.com/in/fernando-olmos-lovera-09547b183/" target="_blank" rel="noopener noreferrer"><img src="assets/btn-linkedin.svg" alt="Conectar en LinkedIn" height="32" /></a>&nbsp;
  <a href="mailto:fol9602@gmail.com" target="_blank" rel="noopener noreferrer"><img src="assets/btn-email.svg" alt="Escribir Correo" height="32" /></a>
</p>

<sub>Estado de México · Español nativo · Inglés técnico · <a href="mailto:fol9602@gmail.com" target="_blank" rel="noopener noreferrer">fol9602@gmail.com</a></sub>

</div>
