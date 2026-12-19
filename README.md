# Lys-cartomante
<!DOCTYPE html>
<html lang="pt-BR">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#301820">


  <style>
    :root {
      --wine: #301820;
      --deep: #211017;
      --gold: #c5a36a;
      --cream: #f1e1ca;
      --muted: #d8c4ae;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background: radial-gradient(
        ellipse at top, #482431, var(--deep) 75%
      );
      color: var(--cream);
      font-family: Georgia, 'Times New Roman', serif;
      line-height: 1.5;
      min-height: 100vh;
      padding: clamp(12px, 3vw, 36px);
    }

    .frame {
      position: relative;
      max-width: 850px;
      margin: auto;
      padding: clamp(24px, 6vw, 64px);
      background: var(--wine);
      border: 2px solid var(--gold);
      box-shadow:
        0 12px 45px #160a10aa,
        inset 0 0 0 5px var(--wine),
        inset 0 0 0 6px #c5a36a80;
    }

    .frame::before,
    .frame::after {
      content: '';
      position: absolute;
      width: 28px;
      height: 28px;
      border: 3px solid var(--gold);
      pointer-events: none;
    }

    .frame::before {
      top: 12px;
      left: 12px;
      border-right: 0;
      border-bottom: 0;
    }

    .frame::after {
      bottom: 12px;
      right: 12px;
      border-left: 0;
      border-top: 0;
    }

    .hero {
      text-align: center;
    }

    .ornament {
      color: var(--gold);
      font-size: 2.6rem;
    }

    .eyebrow {
      color: var(--gold);
      font: 600 .8rem/1.5 Arial, sans-serif;
      letter-spacing: .26em;
      margin: 14px 0 4px;
    }

    h1, h2, p {
      margin: 0;
    }

    h1 {
      font-size: clamp(3rem, 10vw, 6rem);
      line-height: 1.08;
      font-weight: 500;
      letter-spacing: -.045em;
    }

    .subtitle {
      color: var(--muted);
      font-size: 1.15rem;
      margin-top: 8px;
    }

    .divider {
      display: flex;
      align-items: center;
      gap: 12px;
      color: var(--gold);
      margin: 28px auto;
      max-width: 330px;
    }

    .divider::before,
    .divider::after {
      content: '';
      flex: 1;
      height: 1px;
      background: var(--gold);
    }

    main {
      display: grid;
      gap: 30px;
    }

    h2 {
      font-size: clamp(1.5rem, 4vw, 2.15rem);
      font-weight: 500;
      line-height: 1.2;
    }

    .price-list {
      margin-top: 16px;
      border-top: 1px solid #c5a36a70;
    }

    .price-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 15px 2px;
      border-bottom: 1px solid #c5a36a70;
      font-size: clamp(1rem, 3vw, 1.35rem);
    }

    .price-row strong {
      color: var(--gold);
      white-space: nowrap;
      font-weight: 500;
    }

    .feature {
      position: relative;
      overflow: hidden;
      border: 1px solid var(--gold);
      padding: 24px;
      text-align: center;
      background: #3b202a;
    }

    .feature .eyebrow {
      margin-top: 0;
    }

    .feature h2 {
      margin-top: 5px;
    }

    .feature-price {
      color: var(--cream);
      font-size: clamp(2.8rem, 8vw, 4.5rem);
      line-height: 1.2;
      margin-top: 6px;
    }

    .contact {
      text-align: center;
    }

    .contact p {
      color: var(--muted);
      margin-top: 8px;
    }

    .links {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
      margin: 18px 0 8px;
    }

    .links a {
      display: inline-flex;
      justify-content: center;
      align-items: center;
      min-width: 135px;
      padding: 11px 20px;
      border: 1px solid var(--gold);
      color: var(--cream);
      text-decoration: none;
      transition: background .2s, color .2s;
    }

    .links a:hover,
    .links a:focus-visible {
      background: var(--gold);
      color: var(--deep);
    }

    .handle {
      font-size: .9rem;
    }

    footer {
      text-align: center;
      color: var(--gold);
      border-top: 1px solid #c5a36a70;
      padding-top: 18px;
      margin-top: 30px;
      font-size: .85rem;
      letter-spacing: .12em;
    }
  </style>
</head>

<body>

  <div class="frame">

    <header class="hero">
      <div class="ornament">✧</div>
      <p class="eyebrow">MARQUE UMA CONSULTA</p>
      <p class="subtitle">Tiragens e valores</p>

      <div class="divider">
        <span>✦</span>
      </div>
    </header>

    <main>

      <section>
        <h2>Perguntas objetivas</h2>

        <div class="price-list">

          <div class="price-row">
            <span>1 pergunta objetiva</span>
            <strong>R$ 5</strong>
          </div>

          <div class="price-row">
            <span>2 perguntas objetivas</span>
            <strong>R$ 9</strong>
          </div>

          <div class="price-row">
            <span>3 perguntas objetivas</span>
            <strong>R$ 13</strong>
          </div>

          <div class="price-row">
            <span>4 perguntas objetivas</span>
            <strong>R$ 18</strong>
          </div>

        </div>
      </section>

      <section class="feature">
        <p class="eyebrow">TIRAGEM</p>
        <h2>Templo de Afrodite</h2>
        <p class="feature-price">R$ 20</p>
      </section>

      <section class="contact">
        <h2>Redes sociais</h2>
        <p>Para atendimento, chame no privado.</p>

        <div class="links">

          <a href="https://www.instagram.com/lys_cartas?avpt=YnNlbHhsamF5NXh5"
             target="_blank"
             rel="noopener noreferrer">
            Instagram ↗
          </a>

          <a href="https://www.tiktok.com/@lys_cartas?_r=1&_t=ZS-9CMmML9Oo32"
             target="_blank"
             rel="noopener noreferrer">
            TikTok ↗
          </a>

        </div>

        <p class="handle">@lys_cartas</p>
      </section>

    </main>

    <footer>✧ Lys Cartas ✧</footer>

  </div>

</body>
</