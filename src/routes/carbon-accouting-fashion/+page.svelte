<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const painPoints = [
    { title: 'Scattered activity data', text: 'Collecting information across teams, suppliers, spreadsheets and business systems creates friction.' },
    { title: 'Time-consuming calculations', text: 'Manual data cleaning and repeated calculations make annual carbon accounting resource-intensive.' },
    { title: 'Limited transparency', text: 'Generic factors and unclear assumptions make results harder to explain and improve.' }
  ];

  const benefits = [
    { number: '01', title: 'Built for fashion and footwear', text: 'Use a workflow designed around apparel, textiles, footwear and leather goods—not a generic industry template.' },
    { number: '02', title: 'Scope 1, 2 and 3 in one place', text: 'Bring operational emissions and value-chain data together in a consistent carbon accounting process.' },
    { number: '03', title: 'Traceable data and assumptions', text: 'Keep calculation inputs, emission factors and data gaps visible so teams can understand the results.' },
    { number: '04', title: 'Turn results into action', text: 'Identify the largest sources of emissions and focus reduction work where it can make a difference.' }
  ];

  const workflow = [
    { number: '01', title: 'Screen your operations', text: 'Map business activities and determine where emissions belong across Scopes 1, 2 and 3.' },
    { number: '02', title: 'Collect and improve data', text: 'Gather available data, validate inputs and identify gaps that need estimates or supplier follow-up.' },
    { number: '03', title: 'Calculate emissions', text: 'Apply suitable emission factors and calculation methods to create a consistent emissions inventory.' },
    { number: '04', title: 'Analyze and report', text: 'Review hotspots, track progress and prepare the evidence needed for internal and external reporting.' }
  ];
</script>

<svelte:head>
  <title>Carbon Accounting for Fashion | Carimam</title>
  <meta name="description" content="Carbon accounting workflows for fashion, textile and footwear businesses. Organize Scope 1, 2 and 3 emissions data and identify reduction priorities." />
</svelte:head>

<div class="carbon-accounting-page">
  <section class="hero">
    <div class="hero-copy">
      <p class="eyebrow">CARBON ACCOUNTING · FASHION & TEXTILES</p>
      <h1>Carbon accounting software for the fashion industry</h1>
      <p class="hero-subtitle">Bring Scope 1, 2 and 3 emissions into one clear, industry-focused workflow.</p>
      <p class="hero-description">Reduce manual work, improve consistency and understand the emissions behind your business and value chain.</p>
      <a class="primary-button" href="/demo">Get a demo <span aria-hidden="true">→</span></a>
      <div class="hero-proof"><span class="proof-dot"></span> Designed for apparel, textiles, footwear and leather goods</div>
    </div>
    <div class="hero-visual" aria-label="Illustration of a carbon accounting dashboard">
      <div class="dashboard">
        <div class="dash-top"><span class="dash-mark"></span><span>Emissions overview</span><span class="dash-period">FY 2025</span></div>
        <div class="dash-total"><small>Total emissions</small><strong>128,450 <i>tCO₂e</i></strong><span class="dash-change">↓ 8.4% vs. previous year</span></div>
        <div class="dash-chart">
          <div class="chart-head"><span>Emissions by scope</span><span>tCO₂e</span></div>
          <div class="bar-row"><span>Scope 1</span><div class="bar-bg"><i class="bar-one"></i></div><b>8%</b></div>
          <div class="bar-row"><span>Scope 2</span><div class="bar-bg"><i class="bar-two"></i></div><b>17%</b></div>
          <div class="bar-row"><span>Scope 3</span><div class="bar-bg"><i class="bar-three"></i></div><b>75%</b></div>
        </div>
        <div class="dash-bottom"><div><small>Data coverage</small><strong>86%</strong></div><div class="coverage"><i></i></div><span>Inventory status: In review</span></div>
      </div>
      <div class="floating-note"><span class="note-check">✓</span><div><b>Data in one place</b><small>Inputs · factors · evidence</small></div></div>
      <div class="hero-orb"></div>
    </div>
  </section>

  <section class="intro section-wrap">
    <p class="eyebrow">THE CHALLENGE</p>
    <h2>Carbon accounting can demand too much manual work.</h2>
    <p class="section-lead">Fashion value chains are complex. Data often sits across finance, sourcing, operations and suppliers, making it difficult to produce a consistent view of emissions.</p>
    <div class="pain-grid">
      {#each painPoints as item}
        <article class="pain-card">
          <div class="card-icon"><span></span><span></span><span></span></div>
          <h3>{item.title}</h3>
          <p>{item.text}</p>
        </article>
      {/each}
    </div>
  </section>

  <section class="benefits-section">
    <div class="section-wrap">
      <div class="section-heading">
        <div><p class="eyebrow">A WORKFLOW BUILT FOR YOUR INDUSTRY</p><h2>Automated, transparent carbon accounting for apparel and footwear.</h2></div>
        <p>Move from disconnected spreadsheets to an emissions inventory your team can understand, review and act on.</p>
      </div>
      <div class="benefit-grid">
        {#each benefits as item}
          <article class="benefit-card">
            <span class="benefit-number">{item.number}</span>
            <h3>{item.title}</h3>
            <p>{item.text}</p>
            <span class="benefit-arrow" aria-hidden="true">↗</span>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <section class="workflow-section section-wrap">
    <div class="workflow-heading"><p class="eyebrow">HOW IT WORKS</p><h2>From raw data to emissions insights.</h2><p class="section-lead">A repeatable process helps teams build an emissions inventory, understand its limitations and prioritize the next steps.</p></div>
    <div class="workflow-list">
      {#each workflow as item}
        <article class="workflow-step">
          <div class="step-number">{item.number}</div>
          <div class="step-content"><h3>{item.title}</h3><p>{item.text}</p></div>
          <span class="step-symbol" aria-hidden="true">↗</span>
        </article>
      {/each}
    </div>
  </section>

  <section class="closing-cta">
    <div class="cta-orbit orbit-one"></div><div class="cta-orbit orbit-two"></div>
    <div class="cta-content"><p class="eyebrow">MAKE YOUR DATA WORK HARDER</p><h2>Build a clearer picture of your carbon footprint.</h2><p>See how Carimam can help your team organize emissions data and identify practical reduction priorities.</p><a class="primary-button light-button" href="/demo">Book a demo <span aria-hidden="true">→</span></a></div>
  </section>
  <Footer />
</div>

<style>
  :global(body){margin:0}
  .carbon-accounting-page{color:#151b22;background:#fff;font-family:inherit;overflow:hidden}
  .hero{max-width:1240px;margin:0 auto;padding:90px 36px 100px;min-height:540px;display:grid;grid-template-columns:1fr 1fr;align-items:center;gap:48px}
  .hero-copy{max-width:570px;position:relative;z-index:2}
  .eyebrow{font-size:11px;letter-spacing:1.7px;font-weight:750;color:#4668e8;margin:0 0 20px}
  h1{font-size:clamp(42px,5vw,64px);line-height:1.04;letter-spacing:-2.6px;font-weight:650;margin:0 0 22px}
  .hero-subtitle{font-size:21px;line-height:1.45;font-weight:550;margin:0 0 14px;max-width:520px}
  .hero-description{font-size:15px;line-height:1.8;color:#68717c;max-width:490px;margin:0 0 28px}
  .primary-button{display:inline-flex;align-items:center;gap:24px;padding:15px 20px;border-radius:7px;background:#4668e8;color:#fff;text-decoration:none;font-size:14px;font-weight:650;transition:transform .2s,background .2s}
  .primary-button:hover{transform:translateY(-2px);background:#3153d3}
  .hero-proof{display:flex;align-items:center;gap:9px;color:#727b86;font-size:11px;margin-top:22px}
  .proof-dot{width:7px;height:7px;background:#54b89a;border-radius:50%}
  .hero-visual{position:relative;min-height:440px;display:flex;align-items:center;justify-content:center;background:radial-gradient(ellipse at 55% 48%,#e9efff 0%,#f5f7ff 42%,rgba(255,255,255,0) 73%)}
  .dashboard{width:min(100%,430px);background:#fff;border:1px solid #e7eaf1;border-radius:13px;box-shadow:0 25px 75px #263d7920;padding:23px;position:relative;z-index:1;transform:rotate(-2deg)}
  .dash-top{display:flex;align-items:center;gap:8px;font-size:11px;color:#5e6673;padding-bottom:20px;border-bottom:1px solid #edf0f5}
  .dash-mark{width:10px;height:10px;border-radius:3px;background:#4668e8}.dash-period{margin-left:auto;border:1px solid #e7eaf1;padding:5px 8px;border-radius:5px;font-size:9px}
  .dash-total{padding:20px 0 17px;display:flex;flex-direction:column;gap:7px}.dash-total small,.dash-bottom small{font-size:10px;color:#89919d}.dash-total strong{font-size:29px;letter-spacing:-1px}.dash-total strong i{font-style:normal;font-size:11px;color:#7d8792;font-weight:500}.dash-change{font-size:10px;color:#249775}
  .dash-chart{border:1px solid #edf0f5;border-radius:8px;padding:15px 13px}.chart-head{display:flex;justify-content:space-between;color:#69727e;font-size:10px;margin-bottom:18px}.chart-head span:last-child{color:#a0a7b0}
  .bar-row{display:grid;grid-template-columns:48px 1fr 25px;align-items:center;gap:8px;margin:13px 0;font-size:9px;color:#7d8691}.bar-row b{font-size:9px;color:#596270;text-align:right}.bar-bg{height:7px;background:#f0f2f7;border-radius:10px;overflow:hidden}.bar-bg i{height:100%;display:block;border-radius:10px}.bar-one{width:18%;background:#8da4ff}.bar-two{width:38%;background:#617fe9}.bar-three{width:83%;background:#344fc0}
  .dash-bottom{display:grid;grid-template-columns:1fr auto;align-items:center;gap:8px;padding-top:17px}.dash-bottom div:first-child{display:flex;flex-direction:column;gap:5px}.dash-bottom strong{font-size:18px}.coverage{height:5px;background:#edf0f5;border-radius:9px;overflow:hidden;width:100%}.coverage i{display:block;width:86%;height:100%;background:#56b99b;border-radius:9px}.dash-bottom>span{grid-column:1/-1;font-size:9px;color:#9aa2ac;margin-top:3px}
  .floating-note{position:absolute;z-index:2;right:-4px;bottom:55px;display:flex;align-items:center;gap:10px;padding:14px 16px;background:#fff;border:1px solid #edf0f5;border-radius:9px;box-shadow:0 12px 35px #263d791c}.note-check{display:grid;place-items:center;width:28px;height:28px;border-radius:50%;background:#e5f7f0;color:#269a78;font-weight:800}.floating-note div{display:flex;flex-direction:column;gap:4px}.floating-note b{font-size:11px}.floating-note small{font-size:9px;color:#9099a4}.hero-orb{position:absolute;width:300px;height:300px;border:1px solid #dce4ff;border-radius:50%;right:6%;top:10%}
  .section-wrap{max-width:1160px;margin:0 auto;padding-left:36px;padding-right:36px}
  .intro{padding-top:76px;padding-bottom:100px;text-align:center}.intro h2,.workflow-heading h2{font-size:clamp(32px,4vw,46px);letter-spacing:-1.6px;line-height:1.12;max-width:720px;margin:0 auto 18px}.section-lead{font-size:15px;line-height:1.8;color:#727b86;max-width:700px;margin:0 auto}
  .pain-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:48px;text-align:left}.pain-card{padding:27px 25px 30px;border:1px solid #e9ecf2;border-radius:10px;background:#fff}.card-icon{height:30px;display:flex;align-items:end;gap:4px;margin-bottom:22px}.card-icon span{display:block;width:7px;border-radius:3px;background:#cdd7ff}.card-icon span:nth-child(1){height:14px}.card-icon span:nth-child(2){height:24px;background:#8da4ff}.card-icon span:nth-child(3){height:19px;background:#4668e8}.pain-card h3,.benefit-card h3,.workflow-step h3{font-size:17px;letter-spacing:-.3px;margin:0 0 10px}.pain-card p,.benefit-card p,.workflow-step p{font-size:13px;line-height:1.75;color:#737c87;margin:0}
  .benefits-section{background:#f6f8fc;padding:90px 0 100px}.section-heading{display:grid;grid-template-columns:1.2fr .8fr;gap:70px;align-items:end;margin-bottom:38px}.section-heading h2{font-size:clamp(32px,4vw,45px);line-height:1.1;letter-spacing:-1.5px;margin:0;max-width:650px}.section-heading>p{font-size:14px;line-height:1.8;color:#737c87;margin:0 0 4px}.benefit-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}.benefit-card{position:relative;min-height:155px;padding:26px 28px;background:#fff;border:1px solid #e8ebf2;border-radius:10px}.benefit-number{display:block;font-size:10px;letter-spacing:1px;color:#4668e8;margin-bottom:19px;font-weight:750}.benefit-card h3{font-size:18px}.benefit-card p{max-width:450px;padding-right:18px}.benefit-arrow{position:absolute;right:24px;top:24px;color:#9ba8d9;font-size:17px}
  .workflow-section{padding-top:100px;padding-bottom:105px;display:grid;grid-template-columns:.9fr 1.1fr;gap:90px}.workflow-heading h2{margin:0 0 17px;font-size:clamp(32px,3.6vw,43px)}.workflow-heading .section-lead{margin:0}.workflow-list{border-top:1px solid #e6e9ef}.workflow-step{display:grid;grid-template-columns:42px 1fr 20px;gap:16px;padding:22px 0;border-bottom:1px solid #e6e9ef;align-items:start}.step-number{width:32px;height:32px;border:1px solid #dfe5f6;border-radius:50%;display:grid;place-items:center;color:#4668e8;font-size:10px;font-weight:700}.workflow-step h3{margin:4px 0 7px}.step-symbol{color:#a0a9ba;font-size:16px;padding-top:4px}
  .closing-cta{position:relative;overflow:hidden;background:#101a36;color:#fff;text-align:center;padding:83px 25px 90px}.cta-content{position:relative;z-index:1;max-width:690px;margin:0 auto}.closing-cta .eyebrow{color:#a8baff}.closing-cta h2{font-size:clamp(34px,4.5vw,51px);line-height:1.08;letter-spacing:-1.8px;margin:0 auto 18px;max-width:650px}.closing-cta p:not(.eyebrow){font-size:14px;line-height:1.8;color:#c1c9da;max-width:560px;margin:0 auto 27px}.light-button{background:#fff;color:#172345}.light-button:hover{background:#eaf0ff}.cta-orbit{position:absolute;border:1px solid #ffffff12;border-radius:50%;width:490px;height:490px;top:-210px;left:-100px}.orbit-two{width:610px;height:610px;top:auto;left:auto;right:-120px;bottom:-400px}
  @media(max-width:850px){.hero{grid-template-columns:1fr;padding-top:65px;gap:22px}.hero-copy{max-width:700px}.hero-visual{min-height:400px}.section-heading{grid-template-columns:1fr;gap:18px}.workflow-section{grid-template-columns:1fr;gap:38px}.workflow-heading h2{max-width:600px}.floating-note{right:2%}}
  @media(max-width:600px){.hero{padding:52px 22px 55px}.eyebrow{font-size:10px}.hero h1{font-size:42px;letter-spacing:-1.8px}.hero-subtitle{font-size:18px}.hero-visual{min-height:350px}.dashboard{padding:16px;width:calc(100% - 20px)}.dash-total strong{font-size:25px}.floating-note{bottom:20px;right:0;padding:10px}.hero-orb{width:230px;height:230px}.section-wrap{padding-left:22px;padding-right:22px}.intro{padding-top:65px;padding-bottom:70px}.intro h2,.workflow-heading h2{font-size:33px}.pain-grid{grid-template-columns:1fr;gap:12px;margin-top:32px}.pain-card{padding:23px}.benefits-section{padding:65px 0}.section-heading h2{font-size:34px}.benefit-grid{grid-template-columns:1fr}.benefit-card{min-height:0;padding:23px}.workflow-section{padding-top:70px;padding-bottom:75px}.workflow-step{grid-template-columns:34px 1fr 14px;gap:10px}.step-number{width:29px;height:29px}.closing-cta{padding:65px 22px 70px}.closing-cta h2{font-size:36px}}
</style>
