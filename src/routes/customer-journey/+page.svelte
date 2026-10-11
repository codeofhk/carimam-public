<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const phases = [
    {
      number: '01',
      title: 'Collect',
      timing: 'Weeks 1–5',
      description: 'Build the foundations for reliable product-level footprinting by consolidating and structuring the data already available.',
      steps: [
        { title: 'Kick-off and alignment', text: 'Bring together technology, data, production and sustainability stakeholders to align on goals, systems and product data.' },
        { title: 'Data parsing and preparation', text: 'Review, clean, normalize and map product, material, supplier and purchasing data.' },
        { title: 'Connect your systems', text: 'Set up a suitable data flow from existing files, databases, PLM or ERP systems.' },
        { title: 'First footprint estimates', text: 'Get an initial view of product footprints and track which products have been retrieved, completed and measured.' }
      ]
    },
    {
      number: '02',
      title: 'Measure',
      timing: 'Weeks 5–10+',
      description: 'Use initial results to find the biggest impact areas, fill data gaps and progressively improve footprint accuracy.',
      steps: [
        { title: 'Fill data gaps', text: 'Use available data and estimation methods to create an initial picture even when primary data is incomplete.' },
        { title: 'Identify hotspots', text: 'Prioritize products, suppliers and materials that contribute most to the footprint.' },
        { title: 'Gather supplier data', text: 'Collect additional information from suppliers to improve the underlying product data.' },
        { title: 'Increase accuracy', text: 'Refresh calculations as new information becomes available and uncertainty is reduced.' }
      ]
    },
    {
      number: '03',
      title: 'Reduce',
      timing: 'From around Week 10',
      description: 'Translate product-level insights into practical reduction strategies and informed design decisions.',
      steps: [
        { title: 'Build reduction strategies', text: 'Identify opportunities and plan actions aligned with your environmental targets.' },
        { title: 'Run what-if scenarios', text: 'Compare catalog-level scenarios to understand the potential impact of different choices.' },
        { title: 'Improve product design', text: 'Explore changes to materials, suppliers and components and assess their potential carbon impact.' },
        { title: 'Support reporting', text: 'Use structured product data to support reporting workflows and relevant frameworks.' }
      ]
    }
  ];

  const faqs = [
    { q: 'What data is needed to get started?', a: 'Useful inputs can include product taxonomy, product weight, material composition, supplier information and purchasing data. The exact starting point depends on the data available in your systems.' },
    { q: 'How can we share our data?', a: 'Data can start with static files such as spreadsheets. Where appropriate, the setup can progress to connections with databases, data warehouses, PLM or ERP systems.' },
    { q: 'What if our data is incomplete?', a: 'You can begin with the information available. The initial view helps reveal gaps and prioritize where additional data collection is likely to be most valuable.' },
    { q: 'How long does onboarding take?', a: 'The reference journey describes first footprint estimates after roughly 2–5 weeks, with measurement and data improvement continuing afterward. Actual timing depends on data readiness and system access.' }
  ];
  let openFaq = -1;
</script>

<svelte:head>
  <title>Customer Journey | carimam</title>
  <meta name="description" content="A practical journey from product data collection to footprint measurement and carbon reduction." />
</svelte:head>

<main class="journey-page">
  <section class="hero">
    <div class="eyebrow"><span></span> CUSTOMER JOURNEY</div>
    <h1>Your journey from<br /><em>data to action.</em></h1>
    <p class="hero-copy">Turn scattered product data into a clearer view of environmental impact, then use that insight to focus your reduction efforts.</p>
    <a class="primary-button" href="/demo">Discuss your journey <span>→</span></a>
    <div class="journey-line" aria-label="Collect, Measure, Reduce">
      {#each phases as phase, i}
        <div class="journey-stop">
          <span class="stop-number">{phase.number}</span>
          <span class="stop-title">{phase.title}</span>
          {#if i < phases.length - 1}<span class="connector"></span>{/if}
        </div>
      {/each}
    </div>
  </section>

  <section class="intro section-wrap">
    <p class="eyebrow">A CLEAR, COLLABORATIVE PROCESS</p>
    <h2>Three phases.<br /><em>One continuous journey.</em></h2>
    <p>Your customer journey brings data, measurement and action together. Start with the information available, identify the most important hotspots, and use the insights to guide practical reduction efforts.</p>
  </section>

  {#each phases as phase, i}
    <section class:reverse={i === 1} class="phase-section section-wrap">
      <div class="phase-heading">
        <div class="phase-meta"><span>{phase.number}</span><span>{phase.timing}</span></div>
        <h2>{phase.title}</h2>
        <p>{phase.description}</p>
      </div>
      <div class="step-list">
        {#each phase.steps as step, j}
          <article class="step-card">
            <span class="step-index">{String(j + 1).padStart(2, '0')}</span>
            <div><h3>{step.title}</h3><p>{step.text}</p></div>
            <span class="step-arrow">↗</span>
          </article>
        {/each}
      </div>
    </section>
  {/each}

  <section class="support-band">
    <div class="support-inner">
      <p class="eyebrow">EXPERT SUPPORT</p>
      <h2>More than a platform.<br /><em>A team alongside yours.</em></h2>
      <p>From data preparation to decarbonization planning, a successful journey depends on people, processes and reliable information working together.</p>
      <a class="light-button" href="/demo">Talk to our team <span>→</span></a>
    </div>
  </section>

  <section class="faq-section section-wrap">
    <p class="eyebrow">FREQUENTLY ASKED QUESTIONS</p>
    <h2>Start with the essentials.</h2>
    <div class="faq-list">
      {#each faqs as faq, i}
        <article class:expanded={openFaq === i} class="faq-item">
          <button aria-expanded={openFaq === i} onclick={() => openFaq = openFaq === i ? -1 : i}>
            <span>{faq.q}</span><span class="faq-toggle">{openFaq === i ? '−' : '+'}</span>
          </button>
          {#if openFaq === i}<p>{faq.a}</p>{/if}
        </article>
      {/each}
    </div>
  </section>
</main>

<Footer />

<style>
  :global(body) { margin: 0; }
  .journey-page { color: #17191d; background: #fff; }
  .hero { padding: 104px 7vw 72px; background: #f5f7fa; overflow: hidden; }
  .eyebrow { color: #5268e8; font-size: 11px; font-weight: 750; letter-spacing: .14em; margin: 0 0 22px; }
  .eyebrow span { display: inline-block; width: 7px; height: 7px; border-radius: 50%; background: #5268e8; margin-right: 8px; }
  h1, h2, h3, p { margin-top: 0; }
  h1 { max-width: 900px; font-size: clamp(48px, 7.6vw, 92px); line-height: .98; letter-spacing: -.065em; font-weight: 600; margin-bottom: 26px; }
  h1 em, h2 em { color: #6576ed; font-style: normal; }
  .hero-copy { max-width: 570px; font-size: 17px; line-height: 1.7; color: #626875; margin-bottom: 28px; }
  .primary-button, .light-button { display: inline-flex; align-items: center; gap: 32px; text-decoration: none; padding: 15px 19px; border-radius: 8px; background: #596cf0; color: #fff; font-weight: 600; font-size: 14px; }
  .journey-line { display: flex; align-items: center; max-width: 800px; margin-top: 78px; }
  .journey-stop { display: flex; align-items: center; position: relative; flex: 1; gap: 12px; }
  .stop-number { display: grid; place-items: center; width: 42px; height: 42px; border-radius: 50%; border: 1px solid #cdd2df; color: #5868dc; font-size: 12px; background: white; }
  .stop-title { font-size: 14px; font-weight: 650; }
  .connector { height: 1px; background: #cbd0dc; flex: 1; margin: 0 18px 0 8px; }
  .section-wrap { max-width: 1120px; margin: auto; padding: 100px 28px; }
  .intro { max-width: 760px; text-align: center; }
  h2 { font-size: clamp(34px, 4.4vw, 56px); line-height: 1.05; letter-spacing: -.05em; font-weight: 600; margin-bottom: 22px; }
  .intro > p:last-child { max-width: 640px; margin: 0 auto; color: #68707d; line-height: 1.8; font-size: 16px; }
  .phase-section { display: grid; grid-template-columns: .8fr 1.2fr; gap: 9%; border-top: 1px solid #e7e9ef; }
  .phase-section.reverse .phase-heading { order: 2; }
  .phase-section.reverse .step-list { order: 1; }
  .phase-meta { display: flex; gap: 15px; align-items: center; color: #6c7481; font-size: 12px; margin-bottom: 26px; }
  .phase-meta span:first-child { display: grid; place-items: center; width: 36px; height: 36px; border-radius: 50%; background: #edf0ff; color: #5268e8; font-weight: 700; }
  .phase-heading h2 { font-size: 56px; }
  .phase-heading > p { color: #68707d; font-size: 16px; line-height: 1.8; }
  .step-list { display: grid; gap: 12px; }
  .step-card { display: grid; grid-template-columns: 34px 1fr 20px; gap: 14px; align-items: start; padding: 23px 20px; border: 1px solid #e7e9ef; border-radius: 12px; transition: border-color .2s, transform .2s; }
  .step-card:hover { border-color: #9ba7ff; transform: translateY(-2px); }
  .step-index { color: #6979eb; font-size: 12px; font-weight: 700; padding-top: 3px; }
  .step-card h3 { font-size: 16px; margin-bottom: 7px; letter-spacing: -.02em; }
  .step-card p { font-size: 13px; line-height: 1.65; color: #747b87; margin: 0; }
  .step-arrow { color: #8792ed; }
  .support-band { background: #171a22; color: #fff; padding: 90px 7vw; }
  .support-inner { max-width: 1120px; margin: auto; }
  .support-band h2 { font-size: clamp(38px, 5vw, 62px); }
  .support-band .eyebrow { color: #a9b2ff; }
  .support-band p:not(.eyebrow) { max-width: 590px; color: #b8bdc8; line-height: 1.8; font-size: 16px; margin-bottom: 26px; }
  .light-button { background: #fff; color: #17191d; }
  .faq-section { max-width: 900px; }
  .faq-section h2 { margin-bottom: 36px; }
  .faq-list { border-top: 1px solid #e5e7ed; }
  .faq-item { border-bottom: 1px solid #e5e7ed; }
  .faq-item button { display: flex; justify-content: space-between; align-items: center; width: 100%; border: 0; background: transparent; text-align: left; padding: 22px 0; color: #1b1d22; font: inherit; font-weight: 600; cursor: pointer; }
  .faq-toggle { color: #596cf0; font-size: 23px; font-weight: 400; }
  .faq-item p { color: #69717d; line-height: 1.75; font-size: 14px; max-width: 760px; padding: 0 30px 20px 0; margin: 0; }
  @media (max-width: 760px) { .hero { padding: 72px 24px 52px; } .journey-line { margin-top: 54px; align-items: flex-start; } .journey-stop { flex-direction: column; align-items: flex-start; gap: 8px; } .connector { position: absolute; left: 35px; top: 20px; width: calc(100% - 28px); margin: 0; } .stop-title { font-size: 12px; } .section-wrap { padding: 68px 24px; } .phase-section { grid-template-columns: 1fr; gap: 28px; } .phase-section.reverse .phase-heading, .phase-section.reverse .step-list { order: initial; } .phase-heading h2 { font-size: 44px; } .support-band { padding: 68px 24px; } }
</style>
