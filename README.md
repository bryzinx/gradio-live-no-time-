<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>lookism.com</title>
<style>
  :root {
    --black: #000000;
    --white: #ffffff;
    --gray-100: #f5f5f7;
    --gray-200: #e8e8ed;
    --gray-400: #98989d;
    --gray-600: #6e6e73;
    --gray-800: #1d1d1f;
    --glass-bg: rgba(255,255,255,0.08);
    --glass-border: rgba(255,255,255,0.12);
    --glass-blur: blur(24px) saturate(180%);
    --glass-bg-light: rgba(255,255,255,0.72);
    --glass-blur-light: blur(20px) saturate(180%);
    --radius: 18px;
    --radius-sm: 12px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text', 'Helvetica Neue', Arial, sans-serif;
    background: #000;
    color: #fff;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ── BACKGROUNDS ── */
  .bg-noise {
    position: fixed; inset: 0; z-index: 0; pointer-events: none;
    background:
      radial-gradient(ellipse 80% 50% at 20% 20%, rgba(255,255,255,0.04) 0%, transparent 70%),
      radial-gradient(ellipse 60% 60% at 80% 80%, rgba(255,255,255,0.03) 0%, transparent 70%),
      #000;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    height: 56px;
    background: rgba(0,0,0,0.72);
    backdrop-filter: blur(20px) saturate(180%);
    -webkit-backdrop-filter: blur(20px) saturate(180%);
    border-bottom: 1px solid rgba(255,255,255,0.08);
    display: flex; align-items: center; padding: 0 20px;
    gap: 12px;
  }

  .nav-btn {
    width: 36px; height: 36px; border-radius: 50%;
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.12);
    color: #fff; font-size: 15px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; transition: background 0.2s;
    flex-shrink: 0;
  }
  .nav-btn:hover { background: rgba(255,255,255,0.18); }
  .nav-btn svg { width: 16px; height: 16px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }

  .nav-title {
    font-size: 15px; font-weight: 600; letter-spacing: -0.3px;
    flex: 1; text-align: center;
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  }

  .nav-spacer { width: 36px; flex-shrink: 0; }

  /* ── SCREENS ── */
  .screen {
    position: fixed; inset: 0; z-index: 10;
    overflow-y: auto; padding-top: 56px;
    transition: opacity 0.35s cubic-bezier(.4,0,.2,1), transform 0.35s cubic-bezier(.4,0,.2,1);
  }
  .screen.hidden { opacity: 0; pointer-events: none; transform: translateX(32px); }
  .screen.slide-left { transform: translateX(-32px); opacity: 0; pointer-events: none; }

  /* ── HERO ── */
  #home {
    display: flex; flex-direction: column;
  }

  .hero {
    min-height: calc(100vh - 56px);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    padding: 40px 24px 60px;
    text-align: center;
    position: relative;
  }

  .hero-badge {
    display: inline-block;
    padding: 6px 14px; border-radius: 99px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.14);
    font-size: 11px; letter-spacing: 2px; text-transform: uppercase;
    color: #98989d; margin-bottom: 28px;
    backdrop-filter: blur(12px);
  }

  .hero-title {
    font-size: clamp(48px, 10vw, 80px);
    font-weight: 700; letter-spacing: -3px; line-height: 1.0;
    margin-bottom: 16px;
  }

  .hero-title span { color: #6e6e73; }

  .hero-sub {
    font-size: clamp(15px, 3vw, 18px);
    color: #98989d; max-width: 480px;
    line-height: 1.6; margin-bottom: 48px;
    font-weight: 400;
  }

  .hero-cta {
    display: inline-block;
    padding: 14px 32px; border-radius: 99px;
    background: #fff; color: #000;
    font-size: 15px; font-weight: 600;
    cursor: pointer; border: none;
    transition: transform 0.18s, opacity 0.18s;
    letter-spacing: -0.3px;
  }
  .hero-cta:hover { transform: scale(1.02); opacity: 0.92; }
  .hero-cta:active { transform: scale(0.98); }

  .hero-stats {
    display: flex; gap: 40px; margin-top: 64px;
    flex-wrap: wrap; justify-content: center;
  }

  .stat { text-align: center; }
  .stat-num { font-size: 32px; font-weight: 700; letter-spacing: -1.5px; }
  .stat-label { font-size: 12px; color: #6e6e73; text-transform: uppercase; letter-spacing: 1px; margin-top: 4px; }

  /* ── GLASS CARDS ── */
  .glass-card {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: var(--radius);
    backdrop-filter: blur(20px) saturate(140%);
    -webkit-backdrop-filter: blur(20px) saturate(140%);
  }

  /* ── SECTIONS ── */
  .section { padding: 28px 20px; }
  .section-label {
    font-size: 11px; letter-spacing: 2px; text-transform: uppercase;
    color: #6e6e73; margin-bottom: 16px; padding-left: 4px;
  }

  /* ── CATEGORY GRID ── */
  .cat-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }

  @media (min-width: 600px) {
    .cat-grid { grid-template-columns: repeat(3, 1fr); }
  }
  @media (min-width: 900px) {
    .cat-grid { grid-template-columns: repeat(4, 1fr); }
  }

  .cat-card {
    aspect-ratio: 1;
    border-radius: var(--radius);
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    display: flex; flex-direction: column;
    align-items: flex-start; justify-content: flex-end;
    padding: 16px;
    cursor: pointer;
    transition: background 0.2s, transform 0.2s;
    position: relative; overflow: hidden;
  }
  .cat-card:hover { background: rgba(255,255,255,0.1); transform: scale(1.02); }
  .cat-card:active { transform: scale(0.97); }

  .cat-icon { font-size: 28px; margin-bottom: auto; padding-top: 4px; }
  .cat-name { font-size: 14px; font-weight: 600; letter-spacing: -0.3px; line-height: 1.2; }
  .cat-count { font-size: 11px; color: #6e6e73; margin-top: 3px; }
  .cat-progress-bar {
    position: absolute; bottom: 0; left: 0; height: 2px;
    background: rgba(255,255,255,0.3); border-radius: 2px;
    transition: width 0.4s;
  }

  /* ── MODULE LIST ── */
  .module-list { display: flex; flex-direction: column; gap: 8px; }

  .module-item {
    padding: 16px 18px;
    border-radius: var(--radius-sm);
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.09);
    cursor: pointer;
    display: flex; align-items: center; gap: 14px;
    transition: background 0.18s, transform 0.15s;
  }
  .module-item:hover { background: rgba(255,255,255,0.1); }
  .module-item:active { transform: scale(0.99); }
  .module-item.completed { border-color: rgba(255,255,255,0.2); }

  .module-num {
    width: 32px; height: 32px; border-radius: 50%;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.12);
    display: flex; align-items: center; justify-content: center;
    font-size: 12px; font-weight: 600; color: #98989d;
    flex-shrink: 0;
  }
  .module-item.completed .module-num {
    background: rgba(255,255,255,0.9); color: #000;
    border-color: transparent;
  }

  .module-info { flex: 1; min-width: 0; }
  .module-title { font-size: 14px; font-weight: 600; letter-spacing: -0.3px; }
  .module-desc { font-size: 12px; color: #6e6e73; margin-top: 2px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

  .module-arrow { color: #4e4e53; font-size: 14px; flex-shrink: 0; }

  /* ── LESSON SCREEN ── */
  .lesson-content { padding: 24px 20px 100px; max-width: 700px; margin: 0 auto; }

  .lesson-tag {
    display: inline-block; padding: 4px 10px; border-radius: 99px;
    background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.12);
    font-size: 11px; letter-spacing: 1.5px; text-transform: uppercase; color: #6e6e73;
    margin-bottom: 16px;
  }

  .lesson-title {
    font-size: clamp(24px, 5vw, 34px); font-weight: 700;
    letter-spacing: -1.2px; line-height: 1.15;
    margin-bottom: 20px;
  }

  .lesson-body { font-size: 16px; line-height: 1.72; color: #e8e8ed; }
  .lesson-body p { margin-bottom: 18px; }
  .lesson-body h3 {
    font-size: 18px; font-weight: 700; letter-spacing: -0.5px;
    margin: 32px 0 12px; color: #fff;
  }
  .lesson-body ul, .lesson-body ol {
    padding-left: 20px; margin-bottom: 18px;
  }
  .lesson-body li { margin-bottom: 8px; color: #e8e8ed; }
  .lesson-body strong { color: #fff; font-weight: 600; }

  .info-box {
    padding: 16px 18px; border-radius: var(--radius-sm);
    background: rgba(255,255,255,0.05);
    border: 1px solid rgba(255,255,255,0.1);
    margin: 20px 0;
  }
  .info-box-title { font-size: 12px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: #98989d; margin-bottom: 8px; }

  /* ── TASKS ── */
  .tasks-section { margin-top: 36px; }
  .tasks-title { font-size: 14px; font-weight: 700; letter-spacing: 1px; text-transform: uppercase; color: #6e6e73; margin-bottom: 14px; }

  .task-item {
    display: flex; align-items: flex-start; gap: 12px;
    padding: 14px 16px; border-radius: var(--radius-sm);
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.07);
    margin-bottom: 8px;
    cursor: pointer; transition: background 0.18s;
  }
  .task-item:hover { background: rgba(255,255,255,0.08); }
  .task-item.done { opacity: 0.55; }

  .task-check {
    width: 22px; height: 22px; border-radius: 50%;
    border: 1.5px solid rgba(255,255,255,0.25);
    flex-shrink: 0; margin-top: 1px;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
  }
  .task-item.done .task-check {
    background: rgba(255,255,255,0.85); border-color: transparent;
  }
  .task-check-icon { width: 12px; height: 12px; stroke: #000; stroke-width: 2.5; display: none; }
  .task-item.done .task-check-icon { display: block; }

  .task-text { font-size: 14px; line-height: 1.5; }

  .complete-btn {
    width: 100%; padding: 16px; border-radius: var(--radius);
    background: #fff; color: #000;
    font-size: 15px; font-weight: 700; letter-spacing: -0.3px;
    border: none; cursor: pointer; margin-top: 20px;
    transition: opacity 0.18s, transform 0.15s;
  }
  .complete-btn:hover { opacity: 0.9; transform: scale(1.01); }
  .complete-btn:active { transform: scale(0.98); }
  .complete-btn:disabled { opacity: 0.3; cursor: not-allowed; transform: none; }

  /* ── CONGRATS MODAL ── */
  .modal-overlay {
    position: fixed; inset: 0; z-index: 200;
    background: rgba(0,0,0,0.7);
    backdrop-filter: blur(12px);
    display: flex; align-items: center; justify-content: center;
    padding: 24px;
    opacity: 0; pointer-events: none;
    transition: opacity 0.3s;
  }
  .modal-overlay.show { opacity: 1; pointer-events: all; }

  .modal-box {
    background: rgba(28,28,30,0.92);
    border: 1px solid rgba(255,255,255,0.14);
    border-radius: 24px;
    padding: 36px 28px;
    max-width: 340px; width: 100%;
    text-align: center;
    transform: scale(0.92);
    transition: transform 0.3s cubic-bezier(.34,1.56,.64,1);
  }
  .modal-overlay.show .modal-box { transform: scale(1); }

  .modal-icon { font-size: 52px; margin-bottom: 16px; }
  .modal-title { font-size: 24px; font-weight: 700; letter-spacing: -0.8px; margin-bottom: 10px; }
  .modal-sub { font-size: 14px; color: #98989d; line-height: 1.5; margin-bottom: 28px; }

  .modal-btn {
    width: 100%; padding: 14px; border-radius: var(--radius);
    background: #fff; color: #000;
    font-size: 15px; font-weight: 700; border: none; cursor: pointer;
    transition: opacity 0.18s;
  }
  .modal-btn:hover { opacity: 0.88; }

  /* ── PROGRESS BAR (lesson) ── */
  .lesson-progress {
    height: 3px; background: rgba(255,255,255,0.08);
    border-radius: 3px; margin-bottom: 28px; overflow: hidden;
  }
  .lesson-progress-fill { height: 100%; background: #fff; border-radius: 3px; transition: width 0.5s; }

  /* ── SCROLLBAR ── */
  ::-webkit-scrollbar { width: 0px; }

  /* ── PROGRESS OVERVIEW ── */
  .overview-ring { position: relative; width: 80px; height: 80px; margin: 0 auto 12px; }
  .overview-ring svg { transform: rotate(-90deg); }
  .overview-ring-label {
    position: absolute; inset: 0;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    font-size: 18px; font-weight: 700;
  }
  .overview-ring-sub { font-size: 9px; color: #6e6e73; text-transform: uppercase; letter-spacing: 1px; }

  .progress-card {
    padding: 24px; border-radius: var(--radius);
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.1);
    margin: 0 20px 24px;
    display: flex; gap: 20px; align-items: center; flex-wrap: wrap;
  }

  .back-section-btn {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 10px 18px; border-radius: 99px;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.1);
    color: #fff; font-size: 14px; cursor: pointer;
    transition: background 0.2s; margin: 12px 20px 0;
  }
  .back-section-btn:hover { background: rgba(255,255,255,0.14); }

  /* ── DESKTOP LAYOUT ── */
  @media (min-width: 900px) {
    .screen { padding-top: 64px; }
    nav { height: 64px; padding: 0 40px; }
    .hero { min-height: calc(100vh - 64px); }
    .section { padding: 40px 48px; }
    .lesson-content { padding: 40px 48px 120px; }
    .progress-card { margin: 0 48px 32px; }
    .back-section-btn { margin: 16px 48px 0; }
  }

  @media (min-width: 1200px) {
    .cat-grid { grid-template-columns: repeat(5, 1fr); }
  }
</style>
</head>
<body>

<div class="bg-noise"></div>

<!-- NAVIGATION -->
<nav id="mainNav">
  <button class="nav-btn" id="backBtn" onclick="goBack()" style="display:none" aria-label="Voltar">
    <svg viewBox="0 0 24 24"><polyline points="15,18 9,12 15,6"/></svg>
  </button>
  <div id="navTitleSpacer" class="nav-spacer"></div>
  <div class="nav-title" id="navTitle">lookism.com</div>
  <button class="nav-btn" id="homeBtn" onclick="goHome()" style="display:none" aria-label="Inicio">
    <svg viewBox="0 0 24 24"><path d="M3 9.5L12 3l9 6.5V20a1 1 0 01-1 1H5a1 1 0 01-1-1z"/><polyline points="9,21 9,12 15,12 15,21"/></svg>
  </button>
  <div id="navHomeSpacer" class="nav-spacer"></div>
</nav>

<!-- HOME SCREEN -->
<div class="screen" id="home">
  <div class="hero">
    <div class="hero-badge">Programa Completo de Looksmaxing</div>
    <h1 class="hero-title">lookism<span>.com</span></h1>
    <p class="hero-sub">O curso definitivo para maximizar sua aparencia com ciencia, disciplina e metodo. Sem enrolacao.</p>
    <button class="hero-cta" onclick="showCourses()">Comecar agora</button>
    <div class="hero-stats">
      <div class="stat"><div class="stat-num">100+</div><div class="stat-label">Modulos</div></div>
      <div class="stat"><div class="stat-num">8</div><div class="stat-label">Categorias</div></div>
      <div class="stat"><div class="stat-num">0</div><div class="stat-label">Enrolacao</div></div>
    </div>
  </div>

  <div class="section">
    <div class="section-label">Categorias</div>
    <div class="cat-grid" id="homeCategories"></div>
  </div>
</div>

<!-- CATEGORY SCREEN -->
<div class="screen hidden" id="categoryScreen">
  <button class="back-section-btn" onclick="goBack()">
    <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><polyline points="15,18 9,12 15,6"/></svg>
    Categorias
  </button>

  <div id="progressCard" class="progress-card" style="margin-top:20px"></div>

  <div class="section">
    <div class="section-label" id="catLabel"></div>
    <div class="module-list" id="moduleList"></div>
  </div>
</div>

<!-- LESSON SCREEN -->
<div class="screen hidden" id="lessonScreen">
  <div class="lesson-content">
    <div class="lesson-progress"><div class="lesson-progress-fill" id="lessonProgressFill"></div></div>
    <div class="lesson-tag" id="lessonTag"></div>
    <h1 class="lesson-title" id="lessonTitle"></h1>
    <div class="lesson-body" id="lessonBody"></div>
    <div class="tasks-section">
      <div class="tasks-title">Tarefas do Dia</div>
      <div id="taskList"></div>
      <button class="complete-btn" id="completeBtn" onclick="completeLesson()" disabled>Concluir Modulo</button>
    </div>
  </div>
</div>

<!-- CONGRATS MODAL -->
<div class="modal-overlay" id="congratsModal">
  <div class="modal-box">
    <div class="modal-icon">&#10003;</div>
    <div class="modal-title" id="modalTitle">Modulo Concluido</div>
    <div class="modal-sub" id="modalSub">Voce completou todas as tarefas. Continue assim.</div>
    <button class="modal-btn" onclick="closeModal()">Proximo Modulo</button>
  </div>
</div>

<script>
// ── DATA ──────────────────────────────────────────────────────────────────────

const CATEGORIES = [
  {
    id: 'bones',
    name: 'Estrutura Ossea',
    icon: '◎',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Rosto e maxilar',
    modules: [
      {
        title: 'Anatomia do Cranio e Ossos Faciais',
        desc: 'Entenda a estrutura que define sua aparencia',
        tag: 'Fundamentos',
        body: `<p><strong>A estrutura ossea do rosto e o fundamento de toda atratividade facial.</strong> Antes de qualquer outra coisa, voce precisa entender o que esta trabalhando.</p>
        <h3>Os ossos que importam</h3>
        <p>O rosto e composto por 14 ossos: o maxilar (mandibula), dois ossos zigomaticos (malar), dois ossos nasais, dois lacrimais, dois palatinos, dois cornetos, o vomer e o osso etmoide. Para looksmaxing, os que mais importam sao:</p>
        <ul>
          <li><strong>Mandibula</strong>: define a largura do rosto inferior, o angulo mandibular e a projecao do queixo. Osso de maior impacto visual.</li>
          <li><strong>Zigoma</strong>: os pomulos. Quanto mais altos e projetados para frente, maior a atratividade percebida em ambos os sexos.</li>
          <li><strong>Maxilar superior</strong>: suporta os dentes superiores e define a largura do terco medio.</li>
          <li><strong>Ossos frontais</strong>: borda supraorbital. Projecao moderada e associada a masculinidade e dominancia.</li>
          <li><strong>Osso nasal</strong>: define o dorso do nariz e sua projecao.</li>
        </ul>
        <h3>Por que a estrutura ossea e modificavel</h3>
        <p>Os ossos do rosto continuam em processo de remodelamento ao longo de toda a vida. Esse processo e chamado de <strong>remodelacao ossea</strong> e ocorre constantemente. Osteoclastos removem tecido osseo antigo enquanto osteoblastos depositam novo. O equilibrio entre essas atividades determina se voce perde ou ganha densidade e volume osseo.</p>
        <p>Isso significa que, com os estimulos certos — mecanicos, nutricionais e hormonais — e possivel alterar a forma e densidade dos ossos faciais ao longo dos anos.</p>
        <div class="info-box">
          <div class="info-box-title">Principio fundamental</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">A Lei de Wolff afirma que os ossos se adaptam as forcas aplicadas sobre eles. Maior estresse mecanico = maior deposicao ossea naquele ponto.</p>
        </div>
        <h3>Ideal facial objetivo</h3>
        <p>Estudos de atratividade facial mostram consistentemente que os tracos mais valorizados incluem: mandibula larga e angulada, pomulos altos, projecao orbital moderada, nariz reto e proporcional, e simetria elevada. Esses sao os alvos.</p>`,
        tasks: [
          'Pesquise e identifique cada um dos 14 ossos faciais em uma imagem anatomica',
          'Fotografe seu rosto de frente e de perfil com boa iluminacao e salve como baseline',
          'Identifique seus pontos de fraqueza ossea comparando com o padrao de atratividade',
          'Anote em um diario seus objetivos especificos de estrutura'
        ]
      },
      {
        title: 'Densidade Ossea: Nutricao e Protocolo',
        desc: 'Como aumentar a massa ossea atraves da dieta',
        tag: 'Nutrição',
        body: `<p><strong>Densidade ossea baixa e silenciosa e devastadora para a aparencia e saude.</strong> A boa noticia: e amplamente modificavel com nutricao correta.</p>
        <h3>Os nutrientes criticos</h3>
        <p>A combinacao precisa para maximizar densidade ossea envolve quatro nutrientes sinergicos:</p>
        <ul>
          <li><strong>Calcio</strong>: 1000-1200mg diarios. Fontes primarias: leite integral, queijo, sardinha com osso, brocolis. Nao tome mais de 500mg em uma dose.</li>
          <li><strong>Vitamina D3</strong>: 4000-5000 UI diarias, especialmente em regioes com pouco sol. Sem D3, o calcio nao e absorvido. Idealmente monitore com exames.</li>
          <li><strong>Vitamina K2 (MK-7)</strong>: 100-200mcg diarios. Direciona o calcio para os ossos e fora das arterias. Presente em natto, alguns queijos maduros.</li>
          <li><strong>Magnesio</strong>: 300-400mg diarios. Cofator essencial na mineralizacao ossea. Fontes: amendoim, sementes de abobora, spinafre.</li>
        </ul>
        <h3>Proteina e colageno</h3>
        <p>A matriz ossea e 30% colageno. Ingesta proteica adequada (1.6-2.2g por kg de peso corporal) e fundamental. Priorize proteinas de alta qualidade: carne bovina, ovos, peixe. O colageno tipo I e o principal constituinte da matriz ossea.</p>
        <h3>O que evitar</h3>
        <ul>
          <li><strong>Alcool</strong>: inibe osteoblastos diretamente. Mesmo consumo moderado reduz formacao ossea.</li>
          <li><strong>Cigarro</strong>: reduz densidade ossea em ate 25%. Mecanismo multiplo.</li>
          <li><strong>Excesso de refrigerante</strong>: fosfatos competem com calcio pela absorcao.</li>
          <li><strong>Excesso de cafeina</strong>: mais de 400mg por dia aumenta excrecao urinaria de calcio.</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Protocolo diario basico</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Manha: D3 (4000 UI) + K2 (100mcg) + Magnesio (200mg) com a refeicao. Noite: Calcio (500mg) com a refeicao. Proteina distribuida ao longo do dia.</p>
        </div>`,
        tasks: [
          'Faca um inventario de sua dieta atual e identifique deficiencias de calcio, D3 e magnesio',
          'Compre ou separe alimentos ricos nos 4 nutrientes criticos',
          'Implemente o protocolo diario descrito por 7 dias consecutivos',
          'Agende exame de vitamina D se nao tiver feito nos ultimos 6 meses'
        ]
      },
      {
        title: 'Carga Mecanica e Ossos Faciais',
        desc: 'Usando forcas fisicas para remodelar estrutura ossea',
        tag: 'Estimulo mecanico',
        body: `<p><strong>A Lei de Wolff e sua aliada mais poderosa.</strong> Forcas mecanicas aplicadas corretamente estimulam deposicao ossea. Esse e o principio cientifico por tras de varias tecnicas de looksmaxing.</p>
        <h3>Mastigacao dura e prolongada</h3>
        <p>A mandibula responde diretamente ao estresse mastigatorio. Populacoes com dieta pre-industrial tinham mandibulas significativamente mais largas e desenvolvidas que populacoes modernas — a diferenca e a consistencia dos alimentos consumidos ao longo da vida.</p>
        <p>Incluir alimentos duros e fibrosos na dieta (carnes com osso, cenoura crua, macas, nozes inteiras) gera carga mecanica na mandibula e maxilar. Mastigue lentamente, bilateralmente e com forca.</p>
        <h3>Mastic Gum</h3>
        <p>A goma de mastic (resina de Pistacia lentiscus) e significativamente mais dura que chiclete comum. Mastigar mastic gum por 20-40 minutos diarios aplica carga continua e controlada nos musculos masseteres e na mandibula, com potencial de hipertrofia do masseter e estimulo osseo mandibular.</p>
        <ul>
          <li>Comece com 5-10 minutos e aumente progressivamente</li>
          <li>Mastigue bilateralmente para desenvolvimento simetrico</li>
          <li>Nao exagere: sobrecarga pode causar disfuncao temporomandibular</li>
        </ul>
        <h3>Postura da lingua (Mewing)</h3>
        <p>A postura correta da lingua aplica pressao constante e suave no palato. Com o tempo, isso pode expandir o arco palatino, aumentar a largura do terco medio e melhorar o suporte para os pomulos. E um estimulo de baixa intensidade mas alta duracao.</p>
        <div class="info-box">
          <div class="info-box-title">Postura correta da lingua</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Toda a lingua — incluindo a base — pressiona suavemente o palato superior. Dentes levemente fechados ou em oclusao suave. Labios fechados. Respiracao pelo nariz.</p>
        </div>
        <h3>Exercicios de resistencia cervical</h3>
        <p>O pescoco suporta o cranio e influencia como os ossos faciais sao carregados. Um pescoco forte e proporcionalmente desenvolvido e essencial para atratividade masculina e para a saude da coluna cervical.</p>`,
        tasks: [
          'Substitua um lanche por alimentos duros e fibrosos que exijam mastigacao intensa',
          'Compre mastic gum e comece o protocolo de 10 minutos diarios',
          'Pratique a postura correta da lingua por pelo menos 2 horas de forma consciente hoje',
          'Fotografe seu perfil de frente e identifique se ha desvio mandibular ou assimetria'
        ]
      },
      {
        title: 'Bonesmashing: Protocolo e Limites',
        desc: 'O metodo de microtrauma osseo controlado',
        tag: 'Tecnica avancada',
        body: `<p><strong>Bonesmashing e uma tecnica de looksmaxing baseada no principio de que microtraumas osseos controlados estimulam remodelacao e deposicao de tecido osseo novo.</strong> E uma pratica que exige seriedade, progressividade e conhecimento dos limites.</p>
        <h3>O principio por tras do metodo</h3>
        <p>Quando um osso sofre estresse mecanico abaixo do limiar de fratura, o processo de reparo ativa osteoblastos que depositam mais tecido osseo na area estimulada. Atletas que praticam esportes de impacto apresentam maior densidade ossea nas areas submetidas a carga. O bonesmashing tenta replicar esse estimulo de forma localizada.</p>
        <h3>Protocolo basico</h3>
        <p>A tecnica envolve aplicar pressao controlada e repetida nos ossos faciais alvo — principalmente zigomas, mandibula e borda orbital — usando os nos dos dedos ou pequenos objetos com superficies arredondadas.</p>
        <ul>
          <li><strong>Intensidade</strong>: pressao firme, nunca dolorosa ao ponto de ser insuportavel. Desconforto leve e esperado.</li>
          <li><strong>Duracao</strong>: comece com 2-3 minutos por area. Aumente gradualmente ao longo de semanas.</li>
          <li><strong>Frequencia</strong>: a recuperacao ossea exige tempo. 3-4 vezes por semana, nao diariamente.</li>
          <li><strong>Areas alvo primarias</strong>: zigomas (pomulos), angulo mandibular, borda supraorbital, dorso nasal (com extrema cautela).</li>
        </ul>
        <h3>Limites absolutos</h3>
        <p>Existem regras que nao devem ser violadas:</p>
        <ul>
          <li>Nunca aplique forca sobre a articulacao temporomandibular (ATM)</li>
          <li>Nao realize em areas com pele inflamada, acne ativa ou lesoes</li>
          <li>Interrompa imediatamente se houver dor aguda, nao apenas desconforto</li>
          <li>Nao realize na regiao dos olhos nem sobre seios da face</li>
          <li>Se voce usa aparelho ortodontico, consulte um especialista antes</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Expectativa realista</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Resultados sao graduais e acumulativos ao longo de meses e anos. Bonesmashing nao e uma solucao rapida. E um investimento de longo prazo em conjunto com nutricao, mewing e higiene geral.</p>
        </div>
        <h3>Sinergia com outros metodos</h3>
        <p>O bonesmashing e mais eficaz quando combinado com: status nutricional otimo (vitaminas D3, K2, calcio, magnesio), sono adequado (pico de GH durante o sono profundo), e carga mecanica via mastigacao. Isolar uma tecnica reduz significativamente o potencial de resultado.</p>`,
        tasks: [
          'Estude a anatomia dos pontos de aplicacao antes de qualquer pratica',
          'Realize a primeira sessao de 2 minutos nos zigomas com pressao muito leve para familiarizacao',
          'Registre qualquer desconforto anormal e pesquise se e esperado antes de continuar',
          'Confirme que sua nutricao ossea esta otimizada antes de prosseguir com o protocolo'
        ]
      },
      {
        title: 'Hormônios e Desenvolvimento Osseo',
        desc: 'Como otimizar seu ambiente hormonal para crescimento osseo',
        tag: 'Bioquimica',
        body: `<p><strong>Os hormonios sao os sinalizadores mestres do desenvolvimento osseo.</strong> Sem o ambiente hormonal correto, nenhuma tecnica mecanica ou nutricional atingira seu potencial maximo.</p>
        <h3>Testosterona e osso</h3>
        <p>A testosterona e um dos principais estimuladores da formacao ossea. Ela aumenta a atividade dos osteoblastos e reduz a dos osteoclastos, resultando em maior densidade ossea. Alem disso, influencia diretamente o desenvolvimento facial durante a puberdade e continua com papel relevante apos ela.</p>
        <p>Para maximizar testosterona naturalmente: treinamento de forca com movimentos compostos (agachamento, levantamento terra, supino), sono de qualidade (7-9 horas), gordura dietetica adequada (gorduras saturadas e monoinsaturadas sao precursoras de hormonios esteroides), Zinco (15-30mg/dia), Magnesio, e vitamina D3.</p>
        <h3>IGF-1 e hormonio do crescimento</h3>
        <p>O IGF-1 (Fator de Crescimento semelhante a Insulina) e o mediador do hormonio do crescimento nos tecidos. Estimula diretamente a proliferacao de osteoblastos e e critico para formacao ossea. O pico de GH ocorre durante o sono profundo (ondas delta). Isso torna o sono o momento de maior potencial de remodelacao ossea do dia.</p>
        <h3>Cortisol e seu efeito catabólico</h3>
        <p>Cortisol cronico elevado e o inimigo da densidade ossea. Ele inibe osteoblastos, aumenta osteoclastos e reduz a absorcao intestinal de calcio. Reducao do estresse, pratica de meditacao, sono adequado e exercicio moderado sao as principais ferramentas para manter cortisol em nivel saudavel.</p>
        <div class="info-box">
          <div class="info-box-title">Stack hormonal natural</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Treino de forca 3-4x/semana + 8h de sono + D3 + Zinco + Magnesio + gorduras saudaveis + gestao do estresse. Esse conjunto e mais poderoso que qualquer suplemento isolado.</p>
        </div>`,
        tasks: [
          'Calcule sua media de horas de sono da ultima semana e estabeleca uma meta de 8 horas',
          'Adicione uma fonte de Zinco e Magnesio a sua dieta ou suplementacao',
          'Inicie ou mantenha um protocolo de treino de forca com movimentos compostos',
          'Identifique e reduza uma fonte cronica de estresse na sua rotina'
        ]
      },
      {
        title: 'Simetria Facial e Como Melhorar',
        desc: 'Identificacao e correcao de assimetrias',
        tag: 'Analise facial',
        body: `<p><strong>Simetria e o indicador mais consistente de atratividade em todos os estudos de psicologia evolutiva.</strong> Ela sinaliza saude genetica e desenvolvimento sem perturbacoes. Nenhum rosto e perfeitamente simetrico, mas minimizar assimetrias e um objetivo valido e atingivel.</p>
        <h3>Como avaliar sua simetria</h3>
        <p>Fotografie seu rosto de frente com iluminacao uniforme. Use uma linha vertical central (pode desenhar no celular) passando pela ponta do nariz e centro do queixo. Avalie:</p>
        <ul>
          <li>Altura e projecao de cada zigoma</li>
          <li>Nivel dos olhos (um olho levemente mais alto e comum)</li>
          <li>Largura das duas metades do rosto</li>
          <li>Posicao do queixo em relacao a linha central</li>
          <li>Altura e volume de cada lado da mandibula</li>
        </ul>
        <h3>Causas de assimetria</h3>
        <p>As principais causas de assimetria facial incluem: habito de mastigar mais de um lado, postura de sono (sempre dormindo de um lado), postura corporal desequilibrada, respiracao bucal na infancia, e dominancia lateral excessiva em atividades esportivas.</p>
        <h3>Intervencoes para melhora</h3>
        <ul>
          <li><strong>Mastigacao bilateral</strong>: conscientemente mastigue igual dos dois lados</li>
          <li><strong>Posicao de sono</strong>: durma de costas sempre que possivel. E a mudanca mais impactante para reducao de assimetria.</li>
          <li><strong>Mewing bilateral</strong>: pressione a lingua simetricamente no palato</li>
          <li><strong>Exercicios faciais direcionados</strong>: trabalhar o lado mais fraco com exercises de projecao mandibular</li>
          <li><strong>Bonesmashing seletivo</strong>: aplicar mais estimulo no lado menos desenvolvido</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Prioridade maxima</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Dormir de costas e provavelmente a mudanca de maior impacto para simetria que a maioria das pessoas pode fazer hoje. Se voce dorme de lado, comece ai.</p>
        </div>`,
        tasks: [
          'Fotografe seu rosto de frente e trace a linha de simetria — documente as assimetrias',
          'Observe conscientemente de qual lado voce mastiga mais hoje',
          'Experimente dormir de costas esta noite usando um travesseiro cervical adequado',
          'Crie um plano de 30 dias para correcao das assimetrias identificadas'
        ]
      },
      {
        title: 'Postura e Projecao Ossea',
        desc: 'Como a postura afeta a aparencia e o desenvolvimento osseo',
        tag: 'Postura',
        body: `<p><strong>Postura ruim e um multiplicador negativo que cancela todo o progresso de outras tecnicas.</strong> A postura afeta diretamente como os ossos faciais sao percebidos e como sao carregados ao longo do tempo.</p>
        <h3>A postura ideal</h3>
        <p>A postura orthotropica ideal envolve: cabeca em posicao neutra (nuca reta, nao inclinada para frente), ombros para tras e para baixo, peito levemente aberto, abdomen ligeiramente contraido, e pe completamente no chao. A projecao correta da cabeca muda dramaticamente a percepcao do perimetro mandibular e do pescoco.</p>
        <h3>Cabeca para frente: o problema epidemico</h3>
        <p>Cada centimetro que a cabeca avanca em relacao aos ombros adiciona aproximadamente 5kg de carga na cervical. Essa postura comprime as vertebras cervicais, encurta os musculos posteriores do pescoco e reduz a projecao mandibular perceptivel. E um dos fatores mais subestimados em looksmaxing.</p>
        <h3>Protocolo de correcao</h3>
        <ul>
          <li><strong>Chin tucks</strong>: retraia o queixo suavemente sem inclinar a cabeca. 3 series de 15 repeticoes diarias.</li>
          <li><strong>Alongamento do pescoco anterior</strong>: incline a cabeca levemente para tras e para o lado. Segure 30 segundos cada lado.</li>
          <li><strong>Exercicios de retratores escapulares</strong>: rows no cabo, face pulls, band pull-aparts.</li>
          <li><strong>Standing desk ou posicao de tela elevada</strong>: a tela deve estar na altura dos olhos.</li>
        </ul>
        <p>A postura correta, mantida consistentemente, altera a distribuicao de carga nos ossos cervicais e faciais ao longo do tempo, alem de mudar imediatamente como voce e percebido.</p>`,
        tasks: [
          'Grave um video de si mesmo andando e analise a posicao da sua cabeca',
          'Execute 3 series de chin tucks agora',
          'Ajuste a altura da sua tela ou telefone para ficar na altura dos olhos',
          'Defina um lembrete a cada hora para verificar e corrigir sua postura durante o dia'
        ]
      },
      {
        title: 'Analise do Perfil e Projecao Mandibular',
        desc: 'Avaliando e melhorando o perfil facial',
        tag: 'Analise avancada',
        body: `<p><strong>O perfil facial e tao importante quanto a vista frontal — em muitos contextos, mais.</strong> A projecao mandibular e o angulo nasofrontal sao os dois fatores que mais diferenciam perfis atrativos dos medianos.</p>
        <h3>Analise do perfil</h3>
        <p>Fotografe-se de perfil rigorosamente a 90 graus. Trace uma linha vertical a partir do ponto mais prominente da testa. Um rosto ideal tem:</p>
        <ul>
          <li>Nariz que nao ultrapassa significativamente essa linha</li>
          <li>Labio superior ligeiramente atras do nariz</li>
          <li>Queixo projetado aproximadamente na mesma linha ou levemente atras do labio inferior</li>
          <li>Angulo mandibular (jawline) claramente definido</li>
          <li>Pescoco que emerge da mandibula com angulo proximo a 90 graus</li>
        </ul>
        <h3>Deficiencia de queixo (retrognacia)</h3>
        <p>A retrognacia — queixo recuado — e extremamente comum em populacoes modernas devido a dieta macia e respiracao bucal. Ela cria a aparencia de pescoco fraco, face longa e mandibula indefinida. E um dos alvos mais valorizados do looksmaxing nao-cirurgico.</p>
        <h3>Intervencoes naturais</h3>
        <ul>
          <li>Mewing correto com engolimento proprioceptivo (empurrar o queixo levemente para frente durante engolimento)</li>
          <li>Mastigacao de alimentos duros e fibrosos</li>
          <li>Exercicios de projecao mandibular: avance o queixo ao maximo, segure 3 segundos, retorne. 3x15 diarias.</li>
          <li>Mastic gum com enfase na projecao</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Referencia de perfil ideal</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Pesquise por "Frankfort horizontal plane" e "E-line (esthetic line)" para ter uma referencia objetiva de proporcao de perfil. Sao os criterios usados por ortodontistas e cirurgioes maxilofaciais.</p>
        </div>`,
        tasks: [
          'Tire uma foto rigorosa de perfil a 90 graus e trace as linhas de referencia',
          'Execute 3 series de exercicios de projecao mandibular',
          'Pesquise e entenda a linha-E e o plano de Frankfurt',
          'Registre seu perfil atual como ponto de partida para acompanhar evolucao'
        ]
      }
    ]
  },
  {
    id: 'skin',
    name: 'Pele Perfeita',
    icon: '◈',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Acne e cuidados',
    modules: [
      {
        title: 'Entendendo a Acne: Causas Reais',
        desc: 'Por que voce tem espinhas e como parar definitivamente',
        tag: 'Fundamentos',
        body: `<p><strong>A acne nao e causada apenas por falta de higiene.</strong> E um processo inflamatorio multifatorial que envolve hormonios, microbioma, dieta, estresse e genetica. Tratar apenas a superficie e garantir recorrencia.</p>
        <h3>O processo da acne</h3>
        <p>Quatro fatores convergem para criar uma lesao de acne:</p>
        <ol>
          <li><strong>Hiperseborreia</strong>: producao excessiva de sebum pelas glandulas sebaceas, estimulada por androgenios</li>
          <li><strong>Hiperqueratinizacao</strong>: acumulo excessivo de celulas mortas que obstruem o folículo pilosebaceo</li>
          <li><strong>Colonizacao por C. acnes</strong>: a bacteria Cutibacterium acnes se multiplica no ambiente anaerobico do foliculo obstruido</li>
          <li><strong>Inflamacao</strong>: resposta imune que cria o nodulo inflamado visivelL</li>
        </ol>
        <h3>Os gatilhos principais</h3>
        <ul>
          <li><strong>Insulina e IGF-1 elevados</strong>: estimulam sebaceos diretamente. Acucar, farinhas refinadas e laticinios sao os maiores culpados alimentares.</li>
          <li><strong>Estresse cronico</strong>: cortisol eleva androgenios e aumenta producao de sebum</li>
          <li><strong>Sono inadequado</strong>: prejudica a regeneracao da barreira cutanea e o equilibrio hormonal</li>
          <li><strong>Comedogenicos</strong>: alguns oleos e ingredientes cosmeticos obstruem poros. Verifique sempre "non-comedogenic"</li>
          <li><strong>Fricao mecanica</strong>: capacetes, telefone encostado no rosto, maos na face</li>
        </ul>
        <h3>O que nao causa acne</h3>
        <p>Chocolate em si (e o acucar que o acompanha o problema), gordura da dieta (gorduras saudaveis sao neutras ou benéficas para a pele), e sol moderado (UV tem efeito anti-inflamatorio de curto prazo).</p>
        <div class="info-box">
          <div class="info-box-title">Regra de ouro</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Nunca espreme lesoes inflamadas. Isso empurra bacteria para tecidos mais profundos, aumenta a inflamacao e causa cicatrizes permanentes. Nunca.</p>
        </div>`,
        tasks: [
          'Faca um diario alimentar de 3 dias e identifique alimentos de alto indice glicemico',
          'Examine seus cosmeticos e verifique se sao non-comedogenic',
          'Elimine o habito de tocar o rosto hoje — coloque um lembrete no celular',
          'Mude a fronha do travesseiro e estabeleca uma troca semanal'
        ]
      },
      {
        title: 'Rotina de Cuidados com a Pele',
        desc: 'Protocolo manha e noite para pele clara e saudavel',
        tag: 'Rotina diaria',
        body: `<p><strong>Uma rotina consistente e simples supera qualquer produto caro usado de forma irregular.</strong> Consistencia e o principio ativo mais subestimado do skincare.</p>
        <h3>Rotina matinal</h3>
        <ol>
          <li><strong>Limpeza suave</strong>: sabonete facial de pH equilibrado (4.5-5.5). Evite sabonetes corporais no rosto. Use agua morna, nunca quente. 60 segundos de massagem suave.</li>
          <li><strong>Tonizacao (opcional)</strong>: toner sem alcool se voce tem pele oleosa ou acneica. Equilibra pH e prepara para os proximos passos.</li>
          <li><strong>Vitamina C (opcional mas recomendado)</strong>: soro de vitamina C 10-20% de manha. Antioxidante, clareante e estimulador de colageno. Aplique no rosto limpo.</li>
          <li><strong>Hidratante leve</strong>: mesmo pele oleosa precisa de hidratacao. Use formulas oil-free e non-comedogenic.</li>
          <li><strong>Protetor solar</strong>: FPS 30 minimo, todos os dias, inclusive em dias nublados e em ambientes fechados com janelas. Nao e negociavel.</li>
        </ol>
        <h3>Rotina noturna</h3>
        <ol>
          <li><strong>Limpeza dupla</strong>: se usou protetor solar, comece com oleo ou balm de limpeza (dissolve sunscreen), depois sabonete facial.</li>
          <li><strong>Tratamentos ativos</strong>: retinol (comece 2x/semana), niacinamida, ou acido salicilico. Nunca misture retinol com acidos numa mesma noite.</li>
          <li><strong>Hidratante mais rico</strong>: a noite, a pele regenera. Um hidratante mais nutritivo e benéfico.</li>
        </ol>
        <div class="info-box">
          <div class="info-box-title">Os dois ativos que mais importam</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Retinol (a noite): aumenta renovacao celular, combate acne, reduz linhas. Vitamina C (de manha): protecao oxidativa, uniformizacao do tom. Com esses dois, voce ja tem 80% dos resultados.</p>
        </div>
        <h3>O que nunca fazer</h3>
        <ul>
          <li>Lavar o rosto mais de 2 vezes por dia (resseca e estimula mais sebo)</li>
          <li>Usar esfoliantes fisicos abrasivos (microabrasoes aumentam inflamacao)</li>
          <li>Dormir com maquiagem</li>
          <li>Compartilhar toalhas e esponjas faciais</li>
        </ul>`,
        tasks: [
          'Monte sua rotina de cuidados com os produtos que voce ja tem ou compre o minimo: sabonete + hidratante + FPS',
          'Implemente a rotina manha e noite hoje sem excecao',
          'Seque o rosto com papel toalha descartavel ao inves de toalha de tecido',
          'Fotografe sua pele hoje para acompanhar a evolucao ao longo dos meses'
        ]
      },
      {
        title: 'Dieta Anti-Acne',
        desc: 'Alimentos que causam e previnem espinhas',
        tag: 'Nutricao',
        body: `<p><strong>A conexao entre dieta e acne e forte e bem documentada, independente do que cosmetologistas desatualizados ainda afirmam.</strong></p>
        <h3>Alimentos a eliminar ou reduzir</h3>
        <ul>
          <li><strong>Acucar e doces</strong>: indice glicemico alto = pico de insulina = estimulo das glandulas sebaceas. Maior inimigo da pele.</li>
          <li><strong>Farinhas refinadas</strong>: pao branco, massas, biscoitos — mesmo comportamento glicemico do acucar.</li>
          <li><strong>Laticinios</strong>: especialmente leite desnatado. Contem IGF-1 e precursores hormonais que estimulam sebo. Queijos maturados sao menos problematicos.</li>
          <li><strong>Oleos vegetais industriais</strong>: soja, canola, girassol — ricos em omega-6 pro-inflamatorio.</li>
          <li><strong>Fast food e ultraprocessados</strong>: combinam todos os fatores acima.</li>
        </ul>
        <h3>Alimentos que ajudam</h3>
        <ul>
          <li><strong>Omega-3</strong>: sardinha, salmon, atum, linhaça. Anti-inflamatorio sistémico poderoso.</li>
          <li><strong>Zinco</strong>: 30mg/dia reduz acne de forma mensurável em estudos clinicos. Amendoim, carne vermelha, sementes de abobora.</li>
          <li><strong>Vitamina A</strong>: figado, ovos, cenoura. Precursor de retinol interno.</li>
          <li><strong>Probioticos</strong>: equilibram o microbioma intestinal, que impacta diretamente inflamacao sistemica e saude da pele.</li>
          <li><strong>Agua</strong>: hidratacao adequada (2-3 litros por dia) mantem a barreira cutanea funcional.</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Eliminacao de 30 dias</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Elimine completamente acucar, laticinios e farinhas refinadas por 30 dias. Voce tera uma resposta definitiva sobre o impacto da dieta na sua acne especifica.</p>
        </div>`,
        tasks: [
          'Retire todos os alimentos de alto indice glicemico da sua dispensa ou pelo menos identifique os principais',
          'Adicione uma fonte de omega-3 a todas as suas refeicoes esta semana',
          'Compre Zinco 30mg para suplementar se sua ingestao alimentar for baixa',
          'Beba pelo menos 2.5 litros de agua hoje'
        ]
      },
      {
        title: 'Tratamento de Cicatrizes de Acne',
        desc: 'Como minimizar e eliminar marcas existentes',
        tag: 'Reparacao',
        body: `<p><strong>Cicatrizes de acne sao tratáveis.</strong> O processo e lento mas mensuravel com as abordagens corretas.</p>
        <h3>Tipos de cicatrizes</h3>
        <ul>
          <li><strong>Maculares (manchas vermelhas ou roxas)</strong>: nao sao cicatrizes reais, sao inflamacao residual. Desaparecem em semanas a meses. Vitamina C e niacinamida aceleram.</li>
          <li><strong>Hiperpigmentacao pos-inflamatoria (manchas escuras)</strong>: melanina depositada em resposta a inflamacao. Tratavel com acido azelaico, vitamina C, retinol e FPS rigoroso.</li>
          <li><strong>Cicatrizes atróficas (icepick, boxcar, rolling)</strong>: perda de tecido. As mais desafiadoras. Microneedling e o tratamento nao-cirurgico mais eficaz.</li>
          <li><strong>Cicatrizes hipertroficas/queloides</strong>: excesso de tecido. Menos comuns na face.</li>
        </ul>
        <h3>Protocolo de tratamento</h3>
        <ol>
          <li><strong>FPS diario rigoroso</strong>: UV escurece hiperpigmentacao e retarda cura de qualquer cicatriz. E o passo zero.</li>
          <li><strong>Retinol nocturno</strong>: aumenta renovacao celular e producao de colageno. Base do tratamento domiciliar.</li>
          <li><strong>Acido azelaico 10-20%</strong>: anti-inflamatorio, despigmentante e queratolitico. Muito seguro, indicado para todos os tons de pele.</li>
          <li><strong>Niacinamida 5-10%</strong>: inibe transferencia de melanina, reduz tamanho de poros, anti-inflamatorio.</li>
          <li><strong>Dermaroller 0.25-0.5mm domiciliar</strong>: microneedling leve estimula colageno e aumenta absorcao de ativos. Use semanal apos estabelecer rotina base.</li>
        </ol>
        <div class="info-box">
          <div class="info-box-title">Tempo realista</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Manchas maculares: 4-12 semanas. Hiperpigmentacao: 3-6 meses. Cicatrizes atróficas superficiais: 6-18 meses de microneedling consistente. Resultados existem, mas exigem paciencia.</p>
        </div>`,
        tasks: [
          'Classifique suas cicatrizes em um dos tipos descritos e defina o protocolo correspondente',
          'Garanta que esta usando FPS todos os dias — esse e o passo zero',
          'Pesquise e adquira acido azelaico ou niacinamida para iniciar o tratamento',
          'Registre suas cicatrizes com fotos closeup para acompanhar regressao ao longo do tempo'
        ]
      },
      {
        title: 'Higiene do Sono para a Pele',
        desc: 'Como o sono afeta diretamente a saude da pele',
        tag: 'Sono',
        body: `<p><strong>A pele se regenera durante o sono.</strong> Perda de sono e diretamente visivel na face: olheiras, pele opaca, poros mais visiveis, e acne aumentada.</p>
        <h3>O que acontece durante o sono</h3>
        <p>Durante o sono profundo (ondas delta), o corpo libera o pico diario de hormonio do crescimento. Esse hormonio estimula renovacao celular, producao de colageno e reparo de barreiras danificadas. Cortisol atinge seu nivel mais baixo do dia, reduzindo inflamacao sistemica. A circulacao periférica aumenta, trazendo nutrientes para a pele.</p>
        <h3>Privacao de sono e acne</h3>
        <p>Apenas uma noite de sono insuficiente (<6 horas) ja eleva cortisol e PCR (proteina C-reativa, marcador inflamatorio). Cortisol elevado estimula sebaceas. Um ciclo de noites ruins pode desencadear um surto de acne dentro de dias.</p>
        <h3>Protocolo de higiene do sono</h3>
        <ul>
          <li><strong>Horario consistente</strong>: deite e acorde sempre no mesmo horario, inclusive fins de semana</li>
          <li><strong>Zero telas 1 hora antes</strong>: luz azul inibe melatonina. Ou use onibus de luz azul no celular</li>
          <li><strong>Temperatura do quarto</strong>: 18-20 graus e o range ideal para sono profundo</li>
          <li><strong>Escuridao total</strong>: qualquer fonte de luz prejudica a qualidade do sono</li>
          <li><strong>Fronha</strong>: troque semanalmente e prefira algodao. Acumula bacteria e oleosidade</li>
          <li><strong>Posicao</strong>: de costas e a melhor posicao tanto para a pele quanto para a simetria facial</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Calculo do horario de dormir</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Um ciclo de sono dura 90 minutos. Para acordar descansado, calcule: horario de acordar - (90 min x numero de ciclos). Para 5 ciclos (ideal), 7.5 horas. Durma em multiplos de 90 min para nao interromper ciclos.</p>
        </div>`,
        tasks: [
          'Defina hoje o horario fixo que voce vai deitar e o horario que vai acordar — e comprometa-se',
          'Calcule seu horario de dormir ideal usando o metodo de 90 minutos acima',
          'Bloqueie toda fonte de luz do seu quarto ou compre uma mascara de dormir',
          'Ative o filtro de luz azul no seu celular a partir das 20h hoje'
        ]
      },
      {
        title: 'Ingredientes Ativos: O Que Funciona de Verdade',
        desc: 'Guia completo de ingredientes dermatologicos',
        tag: 'Ciencia',
        body: `<p><strong>O mercado de skincare e cheio de promessas sem evidencia.</strong> Este modulo lista apenas ingredientes com evidencia clinica real.</p>
        <h3>Tratamento de acne</h3>
        <ul>
          <li><strong>Acido salicilico (BHA) 0.5-2%</strong>: lipossolúvel, penetra no poro e dissolve comedoes. Excelente para cravos e poros obstruidos.</li>
          <li><strong>Peroxido de benzoila 2.5-5%</strong>: antibacteriano, mata C. acnes. Comecar com 2.5% — mesma eficacia com menos irritacao.</li>
          <li><strong>Retinol / Tretinoina</strong>: retinol e o precursor OTC. Tretinoina e prescricao e mais potente. Ambos aumentam renovacao celular e previnem obstrucao de poros.</li>
          <li><strong>Niacinamida 5-10%</strong>: regula sebo, anti-inflamatorio, multipurpose.</li>
          <li><strong>Acido azelaico 10-20%</strong>: antibacteriano, anti-inflamatorio, despigmentante. Muito seguro.</li>
        </ul>
        <h3>Hidratacao e barreira</h3>
        <ul>
          <li><strong>Ceramidas</strong>: restauram a barreira cutanea. Essenciais para peles sensiveis e apos uso de ativos.</li>
          <li><strong>Acido hialuronico</strong>: humectante que atrai agua para a pele. Funciona melhor sobre pele umida.</li>
          <li><strong>Glicerina</strong>: humectante barato e eficaz. Presente em quase todos os hidratantes decentes.</li>
        </ul>
        <h3>Anti-envelhecimento e textura</h3>
        <ul>
          <li><strong>Retinol / Tretinoina</strong>: o padrao ouro para reducao de rugas e linhas finas.</li>
          <li><strong>Vitamina C (L-ascorbico 10-20%)</strong>: antioxidante, estimula colageno, clareante.</li>
          <li><strong>AHAs (glicolico, lactico)</strong>: esfoliantes quimicos que melhoram textura e luminosidade.</li>
          <li><strong>Peptideos</strong>: estimulam colageno. Evidencia moderada mas boa tolerabilidade.</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Regra de compatibilidade</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Nao misture: Retinol + AHAs/BHAs (mesma aplicacao). Retinol + Vitamina C (mesma aplicacao). Peroxido de benzoila + Retinol (desativa o retinol). Use ativos alternados ou em horarios diferentes.</p>
        </div>`,
        tasks: [
          'Revise seus produtos atuais e identifique quais ativos voce ja usa',
          'Elimine qualquer produto com ingredientes comedogenicos da sua rotina',
          'Escolha um ativo novo para introduzir gradualmente: salicilico, niacinamida ou retinol',
          'Monte um calendario de aplicacao para evitar incompatibilidades entre ativos'
        ]
      }
    ]
  },
  {
    id: 'hair',
    name: 'Cabelo',
    icon: '◐',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Qualquer textura',
    modules: [
      {
        title: 'Entendendo o Cabelo: Estrutura e Crescimento',
        desc: 'O que determina a saude e aparencia do seu cabelo',
        tag: 'Fundamentos',
        body: `<p><strong>Cabelo bonito nao e questao de sorte genetica exclusivamente.</strong> E o resultado de higiene correta, nutricao adequada e ausencia de danos. Entender a estrutura do fio e o primeiro passo.</p>
        <h3>Anatomia do fio de cabelo</h3>
        <p>O fio de cabelo tem duas partes: a <strong>raiz</strong> (viva, dentro do foliculo) e o <strong>haste</strong> (morta, o que voce ve). A haste e composta por tres camadas:</p>
        <ul>
          <li><strong>Medula</strong>: nucleo interno, ausente em alguns tipos de cabelo</li>
          <li><strong>Cortex</strong>: determina resistencia, elasticidade e cor. Onde a queratina vive.</li>
          <li><strong>Cuticula</strong>: camadas de escamas que protegem o cortex. Quando integra = cabelo brilhante. Quando danificada = frizz, ressecamento, quebra.</li>
        </ul>
        <h3>O ciclo de crescimento</h3>
        <p>Cada foliculo passa por tres fases: <strong>anagen</strong> (crescimento ativo, 2-7 anos), <strong>catagen</strong> (transicao, 2-3 semanas), e <strong>telogen</strong> (repouso/queda, 3 meses). Perder 50-100 fios por dia e normal.</p>
        <h3>O que mais danifica o cabelo</h3>
        <ul>
          <li>Calor excessivo sem protetor termico (chapinha, secador, babyliss)</li>
          <li>Processos quimicos: tintura, descoloracao, relaxamento</li>
          <li>Fricao mecanica: toalha abrasiva, escovar molhado com forca</li>
          <li>Deficiencias nutricionais: ferro, biotina, zinc, proteina</li>
          <li>Estresse cronico: pode desencadear efluvio telogen (queda difusa)</li>
        </ul>
        <p>A boa noticia: o foliculo em si e resistente. Com o estimulo certo, foliculos dormentes podem ser reativados e a saude do fio e totalmente restauravel.</p>`,
        tasks: [
          'Avalie o estado atual da sua cuticula: puxe um fio molhado gentilmente — se ele estica muito e quebra, esta danificado',
          'Identifique seus principais habitos danosos (calor, quimica, friccao)',
          'Calcule sua ingestao de proteina diaria — o cabelo e 90% queratina, uma proteina',
          'Fotografe seu cabelo hoje como ponto de partida'
        ]
      },
      {
        title: 'Rotina de Lavagem por Tipo de Cabelo',
        desc: 'Como lavar corretamente cada textura',
        tag: 'Higiene',
        body: `<p><strong>Lavar o cabelo corretamente e mais importante que qualquer produto caro.</strong> A tecnica errada cancela o melhor xampu do mundo.</p>
        <h3>Cabelo liso e ondulado (tipos 1 e 2)</h3>
        <p>Tende a ficar oleoso mais rapido. Frequencia de lavagem: 2-4x por semana. Use xampu com tensioativos suaves (sem sulfatos agressivos se usar calor com frequencia). Concentre o xampu no couro cabeludo, nao nas pontas. Condicionar apenas no comprimento, evitando a raiz.</p>
        <h3>Cabelo cacheado (tipo 3)</h3>
        <p>A cuticula aberta de cabelos cacheados perde umidade facilmente. Frequencia de lavagem: 1-2x por semana. Co-wash (lavar apenas com condicionador) entre as lavagens completas mantem o couro cabeludo menos ressecado. <strong>Nunca esfregue com toalha</strong> — use microfiber ou camiseta de algodao. Defina os cachos com creme ou gel enquanto o cabelo ainda esta completamente molhado.</p>
        <h3>Cabelo crespo (tipo 4)</h3>
        <p>A espiral fechada impede que a oleosidade natural chegue as pontas, tornando esses cabelos os mais secos. Frequencia de lavagem: 1x por semana ou menos. Pre-poo com oleo (coco, rici­no) 30-60 min antes de lavar protege da secagem do xampu. Condicionar com produtos de alta umectacao. LOC method (liquido, oleo, creme) para manter umidade.</p>
        <h3>Regras universais</h3>
        <ul>
          <li>Agua morna, nunca quente (abre cuticula permanentemente)</li>
          <li>Enxague com agua fria no final (fecha cuticula, adiciona brilho)</li>
          <li>Nunca escovar com forca quando molhado — use pente de dente largo de baixo para cima</li>
          <li>Secar o couro cabeludo completamente antes de dormir — umidade + calor = fungos</li>
        </ul>`,
        tasks: [
          'Identifique seu tipo de cabelo (1, 2, 3A/B/C ou 4A/B/C)',
          'Ajuste sua frequencia de lavagem para o recomendado ao seu tipo',
          'Implemente o enxague final com agua fria a partir de hoje',
          'Troque sua toalha por microfiber ou camiseta de algodao para secar'
        ]
      },
      {
        title: 'Nutricao para Cabelo Saudavel',
        desc: 'Vitaminas e minerais que definem o crescimento capilar',
        tag: 'Nutricao',
        body: `<p><strong>O cabelo e um indicador visivel de saude interna.</strong> Deficiencias nutricionais se manifestam no cabelo antes de se tornarem problemas clinicos evidentes.</p>
        <h3>Nutrientes essenciais</h3>
        <ul>
          <li><strong>Proteina</strong>: 1.6-2g/kg/dia. O cabelo e queratina — uma proteina. Sem proteina adequada, o crescimento e comprometido e a forca do fio cai.</li>
          <li><strong>Ferro</strong>: deficiencia e a principal causa de queda de cabelo em mulheres. Fontes: carne vermelha, figado, lentilha. Vitamina C melhora absorcao.</li>
          <li><strong>Biotina (B7)</strong>: deficiencia real de biotina causa queda. A maioria das pessoas nao e deficiente, mas quem tem dieta pobre se beneficia.</li>
          <li><strong>Zinco</strong>: regula o ciclo do foliculo. Deficiencia = queda e crescimento lento. 15-30mg/dia.</li>
          <li><strong>Vitamina D</strong>: receptores de vitamina D estao nos foliculos capilares. Deficiencia esta associada a alopecia.</li>
          <li><strong>Omega-3</strong>: anti-inflamatorio do couro cabeludo, melhora densidade e brilho.</li>
          <li><strong>Vitamina E</strong>: antioxidante que protege o foliculo do dano oxidativo. Presente em nozes, sementes.</li>
        </ul>
        <h3>O que evitar</h3>
        <ul>
          <li>Dietas muito restritivas: perda de peso rapida desencadeia efluvio telogen</li>
          <li>Acucar em excesso: glicacao prejudica a estrutura da queratina</li>
          <li>Alcool em excesso: interfere na absorcao de zinc e biotina</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Se voce tem queda de cabelo</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Exames basicos: hemograma completo, ferritina, TSH (tiroide), vitamina D. Queda de cabelo raramente e genetica pura — frequentemente ha deficiencias corrigiveis por tras.</p>
        </div>`,
        tasks: [
          'Calcule sua ingestao diaria de proteina e ajuste se necessario',
          'Se voce tem queda acima de 100 fios por dia, agende exames de ferritina e vitamina D',
          'Adicione uma fonte de omega-3 a sua dieta esta semana',
          'Adicione Zinco 15mg a sua suplementacao se nao consume carne regularmente'
        ]
      },
      {
        title: 'Estilos por Tipo de Cabelo',
        desc: 'Como maximizar a aparencia de qualquer textura',
        tag: 'Estilo',
        body: `<p><strong>Cabelo bonito nao significa cabelo liso.</strong> Cada textura tem estilos que a valorizam — o objetivo e entender os principios de proporcao, volume e contorno para a sua face especifica.</p>
        <h3>Proporcao e formato do rosto</h3>
        <p>O cabelo serve de moldura para o rosto. O objetivo de qualquer estilo e aproximar a face do formato oval (considerado o mais equilibrado). Principio:</p>
        <ul>
          <li><strong>Rosto redondo</strong>: adicione altura, evite volume lateral. Cortes que alongam.</li>
          <li><strong>Rosto quadrado</strong>: suavize angulos com volume lateral moderado. Evite cortes muito curtos nos lados.</li>
          <li><strong>Rosto triangular invertido</strong>: adicione volume na parte inferior. Evite franja larga.</li>
          <li><strong>Rosto oval</strong>: a maioria dos cortes funciona. Escolha baseado na textura e preferencia pessoal.</li>
        </ul>
        <h3>Cabelo liso: principios</h3>
        <p>Brilho e a principal forma de mostrar saude. Secar com secador em baixa temperatura, escovando no sentido do crescimento fecha a cuticula. Oleo finalizador aplicado minimamente nas pontas adiciona brilho sem empapar. Corte regular (6-8 semanas) elimina pontas duplas que destroem o visual.</p>
        <h3>Cabelo cacheado e crespo: definicao</h3>
        <p>A definicao dos cachos e o objetivo principal. Tecnica Squish to Condish: enquanto condiciona no banho, aperte os fios em direcao ao couro cabeludo para distribuir uniformemente. Aplique gel de fixacao sobre os fios ainda molhados e deixe secar ao ar. Nao toque ate secar completamente — qualquer toque cria frizz.</p>
        <h3>Cuidado universal: as pontas</h3>
        <p>Pontas danificadas comunicam descuido independente do tipo de cabelo. Hidratacao semanal e corte regular sao inegociaveis.</p>`,
        tasks: [
          'Determine o formato do seu rosto usando a fotografia de frente do seu baseline',
          'Pesquise 3 cortes recomendados para o seu formato de rosto e textura',
          'Marque um corte ou aparo nas proximas 2 semanas',
          'Experimente a tecnica de finalizacao correta para seu tipo de cabelo hoje'
        ]
      },
      {
        title: 'Saude do Couro Cabeludo',
        desc: 'Controle de oleosidade, caspa e inflamacao',
        tag: 'Cuidado basico',
        body: `<p><strong>O couro cabeludo e uma extensao da pele do rosto.</strong> Os mesmos principios se aplicam: microbioma, barreira, inflamacao.</p>
        <h3>Caspa (dermatite seborreica)</h3>
        <p>Caspa e causada pelo fungo Malassezia, que se alimenta de sebum e produz acido oleico — que irrita o couro cabeludo de pessoas geneticamente sensiveis. Nao e questao de falta de higiene.</p>
        <p>Tratamento eficaz:</p>
        <ul>
          <li><strong>Piritionato de zinco 1-2%</strong>: o ingrediente mais eficaz para caspa. Presente em xampus medicos. Use 2-3x/semana.</li>
          <li><strong>Sulfeto de selenio 2.5%</strong>: alternativa eficaz, especialmente para casos mais severos.</li>
          <li><strong>Cetoconazol 2%</strong>: prescricao, mais potente. Para casos resistentes.</li>
          <li><strong>Acido salicilico</strong>: dissolve as escamas fisicamente, facilitando remocao.</li>
        </ul>
        <h3>Couro cabeludo oleoso</h3>
        <p>Causas principais: excesso de lavagem (que remove sebum e estimula mais producao), produtos pesados proximos a raiz, e fatores hormonais. Nao massageie com forca ao lavar. Evite condicionador na raiz. Use finalizadores apenas no comprimento.</p>
        <h3>Couro cabeludo seco e irritado</h3>
        <p>Falta de umidade ou dano a barreira. Evite agua quente. Use xampu ultra-suave (sem sulfatos). Aplique oleo de jojoba no couro cabeludo 30 minutos antes de lavar. A jojoba tem composicao quimica semelhante ao sebum humano.</p>`,
        tasks: [
          'Examine seu couro cabeludo: ha caspa, vermelhidao ou irritacao?',
          'Se ha caspa, compre um xampu com piritionato de zinco para iniciar o tratamento',
          'Avalie se voce esta lavando muito ou pouco para seu tipo de couro cabeludo',
          'Massageie o couro cabeludo por 3 minutos com as pontas dos dedos — sem unhas — para estimular circulacao'
        ]
      }
    ]
  },
  {
    id: 'sleep',
    name: 'Sono Otimizado',
    icon: '◑',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Horarios e qualidade',
    modules: [
      {
        title: 'A Ciencia do Sono e a Aparencia',
        desc: 'Por que dormir e o melhor looksmaxing existente',
        tag: 'Fundamentos',
        body: `<p><strong>Sem sono adequado, todos os outros esforcos sao comprometidos.</strong> Durante o sono o corpo repara tecidos, libera hormonios de crescimento, consolida memoria motora e regula inflamacao. E o fundamento de tudo.</p>
        <h3>O que acontece durante o sono</h3>
        <p>O sono e dividido em ciclos de aproximadamente 90 minutos, cada um com fases:</p>
        <ul>
          <li><strong>N1 e N2 (sono leve)</strong>: transicao e preparacao. Temperatura cai, frequencia cardiaca diminui.</li>
          <li><strong>N3 (sono profundo/ondas delta)</strong>: reparacao fisica massiva. Pico de GH. Tecidos sao reparados. Ossos e musculos sao reconstruidos. Sistema imune e ativado.</li>
          <li><strong>REM (sono paradoxal)</strong>: consolidacao de memoria, processamento emocional, e curiosamente — reparo neurologico.</li>
        </ul>
        <h3>Impacto visivel da privacao de sono</h3>
        <p>Estudos com fotos de pessoas com sono insuficiente mostram que observadores avaliam o rosto como menos atraente, menos saudavel e mais velho. Os marcadores visíveis incluem: olheiras mais pronunciadas, pele mais opaca, parpados mais caidos, linhas de expressao mais marcadas, e levemente mais assimetrico.</p>
        <h3>GH e remodelacao facial durante o sono</h3>
        <p>O pico de hormonio do crescimento ocorre nas primeiras 2-3 horas de sono profundo. Com sono de qualidade, isso contribui diretamente para: manutencao de volume osseo facial, turgidez e elasticidade da pele, reparacao de micro-danos nos tecidos. Com sono ruim: remodelacao comprometida, acne aumentada, e perda progressiva de volume ao longo do tempo.</p>`,
        tasks: [
          'Registre quantas horas dormiu nos ultimos 7 dias e calcule a media',
          'Identifique qual e a sua maior barreira para dormir bem',
          'Defina um horario fixo de despertar para amanha — o mesmo sera mantido por 30 dias',
          'Calcule o horario de dormir ideal usando o metodo de 90 minutos (horario acordar - 7.5h = horario de dormir)'
        ]
      },
      {
        title: 'Calcule Seu Horario de Sono',
        desc: 'O protocolo cientifico para dormir na hora certa',
        tag: 'Protocolo',
        body: `<p><strong>Dormir 8 horas na hora errada e menos eficaz que dormir 7 horas no horario biologico correto.</strong> O ritmo circadiano precisa estar sincronizado.</p>
        <h3>O ritmo circadiano</h3>
        <p>O corpo tem um relogio biologico de 24 horas sincronizado principalmente pela luz solar. A melatonina começa a subir 2 horas antes do seu horario natural de dormir. A temperatura corporal cai durante o sono e sobe ao amanhecer, desencadeando o despertar.</p>
        <h3>Como calcular seu horario ideal</h3>
        <p>O metodo mais preciso e o seguinte:</p>
        <ol>
          <li>Nos proximos 5 dias sem compromisso, durma sem alarme</li>
          <li>Observe quando voce sente sono naturalmente e quando acorda naturalmente</li>
          <li>Esse e seu cronotipo real. Respeite-o tanto quanto possivel.</li>
        </ol>
        <p>Se sua vida exige acordar em horario fixo:</p>
        <ul>
          <li>Defina o horario de acordar como ancora</li>
          <li>Subtraia 7.5 horas (5 ciclos de 90min) para o horario de dormir</li>
          <li>Subtraia mais 20-30 minutos para latencia (tempo que voce leva para dormir)</li>
        </ul>
        <h3>Sincronizacao do ritmo circadiano</h3>
        <ul>
          <li><strong>Luz matinal</strong>: expor-se a luz solar nos primeiros 30-60 minutos apos acordar e o sincronizador mais poderoso do ritmo circadiano</li>
          <li><strong>Evitar luz azul a noite</strong>: a partir das 21h, reduzir luz artificial e telas</li>
          <li><strong>Consistencia</strong>: o ritmo circadiano e reforçado pela regularidade. Fins de semana com horarios radicalmente diferentes causam "jet lag social"</li>
          <li><strong>Temperatura</strong>: quarto frio (18-20 graus) acelera a queda de temperatura corporal necessaria para dormir</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Metodo dos 90 minutos</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Acorde 6:30? Durma as 23:00 (7.5h = 5 ciclos). Ou 00:30 (6h = 4 ciclos). Sempre calcule em multiplos de 90 min para nao interromper ciclos. Acordar no meio de um ciclo = cansaco, mesmo com horas suficientes.</p>
        </div>`,
        tasks: [
          'Calcule seu horario de dormir ideal a partir do seu horario fixo de acordar',
          'Coloque o alarme de dormir no celular — sim, para deitar, nao para acordar',
          'Saia de casa por 10 minutos amanha de manha nos primeiros 30 min apos acordar para sincronizar o ritmo circadiano',
          'Configure o modo nao-perturbar no celular para ativar 1 hora antes do horario de dormir'
        ]
      },
      {
        title: 'Suplementacao para Sono',
        desc: 'O que realmente funciona para melhorar o sono',
        tag: 'Suplementos',
        body: `<p><strong>Suplementos podem ser uteis, mas nunca substituem as praticas comportamentais.</strong> Use como complemento, nao como muleta.</p>
        <h3>Suplementos com evidencia solida</h3>
        <ul>
          <li><strong>Magnesio glicinato 200-400mg</strong>: o suplemento mais respaldado para qualidade de sono. Reduz latencia, aumenta tempo de sono profundo. Forme glicinato e preferida (menos efeito laxativo).</li>
          <li><strong>Melatonina 0.5-1mg</strong>: eficaz principalmente para sincronizar ritmo circadiano e para viagens com mudanca de fuso. Doses altas (5-10mg) nao sao mais eficazes e podem ter efeito oposto. Use 30-60 min antes de dormir.</li>
          <li><strong>L-teanina 100-200mg</strong>: aminoacido do cha verde. Reduz ansiedade e promove relaxamento sem sedacao. Sem efeito rebote.</li>
          <li><strong>Ashwagandha KSM-66 300-600mg</strong>: adaptogeno que reduz cortisol noturno. Melhora qualidade do sono em pessoas com estresse elevado. Resultados em 4-8 semanas.</li>
        </ul>
        <h3>O que evitar</h3>
        <ul>
          <li><strong>Cafeina apos 14h</strong>: meia-vida de 5-7 horas. Cafe das 15h ainda esta ativo as 22h.</li>
          <li><strong>Alcool</strong>: induz sono mas fragmenta o sono profundo e suprime REM drasticamente. Sono com alcool nao e reparador.</li>
          <li><strong>Somniferos de prescrição</strong>: dependencia, tolerancia e alteracao da arquitetura do sono. Apenas com indicacao medica.</li>
        </ul>
        <div class="info-box">
          <div class="info-box-title">Stack basico</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Magnesio Glicinato 400mg + L-teanina 200mg, 30 minutos antes de dormir. Esse par e seguro, eficaz e acessivel. Adicione Ashwagandha se o seu problema principal for estresse.</p>
        </div>`,
        tasks: [
          'Calcule seu tempo atual de ingestao de cafeina e avalie se esta impactando o sono',
          'Compre magnesio glicinato se nao tiver — e o suplemento de melhor custo-beneficio para sono',
          'Elimine o alcool por 7 dias e documente o impacto na qualidade do sono',
          'Implemente o stack basico por 14 dias e avalie os resultados'
        ]
      }
    ]
  },
  {
    id: 'posture',
    name: 'Postura e Corpo',
    icon: '|',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Linguagem corporal',
    modules: [
      {
        title: 'Fundamentos da Postura Ideal',
        desc: 'O que a postura correta faz pela sua aparencia',
        tag: 'Fundamentos',
        body: `<p><strong>Postura e linguagem corporal comunicam status e saude antes que voce abra a boca.</strong> Uma postura ruim pode cancelar qualquer progresso facial.</p>
        <h3>O que postura comunica</h3>
        <p>Estudos de psicologia social mostram que postura ereta esta associada a maior confiança percebida, dominancia social, e atratividade. Postura encurvada comunica submissao, insegurança e doenca. O observador processa isso em milissegundos, antes de qualquer avaliacao consciente.</p>
        <h3>Checklist da postura ideal</h3>
        <ul>
          <li>Pe paralelos, peso igualmente distribuido</li>
          <li>Joelhos levemente flexionados, nunca travados</li>
          <li>Pelve neutra (nem inclinada para frente nem para tras em excesso)</li>
          <li>Abdomem levemente contraido</li>
          <li>Ombros para tras e para baixo — nao levantados em direcao as orelhas</li>
          <li>Peito aberto, esternao levemente para cima</li>
          <li>Pescoco longo, queixo paralelo ao chao</li>
          <li>Coroa da cabeça apontando para o teto</li>
        </ul>
        <h3>Por que a maioria das pessoas tem postura ruim</h3>
        <p>A vida moderna cria encurtamentos musculares sistematicos: flexores do quadril encurtados de sentar, peitorais encurtados de tela, trapezio superior tensionado de estresse, e suboccipitais contraidos de texto no celular. Esses desequilibrios precisam ser atacados diretamente — conscientizar a postura sem corrigir os encurtamentos e ineficaz a longo prazo.</p>`,
        tasks: [
          'Tire uma foto lateral da sua postura atual — seja honesto sobre os desvios',
          'Identifique os 2 principais desvios posturais que voce tem',
          'Execute o checklist de postura e mantenha por 10 minutos conscientes agora',
          'Estabeleca um lembrete a cada 2 horas no celular: "verificar postura"'
        ]
      },
      {
        title: 'Correccao de Postura: Protocolos de Exercicios',
        desc: 'Exercicios especificos para cada desvio postural',
        tag: 'Exercicios',
        body: `<p><strong>Conscientizar a postura sem corrigir os desequilibrios musculares e trabalho de Sisifos.</strong> Voce precisa alongar o que esta encurtado e fortalecer o que esta fraco.</p>
        <h3>Cifose toracica (costas arredondadas)</h3>
        <p>Causa: peitorais e anteriores encurtados, romboides e retratores escapulares fracos.</p>
        <ul>
          <li><strong>Alongamento de peitoral</strong>: encaixe a mao em uma parede/porta e gire o corpo para longe. 30 segundos cada lado, 3x/dia.</li>
          <li><strong>Face pulls</strong>: no cabo ou com elastico. 3x15 diarios. O exercicio numero um para postura de ombros.</li>
          <li><strong>Band pull-aparts</strong>: puxar o elastico para os lados mantendo os bracos estendidos. 3x20 diarios.</li>
          <li><strong>Rows</strong>: remada com barra, halter ou cabo. 3x10-12, 3-4x/semana.</li>
        </ul>
        <h3>Hiperlordose lombar (barriga para frente)</h3>
        <p>Causa: flexores do quadril encurtados (iliopsoas), eretores da coluna tensionados, gluteos e abdomen fracos.</p>
        <ul>
          <li><strong>Alongamento do iliopsoas</strong>: afundo profundo com joelho atras no chao. 60 segundos cada lado, 2x/dia.</li>
          <li><strong>Prancha</strong>: isometrico para estabilidade lombar. Comece com 30 segundos, aumente progressivamente.</li>
          <li><strong>Glute bridges</strong>: fortalecem os gluteos, o antagonista dos flexores do quadril. 3x15 diarios.</li>
        </ul>
        <h3>Cabeca para frente</h3>
        <p>Causa: suboccipitais encurtados, profundos do pescoco fracos.</p>
        <ul>
          <li><strong>Chin tucks</strong>: retraia o queixo suavemente. 3x15, varias vezes ao dia.</li>
          <li><strong>Alongamento suboccipital</strong>: queixo para baixo + mao na nuca puxando suavemente para baixo. 30 segundos, 3x/dia.</li>
        </ul>`,
        tasks: [
          'Identifique seu desvio postural principal e execute o protocolo correspondente hoje',
          'Adicione face pulls ou band pull-aparts ao seu treino — sao os mais impactantes',
          'Execute chin tucks 3x agora e defina para ser parte da sua rotina matinal',
          'Incorporate o alongamento do iliopsoas na sua rotina diaria'
        ]
      }
    ]
  },
  {
    id: 'grooming',
    name: 'Grooming',
    icon: '▲',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Higiene e apresentacao',
    modules: [
      {
        title: 'Higiene Pessoal: O Minimo Inegociavel',
        desc: 'Fundamentos que afetam imediatamente como voce e percebido',
        tag: 'Basico',
        body: `<p><strong>Higiene e a base. Nao existe looksmaxing sem ela.</strong> Um rosto bem estruturado perde para um rosto comum com higiene impecavel.</p>
        <h3>A lista inegociavel</h3>
        <ul>
          <li><strong>Banho diario</strong>: agua morna, sabonete de pH neutro para o corpo. Secar completamente antes de vestir.</li>
          <li><strong>Dentição</strong>: escovar 2 minutos 2x ao dia com pasta fluoretada. Fio dental diario — sem excecao. Consulta odontologica semestral. Dentes brancos e alinhados estao entre os maiores sinalizadores de saúde e atratividade.</li>
          <li><strong>Halitose</strong>: 90% da halitose vem da lingua. Raspe a lingua com limpador de lingua todas as manhas antes de escovar. Agua suficiente durante o dia. Dente cariado ou gengivite devem ser tratados.</li>
          <li><strong>Desodorante/antiperspirante</strong>: aplicar na axila seca. Para maior eficacia, aplicar na noite anterior (o ativo age melhor sem suor presente).</li>
          <li><strong>Unhas</strong>: curtas, limpas, sem rebarbas. Unhas mal cuidadas comunicam descuido de forma subconsciente imediata.</li>
          <li><strong>Pelos nasais e auriculares</strong>: apare regularmente. Aparadores electricos sao baratos e seguros.</li>
          <li><strong>Pelos faciais</strong>: barba ou barbeada — mas sempre defina e mantenha a opcao escolhida com precisao.</li>
        </ul>
        <h3>Roupas e odor</h3>
        <p>Roupas limpas e essencial — obviamente. Mas detalhe importante: fabric conditioner em excesso pode causar resistencia bacteriana nos texteis, paradoxalmente piorando o odor com o tempo. Lavar regularmente e suficiente.</p>`,
        tasks: [
          'Compre um limpador de lingua se nao tiver e use amanha de manha',
          'Compre fio dental se nao tiver — use hoje a noite',
          'Examine seus pelos faciais, nasais e auriculares e aparē o que for necessario',
          'Verifique se suas unhas estao cortadas e limpas'
        ]
      },
      {
        title: 'Barba: Como Maximizar o Impacto',
        desc: 'Barba como ferramenta de contorno facial',
        tag: 'Barba',
        body: `<p><strong>A barba pode tanto adicionar quanto subtrair da estrutura facial.</strong> A escolha e o cuidado certos podem iludir proporcoes e criar angulos que levam anos para desenvolver naturalmente.</p>
        <h3>Barba como contorno</h3>
        <p>A barba e uma ferramenta de escultura facial. Com a definicao certa, ela pode:</p>
        <ul>
          <li>Criar a ilusao de mandibula mais larga e angulada</li>
          <li>Disfarcar retrognacia leve (queixo recuado)</li>
          <li>Adicionar volume ao terco inferior em rostos com face longa</li>
          <li>Criar angulo onde nao existe estrutura ossea</li>
        </ul>
        <h3>Regras de definicao de barba</h3>
        <ul>
          <li><strong>Linha do pescoco</strong>: nunca acima do pomo de adao. A linha deve ser 2 dedos acima do pomo de adao, curva natural seguindo o angulo mandibular. Linha muito alta cria "barba flutuante" e elimina o beneficio de estrutura.</li>
          <li><strong>Bochechas</strong>: a maioria das pessoas deve fazer uma linha limpa nas bochechas. Se o crescimento e natural e bem definido, pode deixar crescer naturalmente.</li>
          <li><strong>Simetria</strong>: use guia de aparador. Assimetria na barba e mais perceptivel que no cabelo.</li>
        </ul>
        <h3>Cuidado com a barba</h3>
        <ul>
          <li>Oleo de barba: hidrata os fios e a pele por baixo. Aplique em barba levemente umida</li>
          <li>Balsamo: controla frizz e da forma em barbas medias e longas</li>
          <li>Escova de javali: distribui os oleos naturais e treina os fios na direcao desejada</li>
          <li>Aparagem regular: mesmo para quem quer barba longa, aparar as pontas irregulares mensalmente mantem o aspecto cuidado</li>
        </ul>`,
        tasks: [
          'Avalie sua linha de barba atual — ela esta na posicao correta?',
          'Se voce usa barba, defina e corrija a linha do pescoco segundo o guia acima',
          'Compre oleo de barba se nao tiver — e o minimo para barba saudavel',
          'Decida o estilo de barba ideal para o seu formato de rosto e mandibula'
        ]
      }
    ]
  },
  {
    id: 'fitness',
    name: 'Corpo e Fitness',
    icon: '◆',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Composicao corporal',
    modules: [
      {
        title: 'Composicao Corporal e Atratividade',
        desc: 'O impacto do corpo na percepcao de atratividade geral',
        tag: 'Fundamentos',
        body: `<p><strong>Composicao corporal e o multiplicador mais acessivel de atratividade.</strong> Proporcoes corporais sao avaliadas inconscientemente por todos os observadores.</p>
        <h3>O que a pesquisa mostra</h3>
        <p>Estudos de atratividade fisica mostram consistentemente que certas proporcoes corporais sao valoradas transculturalmente:</p>
        <ul>
          <li><strong>Masculino</strong>: relacao cintura-ombro de 0.75 ou menos e o preditor mais forte de atratividade masculina. Ombros largos, cintura estreita. Proporcionado, nao necessariamente "grande".</li>
          <li><strong>Feminino</strong>: relacao cintura-quadril de 0.7 e o preditor mais forte. Independe do tamanho absoluto.</li>
          <li><strong>Gordura corporal</strong>: muito acima ou abaixo dos ranges saudaveis reduz atratividade. O range de maior atratividade percebida e geralmente 10-18% para homens e 18-25% para mulheres.</li>
        </ul>
        <h3>Por que treinar forca especificamente</h3>
        <p>O treino de forca e superior ao cardio para looksmaxing pelas seguintes razoes:</p>
        <ul>
          <li>Hipertrofia muscular cria as proporcoes valorizadas diretamente</li>
          <li>Aumenta testosterona endogena</li>
          <li>Aumenta densidade ossea</li>
          <li>Aumenta IGF-1 e GH</li>
          <li>Melhora postura ao fortalecer musculatura postural</li>
          <li>Aumenta metabolismo de repouso facilitando manutencao do peso</li>
        </ul>
        <h3>Prioridades de hipertrofia para looksmaxing</h3>
        <p>Se o objetivo e atratividade, priorizE: deltoide lateral (largura de ombros), trapezio superior (espessura de pescoco), lats (formato de V), gluteos (proporcao corpo). Os musculos que mais contribuem para as proporcoes valorizadas.</p>`,
        tasks: [
          'Meça sua relacao cintura-ombro ou cintura-quadril e calcule o valor atual',
          'Defina ou revise seu protocolo de treino de forca — deve incluir movimentos compostos',
          'Calcule sua gordura corporal aproximada e defina uma meta realista',
          'Estabeleca um treino de 3-4 dias por semana com enfase nos grupos musculares prioritarios'
        ]
      },
      {
        title: 'Treino de Forca: Protocolo para Looksmaxing',
        desc: 'Como estruturar o treino para maximizar proporcoes',
        tag: 'Treino',
        body: `<p><strong>Um programa de treino eficaz nao precisa ser complexo.</strong> Consistencia com os movimentos certos supera qualquer programa sofisticado executado de forma inconsistente.</p>
        <h3>Principios de programacao</h3>
        <ul>
          <li><strong>Progressao de carga</strong>: adicione peso ou repeticoes a cada semana ou a cada 2 semanas. Sem progressao = sem estimulo = sem adaptacao.</li>
          <li><strong>Volume adequado</strong>: 10-20 series semanais por grupo muscular para hipertrofia. Comecantes se beneficiam de volumes menores.</li>
          <li><strong>Frequencia</strong>: cada musculo deve ser estimulado 2x por semana para crescimento otimo.</li>
          <li><strong>Tecnica antes de peso</strong>: amplitude completa de movimento com carga adequada produz mais hipertrofia que parciais com peso alto.</li>
        </ul>
        <h3>Programa 3 dias (full body)</h3>
        <p>Segunda: Agachamento, Supino, Remada, Face pull, Triceps. Quarta: Levantamento terra, Desenvolvimento, Chin-up/Pulldown, Rosca, Abdomen. Sexta: Leg press, Supino inclinado, Remada curvada, Elevacao lateral, Gluteos.</p>
        <h3>Enfase em looksmaxing</h3>
        <ul>
          <li><strong>Elevacao lateral</strong>: 4 series de 15-20 repetições por treino. O exercicio mais importante para criar a silhueta em V. A maioria das pessoas faz muito poco.</li>
          <li><strong>Face pulls</strong>: nao e opcional. Saude dos ombros, postura e largura de pescoco.</li>
          <li><strong>Remada</strong>: espessura de costas e a diferença entre um corpo mediocre e um bom.</li>
          <li><strong>Desenvolvimento</strong>: deltoide frontal e lateral, essencial para a silhueta.</li>
        </ul>`,
        tasks: [
          'Adote o programa de 3 dias sugerido ou ajuste seu programa atual para incluir os exercicios prioritarios',
          'Execute 4 series de elevacao lateral hoje, com tecnica estrita',
          'Registre seus pesos e repeticoes atuais para comecar a monitorar progressao',
          'Defina o dia e horario fixo dos seus 3 treinos semanais'
        ]
      }
    ]
  },
  {
    id: 'advanced',
    name: 'Tecnicas Avancadas',
    icon: '●',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Proximos niveis',
    modules: [
      {
        title: 'Mewing: Tecnica Completa e Avancada',
        desc: 'O protocolo completo de reposicionamento lingual',
        tag: 'Avancado',
        body: `<p><strong>Mewing e o nome popular dado ao posicionamento ortotrópico da lingua, desenvolvido pelo ortodontista Dr. John Mew.</strong> E uma das poucas intervencoes nao-cirurgicas com potencial documentado de alterar a estrutura do terco medio facial ao longo do tempo.</p>
        <h3>A tecnica correta — detalhada</h3>
        <p>A maioria das pessoas pratica mewing incorretamente, obtendo zero resultado ou criando problemas. A tecnica correta:</p>
        <ol>
          <li><strong>Toda a lingua no palato</strong>: nao apenas a ponta. A parte posterior da lingua (a base, que muitos nao conseguem controlar inicialmente) deve estar firmemente contra o palato posterior. Isso e o que cria a forca relevante.</li>
          <li><strong>Pressao firme mas nao forcada</strong>: a lingua deve estar em contato ativo com o palato, nao apenas encostada levemente.</li>
          <li><strong>Dentes em contato leve (oclusao habitual)</strong>: os dentes superiores e inferiores devem estar em oclusao suave, nao abertos nem mordidos com forca.</li>
          <li><strong>Labios fechados</strong>: sem esforco, naturalmente.</li>
          <li><strong>Respiracao nasal</strong>: o mewing e incompativel com respiracao bucal. Se voce nao consegue respirar pelo nariz, trate primeiro a obstrucao nasal (desvio de septo, rinite alergica).</li>
        </ol>
        <h3>Progressao</h3>
        <p>Para a maioria das pessoas, conscientizar a postura posterior da lingua e o maior desafio. Exercicio de ativacao: empurre a lingua no palato com a maxima forca por 5 segundos, relaxe, repita. Isso ativa os musculos da base da lingua que sao geralmente inativos.</p>
        <h3>Hard mewing vs soft mewing</h3>
        <p>Hard mewing implica pressao maxima constante. Nao e recomendado. Causa tensao na ATM e dores. Soft mewing — pressao moderada e constante — e o protocolo correto. Mais como uma postura habitual do que um exercicio ativo.</p>
        <div class="info-box">
          <div class="info-box-title">Resultado real</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Adultos veem mudancas mais lentas que adolescentes, mas resultados documentados incluem: expansao do arco palatino, melhora de mordida cruzada leve, e melhora da projeccao do terco medio em praticantes de longo prazo (1+ anos). Nao e rapido.</p>
        </div>`,
        tasks: [
          'Execute o exercicio de ativacao da base da lingua: 5s forca maxima, 5s repouso, 10 repeticoes',
          'Verifique se sua respiracao e nasal — se for bucal, identifique a causa',
          'Pratique a postura completa de mewing por 30 minutos conscientes hoje',
          'Registre se voce sente algum desconforto na ATM — se sim, reduza a pressao'
        ]
      },
      {
        title: 'Iluminacao e Fotografia: Aparecer ao Maximo',
        desc: 'Como a luz altera completamente a percepcao facial',
        tag: 'Pratico',
        body: `<p><strong>A mesma face pode parecer completamente diferente dependendo da iluminacao.</strong> Entender iluminacao e uma habilidade pratica com aplicacoes imediatas.</p>
        <h3>Como a luz cria estrutura</h3>
        <p>Luz e sombra criam a percepcao de volume e estrutura. Uma fonte de luz bem posicionada pode criar sombras que enfatizam zigomas, mandibula e estrutura orbital — estrutura que voce pode ainda estar desenvolvendo.</p>
        <h3>Angulos de luz por objetivo</h3>
        <ul>
          <li><strong>Luz de cima (45 graus frontal superior)</strong>: cria sombras naturais sob os zigomas e destaques no osso frontal. Mais liso e definido. Ideal para fotos e chamadas de video.</li>
          <li><strong>Luz de baixo</strong>: sombras anti-naturais que enfatizam olheiras e criam efeito "horror". Evite.</li>
          <li><strong>Luz lateral</strong>: maximiza percebida profundidade e definicao mandibular. Otimo para perfis.</li>
          <li><strong>Luz frontal difusa</strong>: elimina sombras e "achata" o rosto. O tipo mais lisonjeiro para peles com imperfeicoes, mas menos estrutural.</li>
        </ul>
        <h3>Para chamadas de video e fotos</h3>
        <ul>
          <li>Posicione a camera na altura dos olhos ou levemente acima — nunca abaixo</li>
          <li>Use uma fonte de luz natural (janela) na sua frente, nao atras</li>
          <li>Camera de frente, nao angulo de baixo para cima (cria distorcao)</li>
          <li>Para fotos de perfil: luz levemente de frente-lateral enfatiza jawline</li>
        </ul>
        <h3>Roupas e contraste</h3>
        <p>Roupas de cores escuras proximas ao rosto criam contraste que pode destacar os tracos faciais. Golas que enquadram o rosto podem influenciar a percepcao de formato facial. Detalhes que poucos consideram mas que fazem diferença consistente.</p>`,
        tasks: [
          'Experimente diferentes posicoes de iluminacao em sua casa e fotografe cada uma',
          'Identifique a iluminacao que melhor enfatiza sua estrutura facial',
          'Ajuste a altura da camera para o nivel dos olhos em todas as chamadas de video',
          'Experimente uma fonte de luz lateral para uma foto de perfil e avalie a diferença'
        ]
      },
      {
        title: 'Avaliacao de Progresso e Metricas',
        desc: 'Como medir e monitorar resultados objetivamente',
        tag: 'Sistemico',
        body: `<p><strong>O que nao e medido nao pode ser melhorado.</strong> Estabelecer metricas objetivas e o que separa uma pratica estruturada de uma colecao de habitos aleatorios.</p>
        <h3>Metricas faciais</h3>
        <ul>
          <li><strong>Fotos de frente padronizadas</strong>: mesma luz, mesma distancia, mesma expressao (neutra). Mensal.</li>
          <li><strong>Fotos de perfil padronizadas</strong>: identicas condicoes, 90 graus exatos. Mensal.</li>
          <li><strong>Largura mandibular</strong>: meça em milimetros de angulo a angulo com regua. Trimestral.</li>
          <li><strong>Simetria</strong>: analise das fotos de frente com linha central. Identificar mudancas em assimetrias.</li>
        </ul>
        <h3>Metricas de saude e corpo</h3>
        <ul>
          <li><strong>Peso e composicao corporal</strong>: semanal (mesmo dia, mesma hora, em jejum)</li>
          <li><strong>Medidas corporais</strong>: ombro, cintura, quadril. Mensal.</li>
          <li><strong>Performance no treino</strong>: cargas e repeticoes por exercicio. A cada treino.</li>
          <li><strong>Sono</strong>: horas de sono e qualidade subjetiva (1-10). Diario.</li>
          <li><strong>Pele</strong>: contagem de lesoes ativas, areas de hiperpigmentacao. Semanal.</li>
        </ul>
        <h3>O sistema de registro</h3>
        <p>Use uma planilha simples ou aplicativo de notas. O que importa e a consistencia do registro, nao a sofisticacao da ferramenta. Uma foto mensal bem documentada vale mais que 100 fotos esparsas sem padrao.</p>
        <div class="info-box">
          <div class="info-box-title">A regra dos 90 dias</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">A maioria das mudancas significativas em osso, pele e corpo leva no minimo 90 dias para ser visivelmente mensuravel. Comprometa-se com um protocolo por no minimo 3 meses antes de avaliar se esta funcionando.</p>
        </div>`,
        tasks: [
          'Configure um album de fotos padronizado com as datas e condicoes de cada foto',
          'Tire hoje as fotos de frente e de perfil baseline com as condicoes padronizadas',
          'Crie uma planilha ou documento para registrar suas metricas mensalmente',
          'Defina uma data fixa mensal para revisao de progresso — coloque no calendario'
        ]
      }
    ]
  },
  {
    id: 'mindset',
    name: 'Mentalidade',
    icon: '○',
    color: 'rgba(255,255,255,0.06)',
    desc: 'Disciplina e consistencia',
    modules: [
      {
        title: 'A Mentalidade Correta para Looksmaxing',
        desc: 'Como abordar o processo de forma saudavel e eficaz',
        tag: 'Mentalidade',
        body: `<p><strong>Looksmaxing sem a mentalidade correta leva a obsessao, dismorfia ou desistencia rapida.</strong> A mentalidade certa e o que faz a diferença entre resultados de longo prazo e frustracao.</p>
        <h3>O que looksmaxing nao e</h3>
        <p>Looksmaxing nao e uma busca por perfeicao impossivel. Nao e comparacao constante com padroes de fotomanipulacao. Nao e uma fonte de auto-estima. E uma pratica de otimizacao — o mesmo tipo de racionalizacao que voce aplica ao treino, a dieta e a carreira.</p>
        <h3>O enquadramento correto</h3>
        <p>O looksmaxing e sobre maximizar o seu potencial genetico — nao sobre alcancar um padrao externo arbitrario. Cada pessoa tem uma estrutura genetica com um teto de potencial. O objetivo e aproximar-se desse teto com consistencia e inteligencia.</p>
        <h3>Paciencia como prerequisito</h3>
        <p>Mudancas osseas levam anos. Mudancas de composicao corporal levam meses. Mudancas de pele levam semanas a meses. Quem espera resultados rapidos ou desiste ou adota comportamentos extremos. A perspectiva correta e de anos, nao semanas.</p>
        <h3>Quando parar</h3>
        <p>Se voce percebe que a preocupacao com aparencia esta ocupando mais de 1-2 horas de pensamento por dia, interferindo em relacionamentos, causando ansiedade significativa ou comportamentos compulsivos, isso e um sinal para avaliar se a pratica esta sendo saudavel. Dismorfia corporal e uma condicao real que requer ajuda profissional.</p>
        <div class="info-box">
          <div class="info-box-title">O principio da alavanca</div>
          <p style="font-size:14px;color:#e8e8ed;line-height:1.6">Higiene, postura, composicao corporal, e pele clara representam 80% do impacto de atratividade e sao amplamente controlaveis. Estrutura ossea e o restante. Trabalhe primeiro no que tem o maior retorno imediato.</p>
        </div>`,
        tasks: [
          'Escreva quais sao suas tres principais motivacoes para looksmaxing — sao saudaveis?',
          'Avalie se a quantidade de tempo que voce gasta pensando em aparencia e proporcional',
          'Defina seus objetivos especificos em termos de processo (habitos) nao de resultado (numeros)',
          'Compartilhe seus objetivos com alguem de confiança para accountability'
        ]
      },
      {
        title: 'Construindo Habitos que Duram',
        desc: 'Como garantir consistencia a longo prazo',
        tag: 'Habitos',
        body: `<p><strong>Nenhum protocolo funciona sem consistencia.</strong> A maioria das falhas em looksmaxing nao e falta de conhecimento — e falta de execucao consistente ao longo do tempo.</p>
        <h3>A ciencia dos habitos</h3>
        <p>Habitos funcionam por um loop de tres partes: gatilho, rotina, recompensa. Para criar um habito duradouro, e preciso ancorar o novo comportamento em um gatilho existente e garantir que a recompensa seja imediata ou psicologicamente satisfatoria.</p>
        <h3>Estrategias comprovadas</h3>
        <ul>
          <li><strong>Habito stacking</strong>: adicione o novo habito imediatamente antes ou depois de um habito ja estabelecido. "Depois de escovar os dentes, farei minha rotina de skincare".</li>
          <li><strong>Reducao de friccao</strong>: deixe todos os produtos de skincare visiveis sobre a pia. Deixe o protocolodo mewing como lembrete no celular. Quanto menos friccao para iniciar, maior a probabilidade de execucao.</li>
          <li><strong>Tempo minimo</strong>: em dias dificeis, comprometa-se apenas com o minimo. Uma vez iniciado, a maioria das pessoas completa a rotina. O hab
