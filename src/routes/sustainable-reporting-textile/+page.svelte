<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const differentiators = [
    {
      number: '01',
      title: 'Built for fashion',
      text: 'A reporting workflow designed around apparel, footwear, textile products and their supply chains.'
    },
    {
      number: '02',
      title: 'No manual work',
      text: 'Centralize primary and secondary data, identify gaps and reduce repetitive reporting tasks.'
    },
    {
      number: '03',
      title: 'Accurate and traceable',
      text: 'Connect reporting outputs to product-level footprints, activity data and the assumptions behind them.'
    }
  ];

  const capabilities = [
    {
      number: '01',
      title: 'Corporate carbon accounting',
      text: 'Track Scope 1, 2 and 3 emissions with a product-centric view tailored to fashion and footwear.'
    },
    {
      number: '02',
      title: 'Product-level footprints',
      text: 'Use detailed product footprints to understand impacts across materials, suppliers and manufacturing.'
    },
    {
      number: '03',
      title: 'Centralized climate data',
      text: 'Bring fragmented supplier, product and operational information into one structured source.'
    },
    {
      number: '04',
      title: 'Reporting and disclosure',
      text: 'Organize evidence and prepare reporting outputs for relevant sustainability frameworks.'
    },
    {
      number: '05',
      title: 'Transition planning',
      text: 'Explore reduction opportunities and build practical decarbonization plans using product and supply-chain insights.'
    },
    {
      number: '06',
      title: 'Supplier data collection',
      text: 'Identify missing information and prioritize the data requests that can improve reporting quality.'
    }
  ];

  const workflow = [
    { number: '01', title: 'Connect your data', text: 'Bring together product, supplier, purchasing and operational information from your existing systems.' },
    { number: '02', title: 'Structure and calculate', text: 'Organize the data, surface gaps and connect corporate reporting with product-level emissions.' },
    { number: '03', title: 'Report and improve', text: 'Explore results, prepare disclosures and identify opportunities to reduce emissions over time.' }
  ];
</script>

<svelte:head>
  <title>Sustainability Reporting for Textiles | carimam</title>
  <meta name="description" content="Organize sustainability data, understand emissions and support sustainability reporting for textile, apparel and footwear businesses." />
</svelte:head>

<main class="reporting-page">
  <section class="hero section-shell">
    <div class="hero-copy">
      <div class="eyebrow"><span class="eyebrow-dot"></span> SUSTAINABILITY REPORTING</div>
      <h1>Sustainability reporting software for <span>apparel and footwear</span></h1>
      <p class="hero-lead">Measure, disclose, and reduce your emissions with a connected view of your products, suppliers and operations.</p>
      <div class="hero-actions">
        <a class="button button-primary" href="/demo">Get a demo <span aria-hidden="true">→</span></a>
        <a class="text-link" href="#capabilities">Explore capabilities <span aria-hidden="true">↓</span></a>
      </div>
      <div class="hero-proof">
        <span class="proof-check">✓</span>
        <span>Designed for the complexity of fashion and textile supply chains</span>
      </div>
    </div>

    <div class="report-visual" aria-label="Illustration of a sustainability reporting dashboard">
      <div class="visual-topline"><span class="window-dots"><i></i><i></i><i></i></span><span>CARBON & SUSTAINABILITY OVERVIEW</span><span class="status-pill">LIVE DATA</span></div>
      <div class="visual-body">
        <div class="visual-heading"><div><span class="mini-label">REPORTING WORKSPACE</span><h2>Emissions overview</h2></div><span class="period-pill">Annual view⌄</span></div>
        <div class="metric-grid">
          <div class="metric-card"><span>Total emissions</span><strong>12,480 <small>tCO₂e</small></strong><em>Across reporting boundaries</em></div>
          <div class="metric-card"><span>Data coverage</span><strong>86<small>%</small></strong><em>Structured source data</em></div>
        </div>
        <div class="chart-card">
          <div class="chart-header"><div><strong>Emissions by category</strong><span>Illustrative reporting view</span></div><span class="chart-legend"><i></i> tCO₂e</span></div>
          <div class="bar-chart">
            <div class="bar-row"><span>Materials</span><div class="bar-track"><i style="width:88%"></i></div><b>42%</b></div>
            <div class="bar-row"><span>Manufacturing</span><div class="bar-track"><i style="width:63%"></i></div><b>28%</b></div>
            <div class="bar-row"><span>Transport</span><div class="bar-track"><i style="width:38%"></i></div><b>17%</b></div>
            <div class="bar-row"><span>Operations</span><div class="bar-track"><i style="width:24%"></i></div><b>13%</b></div>
          </div>
        </div>
        <div class="visual-foot"><span class="foot-icon">✓</span><span><strong>Reporting data, connected</strong><small>Product · Supplier · Operations</small></span><span class="foot-arrow">↗</span></div>
      </div>
      <p class="visual-note">Illustrative interface for demonstration purposes.</p>
    </div>
  </section>

  <section class="intro-band">
    <div class="section-shell intro-inner">
      <p class="eyebrow">FROM DATA TO DISCLOSURE</p>
      <h2>Reporting should help you make decisions — not just compile documents.</h2>
      <p>Bring sustainability information into one workflow so teams can understand their impact, support disclosures and focus on meaningful reductions.</p>
    </div>
  </section>

  <section class="section-shell differentiators">
    <div class="section-heading">
      <p class="eyebrow">HOW WE DIFFERENTIATE</p>
      <h2>Designed around the realities of fashion</h2>
      <p>Move beyond disconnected spreadsheets and generic reporting workflows.</p>
    </div>
    <div class="three-cards">
      {#each differentiators as item}
        <article class="differentiator-card">
          <span class="card-number">{item.number}</span>
          <div class="card-symbol">{#if item.number === '01'}◈{:else if item.number === '02'}↗{:else}✓{/if}</div>
          <h3>{item.title}</h3>
          <p>{item.text}</p>
        </article>
      {/each}
    </div>
  </section>

  <section class="workflow-section">
    <div class="section-shell workflow-layout">
      <div class="section-heading workflow-copy">
        <p class="eyebrow">HOW IT WORKS</p>
        <h2>From fragmented inputs to a clearer reporting picture</h2>
        <p>Build a repeatable process for organizing data, understanding emissions and preparing your sustainability disclosures.</p>
        <a class="button button-light" href="/demo">See it in action <span aria-hidden="true">→</span></a>
      </div>
      <div class="workflow-list">
        {#each workflow as step}
          <article class="workflow-step">
            <div class="step-number">{step.number}</div>
            <div><h3>{step.title}</h3><p>{step.text}</p></div>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <section class="section-shell capabilities" id="capabilities">
    <div class="section-heading">
      <p class="eyebrow">CAPABILITIES</p>
      <h2>One connected foundation for sustainability reporting</h2>
      <p>Bring carbon accounting, product footprints and reporting workflows closer together.</p>
    </div>
    <div class="capability-grid">
      {#each capabilities as item}
        <article class="capability-card">
          <span class="capability-number">{item.number}</span>
          <h3>{item.title}</h3>
          <p>{item.text}</p>
          <span class="capability-arrow" aria-hidden="true">↗</span>
        </article>
      {/each}
    </div>
  </section>

  <section class="regulation-band">
    <div class="section-shell regulation-inner">
      <div>
        <p class="eyebrow">REGULATIONS & RESOURCES</p>
        <h2>Stay informed as textile requirements evolve</h2>
        <p>Keep track of the reporting frameworks and policy developments relevant to your business. Confirm applicable requirements with your compliance and legal teams.</p>
      </div>
      <a class="button button-primary" href="/coming-soon?feature=Textile%20Regulations%20Hub">Explore the regulations hub <span aria-hidden="true">→</span></a>
    </div>
  </section>

  <section class="final-cta">
    <div class="section-shell final-cta-inner">
      <p class="eyebrow">MAKE YOUR DATA WORK HARDER</p>
      <h2>Build a more connected approach to sustainability reporting.</h2>
      <p>See how carimam can help your team organize sustainability data and turn it into actionable insight.</p>
      <a class="button button-light" href="/demo">Book your personalized demo <span aria-hidden="true">→</span></a>
    </div>
  </section>
</main>

<Footer />

<style>
  :global(html) { scroll-behavior: smooth; }
  .reporting-page { color: #17211f; background: #fff; overflow: hidden; }
  .section-shell { width: min(1160px, calc(100% - 48px)); margin: 0 auto; }
  .hero { display: grid; grid-template-columns: 1.02fr .98fr; align-items: center; gap: 58px; padding-top: 88px; padding-bottom: 94px; }
  .eyebrow { margin: 0 0 18px; color: #477c68; font-size: 11px; font-weight: 750; letter-spacing: .13em; }
  .eyebrow-dot { display: inline-block; width: 7px; height: 7px; margin-right: 8px; border-radius: 50%; background: #6bb99a; vertical-align: 1px; }
  h1,h2,h3,p { margin-top: 0; }
  h1 { max-width: 610px; margin-bottom: 24px; font-size: clamp(40px, 5vw, 64px); line-height: 1.04; letter-spacing: -.055em; font-weight: 650; }
  h1 span { color: #4e967a; }
  .hero-lead { max-width: 510px; margin-bottom: 28px; color: #64716d; font-size: 18px; line-height: 1.7; }
  .hero-actions { display: flex; align-items: center; gap: 24px; flex-wrap: wrap; }
  .button { display: inline-flex; align-items: center; justify-content: center; gap: 18px; min-height: 48px; padding: 0 20px; border-radius: 7px; text-decoration: none; font-size: 14px; font-weight: 650; transition: transform .2s, background .2s; }
  .button:hover { transform: translateY(-2px); }
  .button-primary { color: #fff; background: #172f29; }
  .button-primary:hover { background: #285344; }
  .text-link { color: #263a33; font-size: 14px; text-decoration: none; font-weight: 600; }
  .text-link span { margin-left: 7px; }
  .hero-proof { display: flex; gap: 10px; align-items: center; margin-top: 30px; color: #73807b; font-size: 12px; }
  .proof-check { display: grid; place-items: center; width: 19px; height: 19px; border-radius: 50%; color: #34785d; background: #e8f4ee; font-weight: 800; }
  .report-visual { position: relative; padding: 0; border: 1px solid #e4eae6; border-radius: 15px; background: #f8faf8; box-shadow: 0 28px 70px #1a3d2c12; transform: rotate(.5deg); }
  .visual-topline { display: flex; gap: 13px; align-items: center; padding: 17px 19px; border-bottom: 1px solid #e5ebe7; color: #8a9690; font-size: 8px; letter-spacing: .09em; }
  .window-dots { display: flex; gap: 4px; }
  .window-dots i { width: 6px; height: 6px; border-radius: 50%; background: #d5ddd8; }
  .status-pill { margin-left: auto; padding: 5px 7px; border-radius: 4px; background: #e4f3eb; color: #438165; font-size: 7px; font-weight: 800; }
  .visual-body { padding: 23px; }
  .visual-heading { display: flex; justify-content: space-between; gap: 10px; align-items: center; margin-bottom: 17px; }
  .mini-label { color: #89958e; font-size: 8px; letter-spacing: .12em; }
  .visual-heading h2 { margin: 5px 0 0; font-size: 20px; letter-spacing: -.04em; }
  .period-pill { padding: 8px 9px; border: 1px solid #e0e7e2; border-radius: 5px; color: #67746d; font-size: 9px; }
  .metric-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .metric-card { padding: 15px; border: 1px solid #e7ece8; border-radius: 8px; background: #fff; }
  .metric-card > span { display: block; color: #87938c; font-size: 9px; }
  .metric-card strong { display: block; margin: 9px 0 5px; color: #203c30; font-size: 25px; letter-spacing: -.04em; }
  .metric-card strong small { font-size: 10px; font-weight: 600; }
  .metric-card em { color: #9ba49e; font-size: 8px; font-style: normal; }
  .chart-card { margin-top: 12px; padding: 16px; border: 1px solid #e7ece8; border-radius: 8px; background: #fff; }
  .chart-header { display: flex; justify-content: space-between; gap: 8px; align-items: center; margin-bottom: 17px; }
  .chart-header strong,.chart-header span { display: block; }
  .chart-header strong { font-size: 11px; }
  .chart-header div span { margin-top: 4px; color: #9aa39e; font-size: 8px; }
  .chart-legend { color: #8d9991; font-size: 8px; }
  .chart-legend i { display: inline-block; width: 6px; height: 6px; margin-right: 4px; border-radius: 2px; background: #5ba587; }
  .bar-chart { display: grid; gap: 13px; }
  .bar-row { display: grid; grid-template-columns: 82px 1fr 25px; gap: 8px; align-items: center; color: #7b8780; font-size: 8px; }
  .bar-row b { color: #506159; font-size: 8px; font-weight: 650; text-align: right; }
  .bar-track { height: 7px; border-radius: 4px; background: #edf1ee; overflow: hidden; }
  .bar-track i { display: block; height: 100%; border-radius: 4px; background: #69ad8c; }
  .visual-foot { display: flex; gap: 10px; align-items: center; margin-top: 12px; padding: 12px; border: 1px solid #e5ebe7; border-radius: 8px; background: #fdfefd; }
  .foot-icon { display: grid; place-items: center; width: 25px; height: 25px; border-radius: 6px; color: #347b5c; background: #e5f4eb; }
  .visual-foot strong,.visual-foot small { display: block; }
  .visual-foot strong { font-size: 9px; }
  .visual-foot small { margin-top: 4px; color: #919c95; font-size: 8px; }
  .foot-arrow { margin-left: auto; color: #668b79; }
  .visual-note { position: absolute; right: 0; bottom: -22px; margin: 0; color: #a1aaa4; font-size: 9px; }
  .intro-band { padding: 75px 0; background: #f4f8f5; text-align: center; }
  .intro-inner { max-width: 790px; }
  .intro-inner h2,.section-heading h2,.workflow-copy h2,.regulation-inner h2,.final-cta h2 { margin-bottom: 17px; font-size: clamp(30px, 4vw, 46px); line-height: 1.12; letter-spacing: -.045em; font-weight: 620; }
  .intro-inner > p:last-child,.section-heading > p:last-child { margin-bottom: 0; color: #718079; font-size: 16px; line-height: 1.75; }
  .differentiators,.capabilities { padding-top: 94px; padding-bottom: 100px; }
  .section-heading { max-width: 690px; margin-bottom: 40px; }
  .section-heading h2 { max-width: 660px; }
  .three-cards { display: grid; grid-template-columns: repeat(3, 1fr); gap: 17px; }
  .differentiator-card { min-height: 235px; padding: 25px; border: 1px solid #e4eae6; border-radius: 11px; background: #fff; }
  .card-number,.capability-number { color: #7ca58f; font-size: 11px; font-weight: 750; letter-spacing: .08em; }
  .card-symbol { display: grid; place-items: center; width: 42px; height: 42px; margin: 21px 0 18px; border-radius: 10px; color: #367657; background: #eaf5ee; font-size: 21px; }
  .differentiator-card h3,.capability-card h3,.workflow-step h3 { margin-bottom: 9px; font-size: 18px; letter-spacing: -.025em; }
  .differentiator-card p,.capability-card p,.workflow-step p { margin-bottom: 0; color: #738078; font-size: 14px; line-height: 1.7; }
  .workflow-section { padding: 90px 0; color: #fff; background: #183b30; }
  .workflow-layout { display: grid; grid-template-columns: .95fr 1.05fr; gap: 90px; align-items: center; }
  .workflow-copy .eyebrow { color: #9ad0b1; }
  .workflow-copy h2 { max-width: 480px; }
  .workflow-copy > p:not(.eyebrow) { max-width: 440px; margin-bottom: 27px; color: #c0d0c7; font-size: 15px; line-height: 1.8; }
  .button-light { color: #173b30; background: #fff; }
  .button-light:hover { background: #eaf5ee; }
  .workflow-list { border-top: 1px solid #ffffff2b; }
  .workflow-step { display: grid; grid-template-columns: 44px 1fr; gap: 20px; padding: 25px 0; border-bottom: 1px solid #ffffff2b; }
  .step-number { display: grid; place-items: center; width: 39px; height: 39px; border: 1px solid #79a18c; border-radius: 50%; color: #b5dfc7; font-size: 11px; }
  .workflow-step h3 { margin-top: 4px; color: #fff; }
  .workflow-step p { max-width: 460px; color: #bed0c6; }
  .capability-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; }
  .capability-card { position: relative; min-height: 205px; padding: 24px; border: 1px solid #e3eae5; border-radius: 10px; background: #fff; transition: border-color .2s, transform .2s; }
  .capability-card:hover { transform: translateY(-3px); border-color: #9dc6ad; }
  .capability-card h3 { margin-top: 22px; }
  .capability-card p { padding-right: 8px; }
  .capability-arrow { position: absolute; top: 22px; right: 22px; color: #6c9b80; }
  .regulation-band { padding: 70px 0; background: #f4f8f5; }
  .regulation-inner { display: flex; justify-content: space-between; gap: 45px; align-items: center; }
  .regulation-inner > div { max-width: 670px; }
  .regulation-inner h2 { font-size: clamp(28px, 3.5vw, 39px); }
  .regulation-inner p:not(.eyebrow) { margin-bottom: 0; color: #6d7b73; font-size: 14px; line-height: 1.75; }
  .regulation-inner .button { flex-shrink: 0; }
  .final-cta { padding: 85px 0; color: #fff; background: #477c68; text-align: center; }
  .final-cta-inner { max-width: 760px; }
  .final-cta .eyebrow { color: #d2eadb; }
  .final-cta h2 { margin-left: auto; margin-right: auto; }
  .final-cta p:not(.eyebrow) { max-width: 590px; margin: 0 auto 28px; color: #e0eee5; font-size: 15px; line-height: 1.8; }
  @media (max-width: 900px) {
    .hero { grid-template-columns: 1fr; gap: 45px; padding-top: 60px; }
    .hero-copy { max-width: 700px; }
    .report-visual { width: min(100%, 570px); margin: 0 auto; }
    .workflow-layout { grid-template-columns: 1fr; gap: 35px; }
    .regulation-inner { align-items: flex-start; flex-direction: column; gap: 25px; }
  }
  @media (max-width: 640px) {
    .section-shell { width: min(100% - 32px, 1160px); }
    .hero { padding-top: 48px; padding-bottom: 70px; }
    h1 { font-size: clamp(38px, 12vw, 52px); }
    .hero-lead { font-size: 16px; }
    .hero-actions { gap: 17px; }
    .hero-proof { align-items: flex-start; line-height: 1.5; }
    .visual-body { padding: 14px; }
    .visual-topline { padding: 12px; font-size: 6px; }
    .metric-card { padding: 11px; }
    .metric-card strong { font-size: 21px; }
    .bar-row { grid-template-columns: 70px 1fr 22px; gap: 5px; }
    .intro-band { padding: 58px 0; }
    .differentiators,.capabilities { padding-top: 65px; padding-bottom: 70px; }
    .three-cards,.capability-grid { grid-template-columns: 1fr; }
    .differentiator-card { min-height: 0; }
    .workflow-section { padding: 65px 0; }
    .workflow-step { gap: 13px; }
    .regulation-band { padding: 58px 0; }
    .final-cta { padding: 65px 0; }
  }
</style>
