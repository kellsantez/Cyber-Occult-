<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cyber Occult · Archivo & Círculo</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #09080c;
      --bg-card: #121018;
      --border-subtle: rgba(216, 180, 226, 0.16);
      --accent: #d8a7ca;
      --accent-glow: rgba(216, 167, 202, 0.25);
      --text-main: #f2eef5;
      --text-muted: #9e95a8;
      --font-display: 'Cinzel Decorative', serif;
      --font-script: 'Pinyon Script', cursive;
      --font-body: 'Plus Jakarta Sans', sans-serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background-color: var(--bg-dark);
      color: var(--text-main);
      font-family: var(--font-body);
      line-height: 1.65;
      min-height: 100vh;
      background-image: radial-gradient(circle at 50% 0%, #1d1426 0%, #09080c 65%);
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.2rem 5%;
      border-bottom: 1px solid var(--border-subtle);
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 50;
    }

    .brand {
      font-family: var(--font-display);
      font-size: 1.35rem;
      letter-spacing: 2px;
      color: var(--accent);
    }

    .controls {
      display: flex;
      gap: 0.75rem;
      align-items: center;
      flex-wrap: wrap;
    }

    select, button {
      background: var(--bg-card);
      color: var(--text-main);
      border: 1px solid var(--border-subtle);
      padding: 0.45rem 0.85rem;
      border-radius: 999px;
      font-family: var(--font-body);
      font-size: 0.82rem;
      cursor: pointer;
      transition: 0.25s;
    }

    button:hover, select:hover {
      border-color: var(--accent);
      box-shadow: 0 0 12px var(--accent-glow);
    }

    .hero {
      text-align: center;
      padding: 4.5rem 5% 3rem;
      max-width: 780px;
      margin: 0 auto;
    }

    .hero-script {
      font-family: var(--font-script);
      font-size: 2.4rem;
      color: var(--accent);
      display: block;
      margin-bottom: -0.4rem;
    }

    .hero h1 {
      font-family: var(--font-display);
      font-size: clamp(2rem, 5vw, 3.2rem);
      font-weight: 400;
      letter-spacing: 3px;
      margin-bottom: 1rem;
    }

    .hero p {
      color: var(--text-muted);
      font-size: 1rem;
      max-width: 600px;
      margin: 0 auto 2rem;
    }

    .container {
      max-width: 1050px;
      margin: 0 auto;
      padding: 1rem 5% 5rem;
    }

    .section-title {
      font-family: var(--font-display);
      font-size: 1.2rem;
      letter-spacing: 2px;
      color: var(--accent);
      margin-bottom: 1.5rem;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 0.5rem;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1.5rem;
      margin-bottom: 3.5rem;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 16px;
      padding: 1.6rem;
      position: relative;
      transition: transform 0.25s;
    }

    .card:hover { transform: translateY(-3px); }

    .badge {
      display: inline-block;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      margin-bottom: 0.9rem;
      border: 1px solid var(--accent);
      color: var(--accent);
    }

    .card h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.45rem;
      margin-bottom: 0.6rem;
    }

    .card p {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 1.2rem;
    }

    .locked-overlay {
      background: rgba(9, 8, 12, 0.82);
      backdrop-filter: blur(4px);
      border-radius: 12px;
      padding: 1rem;
      text-align: center;
      border: 1px dashed var(--border-subtle);
      font-size: 0.85rem;
      color: var(--accent);
    }

    .interactions {
      display: flex;
      gap: 1rem;
      font-size: 0.82rem;
      color: var(--text-muted);
      border-top: 1px solid var(--border-subtle);
      padding-top: 0.8rem;
    }

    .founder-panel {
      background: linear-gradient(145deg, #171221, #0f0d14);
      border: 1px solid var(--accent);
      border-radius: 16px;
      padding: 1.5rem;
      margin-bottom: 2.5rem;
      display: none;
    }

    .founder-panel.active { display: block; }

    .panel-row {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      margin-top: 1rem;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">CYBER OCCULT</div>
    <div class="controls">
      <select id="roleSimulator" onchange="updateView()">
        <option value="visitor">Vista: Visitante</option>
        <option value="academic">Vista: Academic Member</option>
        <option value="close">Vista: Close Cyber Member</option>
        <option value="founder">Vista: Fundadora (Editor)</option>
      </select>

      <select id="langSwitcher" onchange="switchLang()">
        <option value="es">ES · Español</option>
        <option value="pt">PT · Português</option>
      </select>
    </div>
  </header>

  <section class="hero">
    <span class="hero-script" id="heroScript">Archivo Digital & Círculo Íntimo</span>
    <h1>CYBER OCCULT</h1>
    <p id="heroDesc">Un espacio privado de estudios profundos, podcasts, simbolismo, tarot y reflexiones curadas por su fundadora.</p>
    <button id="ctaBtn">Solicitar Acceso al Círculo</button>
  </section>

  <main class="container">
    <!-- Panel exclusivo de la Fundadora -->
    <section class="founder-panel" id="founderPanel">
      <span class="badge">Founder Studio · Modo Edición</span>
      <h3>Personalizar Estética del App</h3>
      <div class="panel-row">
        <div>
          <label style="font-size:0.8rem; color:var(--text-muted); display:block;">Tipografía de Títulos</label>
          <select onchange="changeDisplayFont(this.value)">
            <option value="'Cinzel Decorative', serif">Cinzel Decorative (Mística)</option>
            <option value="'Cormorant Garamond', serif">Cormorant Garamond (Editorial)</option>
            <option value="'Pinyon Script', cursive">Pinyon Script (Cursiva Clásica)</option>
          </select>
        </div>
        <div>
          <label style="font-size:0.8rem; color:var(--text-muted); display:block;">Tipografía de Lectura</label>
          <select onchange="changeBodyFont(this.value)">
            <option value="'Plus Jakarta Sans', sans-serif">Plus Jakarta Sans (Limpia)</option>
            <option value="'Cormorant Garamond', serif">Cormorant Garamond (Literaria)</option>
          </select>
        </div>
        <div>
          <label style="font-size:0.8rem; color:var(--text-muted); display:block;">Color de Acento</label>
          <select onchange="changeAccent(this.value)">
            <option value="#d8a7ca">Rosa Etéreo</option>
            <option value="#c9a96e">Oro Antiguo</option>
            <option value="#a8b5e0">Plata Lunar</option>
          </select>
        </div>
      </div>
    </section>

    <h2 class="section-title" id="feedTitle">Publicaciones & Archivos</h2>

    <div class="grid">
      <!-- Post 1: Academic + Close -->
      <article class="card">
        <span class="badge">Academic Member</span>
        <h3>Ep. 04 · Simbolismo y Memoria</h3>
        <p>Ensayo escrito + audio privado analizando arquetipos y estructuras simbólicas en la cultura contemporánea.</p>
        <div id="contentAcademic"></div>
      </article>

      <!-- Post 2: Close Cyber Member -->
      <article class="card">
        <span class="badge">Close Cyber Member</span>
        <h3>Lectura Colectiva & Estudios Ocultos</h3>
        <p>Video análisis completo, tirada de Tarot comentada paso a paso y notas reservadas del círculo íntimo.</p>
        <div id="contentClose"></div>
      </article>

      <!-- Post 3: Perfil de la Fundadora -->
      <article class="card">
        <span class="badge">Diario de la Fundadora</span>
        <h3>Notas de Investigación · Kell Santez</h3>
        <p>Bitácora personal de estudios avanzados, bibliografía recomendada y reflexiones fuera de redes sociales.</p>
        <div id="contentFounder"></div>
      </article>
    </div>
  </main>

  <script>
    const texts = {
      es: {
        heroScript: "Archivo Digital & Círculo Íntimo",
        heroDesc: "Un espacio privado de estudios profundos, podcasts, simbolismo, tarot y reflexiones curadas por su fundadora.",
        ctaBtn: "Solicitar Acceso al Círculo",
        feedTitle: "Publicaciones & Archivos",
        lockAcademic: "🔒 Contenido exclusivo para Academic & Close Members",
        lockClose: "🔒 Exclusivo para Close Cyber Members (Tarot, Videos & Ocultismo)",
        unlocked: "▶ Reproducir Audio / Leer Completo",
        interact: "♡ Me gusta · 💬 Comentar como miembro"
      },
      pt: {
        heroScript: "Arquivo Digital & Círculo Íntimo",
        heroDesc: "Um espaço privado de estudos profundos, podcasts, simbolismo, tarot e reflexões curadas pela fundadora.",
        ctaBtn: "Solicitar Acesso ao Círculo",
        feedTitle: "Publicações & Arquivos",
        lockAcademic: "🔒 Conteúdo exclusivo para Academic & Close Members",
        lockClose: "🔒 Exclusivo para Close Cyber Members (Tarot, Vídeos & Ocultismo)",
        unlocked: "▶ Ouvir Áudio / Ler Completo",
        interact: "♡ Curtir · 💬 Comentar como membro"
      }
    };

    function updateView() {
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cyber Occult · Panel de la Fundadora</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #09080c;
      --bg-card: #121018;
      --bg-input: #191622;
      --border-subtle: rgba(216, 180, 226, 0.18);
      --accent: #d8a7ca;
      --accent-glow: rgba(216, 167, 202, 0.25);
      --text-main: #f2eef5;
      --text-muted: #9e95a8;
      --font-display: 'Cinzel Decorative', serif;
      --font-script: 'Pinyon Script', cursive;
      --font-body: 'Plus Jakarta Sans', sans-serif;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background-color: var(--bg-dark);
      color: var(--text-main);
      font-family: var(--font-body);
      min-height: 100vh;
      background-image: radial-gradient(circle at 50% 0%, #1d1426 0%, #09080c 70%);
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.2rem 5%;
      border-bottom: 1px solid var(--border-subtle);
      position: sticky;
      top: 0;
      background: rgba(9, 8, 12, 0.85);
      backdrop-filter: blur(10px);
      z-index: 20;
    }

    .brand {
      font-family: var(--font-display);
      font-size: 1.2rem;
      letter-spacing: 2px;
      color: var(--accent);
    }

    .header-actions {
      display: flex;
      gap: 0.7rem;
      align-items: center;
    }

    select, input[type="text"], input[type="url"], textarea {
      background: var(--bg-input);
      color: var(--text-main);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 0.65rem 0.9rem;
      font-family: var(--font-body);
      font-size: 0.88rem;
      outline: none;
    }

    select:focus, input:focus, textarea:focus {
      border-color: var(--accent);
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 2.2rem 5% 4rem;
    }

    .top-banner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 2rem;
    }

    .script-sub {
      font-family: var(--font-script);
      font-size: 2rem;
      color: var(--accent);
      display: block;
      margin-bottom: -0.4rem;
    }

    h1 {
      font-family: var(--font-display);
      font-size: 1.7rem;
      font-weight: 400;
      letter-spacing: 2px;
    }

    .tabs {
      display: flex;
      gap: 0.6rem;
      margin-bottom: 2rem;
      flex-wrap: wrap;
    }

    .tab-btn {
      background: var(--bg-card);
      color: var(--text-muted);
      border: 1px solid var(--border-subtle);
      padding: 0.6rem 1.2rem;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.85rem;
      transition: 0.2s;
    }

    .tab-btn.active {
      background: var(--accent);
      color: #09080c;
      border-color: var(--accent);
      font-weight: 600;
    }

    .panel-section { display: none; }
    .panel-section.active { display: block; }

    .grid-2 {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 1.8rem;
    }

    @media (max-width: 820px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 18px;
      padding: 1.6rem;
      margin-bottom: 1.2rem;
    }

    .card h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.4rem;
      color: var(--accent);
      margin-bottom: 1rem;
    }

    .field { margin-bottom: 1rem; }

    label {
      display: block;
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 0.35rem;
    }

    input[type="text"], input[type="url"], textarea, .full-select {
      width: 100%;
    }

    textarea { min-height: 110px; resize: vertical; }

    .btn-primary {
      background: var(--accent);
      color: #09080c;
      border: none;
      border-radius: 999px;
      padding: 0.75rem 1.4rem;
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
      transition: 0.2s;
    }

    .btn-primary:hover {
      box-shadow: 0 0 18px var(--accent-glow);
    }

    .btn-outline {
      background: transparent;
      color: var(--text-main);
      border: 1px solid var(--border-subtle);
      border-radius: 999px;
      padding: 0.45rem 0.95rem;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .btn-outline:hover { border-color: var(--accent); color: var(--accent); }

    .request-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
      padding: 1.1rem;
      background: var(--bg-input);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      margin-bottom: 0.9rem;
    }

    .badge {
      display: inline-block;
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      padding: 0.2rem 0.6rem;
      border-radius: 999px;
      border: 1px solid var(--accent);
      color: var(--accent);
      margin-bottom: 0.35rem;
    }

    .muted { color: var(--text-muted); font-size: 0.84rem; }

    .post-preview {
      border: 1px dashed var(--accent);
      border-radius: 16px;
      padding: 1.4rem;
      background: rgba(216, 167, 202, 0.03);
    }

    .post-preview h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.45rem;
      margin: 0.4rem 0;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">CYBER OCCULT · STUDIO</div>
    <div class="header-actions">
      <select id="langSwitcher" onchange="switchLang()">
        <option value="es">ES · Español</option>
        <option value="pt">PT · Português</option>
        <option value="en">EN · English</option>
      </select>
    </div>
  </header>

  <main class="container">
    <div class="top-banner">
      <div>
        <span class="script-sub" id="tWelcome">Bienvenida, Fundadora</span>
        <h1 id="tMainTitle">Panel de Control & Edición</h1>
      </div>
    </div>

<div class="tabs">
      <button class="tab-btn active" onclick="openTab('tabPublish', this)" id="tTabPublish">✦ Publicar Contenido</button>
      <button class="tab-btn" onclick="openTab('tabMembers', this)" id="tTabMembers">✦ Solicitudes de Acceso (2)</button>
      <button class="tab-btn" onclick="openTab('tabDesign', this)" id="tTabDesign">✦ Editar Estética y Fuentes</button>
    </div> 
    <!-- PESTAÑA 1: PUBLICAR CONTENIDO -->
    <section class="panel-section active" id="tabPublish">
      <div class="grid-2">
        <div class="card">
          <h2 id="tNewPostTitle">Nueva Publicación</h2>
          <form onsubmit="publishPost(event)">
            <div class="field">
              <label id="tLabelLevel">Nivel de Acceso (¿Quién puede verlo?)</label>
              <select id="postTier" class="full-select" onchange="updatePreview()">
                <option value="Academic Member">Academic Member (Estudios, textos y audios)</option>
                <option value="Close Cyber Member">Close Cyber Member (Ocultismo, videos y Tarot)</option>
                <option value="Perfil de la Fundadora">Perfil de la Fundadora (Notas profundas)</option>
              </select>
            </div>

   <div class="field">
              <label id="tLabelPostTitle">Título de la publicación</label>
              <input type="text" id="postTitle" required placeholder="Ej. Arquetipos Lunares y Tarot" oninput="updatePreview()" />
            </div>

   <div class="field">
              <label id="tLabelPostBody">Texto / Ensayo / Notas</label>
              <textarea id="postBody" required placeholder="Escribe aquí tu estudio, reflexión o interpretación..." oninput="updatePreview()"></textarea>
            </div>

  <div class="field">
              <label id="tLabelMedia">Enlace de Video (YouTube No Listado) o Audio (opcional)</label>
              <input type="url" id="postMedia" placeholder="https://youtube.com..." oninput="updatePreview()" />
            </div>

  <button type="submit" class="btn-primary" id="tBtnPublish">Publicar en Cyber Occult</button>
          </form>
        </div>

   <div>
          <div class="card">
            <h2 id="tPreviewHeader">Vista Previa en Vivo</h2>
            <div class="post-preview">
              <span class="badge" id="prevBadge">Academic Member</span>
              <h3 id="prevTitle">Título de tu publicación...</h3>
              <p class="muted" id="prevBody" style="margin-bottom:0.8rem;">El contenido escrito aparecerá aquí con la tipografía elegida.</p>
              <div id="prevMedia" style="font-size:0.8rem; color:var(--accent);"></div>
            </div>
          </div>

  <div class="card">
            <h2 id="tRecentPosts">Publicaciones Recientes</h2>
            <div id="publishedList" class="muted">Aún no has publicado nada en esta sesión.</div>
          </div>
        </div>
      </div>
    </section>
<!-- PESTAÑA 2: APROBAR MIEMBROS -->
    <section class="panel-section" id="tabMembers">
      <div class="card">
        <h2 id="tPendingHeader">Solicitudes Pendientes de Aprobación</h2>
        <div id="requestsContainer">
          <div class="request-item" id="req-1">
            <div>
              <span class="badge">Close Cyber Member</span>
              <p><strong>Camila</strong> · <span class="muted">@camilaluna · camila@email.com</span></p>
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cyber Occult · Archivo, Círculo & Maritza AI</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #09080c;
      --bg-card: #121018;
      --bg-input: #191622;
      --border-subtle: rgba(216, 180, 226, 0.18);
      --accent: #d8a7ca;
      --accent-glow: rgba(216, 167, 202, 0.25);
      --text-main: #f2eef5;
      --text-muted: #9e95a8;
      --font-display: 'Cinzel Decorative', serif;
      --font-script: 'Pinyon Script', cursive;
      --font-body: 'Plus Jakarta Sans', sans-serif;
    }

   * { box-sizing: border-box; margin: 0; padding: 0; }

  body { background-color: var(--bg-dark);
      color: var(--text-main);
      font-family: var(--font-body);
      line-height: 1.65;
      min-height: 100vh;
      background-image: radial-gradient(circle at 50% 0%, #1d1426 0%, #09080c 70%);
    }

   header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1rem 5%;
      border-bottom: 1px solid var(--border-subtle);
      backdrop-filter: blur(12px);
      background: rgba(9, 8, 12, 0.85);
      position: sticky;
      top: 0;
      z-index: 50;
      flex-wrap: wrap;
      gap: 0.8rem;
    }

   .brand {
      font-family: var(--font-display);
      font-size: 1.3rem;
      letter-spacing: 2px;
      color: var(--accent);
      cursor: pointer;
    }

   .controls {
      display: flex;
      gap: 0.6rem;
      align-items: center;
      flex-wrap: wrap;
    }

  select, button, input, textarea {
      background: var(--bg-input);
      color: var(--text-main);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 0.5rem 0.85rem;
      font-family: var(--font-body);
      font-size: 0.84rem;
      outline: none;
      transition: 0.25s;
    }

   select, button { border-radius: 999px; cursor: pointer; }
    button:hover, select:hover { border-color: var(--accent); box-shadow: 0 0 12px var(--accent-glow); }

  .btn-accent {
      background: var(--accent);
      color: #09080c;
      border: none;
      font-weight: 600;
    }

   .nav-bar {
      display: flex;
      justify-content: center;
      gap: 0.6rem;
      padding: 1rem 5%;
      border-bottom: 1px solid var(--border-subtle);
      flex-wrap: wrap;
    }

  .nav-pill {
      background: transparent;
      color: var(--text-muted);
      border: 1px solid transparent;
      padding: 0.45rem 1rem;
      font-size: 0.85rem;
    }

   .nav-pill.active {
      border-color: var(--accent);
      color: var(--accent);
      background: rgba(216, 167, 202, 0.08);
    }

   .view-section { display: none; }
    .view-section.active { display: block; }

   .hero {
      text-align: center;
      padding: 3.5rem 5% 2.5rem;
      max-width: 780px;
      margin: 0 auto;
    }

   .hero-script {
      font-family: var(--font-script);
      font-size: 2.3rem;
      color: var(--accent);
      display: block;
      margin-bottom: -0.4rem;
    }

   .hero h1 {
      font-family: var(--font-display);
      font-size: clamp(2rem, 5vw, 3.1rem);
      font-weight: 400;
      letter-spacing: 3px;
      margin-bottom: 0.8rem;
    }

   .hero p {
      color: var(--text-muted);
      font-size: 0.95rem;
      max-width: 600px;
      margin: 0 auto 1.6rem;
    }

   .container {
      max-width: 1050px;
      margin: 0 auto;
      padding: 1.5rem 5% 4.5rem;
    }

  .section-title {
      font-family: var(--font-display);
      font-size: 1.15rem;
      letter-spacing: 2px;
      color: var(--accent);
      margin-bottom: 1.4rem;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 0.5rem;
    }

   .grid {
    display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 1.4rem;
      margin-bottom: 2.5rem;
    }

   .card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 18px;
      padding: 1.6rem;
    }

   .badge {
      display: inline-block;
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 1.4px;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      margin-bottom: 0.8rem;
      border: 1px solid var(--accent);
      color: var(--accent);
    }

   .card h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.45rem;
      margin-bottom: 0.5rem;
    }

  .card p {
      color: var(--text-muted);
      font-size: 0.88rem;
      margin-bottom: 1rem;
    }

   .locked-overlay {
      background: rgba(9, 8, 12, 0.85);
      border-radius: 12px;
      padding: 0.9rem;
      text-align: center;
      border: 1px dashed var(--border-subtle);
      font-size: 0.82rem;
      color: var(--accent);
    }

  .interactions {
      display: flex;
      gap: 1rem;
      font-size: 0.82rem;
      color: var(--text-muted);
      border-top: 1px solid var(--border-subtle);
      padding-top: 0.8rem;
    }

   /* MARITZA AI CHAT */
    .chat-box {
      max-width: 760px;
      margin: 0 auto;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 20px;
      overflow: hidden;
    }

   .chat-header {
      padding: 1.2rem 1.5rem;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(216, 167, 202, 0.04);
    }

  .chat-messages {
      height: 340px;
      overflow-y: auto;
      padding: 1.4rem;
      display: flex;
      flex-direction: column;
      gap: 0.9rem;
    }

   .msg {
      max-width: 82%;
      padding: 0.85rem 1.1rem;
      border-radius: 16px;
      font-size: 0.88rem;
      line-height: 1.5;
    }

  .msg.maritza {
      background: var(--bg-input);
      border: 1px solid var(--border-subtle);
      align-self: flex-start;
    }

   .msg.user {
      background: var(--accent);
      color: #09080c;
      align-self: flex-end;
      font-weight: 500;
    }

  .chat-input-area {
      display: flex;
      gap: 0.6rem;
      padding: 1rem;
      border-top: 1px solid var(--border-subtle);
    }

  .chat-input-area input {
      flex: 1;
      border-radius: 999px;
      padding: 0.7rem 1.1rem;
    }
 /* FORMS */
    .form-box {
      max-width: 520px;
      margin: 0 auto;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 20px;
      padding: 2rem;
    }

  .field { margin-bottom: 1rem; }
    .field label { display: block; font-size: 0.8rem; color: var(--text-muted); margin-bottom: 0.35rem; }
    .field input, .field textarea, .field select { width: 100%; border-radius: 12px; }
    .hidden { display: none; }
  </style>
</head>
<body>

  <header>
    <div class="brand" onclick="switchView('home')">CYBER OCCULT</div>
    <div class="controls">
    <select id="roleSimulator" onchange="updatePermissions()">
    <option value="visitor">Vista: Visitante</option>
    <option value="academic">Vista: Academic Member</option>
    <option value="close">Vista: Close Cyber Member</option>
        <option value="founder">Vista: Fundadora (Studio)</option>
      </select>

  <select id="langSwitcher" onchange="switchLang()">
       <option value="es">ES · Español</option>
       <option value="pt">PT · Português</option>
        <option value="en">EN · English</option>
      </select>
    </div>
  </header>

  <nav class="nav-bar">
    <button class="nav-pill active" id="navHome" onclick="switchView('home', this)">Archivo & Feed</button>
    <button class="nav-pill" id="navMaritza" onclick="switchView('maritza', this)">✦ Maritza AI</button>
    <button class="nav-pill" id="navAccess" onclick="switchView('access', this)">Solicitar Acceso / Perfil</button>
    <button class="nav-pill hidden" id="navFounder" onclick="switchView('founder', this)">Founder Studio</button>
  </nav>

  <!-- 1. VISTA PRINCIPAL -->
  <section class="view-section active" id="view-home">
    <div class="hero">
      <span class="hero-script" id="heroScript">Archivo Digital & Círculo Íntimo</span>
      <h1>CYBER OCCULT</h1>
      <p id="heroDesc">Neurociencia, espiritualidad, tarot, psicología, arte, estética alternativa y estudios ocultos curados por su fundadora.</p>
      <button class="btn-accent" id="ctaBtn" onclick="switchView('access')">Solicitar Acceso al Círculo</button>
    </div>

  <div class="container">
      <h2 class="section-title" id="feedTitle">Publicaciones & Estudios</h2>
      <div class="grid" id="postsGrid">
        <article class="card">
          <span class="badge">Academic Member</span>
          <h3>Neurociencia de la Manifestación & Simbolismo</h3>
          <p>Ensayo escrito + audio analizando cómo el cerebro procesa arquetipos, atención focalizada y rituales simbólicos.</p>
          <div class="tier-slot" data-tier="academic"></div>
        </article>

  <article class="card">
          <span class="badge">Close Cyber Member</span>
          <h3>Lectura de Tarot & Ocultismo Aplicado</h3>
          <p>Video privado, tirada comentada carta por carta y notas esotéricas reservadas para el círculo íntimo.</p>
          <div class="tier-slot" data-tier="close"></div>
        </article>

  <article class="card">
          <span class="badge">Perfil de la Fundadora</span>
          <h3>Bitácora de Kell Santez · Estética & Psicología</h3>
