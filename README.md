<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fernanda Ribeiro | Portfólio</title>
<meta name="description" content="Portfólio de Fernanda Ribeiro, desenvolvedora em formação com foco em Back-end Java e desenvolvimento Web.">
<link rel="icon" href="https://github.com/f3f3h.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&family=Fira+Code:wght@500&display=swap" rel="stylesheet">
<style>
  :root {
    --rosa: #c2185b;
    --rosa-claro: #f06292;
    --rosa-bg: #fff0f6;
    --rosa-borda: #f8c8dc;
    --vinho: #4a0d2b;
    --texto: #3a2430;
    --texto-suave: #7a5c6a;
    --branco: #ffffff;
    --raio: 18px;
    --sombra: 0 10px 30px rgba(194, 24, 91, .10);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body { font-family: 'Poppins', system-ui, sans-serif; color: var(--texto); background: var(--branco); line-height: 1.65; }
  a { color: inherit; text-decoration: none; }
  img { max-width: 100%; display: block; }
  .container { width: min(1100px, 92%); margin: 0 auto; }
  section { padding: 90px 0; }
  .titulo-secao { text-align: center; margin-bottom: 48px; }
  .titulo-secao span { font-family: 'Fira Code', monospace; color: var(--rosa); font-size: .9rem; }
  .titulo-secao h2 { font-size: clamp(1.8rem, 4vw, 2.4rem); color: var(--vinho); font-weight: 700; }

  /* Navegação */
  header { position: fixed; inset: 0 0 auto 0; z-index: 50; background: rgba(255,255,255,.85); backdrop-filter: blur(10px); border-bottom: 1px solid var(--rosa-borda); }
  nav { display: flex; align-items: center; justify-content: space-between; height: 68px; }
  .logo { font-weight: 800; font-size: 1.3rem; color: var(--vinho); }
  .logo b { color: var(--rosa); }
  .menu { display: flex; gap: 22px; list-style: none; }
  .menu a { font-weight: 500; font-size: .95rem; color: var(--texto-suave); transition: color .2s; }
  .menu a:hover { color: var(--rosa); }
  .menu-btn { display: none; background: none; border: 0; font-size: 1.6rem; color: var(--vinho); cursor: pointer; }

  /* Hero */
  .hero { min-height: 100vh; display: flex; align-items: center; padding-top: 110px; background: linear-gradient(135deg, #fff 0%, var(--rosa-bg) 55%, #fde0ec 100%); position: relative; overflow: hidden; }
  .hero::after { content: ""; position: absolute; width: 520px; height: 520px; right: -140px; top: -120px; border-radius: 50%; background: radial-gradient(circle, rgba(240,98,146,.25), transparent 70%); }
  .hero-grid { display: grid; grid-template-columns: 1.3fr 1fr; gap: 50px; align-items: center; position: relative; z-index: 1; }
  .ola { font-family: 'Fira Code', monospace; color: var(--rosa); font-size: 1rem; }
  .hero h1 { font-size: clamp(2.4rem, 6vw, 3.8rem); line-height: 1.1; color: var(--vinho); font-weight: 800; margin: 8px 0 14px; }
  .hero h1 em { font-style: normal; background: linear-gradient(90deg, var(--rosa-claro), var(--rosa)); -webkit-background-clip: text; background-clip: text; color: transparent; }
  .cargo { font-size: 1.2rem; font-weight: 600; color: var(--texto); min-height: 1.9em; }
  .cargo .cursor { display: inline-block; width: 2px; background: var(--rosa); margin-left: 3px; animation: pisca 1s step-end infinite; }
  @keyframes pisca { 50% { opacity: 0; } }
  .hero p.resumo { color: var(--texto-suave); max-width: 540px; margin: 16px 0 30px; }
  .botoes { display: flex; flex-wrap: wrap; gap: 14px; }
  .btn { display: inline-flex; align-items: center; gap: 8px; padding: 13px 26px; border-radius: 999px; font-weight: 600; font-size: .95rem; transition: transform .2s, box-shadow .2s, background .2s; }
  .btn-principal { background: var(--rosa); color: #fff; box-shadow: 0 8px 20px rgba(194,24,91,.3); }
  .btn-principal:hover { transform: translateY(-2px); background: #a8124d; }
  .btn-secundario { border: 2px solid var(--rosa); color: var(--rosa); }
  .btn-secundario:hover { background: var(--rosa); color: #fff; }
  .redes { display: flex; gap: 12px; margin-top: 28px; }
  .redes a { width: 44px; height: 44px; border-radius: 50%; display: grid; place-items: center; background: #fff; border: 1px solid var(--rosa-borda); transition: transform .2s, background .2s; }
  .redes a:hover { transform: translateY(-3px); background: var(--rosa); }
  .redes a:hover svg { fill: #fff; }
  .redes svg { width: 20px; height: 20px; fill: var(--rosa); transition: fill .2s; }
  .foto { justify-self: center; position: relative; }
  .foto img { width: min(340px, 75vw); aspect-ratio: 1; object-fit: cover; border-radius: 42% 58% 55% 45% / 48% 42% 58% 52%; border: 6px solid #fff; box-shadow: 0 20px 50px rgba(194,24,91,.25); }
  .selo { position: absolute; background: #fff; border-radius: 14px; padding: 10px 16px; box-shadow: var(--sombra); font-size: .85rem; font-weight: 600; color: var(--vinho); display: flex; align-items: center; gap: 8px; }
  .selo.s1 { left: -30px; bottom: 40px; }
  .selo.s2 { right: -20px; top: 30px; }

  /* Sobre */
  .sobre-grid { display: grid; grid-template-columns: 1.2fr 1fr; gap: 50px; align-items: start; }
  .sobre-texto p { margin-bottom: 16px; color: var(--texto-suave); }
  .sobre-texto strong { color: var(--vinho); }
  .numeros { display: grid; grid-template-columns: repeat(2, 1fr); gap: 18px; }
  .numero { background: var(--rosa-bg); border: 1px solid var(--rosa-borda); border-radius: var(--raio); padding: 24px; text-align: center; }
  .numero b { display: block; font-size: 2.2rem; color: var(--rosa); font-weight: 800; line-height: 1.1; }
  .numero span { font-size: .9rem; color: var(--texto-suave); }

  /* Habilidades */
  .habilidades { background: var(--rosa-bg); }
  .hab-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 22px; }
  .hab-card { background: #fff; border-radius: var(--raio); padding: 26px 22px; box-shadow: var(--sombra); }
  .hab-card h3 { font-size: 1.05rem; color: var(--vinho); margin-bottom: 16px; display: flex; align-items: center; gap: 8px; }
  .hab-card img { height: 42px; width: auto; margin-bottom: 14px; }
  .tags { display: flex; flex-wrap: wrap; gap: 8px; }
  .tag { font-size: .78rem; font-weight: 500; padding: 4px 12px; border-radius: 999px; background: var(--rosa-bg); color: var(--rosa); border: 1px solid var(--rosa-borda); }

  /* Projetos */
  .filtros { display: flex; justify-content: center; flex-wrap: wrap; gap: 10px; margin-bottom: 40px; }
  .filtro { border: 2px solid var(--rosa-borda); background: #fff; color: var(--texto-suave); padding: 8px 20px; border-radius: 999px; font: 600 .9rem 'Poppins', sans-serif; cursor: pointer; transition: all .2s; }
  .filtro:hover { border-color: var(--rosa-claro); color: var(--rosa); }
  .filtro.ativo { background: var(--rosa); border-color: var(--rosa); color: #fff; }
  .proj-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
  .proj { background: #fff; border: 1px solid var(--rosa-borda); border-radius: var(--raio); padding: 26px; display: flex; flex-direction: column; transition: transform .25s, box-shadow .25s; }
  .proj:hover { transform: translateY(-6px); box-shadow: 0 18px 40px rgba(194,24,91,.15); }
  .proj.oculto { display: none; }
  .proj-topo { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
  .proj-icone { width: 48px; height: 48px; border-radius: 14px; background: linear-gradient(135deg, var(--rosa-claro), var(--rosa)); display: grid; place-items: center; font-size: 1.4rem; }
  .proj-cat { font-size: .75rem; font-weight: 600; color: var(--rosa); background: var(--rosa-bg); padding: 4px 10px; border-radius: 999px; }
  .proj h3 { font-size: 1.15rem; color: var(--vinho); margin-bottom: 8px; line-height: 1.3; }
  .proj p { font-size: .9rem; color: var(--texto-suave); flex: 1; margin-bottom: 16px; }
  .proj .tags { margin-bottom: 18px; }
  .proj-links { display: flex; gap: 16px; padding-top: 16px; border-top: 1px dashed var(--rosa-borda); }
  .proj-links a { font-size: .88rem; font-weight: 600; color: var(--rosa); display: inline-flex; align-items: center; gap: 6px; }
  .proj-links a:hover { text-decoration: underline; }
  .proj.destaque { grid-column: span 2; background: linear-gradient(135deg, #fff 0%, var(--rosa-bg) 100%); }
  .proj.destaque h3 { font-size: 1.4rem; }
  .ver-mais { text-align: center; margin-top: 40px; }

  /* Formação */
  .formacao { background: var(--rosa-bg); }
  .timeline { max-width: 760px; margin: 0 auto; position: relative; padding-left: 34px; }
  .timeline::before { content: ""; position: absolute; left: 9px; top: 6px; bottom: 6px; width: 3px; background: linear-gradient(var(--rosa-claro), var(--rosa)); border-radius: 3px; }
  .item { position: relative; background: #fff; border-radius: var(--raio); padding: 22px 26px; box-shadow: var(--sombra); margin-bottom: 22px; }
  .item::before { content: ""; position: absolute; left: -32px; top: 26px; width: 17px; height: 17px; border-radius: 50%; background: #fff; border: 4px solid var(--rosa); }
  .item small { font-family: 'Fira Code', monospace; color: var(--rosa); font-size: .8rem; }
  .item h3 { color: var(--vinho); font-size: 1.1rem; margin: 2px 0 4px; }
  .item p { color: var(--texto-suave); font-size: .92rem; }

  /* Contato */
  .contato-box { background: linear-gradient(135deg, var(--rosa-claro), var(--rosa)); border-radius: 28px; padding: 60px 40px; text-align: center; color: #fff; box-shadow: 0 20px 50px rgba(194,24,91,.3); }
  .contato-box h2 { font-size: clamp(1.8rem, 4vw, 2.4rem); margin-bottom: 10px; }
  .contato-box p { opacity: .92; max-width: 560px; margin: 0 auto 30px; }
  .contato-box .botoes { justify-content: center; }
  .btn-branco { background: #fff; color: var(--rosa); }
  .btn-branco:hover { transform: translateY(-2px); }
  .btn-contorno { border: 2px solid #fff; color: #fff; }
  .btn-contorno:hover { background: #fff; color: var(--rosa); }
  .btn svg { width: 18px; height: 18px; fill: currentColor; }

  /* Experiência */
  .exp-card { display: flex; gap: 28px; max-width: 900px; margin: 0 auto; background: linear-gradient(135deg, #fff 0%, var(--rosa-bg) 100%); border: 1px solid var(--rosa-borda); border-radius: 24px; padding: 34px; box-shadow: var(--sombra); }
  .exp-logo { flex: none; width: 76px; height: 76px; border-radius: 20px; background: linear-gradient(135deg, var(--rosa-claro), var(--rosa)); display: grid; place-items: center; font-size: 2.2rem; }
  .exp-info small { font-family: 'Fira Code', monospace; color: #fff; background: var(--rosa); padding: 2px 10px; border-radius: 999px; font-size: .75rem; }
  .exp-info h3 { color: var(--vinho); font-size: 1.4rem; margin-top: 8px; }
  .exp-empresa { color: var(--rosa); font-weight: 600; margin-bottom: 10px; }
  .exp-info p { color: var(--texto-suave); margin-bottom: 16px; }

  /* Certificações */
  .cert-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
  .cert { display: flex; gap: 16px; align-items: center; background: #fff; border: 1px solid var(--rosa-borda); border-radius: var(--raio); padding: 18px 20px; transition: transform .2s, box-shadow .2s; }
  a.cert:hover { transform: translateY(-4px); box-shadow: 0 14px 30px rgba(194,24,91,.14); }
  .cert-icone { flex: none; width: 46px; height: 46px; border-radius: 12px; background: var(--rosa-bg); display: grid; place-items: center; font-size: 1.4rem; }
  .cert h3 { font-size: .95rem; color: var(--vinho); line-height: 1.35; }
  .cert p { font-size: .82rem; color: var(--texto-suave); }

  footer { text-align: center; padding: 30px 0 40px; color: var(--texto-suave); font-size: .9rem; }
  footer b { color: var(--rosa); }

  /* Animação ao rolar */
  .revelar { opacity: 0; transform: translateY(30px); transition: opacity .7s ease, transform .7s ease; }
  .revelar.visivel { opacity: 1; transform: none; }
  @media (prefers-reduced-motion: reduce) { .revelar { opacity: 1; transform: none; transition: none; } html { scroll-behavior: auto; } }

  /* Responsivo */
  @media (max-width: 960px) {
    .hab-grid { grid-template-columns: repeat(2, 1fr); }
    .proj-grid, .cert-grid { grid-template-columns: repeat(2, 1fr); }
  }
  @media (max-width: 860px) {
    .menu { position: absolute; top: 68px; left: 0; right: 0; flex-direction: column; gap: 0; background: #fff; border-bottom: 1px solid var(--rosa-borda); display: none; }
    .menu.aberto { display: flex; }
    .menu a { display: block; padding: 14px 4%; }
    .menu-btn { display: block; }
    .hero-grid, .sobre-grid { grid-template-columns: 1fr; text-align: center; }
    .hero p.resumo { margin-inline: auto; }
    .botoes, .redes { justify-content: center; }
    .foto { order: -1; }
    .selo { display: none; }
    .proj-grid, .hab-grid, .cert-grid { grid-template-columns: 1fr; }
    .exp-card { flex-direction: column; align-items: center; text-align: center; padding: 26px; }
    .exp-info .tags { justify-content: center; }
    .proj.destaque { grid-column: auto; }
    section { padding: 70px 0; }
  }
</style>
</head>
<body>

<header>
  <nav class="container">
    <a href="#inicio" class="logo">Fernanda<b>.</b></a>
    <button class="menu-btn" aria-label="Abrir menu" id="menuBtn">☰</button>
    <ul class="menu" id="menu">
      <li><a href="#sobre">Sobre</a></li>
      <li><a href="#habilidades">Habilidades</a></li>
      <li><a href="#experiencia">Experiência</a></li>
      <li><a href="#projetos">Projetos</a></li>
      <li><a href="#formacao">Formação</a></li>
      <li><a href="#certificacoes">Certificações</a></li>
      <li><a href="#contato">Contato</a></li>
    </ul>
  </nav>
</header>

<!-- INÍCIO -->
<section class="hero" id="inicio">
  <div class="container hero-grid">
    <div>
      <span class="ola">&lt;Olá, mundo! /&gt; 💗</span>
      <h1>Eu sou a <em>Fernanda Ribeiro</em></h1>
      <div class="cargo"><span id="digitando"></span><span class="cursor">&nbsp;</span></div>
      <p class="resumo">Desenvolvedora Full Stack no Xepa+ e formada em Gestão da Tecnologia da Informação pelo Senac. Crio APIs com Java e Spring Boot, interfaces com React e uno desenvolvimento, UI/UX e governança de TI para transformar ideias em soluções reais.</p>
      <div class="botoes">
        <a href="#projetos" class="btn btn-principal">Ver projetos →</a>
        <a href="#contato" class="btn btn-secundario">Fale comigo</a>
      </div>
      <div class="redes">
        <a href="https://github.com/f3f3h" target="_blank" rel="noopener" aria-label="GitHub"><svg viewBox="0 0 24 24"><path d="M12 .5C5.65.5.5 5.65.5 12a11.5 11.5 0 0 0 7.86 10.92c.58.1.79-.25.79-.56v-2c-3.2.7-3.88-1.37-3.88-1.37-.53-1.33-1.29-1.69-1.29-1.69-1.05-.72.08-.7.08-.7 1.16.08 1.78 1.2 1.78 1.2 1.03 1.77 2.71 1.26 3.37.96.1-.75.4-1.26.73-1.55-2.55-.29-5.24-1.28-5.24-5.68 0-1.26.45-2.28 1.19-3.09-.12-.29-.52-1.46.11-3.05 0 0 .97-.31 3.17 1.18a11 11 0 0 1 5.77 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.81 1.19 1.83 1.19 3.09 0 4.41-2.7 5.38-5.26 5.67.41.36.78 1.06.78 2.14v3.17c0 .31.21.67.8.56A11.5 11.5 0 0 0 23.5 12C23.5 5.65 18.35.5 12 .5Z"/></svg></a>
        <a href="https://www.linkedin.com/in/f3f3h/" target="_blank" rel="noopener" aria-label="LinkedIn"><svg viewBox="0 0 24 24"><path d="M20.45 20.45h-3.56v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.34V9h3.42v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28ZM5.34 7.43a2.06 2.06 0 1 1 0-4.13 2.06 2.06 0 0 1 0 4.13ZM7.12 20.45H3.56V9h3.56v11.45ZM22.22 0H1.77C.79 0 0 .77 0 1.73v20.54C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.73V1.73C24 .77 23.2 0 22.22 0Z"/></svg></a>
        <a href="mailto:f3rnandarib3iro@gmail.com" aria-label="E-mail"><svg viewBox="0 0 24 24"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2Zm0 4.24-8 5-8-5V6l8 5 8-5v2.24Z"/></svg></a>
      </div>
    </div>
    <div class="foto">
      <img src="https://github.com/f3f3h.png" alt="Foto de Fernanda Ribeiro">
      <div class="selo s1">☕ Full Stack Java</div>
      <div class="selo s2">🎓 SENAC-SP</div>
    </div>
  </div>
</section>

<!-- SOBRE -->
<section id="sobre">
  <div class="container">
    <div class="titulo-secao revelar"><span>// sobre mim</span><h2>Quem sou eu</h2></div>
    <div class="sobre-grid">
      <div class="sobre-texto revelar">
        <p>Sou <strong>Fernanda Ribeiro</strong>, <strong>Desenvolvedora Full Stack</strong> e formada em <strong>Gestão da Tecnologia da Informação</strong> pelo <strong>Centro Universitário Senac</strong>. Minha formação une a visão de negócio, governança de TI e gestão de projetos com a parte prática do desenvolvimento.</p>
        <p>No <strong>Xepa+ 🍃</strong> desenvolvo uma plataforma que conecta feirantes e consumidores, trabalhando com <strong>Java, Spring Boot, React e MySQL</strong>. Também já construí APIs REST com autenticação JWT, microsserviços com <strong>Node.js, Python e Docker</strong> e interfaces acessíveis, do protótipo no <strong>Figma</strong> ao código.</p>
        <p>Hoje curso <strong>Desenvolvedor Web Java no Instituto PROA</strong> e o <strong>Técnico em Informática para Internet no IFSULDEMINAS</strong>. Estou aberta a oportunidades de <strong>estágio, trainee e júnior</strong>.</p>
      </div>
      <div class="numeros revelar">
        <div class="numero"><b id="nRepos">30+</b><span>repositórios no GitHub</span></div>
        <div class="numero"><b>600+</b><span>contribuições desde 2024</span></div>
        <div class="numero"><b>4</b><span>projetos publicados online</span></div>
        <div class="numero"><b>20+</b><span>cursos e certificações</span></div>
      </div>
    </div>
  </div>
</section>

<!-- HABILIDADES -->
<section class="habilidades" id="habilidades">
  <div class="container">
    <div class="titulo-secao revelar"><span>// stack</span><h2>Habilidades</h2></div>
    <div class="hab-grid">
      <div class="hab-card revelar">
        <h3>☕ Back-end</h3>
        <img src="https://skillicons.dev/icons?i=java,spring,nodejs,python" alt="Java, Spring, Node.js, Python">
        <div class="tags"><span class="tag">Java 17</span><span class="tag">Spring Boot</span><span class="tag">Spring Security</span><span class="tag">JWT</span><span class="tag">Node.js</span><span class="tag">Express</span><span class="tag">FastAPI</span></div>
      </div>
      <div class="hab-card revelar">
        <h3>🎨 Front-end</h3>
        <img src="https://skillicons.dev/icons?i=html,css,js,react" alt="HTML, CSS, JavaScript, React">
        <div class="tags"><span class="tag">HTML5</span><span class="tag">CSS3</span><span class="tag">JavaScript</span><span class="tag">React</span><span class="tag">UI/UX</span><span class="tag">Figma</span><span class="tag">Acessibilidade</span></div>
      </div>
      <div class="hab-card revelar">
        <h3>🗄️ Dados</h3>
        <img src="https://skillicons.dev/icons?i=mysql" alt="MySQL">
        <div class="tags"><span class="tag">MySQL</span><span class="tag">JPA / Hibernate</span><span class="tag">Flyway</span><span class="tag">SQL</span></div>
      </div>
      <div class="hab-card revelar">
        <h3>🧭 Gestão e ferramentas</h3>
        <img src="https://skillicons.dev/icons?i=aws,docker,git,figma" alt="AWS, Docker, Git, Figma">
        <div class="tags"><span class="tag">Docker</span><span class="tag">Git e GitHub</span><span class="tag">AWS</span><span class="tag">Scrum</span><span class="tag">ITIL</span><span class="tag">Governança de TI</span><span class="tag">BPMN / BizAgi</span><span class="tag">Design Thinking</span></div>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIÊNCIA -->
<section class="experiencia" id="experiencia">
  <div class="container">
    <div class="titulo-secao revelar"><span>// experiência</span><h2>Onde estou atuando</h2></div>
    <div class="exp-card revelar">
      <div class="exp-logo">🍃</div>
      <div class="exp-info">
        <small>Atual</small>
        <h3>Desenvolvedora Full Stack</h3>
        <p class="exp-empresa">Xepa+</p>
        <p>Desenvolvimento da plataforma que conecta feirantes e consumidores para reduzir o desperdício de alimentos e gerar oportunidades para pequenos comerciantes. Atuo no Back-end com Java e Spring Boot, na construção de APIs REST, no banco de dados MySQL e no Front-end com React, além da documentação técnica e do trabalho com Scrum.</p>
        <div class="tags"><span class="tag">Java</span><span class="tag">Spring Boot</span><span class="tag">React</span><span class="tag">MySQL</span><span class="tag">API REST</span><span class="tag">Git</span><span class="tag">Scrum</span><span class="tag">Documentação técnica</span></div>
      </div>
    </div>
  </div>
</section>

<!-- PROJETOS -->
<section id="projetos">
  <div class="container">
    <div class="titulo-secao revelar"><span>// portfólio</span><h2>Projetos</h2></div>

    <div class="filtros revelar">
      <button class="filtro ativo" data-filtro="todos">Todos</button>
      <button class="filtro" data-filtro="backend">Back-end</button>
      <button class="filtro" data-filtro="web">Web</button>
      <button class="filtro" data-filtro="fintech">Fintech</button>
      <button class="filtro" data-filtro="uiux">UI/UX</button>
    </div>

    <div class="proj-grid">
      <article class="proj destaque revelar" data-cat="backend web fintech">
        <div class="proj-topo"><div class="proj-icone">🏦</div><span class="proj-cat">Microsserviços</span></div>
        <h3>FRG – Fintech Risk Governance</h3>
        <p>Plataforma bancária baseada em microsserviços que identifica comportamentos suspeitos em transações Pix, com regras de risco, localização segura, alertas automatizados e painel administrativo. Une governança de TI, compliance e gestão de riscos.</p>
        <div class="tags"><span class="tag">Node.js</span><span class="tag">Express</span><span class="tag">MySQL</span><span class="tag">Docker</span><span class="tag">JavaScript</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/fintech-risk-api-docker" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="backend">
        <div class="proj-topo"><div class="proj-icone">💬</div><span class="proj-cat">API REST</span></div>
        <h3>Fórum Hub API</h3>
        <p>API RESTful para tópicos e discussões, com cadastro de usuários, autenticação JWT e arquitetura em camadas. Desafio do programa Oracle Next Education.</p>
        <div class="tags"><span class="tag">Java 17</span><span class="tag">Spring Boot</span><span class="tag">Security</span><span class="tag">Flyway</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/ForumHub" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="web uiux">
        <div class="proj-topo"><div class="proj-icone">🚀</div><span class="proj-cat">Plataforma Web</span></div>
        <h3>Do Zer0 ao Tech</h3>
        <p>Plataforma educacional para quem quer começar na tecnologia, com trilhas de carreira, questionário de afinidade e menu de acessibilidade. Projeto em equipe no PROA, em que atuei com UI Design e Front-end.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span><span class="tag">Acessibilidade</span></div>
        <div class="proj-links"><a href="https://do-zero-ao-tech-uc1.vercel.app/" target="_blank" rel="noopener">Ver online ↗</a><a href="https://github.com/f3f3h/DoZer0AoTech" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="backend fintech">
        <div class="proj-topo"><div class="proj-icone">📈</div><span class="proj-cat">Microsserviço</span></div>
        <h3>API de Análise de Risco</h3>
        <p>Processo de negócio modelado em BPMN transformado em microsserviço: calcula score de risco, classifica transações e detecta anomalias, com interface web integrada.</p>
        <div class="tags"><span class="tag">Python</span><span class="tag">FastAPI</span><span class="tag">BPMN</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/Analise-De-Riscos-Em-Fintechs" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="backend">
        <div class="proj-topo"><div class="proj-icone">📚</div><span class="proj-cat">Java + API</span></div>
        <h3>LiterAlura</h3>
        <p>Catálogo de livros e autores que consome a API Gutendex, salva os dados no banco e permite filtrar por idioma e por autores vivos em determinado ano.</p>
        <div class="tags"><span class="tag">Java 17</span><span class="tag">Spring</span><span class="tag">JPA</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/LiterAlura" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="backend">
        <div class="proj-topo"><div class="proj-icone">💱</div><span class="proj-cat">Java + API</span></div>
        <h3>Conversor de Moedas</h3>
        <p>Aplicação de console que consulta taxas de câmbio em tempo real pela ExchangeRate API e converte entre Real, Dólar e Euro.</p>
        <div class="tags"><span class="tag">Java</span><span class="tag">Maven</span><span class="tag">API REST</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/conversor-de-moedas" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="backend">
        <div class="proj-topo"><div class="proj-icone">📋</div><span class="proj-cat">POO</span></div>
        <h3>Gerenciador de Tarefas</h3>
        <p>Sistema para organizar tarefas pessoais, de estudo e de trabalho, aplicando herança e classes abstratas da orientação a objetos.</p>
        <div class="tags"><span class="tag">Java</span><span class="tag">POO</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/GerenciadorDeTarefas" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="web">
        <div class="proj-topo"><div class="proj-icone">🎸</div><span class="proj-cat">React</span></div>
        <h3>Loja de Instrumentos</h3>
        <p>Página de loja construída com componentes React, reproduzindo fielmente um layout de referência.</p>
        <div class="tags"><span class="tag">React</span><span class="tag">JavaScript</span><span class="tag">CSS</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/loja_instrumentos" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="web">
        <div class="proj-topo"><div class="proj-icone">🔐</div><span class="proj-cat">Web</span></div>
        <h3>Decodificador de Texto</h3>
        <p>Criptografa e descriptografa mensagens com regras de substituição e copia o resultado com um clique. Challenge do Oracle Next Education.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span></div>
        <div class="proj-links"><a href="https://decodificador-texto-ashy.vercel.app/" target="_blank" rel="noopener">Ver online ↗</a><a href="https://github.com/f3f3h/decodificador-texto" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="web">
        <div class="proj-topo"><div class="proj-icone">🎲</div><span class="proj-cat">Jogo Web</span></div>
        <h3>Jogo do Número Secreto</h3>
        <p>Jogo de adivinhação com dicas, contador de tentativas e narração por voz das instruções.</p>
        <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span></div>
        <div class="proj-links"><a href="https://jogo-do-numero-secreto-sooty-rho.vercel.app/" target="_blank" rel="noopener">Ver online ↗</a><a href="https://github.com/f3f3h/jogo-do-numero-secreto" target="_blank" rel="noopener">Código →</a></div>
      </article>

      <article class="proj revelar" data-cat="web uiux">
        <div class="proj-topo"><div class="proj-icone">🧩</div><span class="proj-cat">UI/UX + Front-end</span></div>
        <h3>ATtention</h3>
        <p>Plataforma que conecta famílias de crianças e adolescentes com TEA a acompanhantes terapêuticos, com busca por filtros, perfis, conteúdos e chatbot. Criei as interfaces no Figma e desenvolvi o Front-end.</p>
        <div class="tags"><span class="tag">Figma</span><span class="tag">UX</span><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span></div>
        <div class="proj-links"><a href="https://github.com/f3f3h/ATtention" target="_blank" rel="noopener">Código →</a></div>
      </article>
    </div>

    <div class="ver-mais revelar"><a href="https://github.com/f3f3h?tab=repositories" target="_blank" rel="noopener" class="btn btn-secundario">Ver todos os repositórios no GitHub ↗</a></div>
  </div>
</section>

<!-- FORMAÇÃO -->
<section class="formacao" id="formacao">
  <div class="container">
    <div class="titulo-secao revelar"><span>// trajetória</span><h2>Formação acadêmica</h2></div>
    <div class="timeline">
      <div class="item revelar">
        <small>ago. 2026 – ago. 2027 · em andamento</small>
        <h3>Técnico em Informática para Internet</h3>
        <p>Instituto Federal do Sul de Minas Gerais (IFSULDEMINAS)</p>
      </div>
      <div class="item revelar">
        <small>jul. 2026 – dez. 2026</small>
        <h3>Desenvolvedor Web Java</h3>
        <p>Instituto PROA · HTML, CSS, JavaScript, React e Java, com projetos em equipe como o ATtention e o Do Zer0 ao Tech.</p>
      </div>
      <div class="item revelar">
        <small>fev. 2024 – jun. 2026</small>
        <h3>Gestão da Tecnologia da Informação</h3>
        <p>Centro Universitário Senac · Governança de TI e de dados, ITIL, gestão de projetos, modelagem de processos (BizAgi), análise de requisitos, qualidade de software e desenvolvimento de sistemas.</p>
      </div>
    </div>
  </div>
</section>

<!-- CERTIFICAÇÕES -->
<section id="certificacoes">
  <div class="container">
    <div class="titulo-secao revelar"><span>// aprendizado contínuo</span><h2>Certificações</h2></div>
    <div class="cert-grid">
      <a class="cert revelar" href="https://courses.edx.org/certificates/58573b8334f24960bef5de4fadfa0fc0" target="_blank" rel="noopener">
        <div class="cert-icone">🎓</div>
        <div><h3>CS50x: Introduction to Computer Science</h3><p>HarvardX · edX · jan. 2025</p></div>
      </a>
      <a class="cert revelar" href="https://cursos.alura.com.br/program/certificate/7a3ae549-0fc7-46f6-baa2-c318a0d2d3f8" target="_blank" rel="noopener">
        <div class="cert-icone">☕</div>
        <div><h3>Oracle Next Education – Back-end</h3><p>Oracle + Alura · jan. 2025</p></div>
      </a>
      <a class="cert revelar" href="https://cursos.alura.com.br/degree/certificate/c6f20322-ec08-4e9f-9f0d-03a4f29723c6" target="_blank" rel="noopener">
        <div class="cert-icone">🌱</div>
        <div><h3>Formação Java e Spring Framework</h3><p>Alura · ONE · jan. 2025</p></div>
      </a>
      <a class="cert revelar" href="https://cursos.alura.com.br/degree/certificate/79f3f75a-a4b7-4720-a7f2-be77c7132456" target="_blank" rel="noopener">
        <div class="cert-icone">🌐</div>
        <div><h3>Java Web: aplicações com Spring Boot</h3><p>Alura · dez. 2024</p></div>
      </a>
      <a class="cert revelar" href="https://cursos.alura.com.br/degree/certificate/78891846-bc3a-41fe-bb8a-b92459c1adc2" target="_blank" rel="noopener">
        <div class="cert-icone">🤖</div>
        <div><h3>Formação Inteligência Artificial e Java</h3><p>Alura · ONE · dez. 2024</p></div>
      </a>
      <a class="cert revelar" href="https://cursos.alura.com.br/degree/certificate/3e5d9d07-a12d-468e-ba34-3a07c108b69b" target="_blank" rel="noopener">
        <div class="cert-icone">🧩</div>
        <div><h3>Formação Java e Orientação a Objetos</h3><p>Alura · ONE · jan. 2025</p></div>
      </a>
      <a class="cert revelar" href="https://www.credly.com/badges/5b0c59cb-fd57-42bd-9778-1a5927a40fe7" target="_blank" rel="noopener">
        <div class="cert-icone">💡</div>
        <div><h3>Enterprise Design Thinking Practitioner</h3><p>IBM · out. 2024</p></div>
      </a>
      <div class="cert revelar">
        <div class="cert-icone">🔌</div>
        <div><h3>Noções Básicas de Rede</h3><p>Cisco Networking Academy · out. 2024</p></div>
      </div>
      <div class="cert revelar">
        <div class="cert-icone">📘</div>
        <div><h3>Introdução à Linguagem Java (40h)</h3><p>Senac São Paulo · dez. 2025</p></div>
      </div>
    </div>
    <div class="ver-mais revelar"><a href="https://www.linkedin.com/in/f3f3h/details/certifications/" target="_blank" rel="noopener" class="btn btn-secundario">Ver todas as certificações no LinkedIn ↗</a></div>
  </div>
</section>

<!-- CONTATO -->
<section id="contato">
  <div class="container">
    <div class="contato-box revelar">
      <h2>Vamos conversar? 💌</h2>
      <p>Estou aberta a oportunidades de estágio, trainee e júnior, e também a trocar ideias sobre tecnologia e projetos.</p>
      <div class="botoes">
        <a href="mailto:f3rnandarib3iro@gmail.com" class="btn btn-branco"><svg viewBox="0 0 24 24"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2Zm0 4.24-8 5-8-5V6l8 5 8-5v2.24Z"/></svg>Enviar e-mail</a>
        <a href="https://www.linkedin.com/in/f3f3h/" target="_blank" rel="noopener" class="btn btn-contorno"><svg viewBox="0 0 24 24"><path d="M20.45 20.45h-3.56v-5.57c0-1.33-.02-3.04-1.85-3.04-1.85 0-2.14 1.45-2.14 2.94v5.67H9.34V9h3.42v1.56h.05c.48-.9 1.64-1.85 3.37-1.85 3.6 0 4.27 2.37 4.27 5.46v6.28ZM5.34 7.43a2.06 2.06 0 1 1 0-4.13 2.06 2.06 0 0 1 0 4.13ZM7.12 20.45H3.56V9h3.56v11.45ZM22.22 0H1.77C.79 0 0 .77 0 1.73v20.54C0 23.23.79 24 1.77 24h20.45c.98 0 1.78-.77 1.78-1.73V1.73C24 .77 23.2 0 22.22 0Z"/></svg>LinkedIn</a>
        <a href="https://github.com/f3f3h" target="_blank" rel="noopener" class="btn btn-contorno"><svg viewBox="0 0 24 24"><path d="M12 .5C5.65.5.5 5.65.5 12a11.5 11.5 0 0 0 7.86 10.92c.58.1.79-.25.79-.56v-2c-3.2.7-3.88-1.37-3.88-1.37-.53-1.33-1.29-1.69-1.29-1.69-1.05-.72.08-.7.08-.7 1.16.08 1.78 1.2 1.78 1.2 1.03 1.77 2.71 1.26 3.37.96.1-.75.4-1.26.73-1.55-2.55-.29-5.24-1.28-5.24-5.68 0-1.26.45-2.28 1.19-3.09-.12-.29-.52-1.46.11-3.05 0 0 .97-.31 3.17 1.18a11 11 0 0 1 5.77 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.81 1.19 1.83 1.19 3.09 0 4.41-2.7 5.38-5.26 5.67.41.36.78 1.06.78 2.14v3.17c0 .31.21.67.8.56A11.5 11.5 0 0 0 23.5 12C23.5 5.65 18.35.5 12 .5Z"/></svg>GitHub</a>
      </div>
    </div>
  </div>
</section>

<footer>
  <p>Feito com <b>💗</b> por Fernanda Ribeiro · <span id="ano"></span></p>
</footer>

<script>
  // Texto digitando
  const frases = ['Desenvolvedora Full Stack Java', 'Spring Boot · React · MySQL', 'UI/UX e Front-end acessível', 'Gestão e Governança de TI'];
  const alvo = document.getElementById('digitando');
  let f = 0, c = 0, apagando = false;
  function digitar() {
    const frase = frases[f];
    alvo.textContent = frase.slice(0, c);
    if (!apagando && c < frase.length) { c++; setTimeout(digitar, 70); }
    else if (!apagando) { apagando = true; setTimeout(digitar, 1600); }
    else if (c > 0) { c--; setTimeout(digitar, 35); }
    else { apagando = false; f = (f + 1) % frases.length; setTimeout(digitar, 300); }
  }
  digitar();

  // Menu no celular
  const menu = document.getElementById('menu');
  document.getElementById('menuBtn').addEventListener('click', () => menu.classList.toggle('aberto'));
  menu.querySelectorAll('a').forEach(a => a.addEventListener('click', () => menu.classList.remove('aberto')));

  // Filtro de projetos
  document.querySelectorAll('.filtro').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.filtro').forEach(b => b.classList.remove('ativo'));
      btn.classList.add('ativo');
      const cat = btn.dataset.filtro;
      document.querySelectorAll('.proj').forEach(p => {
        p.classList.toggle('oculto', cat !== 'todos' && !p.dataset.cat.split(' ').includes(cat));
      });
    });
  });

  // Revelar ao rolar
  const obs = new IntersectionObserver(entradas => {
    entradas.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visivel'); obs.unobserve(e.target); } });
  }, { threshold: .12 });
  document.querySelectorAll('.revelar').forEach(el => obs.observe(el));

  // Número de repositórios atualizado pelo GitHub
  fetch('https://api.github.com/users/f3f3h')
    .then(r => r.ok ? r.json() : null)
    .then(d => { if (d && d.public_repos) document.getElementById('nRepos').textContent = d.public_repos; })
    .catch(() => {});

  document.getElementById('ano').textContent = new Date().getFullYear();
</script>
</body>
</html>
