---
theme: apple-basic
title: Auditoría de Sistemas
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: fade
mdc: true
fonts:
  sans: "Inter"
  serif: "Inter"
  mono: "JetBrains Mono"
controls: false
hideInToc: true
remoteAssets: false
selectable: false
record: false
---

<div class="cover">
  <div class="cover-eyebrow">Para futuras ingenieras de sistemas</div>
  <h1 class="cover-title">Auditoría de Sistemas</h1>
  <div class="cover-subtitle">Una carrera que combina tecnología, riesgo y mucha curiosidad</div>
  <div class="cover-author">
    <div class="author-name">Tamy Chacón</div>
    <a href="https://www.linkedin.com/in/tamychacon" target="_blank" class="author-link">
      <carbon:logo-linkedin /> linkedin.com/in/tamychacon
    </a>
  </div>
</div>

<style>
.cover { display: flex; flex-direction: column; align-items: center; justify-content: center; height: 100%; gap: 1rem; padding: 1rem 2rem; }
.cover-eyebrow { text-transform: uppercase; letter-spacing: 0.25em; font-size: 0.8rem; color: #3b82f6; font-weight: 600; }
.cover-title { font-size: 4.5rem; font-weight: 800; letter-spacing: -0.02em; margin: 0; padding: 0.2em 0; color: #0f172a; line-height: 1.15; overflow: visible; }
.cover-subtitle { font-size: 1.3rem; color: #475569; max-width: 720px; text-align: center; line-height: 1.5; }
.cover-author { margin-top: 2rem; display: flex; flex-direction: column; align-items: center; gap: 0.5rem; }
.author-name { font-weight: 600; font-size: 1.1rem; }
.author-link { color: #0a66c2; display: flex; align-items: center; gap: 0.5rem; text-decoration: none; }
.author-link:hover { text-decoration: underline; }
</style>

---

# Hola, soy Tamy

<div class="profile-layout">

<div class="profile-left">
  <img src="/tamy.jpg" class="profile-photo" alt="Tamy Chacón" />
  <a href="https://www.linkedin.com/in/tamychacon" target="_blank" class="profile-link">
    <carbon:logo-linkedin /> linkedin.com/in/tamychacon
  </a>
</div>

<div class="profile-right">

<p class="profile-intro"><strong>Auditora Senior de TI</strong> con experiencia en auditorías de sistemas, en distintas industrias.</p>

<div class="career-grid">
  <div class="career-card career-external">
    <div class="career-tag">AUDITORÍA EXTERNA</div>
    <div class="career-name">PwC</div>
    <div class="career-detail">Los sectores</div>
  </div>
  <div class="career-card career-internal">
    <div class="career-tag career-tag-green">AUDITORÍA INTERNA</div>
    <div class="career-name">Banco de Crédito del Perú</div>
    <div class="career-detail">Auditora Senior de TI en Riesgos de Inversión, perfil Data </div>
  </div>
</div>

<div class="profile-meta">
  <div class="meta-block">
    <div class="meta-label">Marcos que aplico</div>
    <div class="badges">
      <span class="badge">ISA</span>
      <span class="badge">PCAOB</span>
      <span class="badge">ISO 27001</span>
      <span class="badge">COBIT</span>
      <span class="badge">COSO</span>
    </div>
  </div>
  <div class="meta-block">
    <div class="meta-label">Lo que estoy aprendiendo</div>
    <div class="badges">
      <span class="badge badge-soft">Certificación CISA</span>
      <span class="badge badge-soft">Auditoría de IA</span>
      <span class="badge badge-soft">Maestría en Finanzas</span>
    </div>
  </div>
</div>

</div>

</div>

<style>
.profile-layout { display: grid; grid-template-columns: 280px 1fr; gap: 2.5rem; align-items: start; margin-top: 0.5rem; }
.profile-left { display: flex; flex-direction: column; align-items: center; gap: 0.85rem; }
.profile-photo { width: 240px; height: 240px; object-fit: cover; border-radius: 50%; box-shadow: 0 20px 40px -20px rgba(0,0,0,0.35); border: 5px solid white; }
.profile-link { display: flex; align-items: center; gap: 0.4rem; color: #0a66c2; font-size: 0.85rem; text-decoration: none; }
.profile-link:hover { text-decoration: underline; }
.profile-intro { font-size: 1.05rem; color: #334155; line-height: 1.6; margin: 0 0 1.25rem 0; }
.career-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0.85rem; margin-bottom: 1.25rem; }
.career-card { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1rem; box-shadow: 0 4px 12px -6px rgba(0,0,0,0.08); }
.career-tag { display: inline-block; font-size: 0.65rem; letter-spacing: 0.15em; font-weight: 700; padding: 0.2rem 0.55rem; border-radius: 5px; background: #fef3c7; color: #92400e; margin-bottom: 0.5rem; }
.career-tag-green { background: #dcfce7; color: #166534; }
.career-name { font-weight: 700; font-size: 1.05rem; color: #0f172a; margin-bottom: 0.25rem; }
.career-detail { font-size: 0.8rem; color: #64748b; line-height: 1.4; }
.career-external { border-left: 4px solid #d97706; }
.career-internal { border-left: 4px solid #16a34a; }
.profile-meta { display: flex; flex-direction: column; gap: 0.85rem; }
.meta-block { }
.meta-label { font-size: 0.65rem; letter-spacing: 0.18em; font-weight: 700; color: #64748b; margin-bottom: 0.5rem; }
.badges { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.badge { background: #f1f5f9; border: 1px solid #e2e8f0; padding: 0.3rem 0.75rem; border-radius: 9999px; font-size: 0.78rem; font-weight: 600; color: #334155; }
.badge-soft { background: #eff6ff; border-color: #bfdbfe; color: #1e40af; }
</style>

---

# Externa vs. Interna: ¿qué las diferencia?

<div class="vs-layout">

<div class="vs-card vs-external-card">
  <div class="vs-tag">AUDITORÍA EXTERNA</div>
  <h3>Asegura los EE.FF.</h3>
  <p>Los datos de los estados financieros salen de procesos que soportan aplicaciones.</p>
  <ul>
    <li>Prioriza apps que soportan <strong>EE.FF.</strong></li>
    <li>Foco en <strong>prevención de fraude</strong></li>
    <li>Reporta a accionistas y reguladores</li>
  </ul>
  <div class="vs-logos">
    <div class="logo-pill"><img src="/logos/pwc.svg" alt="PwC" /></div>
    <div class="logo-pill"><img src="/logos/deloitte-1.svg" alt="Deloitte" /></div>
    <div class="logo-pill"><img src="/logos/EY_logo_2019.svg.png" alt="EY" /></div>
    <div class="logo-pill"><img src="/logos/kpmg-logo.svg" alt="KPMG" /></div>
  </div>
  <div class="vs-caption">Las "Big Four" lideran la auditoría externa global</div>
</div>

<div class="vs-card vs-internal-card">
  <div class="vs-tag vs-tag-green">AUDITORÍA INTERNA</div>
  <h3>Asegura los controles internos</h3>
  <p>Cubre cualquier aplicación importante para el proceso, no solo las que soportan EE.FF.</p>
  <ul>
    <li>Foco en <strong>buen funcionamiento y continuidad</strong></li>
    <li>Reporta al Comité de Auditoría</li>
    <li>Aliado del negocio a lo largo del año</li>
  </ul>
  <div class="vs-logos vs-logos-internal">
    <div class="logo-text-pill">Bancos</div>
    <div class="logo-text-pill">Aseguradoras</div>
    <div class="logo-text-pill">Retail</div>
    <div class="logo-text-pill">Tech</div>
  </div>
  <div class="vs-caption">El equipo interno de cada empresa lo ejecuta</div>
</div>

</div>

<style>
.vs-layout { display: grid; grid-template-columns: 1fr 1fr; gap: 1.25rem; margin-top: 0.5rem; }
.vs-card { background: white; border-radius: 16px; padding: 1.5rem; box-shadow: 0 6px 24px -12px rgba(0,0,0,0.15); border: 1px solid #e2e8f0; display: flex; flex-direction: column; }
.vs-external-card { border-top: 4px solid #d97706; }
.vs-internal-card { border-top: 4px solid #16a34a; }
.vs-tag { display: inline-block; font-size: 0.68rem; letter-spacing: 0.18em; font-weight: 700; padding: 0.25rem 0.7rem; border-radius: 6px; background: #fef3c7; color: #92400e; margin-bottom: 0.5rem; align-self: flex-start; }
.vs-tag-green { background: #dcfce7; color: #166534; }
.vs-card h3 { font-size: 1.2rem; margin: 0.25rem 0 0.5rem 0; font-weight: 700; }
.vs-card p { color: #475569; margin: 0 0 0.75rem 0; font-size: 0.92rem; }
.vs-card ul { padding-left: 1.2rem; margin: 0 0 1rem 0; }
.vs-card li { margin-bottom: 0.35rem; font-size: 0.88rem; color: #334155; }
.vs-logos { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.5rem; margin-top: auto; }
.logo-pill { background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 10px; padding: 0.5rem; display: flex; align-items: center; justify-content: center; height: 56px; }
.logo-pill img { max-height: 36px; max-width: 90%; object-fit: contain; }
.logo-text-pill { background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 10px; padding: 0.75rem 0.5rem; display: flex; align-items: center; justify-content: center; height: 56px; font-weight: 700; font-size: 0.85rem; color: #166534; }
.vs-caption { font-size: 0.75rem; color: #64748b; text-align: center; margin-top: 0.6rem; font-style: italic; }
</style>

---

# El enfoque del auditor de sistemas

<div class="approach">

<p class="approach-lead">Hay muchísimas aplicaciones, riesgos y controles.</p>

<p class="approach-body">Auditarlo <strong>todo</strong> es imposible. Por eso el auditor de sistemas <strong>prioriza según su experiencia</strong>: criticidad del proceso, exposición al fraude, complejidad técnica y dependencias externas.</p>

<div class="priority-pills">
  <span class="pill">Criticidad</span>
  <span class="pill">Riesgo</span>
  <span class="pill">Complejidad</span>
  <span class="pill">Dependencias</span>
  <span class="pill">Histórico</span>
</div>

<p class="approach-tip">Spoiler: tu intuición técnica como ingeniera de sistemas vale oro acá.</p>

</div>

<style>
.approach { text-align: center; max-width: 850px; margin: 0 auto; }
.approach-lead { font-size: 1.5rem; font-weight: 700; color: #0f172a; margin-bottom: 1rem; }
.approach-body { font-size: 1.05rem; color: #475569; line-height: 1.7; }
.priority-pills { display: flex; justify-content: center; gap: 0.75rem; margin-top: 2rem; flex-wrap: wrap; }
.pill { background: linear-gradient(135deg, #3b82f6, #1e40af); color: white; padding: 0.5rem 1.25rem; border-radius: 9999px; font-size: 0.85rem; font-weight: 600; box-shadow: 0 4px 12px -4px rgba(59,130,246,0.4); }
.approach-tip { margin-top: 2rem; font-size: 1rem; color: #1e40af; font-style: italic; }
</style>

---

<div class="proceso-slide">

<h1 class="proceso-title">El proceso de Auditoría de Sistemas</h1>

<div class="img-container">
  <img src="/proceso-auditoria-sistemas.jpg" alt="Diagrama del proceso de auditoría de sistemas" />
</div>

<p class="proceso-caption">9 etapas en un ciclo continuo. El <strong>seguimiento</strong> cierra cada auditoría y alimenta la siguiente.</p>

</div>

<style>
.proceso-slide { display: flex; flex-direction: column; height: 100%; padding: 0; margin: -1rem -0.75rem; }
.proceso-title { font-size: 1.5rem !important; margin: 0 0 0.5rem 0 !important; padding: 0 !important; }
.img-container { flex: 1; min-height: 0; display: flex; align-items: center; justify-content: center; }
.img-container img { max-width: 100%; max-height: 100%; object-fit: contain; border-radius: 10px; box-shadow: 0 6px 20px -8px rgba(0,0,0,0.2); border: 1px solid #e2e8f0; }
.proceso-caption { text-align: center; color: #475569; font-size: 0.85rem; margin: 0.5rem 0 0 0; }
</style>

---

# Arquitectura y entendimiento del sistema

<p class="section-lead">Antes de auditar, hay que <strong>entender cómo funciona</strong>. Esto es lo que pido y reviso:</p>

<div class="arch-grid">

<div class="arch-card">
  <img src="/logos/archimate.svg" alt="ArchiMate" class="arch-visual" />
  <h4>Arquitectura empresarial</h4>
  <p>Modelado en <strong>Archi (ArchiMate)</strong>: capas de negocio, aplicación y tecnología.</p>
</div>

<div class="arch-card">
  <div class="arch-icon-wrap"><carbon:network-3 class="arch-icon" style="color:#9333ea" /></div>
  <h4>Topología de red</h4>
  <p>Segmentación, firewalls, zonas DMZ, conexiones con terceros.</p>
</div>

<div class="arch-card">
  <div class="arch-icon-wrap"><carbon:cloud-services class="arch-icon" style="color:#0891b2" /></div>
  <h4>Arquitecturas Cloud</h4>
  <p>Diagramas con servicios <strong>Azure</strong>: VPNs, IAM, balanceadores, BD gestionadas.</p>
</div>

<div class="arch-card">
  <div class="arch-icon-wrap"><carbon:flow class="arch-icon" style="color:#d97706" /></div>
  <h4>Flujos de datos</h4>
  <p>Cómo viaja la información entre aplicaciones, dónde se transforma, dónde se persiste.</p>
</div>

</div>

<style>
.section-lead { color: #475569; margin-bottom: 1.25rem; font-size: 1rem; }
.arch-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1rem; }
.arch-card { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1.25rem; box-shadow: 0 4px 16px -8px rgba(0,0,0,0.08); display: flex; flex-direction: column; }
.arch-visual { height: 50px; width: auto; object-fit: contain; margin-bottom: 0.65rem; align-self: flex-start; }
.arch-icon-wrap { height: 50px; display: flex; align-items: center; margin-bottom: 0.65rem; }
.arch-icon { font-size: 2.25rem; }
.arch-card h4 { font-size: 1rem; font-weight: 700; margin: 0 0 0.4rem 0; color: #0f172a; }
.arch-card p { font-size: 0.85rem; color: #475569; line-height: 1.5; margin: 0; }
</style>

---

# Controles Generales de TI + Terceros

<div class="itgc-section">

<div class="itgc-grid">
  <div class="itgc-card">
    <carbon:user-access class="itgc-icon" />
    <div class="itgc-name">Accesos</div>
    <div class="itgc-desc">Provisión, revisión y baja oportuna de usuarios</div>
  </div>
  <div class="itgc-card">
    <carbon:change-catalog class="itgc-icon" />
    <div class="itgc-name">Cambios</div>
    <div class="itgc-desc">Aprobación, pruebas y pase a producción controlado</div>
  </div>
  <div class="itgc-card">
    <carbon:data-backup class="itgc-icon" />
    <div class="itgc-name">Backups</div>
    <div class="itgc-desc">Frecuencia, custodia y pruebas de restauración</div>
  </div>
  <div class="itgc-card">
    <carbon:recycle class="itgc-icon" />
    <div class="itgc-name">DRP</div>
    <div class="itgc-desc">Plan de recuperación ante desastres con RTO y RPO</div>
  </div>
  <div class="itgc-card">
    <carbon:continuous-deployment class="itgc-icon" />
    <div class="itgc-name">Continuidad</div>
    <div class="itgc-desc">BCP, simulacros y planes de contingencia</div>
  </div>
  <div class="itgc-card">
    <carbon:warning-alt class="itgc-icon" />
    <div class="itgc-name">Incidentes</div>
    <div class="itgc-desc">Detección, escalamiento y resolución oportuna</div>
  </div>
  <div class="itgc-card">
    <carbon:event-schedule class="itgc-icon" />
    <div class="itgc-name">Jobs</div>
    <div class="itgc-desc">Programación, monitoreo y manejo de fallas batch</div>
  </div>
  <div class="itgc-card">
    <carbon:user-role class="itgc-icon" />
    <div class="itgc-name">SoD</div>
    <div class="itgc-desc">Segregación de funciones y conflictos de roles</div>
  </div>
  <div class="itgc-card">
    <carbon:user-multiple class="itgc-icon" />
    <div class="itgc-name">Proveedores</div>
    <div class="itgc-desc">Identificación de críticos y evaluación de riesgo</div>
  </div>
  <div class="itgc-card">
    <carbon:document class="itgc-icon" />
    <div class="itgc-name">Contratos</div>
    <div class="itgc-desc">Cláusulas de seguridad y derecho a auditar</div>
  </div>
  <div class="itgc-card">
    <carbon:meter class="itgc-icon" />
    <div class="itgc-name">SLAs</div>
    <div class="itgc-desc">Cumplimiento, métricas y penalidades acordadas</div>
  </div>
  <div class="itgc-card">
    <carbon:rule class="itgc-icon" />
    <div class="itgc-name">Cumplimiento</div>
    <div class="itgc-desc">Regulatorio aplicable y certificaciones del tercero</div>
  </div>
</div>

</div>

<style>
.itgc-section { margin-top: 0.5rem; }
.itgc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.75rem; }
.itgc-card { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 0.85rem 0.85rem; display: flex; flex-direction: column; align-items: flex-start; gap: 0.3rem; box-shadow: 0 2px 8px -4px rgba(0,0,0,0.06); }
.itgc-card .itgc-icon { font-size: 1.5rem; color: #3b82f6; }
.itgc-name { font-weight: 700; font-size: 0.95rem; color: #0f172a; }
.itgc-desc { font-size: 0.75rem; color: #64748b; line-height: 1.4; }
</style>

---

# Infraestructura y Seguridad

<div class="infra-section">

<div class="logo-row">
  <div class="logo-tile">
    <img src="/logos/Microsoft_Azure.svg.png" alt="Azure" />
    <span>Azure</span>
  </div>
  <div class="logo-tile">
    <img src="/logos/vault-enterprise.svg" alt="HashiCorp Vault" />
    <span>HashiCorp Vault</span>
  </div>
  <div class="logo-tile">
    <div class="logo-icon-wrap"><carbon:firewall style="color:#F38020" /></div>
    <span>Firewall</span>
  </div>
  <div class="logo-tile">
    <div class="logo-icon-wrap"><carbon:data-base style="color:#4169E1" /></div>
    <span>Bases de datos</span>
  </div>
</div>

<div class="infra-grid">
  <div class="infra-block">
    <div class="infra-label">PLATAFORMA Y RED</div>
    <ul>
      <li><strong>Azure</strong> — IAM, recursos, políticas, NSGs</li>
      <li><strong>Firewall</strong> — reglas, segmentación, logs</li>
      <li><strong>Bases de datos</strong> — accesos, cifrado, auditoría</li>
      <li><strong>Almacenamiento</strong> — clasificación, retención</li>
    </ul>
  </div>
  <div class="infra-block">
    <div class="infra-label">SECRETOS Y APIs</div>
    <ul>
      <li><strong>HashiCorp Vault</strong> — gestión de secretos</li>
      <li><strong>APIs</strong> — autenticación, throttling</li>
      <li><strong>Endpoints</strong> — protección y parches</li>
      <li>Cifrado <strong>en tránsito</strong> y <strong>en reposo</strong></li>
    </ul>
  </div>
</div>

</div>

<style>
.logo-row { display: flex; justify-content: center; gap: 1rem; margin-bottom: 1.25rem; flex-wrap: wrap; }
.logo-tile { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 0.75rem 1rem; display: flex; align-items: center; gap: 0.6rem; box-shadow: 0 2px 8px -4px rgba(0,0,0,0.06); }
.logo-tile img { width: 32px; height: 32px; object-fit: contain; }
.logo-icon-wrap { width: 32px; height: 32px; display: flex; align-items: center; justify-content: center; }
.logo-icon-wrap svg { font-size: 1.75rem; }
.logo-tile span { font-weight: 600; font-size: 0.9rem; }
.infra-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.25rem; }
.infra-block { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1.25rem; box-shadow: 0 2px 8px -4px rgba(0,0,0,0.06); }
.infra-label { font-size: 0.7rem; letter-spacing: 0.2em; color: #64748b; font-weight: 700; margin-bottom: 0.65rem; }
.infra-block ul { padding-left: 1.2rem; margin: 0; }
.infra-block li { font-size: 0.9rem; margin-bottom: 0.4rem; color: #334155; }
</style>

---

# Monitoreo y Vulnerabilidades

<div class="monitor-grid">

<div class="monitor-card">
  <img src="/logos/logo-qualys-1.svg" alt="Qualys" class="monitor-logo" />
  <h4>Qualys</h4>
  <ul>
    <li>Escaneo de <strong>vulnerabilidades</strong></li>
    <li>Inventario de activos</li>
    <li>Priorización por CVSS</li>
    <li>Tendencia de remediación</li>
  </ul>
</div>

<div class="monitor-card">
  <img src="/logos/Grafana_logo.svg.png" alt="Grafana" class="monitor-logo" />
  <h4>Grafana</h4>
  <ul>
    <li>Dashboards de <strong>monitoreo</strong></li>
    <li>Métricas de disponibilidad</li>
    <li>Alertas operativas</li>
    <li>Visualización de SLAs</li>
  </ul>
</div>

<div class="monitor-card">
  <div class="monitor-icon"><carbon:security style="color:#9333ea; font-size: 2.5rem" /></div>
  <h4>Ethical Hacking</h4>
  <ul>
    <li>Informes de <strong>pentest</strong></li>
    <li>Hallazgos críticos</li>
    <li>Validación de remediación</li>
    <li>Reincidencia detectada</li>
  </ul>
</div>

</div>

<style>
.monitor-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.25rem; margin-top: 1rem; }
.monitor-card { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1.25rem; box-shadow: 0 2px 8px -4px rgba(0,0,0,0.06); }
.monitor-logo { width: auto; height: 36px; object-fit: contain; margin-bottom: 0.5rem; align-self: flex-start; display: block; }
.monitor-icon { margin-bottom: 0.5rem; height: 40px; display: flex; align-items: center; }
.monitor-card h4 { font-size: 1.1rem; font-weight: 700; margin: 0 0 0.65rem 0; }
.monitor-card ul { padding-left: 1.2rem; margin: 0; }
.monitor-card li { font-size: 0.88rem; margin-bottom: 0.35rem; color: #334155; }
</style>

---

# Aplicaciones Empresariales

<p class="section-lead">Aplicaciones críticas que he auditado en distintos sectores:</p>

<div class="apps-grid">

<div class="app-card">
  <img src="/logos/SAP_2011_logo.svg.png" alt="SAP" />
  <div class="app-name">SAP</div>
  <div class="app-sector">ERP global</div>
</div>

<div class="app-card">
  <img src="/logos/Bloomberg-Symbol.png" alt="Bloomberg" />
  <div class="app-name">Bloomberg</div>
  <div class="app-sector">Datos financieros</div>
</div>

<div class="app-card">
  <div class="app-logo-text" style="background: linear-gradient(135deg, #059669, #34d399);">C</div>
  <div class="app-name">Calypso</div>
  <div class="app-sector">Trading & Finance</div>
</div>

<div class="app-card">
  <div class="app-logo-text" style="background: linear-gradient(135deg, #dc2626, #f87171);">$</div>
  <div class="app-name">LBTR — BCRP</div>
  <div class="app-sector">Pagos en tiempo real</div>
</div>

</div>

<p class="apps-note"><strong>Lo que reviso:</strong> controles aplicativos, SoD, accesos, transportes/cambios, jobs, integraciones, logs de transacciones críticas.</p>

<style>
.apps-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1rem; margin-top: 0.5rem; max-width: 900px; margin-left: auto; margin-right: auto; }
.app-card { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1rem 0.5rem; text-align: center; box-shadow: 0 4px 12px -6px rgba(0,0,0,0.08); display: flex; flex-direction: column; align-items: center; gap: 0.5rem; }
.app-card img { width: 60px; height: 38px; object-fit: contain; }
.app-logo-text { width: 60px; height: 38px; border-radius: 8px; color: white; display: flex; align-items: center; justify-content: center; font-weight: 800; font-size: 1.4rem; }
.app-name { font-weight: 700; font-size: 0.92rem; color: #0f172a; }
.app-sector { font-size: 0.75rem; color: #64748b; }
.apps-note { background: #eff6ff; border-left: 3px solid #3b82f6; padding: 0.85rem 1rem; border-radius: 8px; margin-top: 1.25rem; font-size: 0.92rem; color: #1e3a8a; }
</style>

---

# Herramientas de Auditoría TI

<div class="tools-grid">

<div class="tool-card">
  <img src="/logos/python.svg" alt="Python" />
  <div class="tool-name">Python</div>
  <div class="tool-desc">Automatización, análisis de logs, pruebas masivas</div>
</div>

<div class="tool-card">
  <img src="/logos/Alteryx-Icon-Logo-Vector.svg-.png" alt="Alteryx" />
  <div class="tool-name">Alteryx</div>
  <div class="tool-desc">ETL visual, pruebas analíticas, flujos repetibles</div>
</div>

<div class="tool-card">
  <img src="/logos/Databricks-Emblem.png" alt="Databricks" />
  <div class="tool-name">Databricks</div>
  <div class="tool-desc">Plataforma de datos y analítica avanzada</div>
</div>

<div class="tool-card">
  <img src="/logos/Microsoft_Power_Platform_logo.svg.png" alt="Power Platform" />
  <div class="tool-name">Power Platform</div>
  <div class="tool-desc">Dashboards, automatización y apps low-code</div>
</div>

</div>

<div class="tools-quote">"Los datos crudos cuentan una historia; nuestra labor es hacerla auditable."</div>

<style>
.tools-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1.25rem; margin-top: 1.5rem; max-width: 900px; margin-left: auto; margin-right: auto; }
.tool-card { background: white; border: 1px solid #e2e8f0; border-radius: 14px; padding: 1.5rem 1.25rem; text-align: center; box-shadow: 0 4px 16px -8px rgba(0,0,0,0.08); display: flex; flex-direction: column; align-items: center; gap: 0.6rem; }
.tool-card img { width: 64px; height: 64px; object-fit: contain; }
.tool-name { font-size: 1.05rem; font-weight: 700; }
.tool-desc { font-size: 0.8rem; color: #64748b; line-height: 1.5; }
.tools-quote { text-align: center; font-style: italic; color: #64748b; margin-top: 2rem; }
</style>

---

# Laboratorio de Ciberseguridad

<p class="section-lead">Tipos de herramientas que se usan en un lab de ciberseguridad (como el del BCP):</p>

<div class="cyber-grid">

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:network-3 style="color:#3b82f6" /></div>
  <h4>Análisis de tráfico</h4>
  <p>Captura y análisis profundo de paquetes en red.</p>
  <div class="cyber-tag">Network Analyzers</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:search style="color:#d97706" /></div>
  <h4>Escáneres de vulnerabilidades</h4>
  <p>Identificación automatizada de fallas en sistemas y apps.</p>
  <div class="cyber-tag">Vulnerability Scanners</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:debug style="color:#dc2626" /></div>
  <h4>Pentest de aplicaciones</h4>
  <p>Interceptación y manipulación de tráfico HTTP/S.</p>
  <div class="cyber-tag">Web App Pentest Suites</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:locked style="color:#7c3aed" /></div>
  <h4>Análisis forense</h4>
  <p>Reconstrucción de incidentes y evidencia digital.</p>
  <div class="cyber-tag">Forensics Toolkits</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:password style="color:#16a34a" /></div>
  <h4>Pruebas de credenciales</h4>
  <p>Validación de contraseñas y autenticación.</p>
  <div class="cyber-tag">Password Auditors</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:earth style="color:#0891b2" /></div>
  <h4>OSINT</h4>
  <p>Recolección de inteligencia de fuentes abiertas.</p>
  <div class="cyber-tag">OSINT Tools</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:dashboard style="color:#ec4899" /></div>
  <h4>SIEM y correlación</h4>
  <p>Centralización de logs y detección de eventos.</p>
  <div class="cyber-tag">SIEM Platforms</div>
</div>

<div class="cyber-cat">
  <div class="cyber-icon-wrap"><carbon:virtual-machine style="color:#ca8a04" /></div>
  <h4>Sandboxing</h4>
  <p>Análisis de malware en entornos aislados.</p>
  <div class="cyber-tag">Malware Sandboxes</div>
</div>

</div>

<style>
.cyber-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 0.85rem; margin-top: 0.5rem; }
.cyber-cat { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1rem; box-shadow: 0 2px 8px -4px rgba(0,0,0,0.06); display: flex; flex-direction: column; gap: 0.35rem; }
.cyber-icon-wrap { height: 32px; display: flex; align-items: center; }
.cyber-icon-wrap svg { font-size: 1.75rem; }
.cyber-cat h4 { font-size: 0.92rem; font-weight: 700; margin: 0; color: #0f172a; }
.cyber-cat p { font-size: 0.78rem; color: #475569; margin: 0; line-height: 1.45; }
.cyber-tag { font-size: 0.68rem; letter-spacing: 0.08em; font-weight: 700; color: #3b82f6; background: #eff6ff; padding: 0.2rem 0.5rem; border-radius: 5px; align-self: flex-start; margin-top: 0.25rem; }
</style>

---

<div class="future-slide">

<div class="future-eyebrow">EL FUTURO</div>
<h1 class="future-title">El auditor de sistemas del futuro</h1>

<p class="future-lead">La auditoría ya no es solo revisar papeles.</p>

<div class="future-pillars">
  <div class="future-pillar"><div class="fp-icon"><carbon:diagram style="color:#3b82f6" /></div><span>Entender arquitecturas</span></div>
  <div class="future-pillar"><div class="fp-icon"><carbon:continuous-deployment style="color:#16a34a" /></div><span>Asegurar continuidad</span></div>
  <div class="future-pillar"><div class="fp-icon"><carbon:checkmark-outline style="color:#d97706" /></div><span>Calidad de datos</span></div>
  <div class="future-pillar"><div class="fp-icon"><carbon:settings-services style="color:#7c3aed" /></div><span>Automatizar controles</span></div>
  <div class="future-pillar"><div class="fp-icon"><carbon:cognitive style="color:#ec4899" /></div><span>Incluso usando IA</span></div>
</div>

<p class="future-final">El auditor del futuro <strong>no compite con la IA: la audita y la usa</strong>.</p>

</div>

<style>
.future-slide { max-width: 1000px; margin: 0 auto; }
.future-eyebrow { text-transform: uppercase; letter-spacing: 0.25em; font-size: 0.8rem; color: #3b82f6; font-weight: 600; margin-bottom: 0.5rem; }
.future-title { font-size: 3rem; font-weight: 800; margin: 0 0 1rem 0; letter-spacing: -0.02em; color: #0f172a; line-height: 1.2; }
.future-lead { font-size: 1.25rem; color: #475569; margin-bottom: 2rem; }
.future-pillars { display: grid; grid-template-columns: repeat(5, 1fr); gap: 0.75rem; margin: 1.5rem 0; }
.future-pillar { background: white; border: 1px solid #e2e8f0; border-radius: 12px; padding: 1rem 0.5rem; display: flex; flex-direction: column; align-items: center; gap: 0.5rem; box-shadow: 0 2px 8px -4px rgba(0,0,0,0.06); }
.fp-icon { height: 32px; display: flex; align-items: center; }
.fp-icon svg { font-size: 1.75rem; }
.future-pillar span { font-size: 0.8rem; font-weight: 600; text-align: center; color: #334155; }
.future-final { font-size: 1.1rem; color: #1e40af; margin-top: 1.5rem; }
</style>

---

<div class="thanks-wrapper">
<div class="thanks-content">

<h1 class="thanks-title">Gracias</h1>

<p class="thanks-sub">¿Conversamos? Las preguntas son bienvenidas</p>

<div class="thanks-card">
<img src="/tamy.jpg" class="thanks-photo" alt="Tamy Chacón" />
<div class="thanks-info">
<div class="thanks-name">Tamy Chacón</div>
<div class="thanks-role">Auditora Senior de TI · BCP</div>
<a href="https://www.linkedin.com/in/tamychacon" target="_blank" class="thanks-link"><carbon:logo-linkedin /> linkedin.com/in/tamychacon</a>
</div>
</div>

</div>
</div>

<style>
.thanks-wrapper { display: flex; align-items: center; justify-content: center; height: 100%; width: 100%; margin: -2.25rem -2.75rem; padding: 2.25rem 2.75rem; }
.thanks-content { display: flex; flex-direction: column; align-items: center; gap: 1rem; text-align: center; }
.thanks-title { font-size: 5rem !important; font-weight: 800; margin: 0; padding: 0.2em 0; color: #0f172a; letter-spacing: -0.02em; line-height: 1.15; }
.thanks-sub { font-size: 1.25rem; color: #475569; margin: 0 0 1.5rem 0; }
.thanks-card { background: white; border: 1px solid #e2e8f0; border-radius: 16px; padding: 1.5rem 2.5rem; box-shadow: 0 10px 30px -10px rgba(0,0,0,0.15); display: flex; flex-direction: row; align-items: center; gap: 1.5rem; }
.thanks-photo { width: 90px !important; height: 90px !important; max-width: 90px !important; max-height: 90px !important; border-radius: 50%; object-fit: cover; border: 3px solid white; box-shadow: 0 4px 12px -4px rgba(0,0,0,0.2); flex-shrink: 0; }
.thanks-info { display: flex; flex-direction: column; align-items: flex-start; gap: 0.25rem; }
.thanks-name { font-size: 1.4rem; font-weight: 700; }
.thanks-role { color: #64748b; }
.thanks-link { color: #0a66c2; display: flex; align-items: center; gap: 0.5rem; margin-top: 0.5rem; font-weight: 600; text-decoration: none; }
.thanks-link:hover { text-decoration: underline; }
</style>
