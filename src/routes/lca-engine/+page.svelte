<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const capabilities = [
    {
      number: '01',
      title: 'Cradle-to-grave product footprints',
      description: 'Understand product impact across materials, manufacturing, transport, use and end of life — not just one part of the value chain.',
      image: '/images/lca-engine/cradle-to-grave.svg',
      alt: 'Cradle-to-grave product life cycle footprint illustration'
    },
    {
      number: '02',
      title: 'A transparent LCA engine',
      description: 'Trace calculations back to the data and assumptions behind them. Make results easier to explain, review and improve over time.',
      image: '/images/lca-engine/transparent-lca-engine.svg',
      alt: 'Illustration of the transparent LCA engine'
    },
    {
      number: '03',
      title: 'Custom emission factors',
      description: 'Use supplier-specific and business-specific information where available, while keeping assumptions visible when secondary data is needed.',
      image: '/images/lca-engine/custom-emission-factors.svg',
      alt: 'Custom emission factors illustration'
    },
    {
      number: '04',
      title: 'Smart data-gap handling',
      description: 'Work with the information you have. Structured heuristics help address incomplete product data and make uncertainty easier to understand.',
      image: '/images/lca-engine/proprietary-heuristics.svg',
      alt: 'Illustration of data heuristics used in LCA calculations'
    },
    {
      number: '05',
      title: 'Understand footprint uncertainty',
      description: 'See where data quality and assumptions affect a result, so teams can prioritise the information that will improve the assessment most.',
      image: '/images/lca-engine/footprint-uncertainty.svg',
      alt: 'Footprint uncertainty illustration'
    }
  ];

  const steps = [
    { number: '01', title: 'Bring product data together', detail: 'Start with product specifications, materials, supplier information and manufacturing data.' },
    { number: '02', title: 'Calculate product impact', detail: 'Connect the available inputs to life-cycle stages and relevant emission factors.' },
    { number: '03', title: 'Find what matters most', detail: 'Identify impact hotspots and data gaps to guide the next round of improvements.' }
  ];
</script>

<svelte:head>
  <title>LCA Engine | carimam</title>
  <meta name="description" content="Assess fashion products with a transparent, product-level life cycle assessment engine built to work with real-world supply-chain data." />
</svelte:head>

<main class="lca-page">
  <section class="lca-hero" aria-labelledby="lca-title">
    <div class="hero-copy">
      <p class="eyebrow"><span class="eyebrow-dot"></span> PRODUCT LIFE CYCLE ASSESSMENT</p>
      <h1 id="lca-title">Run life cycle assessments for your products in <span>weeks, not months.</span></h1>
      <p class="hero-description">A product-level LCA engine designed for the complexity of fashion. Understand where impact comes from, make assumptions visible, and turn product data into decisions.</p>
      <div class="hero-actions">
        <a class="button button-dark" href="/demo">Get a demo <span aria-hidden="true">↗</span></a>
        <a class="button button-light" href="#engine-capabilities">Discover the LCA engine <span aria-hidden="true">↓</span></a>
      </div>
      <div class="hero-points">
        <span><i aria-hidden="true">✓</i> Product-level insights</span>
        <span><i aria-hidden="true">✓</i> Transparent assumptions</span>
        <span><i aria-hidden="true">✓</i> Built for fashion data</span>
      </div>
    </div>
    <div class="hero-art" aria-label="LCA engine illustration">
      <div class="art-topline"><span class="art-dot"></span><span>PRODUCT LCA WORKSPACE</span><span class="art-status">Illustrative preview</span></div>
      <div class="art-image-wrap">
        <img src="/images/lca-engine/run-life-cycle.png" alt="Product life cycle assessment workflow preview" />
      </div>
      <div class="art-bottomline"><span class="status-check">✓</span><span><b>From product data to impact</b><small>One connected assessment workflow</small></span><span class="art-arrow">↗</span></div>
    </div>
    <nav class="hero-jumps" aria-label="LCA engine sections">
      <span>EXPLORE THE ENGINE</span>
      <a href="#engine-capabilities">Engine capabilities <b>↘</b></a>
      <a href="#how-it-works">How it works <b>↘</b></a>
      <a href="#lca-cta">Talk to our team <b>↗</b></a>
    </nav>
  </section>

  <section class="intro-section" id="engine-capabilities">
    <div class="section-heading">
      <p class="eyebrow">A PRACTICAL APPROACH TO LCA</p>
      <h2>Product impact, with the detail <span>behind the number.</span></h2>
      <p>Fashion product footprints depend on many connected decisions — from fibre and fabric choices to manufacturing processes and end of life. The LCA engine helps bring those stages into one clear assessment.</p>
    </div>
    <div class="capability-grid">
      {#each capabilities as item (item.number)}
        <article class="capability-card">
          <div class="card-top"><span class="card-number">{item.number}</span><span class="card-mark" aria-hidden="true">↗</span></div>
          <div class="capability-art"><img src={item.image} alt={item.alt} loading="lazy" /></div>
          <div class="capability-copy"><h3>{item.title}</h3><p>{item.description}</p></div>
        </article>
      {/each}
    </div>
  </section>

  <section class="workflow-section" id="how-it-works">
    <div class="workflow-copy">
      <p class="eyebrow">FROM INPUTS TO ACTION</p>
      <h2>Make every assessment a step toward <span>better product decisions.</span></h2>
      <p class="workflow-description">A useful LCA should do more than produce a score. It should help teams understand the drivers behind that score and decide what data or design choices to work on next.</p>
      <a class="text-link" href="/demo">See how it works <span aria-hidden="true">↗</span></a>
    </div>
    <div class="steps-list">
      {#each steps as step (step.number)}
        <div class="workflow-step"><span class="step-number">{step.number}</span><div><h3>{step.title}</h3><p>{step.detail}</p></div><span class="step-arrow" aria-hidden="true">↗</span></div>
      {/each}
    </div>
  </section>

  <section class="lca-cta" id="lca-cta">
    <div><p class="eyebrow">MAKE PRODUCT DATA WORK HARDER</p><h2>Ready to see what’s behind your products’ footprint?</h2><p>Explore how product-level LCA can fit into your existing sustainability and product workflows.</p></div>
    <a class="button button-dark" href="/demo">Talk to our team <span aria-hidden="true">↗</span></a>
  </section>
</main>

<Footer />

<style>
  :global(html) { scroll-behavior: smooth; }
  .lca-page { --ink: #101010; --muted: #666b70; --line: #e7e9eb; --blue: #dfeaff; --blue-strong: #376cf6; --green: #dff3e6; color: var(--ink); overflow: hidden; }
  .lca-page * { box-sizing: border-box; }
  .lca-hero { padding: 88px max(5.5vw, 24px) 0; background: #fbfbfa; }
  .hero-copy { max-width: 930px; margin: 0 auto; text-align: center; }
  .eyebrow { display: flex; align-items: center; gap: 9px; margin: 0 0 22px; font-size: 11px; font-weight: 750; letter-spacing: .13em; color: #60656a; }
  .hero-copy .eyebrow, .section-heading .eyebrow, .workflow-copy .eyebrow, .lca-cta .eyebrow { justify-content: center; }
  .eyebrow-dot { display: inline-block; width: 7px; height: 7px; border-radius: 50%; background: var(--blue-strong); }
  h1, h2, h3, p { margin-top: 0; }
  h1 { max-width: 880px; margin: 0 auto 22px; font-size: clamp(42px, 5.5vw, 72px); line-height: 1.04; letter-spacing: -.055em; font-weight: 650; }
  h1 span, h2 span { color: #4776e8; }
  .hero-description { max-width: 660px; margin: 0 auto; color: var(--muted); font-size: 17px; line-height: 1.75; }
  .hero-actions { display: flex; justify-content: center; flex-wrap: wrap; gap: 12px; margin-top: 29px; }
  .button { display: inline-flex; align-items: center; justify-content: center; gap: 20px; min-height: 48px; padding: 0 20px; border: 1px solid #111; border-radius: 7px; font-size: 13px; font-weight: 650; text-decoration: none; transition: transform .2s, background .2s; }
  .button:hover { transform: translateY(-2px); }
  .button-dark { background: #111; color: white; }
  .button-dark:hover { background: #303030; }
  .button-light { background: white; color: #111; border-color: #dfe1e4; }
  .hero-points { display: flex; justify-content: center; flex-wrap: wrap; gap: 22px; margin-top: 26px; color: #555b60; font-size: 12px; }
  .hero-points i { display: inline-grid; place-items: center; width: 16px; height: 16px; margin-right: 5px; border-radius: 50%; background: var(--green); color: #26734a; font-size: 10px; font-style: normal; }
  .hero-art { position: relative; max-width: 1030px; margin: 54px auto 0; padding: 14px; border: 1px solid #e5e7e9; border-radius: 15px; background: white; box-shadow: 0 24px 70px #17233a12; }
  .art-topline { display: flex; align-items: center; gap: 9px; padding: 4px 7px 14px; font-size: 9px; letter-spacing: .1em; font-weight: 750; color: #6e7479; }
  .art-dot { width: 7px; height: 7px; border-radius: 50%; background: #6bc48c; }
  .art-status { margin-left: auto; letter-spacing: 0; font-weight: 500; }
  .art-image-wrap { min-height: 220px; display: grid; place-items: center; overflow: hidden; border-radius: 9px; background: #f7f9fc; }
  .art-image-wrap img { display: block; width: 100%; max-height: 440px; object-fit: contain; }
  .art-bottomline { display: flex; align-items: center; gap: 11px; padding: 15px 7px 3px; text-align: left; }
  .status-check { display: grid; place-items: center; width: 29px; height: 29px; border-radius: 8px; background: var(--green); color: #287a4c; }
  .art-bottomline b, .art-bottomline small { display: block; }
  .art-bottomline b { font-size: 12px; }
  .art-bottomline small { margin-top: 3px; color: #777e83; font-size: 11px; }
  .art-arrow { margin-left: auto; color: #71777d; }
  .hero-jumps { display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: 27px; padding: 27px 0 29px; margin-top: 32px; border-top: 1px solid var(--line); }
  .hero-jumps > span { color: #777d82; font-size: 10px; font-weight: 750; letter-spacing: .12em; }
  .hero-jumps a { display: inline-flex; gap: 12px; align-items: center; color: #282b2e; text-decoration: none; font-size: 12px; }
  .hero-jumps a b { color: #4776e8; }
  .intro-section { padding: 100px max(5.5vw, 24px) 108px; }
  .section-heading { max-width: 760px; margin: 0 auto 45px; text-align: center; }
  h2 { margin-bottom: 18px; font-size: clamp(32px, 4vw, 51px); line-height: 1.12; letter-spacing: -.045em; font-weight: 640; }
  .section-heading > p:last-child, .workflow-description { max-width: 680px; margin: 0 auto; color: var(--muted); font-size: 15px; line-height: 1.8; }
  .capability-grid { display: grid; grid-template-columns: repeat(6, minmax(0, 1fr)); gap: 18px; max-width: 1180px; margin: 0 auto; }
  .capability-card { grid-column: span 2; display: flex; flex-direction: column; min-width: 0; padding: 22px; border: 1px solid var(--line); border-radius: 12px; background: #fff; transition: border-color .2s, transform .2s; }
  .capability-card:nth-child(4) { grid-column: 2 / span 2; }
  .capability-card:hover { transform: translateY(-3px); border-color: #c9d7f8; }
  .card-top { display: flex; justify-content: space-between; align-items: center; }
  .card-number { color: #777e84; font-size: 11px; letter-spacing: .08em; }
  .card-mark { display: grid; place-items: center; width: 28px; height: 28px; border-radius: 50%; background: #f3f6fc; color: #4776e8; }
  .capability-art { display: grid; place-items: center; height: 175px; margin: 8px 0 18px; overflow: hidden; }
  .capability-art img { display: block; max-width: 100%; width: 100%; max-height: 175px; object-fit: contain; }
  .capability-copy h3 { margin-bottom: 10px; font-size: 18px; letter-spacing: -.025em; line-height: 1.3; }
  .capability-copy p { margin-bottom: 2px; color: var(--muted); font-size: 13px; line-height: 1.75; }
  .workflow-section { display: grid; grid-template-columns: .9fr 1.1fr; align-items: start; gap: 9vw; padding: 95px max(8vw, 24px); background: #f6f8fb; }
  .workflow-copy .eyebrow { justify-content: flex-start; }
  .workflow-copy h2 { max-width: 520px; }
  .workflow-description { margin: 0; }
  .text-link { display: inline-flex; align-items: center; gap: 16px; margin-top: 25px; color: #111; font-size: 13px; font-weight: 700; text-decoration: none; }
  .text-link span { color: var(--blue-strong); }
  .steps-list { border-top: 1px solid #dfe3e8; }
  .workflow-step { display: grid; grid-template-columns: 42px 1fr 20px; gap: 13px; align-items: start; padding: 24px 0; border-bottom: 1px solid #dfe3e8; }
  .step-number { color: #4776e8; font-size: 11px; font-weight: 750; padding-top: 4px; }
  .workflow-step h3 { margin-bottom: 7px; font-size: 16px; }
  .workflow-step p { max-width: 450px; margin-bottom: 0; color: var(--muted); font-size: 13px; line-height: 1.7; }
  .step-arrow { color: #4776e8; }
  .lca-cta { display: flex; align-items: center; justify-content: space-between; gap: 30px; margin: 80px max(5.5vw, 24px); padding: 48px 50px; border: 1px solid var(--line); border-radius: 14px; background: #fff; }
  .lca-cta > div { max-width: 700px; }
  .lca-cta .eyebrow { justify-content: flex-start; margin-bottom: 14px; }
  .lca-cta h2 { margin-bottom: 10px; font-size: clamp(28px, 3.1vw, 39px); }
  .lca-cta p:last-child { margin-bottom: 0; color: var(--muted); font-size: 14px; line-height: 1.7; }
  @media (max-width: 850px) { .lca-hero { padding-top: 65px; } .capability-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } .capability-card, .capability-card:nth-child(4) { grid-column: auto; } .capability-card:last-child { grid-column: 1 / -1; } .workflow-section { grid-template-columns: 1fr; gap: 40px; } .lca-cta { align-items: flex-start; flex-direction: column; padding: 35px; } }
  @media (max-width: 560px) { .lca-hero { padding-right: 18px; padding-left: 18px; } .hero-copy { text-align: left; } .hero-copy .eyebrow { justify-content: flex-start; } h1 { font-size: 42px; } .hero-description { font-size: 15px; } .hero-actions { justify-content: flex-start; } .hero-points { justify-content: flex-start; gap: 11px 17px; } .hero-art { margin-top: 38px; padding: 9px; } .art-image-wrap { min-height: 145px; } .hero-jumps { justify-content: flex-start; gap: 17px; } .hero-jumps > span { width: 100%; } .intro-section { padding: 72px 18px; } .section-heading { text-align: left; } .section-heading .eyebrow { justify-content: flex-start; } .capability-grid { grid-template-columns: 1fr; } .capability-card, .capability-card:nth-child(4), .capability-card:last-child { grid-column: auto; } .capability-art { height: 160px; } .workflow-section { padding: 70px 22px; } .workflow-copy .eyebrow { justify-content: flex-start; } .lca-cta { margin: 48px 18px; padding: 28px 22px; } }
</style>
