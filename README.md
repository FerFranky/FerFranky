<p align="center">
  <a href="https://ferfranky.github.io/">
    <img src="assets/banner.svg" alt="Fernando Olmos Lovera — AI Agents &amp; Automation, Senior Software Engineer, Full Stack &amp; Back-End (PHP / Laravel), Technical Lead" width="100%" />
  </a>
</p>

<div align="center">

[![Portafolio](https://img.shields.io/badge/%E2%96%B6_Portafolio_Web-ferfranky.github.io-14B8A6?style=for-the-badge&labelColor=080D12)](https://ferfranky.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Fernando_Olmos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernando-olmos-lovera-09547b183/)
[![Email](https://img.shields.io/badge/Email-fol9602%40gmail.com-0EA5E9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fol9602@gmail.com)
![Modalidad](https://img.shields.io/badge/Disponible-Remoto_e_H%C3%ADbrido-10B981?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

## 🚀 Sobre mí

<img align="right" src="assets/fernando-retrato-circular.png" width="164" alt="Retrato de Fernando Olmos Lovera" />

**AI Agents & Automation · Senior Software Engineer · Full Stack & Back-End (PHP / Laravel) · Technical Lead · Software Architecture**

Ingeniero en Sistemas Computacionales con **más de 7 años de experiencia** construyendo plataformas web, microservicios, APIs REST, aplicaciones móviles y flujos de ingeniería **AI-First** con pruebas automatizadas.

- 🛒 **E-commerce de alta concurrencia (EnviaFlores.com):** migré reglas del carrito y backend de ventas de CakePHP a microservicios en **Laravel + FrankenPHP + Octane**, optimicé consultas MySQL, caché selectivo en Redis y eventos asíncronos con **Kafka** (reduciendo procesos clave de **3–4 s a 600–800 ms**), e impulsé la adopción de **cultura de testing**, **cultura AI-First** y decisiones arquitectónicas para escalabilidad.
- 🌐 **Plataformas SaaS multi-tenant:** implementé cerca del **90 %** de una plataforma **ISP multi-tenant** (actualmente en beta, desde la definición hasta la operación con tenants aislados y Cloudflare) y participé en el desarrollo multi-tenant y la base móvil en React Native de un **POS multi-tenant**.
- 👥 **Liderazgo técnico:** lideré un equipo de **3 desarrolladores** en Panamotors Trucks (ERP en React) e implementé el panel web y dos versiones de la app móvil de Incognitrade (Ionic/Angular y React Native).
- 🤖 **Ingeniería con agentes de IA:** diseño orquestadores propios (**Orbi Code Agents**), adapto herramientas creativas multi-agente (**Codex** y **Antigravity**) y construyo productos con LLMs en producción y beta (**Radar Mazahua**, **Orbi CV**).
- 📄 **Investigación aplicada:** coautor del artículo [*"Clasificador de plantas medicinales por medio de Deep Learning"*](https://rcs.cic.ipn.mx/2019_148_7/Clasificador%20de%20plantas%20medicinales%20por%20medio%20de%20Deep%20Learning.pdf) (*Research in Computing Science*, 2019).

<br clear="right" />

```php
<?php

namespace FerFranky;

final class FernandoOlmos extends Engineer
{
    public array $roles = [
        'AI Agents & Automation',
        'Senior Software Engineer',
        'Full Stack & Back-End (PHP / Laravel)',
        'Technical Lead',
        'Software Architecture',
    ];

    public string $modalidad = 'Remoto e híbrido · Estado de México';

    public function stack(): array
    {
        return [
            'backend'  => ['PHP 8', 'Laravel', 'FrankenPHP', 'Octane', 'CakePHP', 'Python'],
            'datos'    => ['MySQL', 'PostgreSQL', 'Redis', 'Kafka', 'Docker', 'Cloudflare'],
            'frontend' => ['Vue.js', 'Inertia', 'React', 'React Native', 'Expo', 'TypeScript'],
            'ia'       => ['Groq', 'OpenAI Codex', 'Claude', 'Antigravity', 'agentes'],
            'calidad'  => ['TDD', 'PHPUnit', 'Playwright', 'Locust', 'Sentry', 'Grafana'],
        ];
    }

    public function principios(): array
    {
        return [
            'Arquitectura escalable y decisiones respaldadas con métricas reales.',
            'Cultura de testing: TDD, pruebas unitarias, de contrato, humo HTTP y carga.',
            'Cultura AI-First con roles desacoplados: canonizar, implementar y validar con evidencia.',
            'Aislamiento estricto por tenant y cero compromisos en seguridad.',
        ];
    }
}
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

```mermaid
flowchart LR
  I["📋 Issue"] --> C["🔎 Canonizador<br/>Groq · criterios"]
  C --> W["🛠️ Implementador<br/>Codex · entorno aislado"]
  W --> V["✅ Validador<br/>Antigravity / Claude"]
  V -.->|Ajustes| W
  V -->|PASS + evidencia| D["🚀 Entrega verificada"]
```

| Frente | Cómo lo aplico |
|---|---|
| **Orbi Code Agents (CLI propio)** | Orquestador local reutilizable en 3 etapas desacopladas (`CanonicalIssue.json` → `ImplementationResult.json` → `PASS / FAIL / NEEDS-HUMAN`). Lee el `AGENTS.md` del repositorio objetivo, trabaja en entornos aislados y guarda evidencia de cada ejecución. |
| **Flujo AI-First en EnviaFlores** | Impulsé la adopción de un flujo donde agentes con **Groq** verifican y estructuran incidencias, **Codex** implementa cambios y agentes validadores revisan el código y ejecutan pruebas; además de **Claude** para pruebas de humo HTTP y escenarios de carga en **Locust**. |
| **Adaptación multi-agente de herramientas** | Adapté la herramienta de producción de videos animados (originalmente para Claude) para operar también con **Codex** y **Antigravity** en Windows, con estilos personalizados y renderizado por partes. |
| **IA integrada en productos reales** | **Radar Mazahua** (redacción asistida con Groq + publicación con Muse), **Orbi CV** (agente conversacional ATS por WhatsApp y Telegram) y Copilot con límites de tokens y guardrails en **ISP**. |

---

## 🛠️ Stack técnico

<p>
  <img src="https://skillicons.dev/icons?i=php,laravel,py,django,flask,java,nodejs&theme=dark" alt="Back-End: PHP, Laravel, Python, Django, Flask, Java, Node.js" /><br/>
  <img src="https://skillicons.dev/icons?i=ts,js,vue,react,angular,tailwind&theme=dark" alt="Front-End y móvil: TypeScript, JavaScript, Vue.js, React, React Native, Angular, Tailwind CSS" /><br/>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,redis,kafka,docker,cloudflare,git,githubactions&theme=dark" alt="Datos e infraestructura: MySQL, PostgreSQL, Redis, Kafka, Docker, Cloudflare, Git, GitHub Actions" /><br/>
  <img src="https://skillicons.dev/icons?i=grafana,sentry,godot&theme=dark" alt="Observabilidad y motores: Grafana, Sentry, Godot" />
</p>

**IA, testing y arquitectura:**

![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square&logoColor=white)
![OpenAI Codex](https://img.shields.io/badge/OpenAI_Codex-0F172A?style=flat-square&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-14B8A6?style=flat-square&logoColor=white)
![FrankenPHP + Octane](https://img.shields.io/badge/FrankenPHP_%2B_Octane-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![React Native + Expo](https://img.shields.io/badge/React_Native_%2B_Expo-0EA5E9?style=flat-square&logo=react&logoColor=white)
![TDD + PHPUnit](https://img.shields.io/badge/TDD_%2B_PHPUnit-10B981?style=flat-square&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Locust](https://img.shields.io/badge/Locust-F59E0B?style=flat-square&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)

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

Fork privado ([`videos-animados-2d-app`](https://github.com/FerFranky/videos-animados-2d-app)) que adapta una herramienta originalmente diseñada para Claude, permitiéndole operar también con **Codex** y **Antigravity** en Windows, con generación por partes, recuperación de tomas de IA y nuevos estilos visuales (incluido terror).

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
      <a href="https://radarmazahua.com/"><img src="assets/radar-mazahua.jpg" alt="Radar Mazahua en producción" /></a>
      <h3>📰 <a href="https://radarmazahua.com/">Radar Mazahua</a> · En producción</h3>
      <p>Plataforma regional de noticias en <b>monolito modular Laravel</b>. Ingiere fuentes RSS, redacta notas asistidas con <b>Groq</b> y automatiza la publicación con el agente <b>Muse</b>.</p>
      <sub><code>Laravel</code> <code>Groq</code> <code>RSS</code> <code>Muse</code> <code>Docker</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://cv.orbi-space.com/"><img src="assets/orbi-cv.jpg" alt="Orbi CV en beta" /></a>
      <h3>📄 <a href="https://cv.orbi-space.com/">Orbi CV</a> · En beta</h3>
      <p>Micro-SaaS con <b>arquitectura hexagonal estricta (PHP 8.3+)</b>. Recopila la trayectoria del usuario por <b>WhatsApp y Telegram</b> (texto o notas de voz) y genera CVs optimizados para filtros ATS con <b>Groq</b> y pagos con Mercado Pago.</p>
      <sub><code>PHP 8.3</code> <code>Hexagonal</code> <code>Groq</code> <code>WhatsApp/Telegram</code> <code>Mercado Pago</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://play.google.com/store/apps/details?id=com.ferfranky.foodballgo"><img src="assets/foodball-site.jpg" alt="Foodball Go — videojuego publicado en Google Play" /></a>
      <h3>⚽ <a href="https://play.google.com/store/apps/details?id=com.ferfranky.foodballgo">Foodball Go</a> · Google Play</h3>
      <p>Videojuego arcade de fútbol desarrollado en <b>Godot 4</b> con asistencia de agentes de IA. <b>Publicado en <a href="https://play.google.com/store/apps/details?id=com.ferfranky.foodballgo">Google Play</a></b> y recibiendo actualizaciones activas (<a href="https://ferfranky.github.io/foodball-go-site/">sitio oficial ↗</a>).</p>
      <sub><code>Godot 4</code> <code>GDScript</code> <code>Android</code> <code>AI-Assisted</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://play.google.com/store/apps/details?id=com.ferfrankydev.geotracex"><img src="assets/geotracex-feature.png" alt="GeoTraceX — app Android en Google Play" /></a>
      <h3>📍 <a href="https://play.google.com/store/apps/details?id=com.ferfrankydev.geotracex">GeoTraceX</a> · Google Play</h3>
      <p>App Android publicada en Google Play para medir terrenos en campo mediante GPS. Dibuja el plano interactivo, registra coordenadas y calcula <b>área y perímetro en tiempo real</b>.</p>
      <sub><code>React Native</code> <code>Expo</code> <code>GPS</code> <code>Android</code></sub>
    </td>
  </tr>
</table>

- **⚙️ Orbi Code Agents** *(privado)* · CLI reutilizable para canonizar, implementar con Codex y validar incidencias de GitHub en entornos aislados con evidencia.
- **🧱 [Clean Architecture Example](https://github.com/FerFranky/clean-architecture-example)** *(público)* · Ejemplo en Laravel con casos de uso, interfaces, repositorios e inyección de dependencias.

---

## 🧭 Trayectoria

```mermaid
timeline
    2019 : Independiente · Soluciones a medida en PHP y Java, puntos de venta
    2020 : Kasu · Desarrollador Laravel en aplicaciones financieras y APIs
    2021 : Panamotors Trucks · Líder técnico de 3 devs · ERP en React
         : Incognitrade · Panel Vue.js + app móvil (Ionic/Angular → React Native)
    2023 : Afirma Solutions · Backend Lead en microservicios Laravel + Zoom + Keycloak
    2024 : EnviaFlores.com · Full Stack · Migración CakePHP → Laravel, Kafka, TDD y AI-First
    2026 : Plataformas SaaS multi-tenant (ISP, POS), Aurora Mobile y Orbi Code Agents
```

- **EnviaFlores.com** · Desarrollador Full Stack · *Jul 2024 – Nov 2026* — Migración de carrito y backend de ventas de alta concurrencia (CakePHP → Laravel + FrankenPHP + Octane), optimización **3–4 s → 600–800 ms** (MySQL, Redis, Kafka), cultura de testing (TDD, Locust, Sentry/Grafana), cultura AI-First (Groq, Codex, Claude) y propuestas arquitectónicas clave.
- **Afirma Solutions** · Desarrollador Full Stack · *Sep 2023 – Jul 2024* — Liderazgo backend de plataforma de cursos en microservicios PHP/Laravel, integración de Zoom, MySQL, PostgreSQL, Keycloak y Docker.
- **Panamotors Trucks** · Líder Técnico · *Feb 2021 – Sep 2023* — Liderazgo de 3 desarrolladores, ERP automotriz en React; en el proyecto externo **Incognitrade** desarrollé la plataforma de cursos/panel en Vue.js y lideré su app móvil en dos versiones (Ionic/Angular y React Native, distribución fuera de tiendas); integraciones con Conekta, Stripe, Mercado Pago y PayPal.
- **Kasu** · Desarrollador Laravel · *May 2020 – Abr 2022* — Aplicaciones financieras y APIs internas.
- **Independiente** · Desarrollador de Software · *Feb 2019 – May 2020* — Soluciones a medida en PHP y Java y sistemas de punto de venta.

---

## 🎓 Formación, certificaciones y publicación científica

- **Ingeniería en Sistemas Computacionales** · Tecnológico de Estudios Superiores de Jocotitlán (2014 – 2018) · Especialidad en Redes de Computadoras y Sistemas Distribuidos.
- 📄 **Publicación científica (2019):** Coautor de [*"Clasificador de plantas medicinales por medio de Deep Learning"*](https://rcs.cic.ipn.mx/2019_148_7/Clasificador%20de%20plantas%20medicinales%20por%20medio%20de%20Deep%20Learning.pdf), *Research in Computing Science*, 148(7), pp. 65–78, 2019 — clasificación de imágenes con redes neuronales convolucionales (CNN).
- **Certificaciones verificadas (Google / Coursera / Credly, 2026):**
  - [Google AI Fundamentals — Badge Credly ↗](https://www.credly.com/go/XhqW9sI8) · [Certificado Coursera ↗](https://coursera.org/verify/AG55MJLBY2KK)
  - [Google AI for Research and Insights ↗](https://coursera.org/verify/RYTLR2YIPVD4) · [Google AI for Brainstorming and Planning ↗](https://coursera.org/verify/BH32BXGX9D8V)
  - [Google AI for Writing and Communicating ↗](https://coursera.org/verify/0W949XOCIDCJ) · [Google AI for Content Creation ↗](https://coursera.org/verify/KDX4NUAV2NAU)
- **Formación complementaria adicional:** Google AI for App Building y Google AI for Data Analysis (Coursera, 2026) · Introduction to GitHub Copilot (Microsoft Learn) · Angular: From Zero to Expert (Udemy, 2024) · Fundamentos de Arquitectura de Software (Platzi, 2022).

---

<details>
<summary><b>🇺🇸 In English · Executive Summary</b></summary>

<br/>

**AI Agents & Automation · Senior Software Engineer · Full Stack & Back-End (PHP / Laravel) · Technical Lead** with **7+ years** building high-concurrency e-commerce backends, multi-tenant SaaS platforms, mobile apps, and AI-First engineering workflows.

- **EnviaFlores.com (Jul 2024 – Nov 2026):** Contributed from inception to production in migrating the high-concurrency sales backend and cart rules from CakePHP to Laravel microservices (FrankenPHP + Octane) ahead of Valentine's Day. Optimized MySQL queries/indexes, introduced selective Redis caching and Kafka async events — **reducing specific processes from 3–4 s to 600–800 ms**. Championed **testing culture** (TDD, Locust load testing, HTTP smoke tests), **AI-First engineering** (Groq, Codex, Claude), and key architectural proposals for scalability.
- **Multi-Tenant SaaS & Mobile:** Built **~90 %** of a multi-tenant **ISP platform** (beta — Laravel 13, Vue 3, Spatie Multitenancy, PostgreSQL, Redis, Cloudflare, Playwright E2E), contributed to a multi-tenant **POS** and its React Native base, and am developing the **Aurora Trading** mobile app in React Native / TypeScript.
- **Leadership & Earlier Work:** Led a team of 3 developers at **Panamotors Trucks** (React automotive ERP + Incognitrade Vue.js course platform and Ionic/React Native mobile apps) and led Laravel microservices backend with Zoom & Keycloak at **Afirma Solutions (Sep 2023 – Jul 2024)**.
- **AI Products & Research:** Creator of **Orbi Code Agents** (3-stage CLI orchestrator), **Radar Mazahua** (production), **Orbi CV** (beta, hexagonal PHP 8.3), **Foodball Go** & **GeoTraceX** (Google Play), and co-author of a [**2019 Deep Learning CNN paper**](https://rcs.cic.ipn.mx/2019_148_7/Clasificador%20de%20plantas%20medicinales%20por%20medio%20de%20Deep%20Learning.pdf) (*Research in Computing Science*, 148(7), pp. 65–78).

</details>

<div align="center">

### 📫 ¿Platicamos?

**Disponible para oportunidades remotas e híbridas** como Senior Software Engineer, AI Agents / Automation Engineer, Back-End / Full Stack o Technical Lead.

[![Portafolio](https://img.shields.io/badge/Explorar_Portafolio_Interactivo-14B8A6?style=for-the-badge&logo=githubpages&logoColor=white)](https://ferfranky.github.io/)
[![LinkedIn](https://img.shields.io/badge/Conectar_en_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fernando-olmos-lovera-09547b183/)
[![Email](https://img.shields.io/badge/Escribir_Correo-0EA5E9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fol9602@gmail.com)

<sub>Estado de México · Español nativo · Inglés técnico · <a href="mailto:fol9602@gmail.com">fol9602@gmail.com</a></sub>

</div>
