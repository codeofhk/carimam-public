<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const plans = [
    {
      name: 'Essential',
      eyebrow: 'Product-level impact',
      description: 'Measure and act at product-level granularity.',
      features: [
        'SKU-level product LCA for CO₂e',
        'Automated data imports and synchronization',
        'Data-gap filling using product heuristics and machine learning',
        'Uncertainty KPI to prioritize data collection',
        'Product, material and supplier analysis',
        'Yearly company footprint comparisons',
        'Product-level what-if scenarios',
        'French Climate & Resilience law eco-label support'
      ],
      cta: 'Get pricing'
    },
    {
      name: 'Professional',
      eyebrow: 'Company-level accounting',
      description: 'Create company-level reports across all scopes.',
      features: [
        'Full GHG Protocol inventory for Scopes 1, 2 and 3',
        'Custom dimensions for reporting and analytics',
        'Monthly progress tracking and carbon forecasts',
        'Purchase-order-driven footprint updates',
        'Carbon reduction initiative simulations',
        'Industry-standard reporting support, including CDP and SASB',
        'Personalized corporate decarbonization strategy'
      ],
      cta: 'Get pricing'
    },
    {
      name: 'Advanced',
      eyebrow: 'Strategy and reporting',
      description: 'Act on targets and track progress across your business.',
      features: [
        'SKU-level environmental score across 16 PEFCR indicators',
        'Customized ESG reports, including material baskets',
        'CSRD environmental reporting support',
        'SBTi and FLAG target-setting support',
        'Single Sign-On (SSO)',
        'Direct access to regulations and compliance experts',
        'Advanced reporting and decarbonization planning'
      ],
      cta: 'Get pricing'
    }
  ];

  const included = [
    { title: 'Interactive platform', detail: 'Access to the real-time interactive platform.' },
    { title: 'Standards-aligned methodology', detail: 'Designed around ISO 14040, PEFCR and GHG Protocol requirements.' },
    { title: 'Personalized onboarding', detail: 'Tailored onboarding to fit your data and decarbonization goals.' },
    { title: 'Data cleaning and mapping', detail: 'Consolidate, normalize and map product and supplier data.' }
  ];
</script>

<svelte:head>
  <title>Pricing | carimam</title>
  <meta name="description" content="Explore tailored carimam plans for product LCA, carbon accounting and sustainability reporting." />
</svelte:head>

<main class="pricing-page">
  <section class="hero">
    <div class="hero-inner">
      <span class="eyebrow">Flexible plans for fashion and textile</span>
      <h1>Plans to measure, reduce and report your environmental footprint</h1>
      <p class="hero-copy">Choose the capabilities that fit your decarbonization journey. Start with product-level impact, then expand into company-wide accounting, reporting and target tracking as your strategy matures.</p>
      <a class="primary-button" href="/demo">Talk to our team <span aria-hidden="true">↗</span></a>
      <p class="hero-note">Tailored pricing based on your business, data and reporting needs.</p>
    </div>
    <div class="hero-decoration" aria-hidden="true">
      <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
      <div class="orbit-core"><span>CO₂</span><small>Impact data</small></div>
      <div class="floating-chip chip-one">Product LCA</div><div class="floating-chip chip-two">Scopes 1–3</div><div class="floating-chip chip-three">Reporting</div>
    </div>
  </section>

  <section class="plans section-wrap" aria-labelledby="plans-title">
    <div class="section-heading">
      <span class="eyebrow">Choose your plan</span>
      <h2 id="plans-title">Start with what you need. Scale when you're ready.</h2>
      <p>Pricing is customized to your product range, company structure and goals. Speak with our team to get a proposal.</p>
    </div>
    <div class="plan-grid">
      {#each plans as plan, i}
        <article class:featured={i === 1} class="plan-card">
          {#if i === 1}<span class="popular-tag">Company-wide view</span>{/if}
          <span class="plan-eyebrow">{plan.eyebrow}</span>
          <h3>{plan.name}</h3>
          <p class="plan-description">{plan.description}</p>
          <a class="plan-button" href="/demo?plan={encodeURIComponent(plan.name)}">{plan.cta} <span aria-hidden="true">→</span></a>
          <div class="plan-divider"></div>
          <p class="features-label">Plan highlights</p>
          <ul>
            {#each plan.features as feature}
              <li><span class="check" aria-hidden="true">✓</span><span>{feature}</span></li>
            {/each}
          </ul>
        </article>
      {/each}
    </div>
    <p class="pricing-footnote">Plan descriptions summarize key capabilities. Final scope and pricing are confirmed during consultation.</p>
  </section>

  <section class="included-section">
    <div class="section-wrap included-layout">
      <div class="included-intro">
        <span class="eyebrow">Included across plans</span>
        <h2>A strong foundation for reliable footprint data.</h2>
        <p>Every plan is supported by a consistent data foundation and a platform designed for fashion and textile workflows.</p>
        <a class="text-link" href="/demo">Discuss your requirements <span aria-hidden="true">→</span></a>
      </div>
      <div class="included-grid">
        {#each included as item, i}
          <article class="included-card">
            <span class="included-number">0{i + 1}</span>
            <h3>{item.title}</h3>
            <p>{item.detail}</p>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <section class="compare-section section-wrap">
    <div class="section-heading">
      <span class="eyebrow">Find the right fit</span>
      <h2>One platform. Capabilities that grow with you.</h2>
      <p>Use this overview to identify a starting point; the final plan can be tailored to your organization.</p>
    </div>
    <div class="comparison-table-wrap">
      <table>
        <thead><tr><th>Capability</th><th>Essential</th><th>Professional</th><th>Advanced</th></tr></thead>
        <tbody>
          <tr><td>Product-level CO₂e LCA</td><td>Included</td><td>Included</td><td>Included</td></tr>
          <tr><td>Data imports, cleaning and mapping</td><td>Included</td><td>Included</td><td>Included</td></tr>
          <tr><td>Company GHG inventory (Scopes 1, 2 and 3)</td><td>—</td><td>Included</td><td>Included</td></tr>
          <tr><td>Carbon forecasts and initiative scenarios</td><td>Product-level</td><td>Included</td><td>Advanced</td></tr>
          <tr><td>CSRD and ESG reporting support</td><td>—</td><td>Selected reports</td><td>Included</td></tr>
          <tr><td>PEFCR environmental indicators</td><td>Optional scope</td><td>Optional scope</td><td>Included</td></tr>
          <tr><td>Target-setting and compliance support</td><td>—</td><td>Strategy support</td><td>Included</td></tr>
        </tbody>
      </table>
    </div>
    <p class="pricing-footnote">This comparison is indicative and does not replace a tailored proposal.</p>
  </section>

  <section class="closing-cta">
    <div class="closing-inner">
      <span class="eyebrow">Let's find your fit</span>
      <h2>Build a decarbonization plan around your business.</h2>
      <p>Tell us about your products, data systems and reporting goals. We'll help identify the right starting point.</p>
      <a class="primary-button light-button" href="/demo">Get a personalized proposal <span aria-hidden="true">↗</span></a>
    </div>
  </section>
</main>

<Footer />

<style>
  :global(body){margin:0}
  .pricing-page{color:#16191d;background:#fff;font-family:inherit;overflow:hidden}
  .hero{position:relative;display:grid;grid-template-columns:minmax(0,1.1fr) minmax(300px,.9fr);align-items:center;gap:36px;min-height:520px;padding:90px max(6vw,24px);background:#f5f7fb;isolation:isolate}
  .hero-inner{max-width:720px;z-index:1}.eyebrow{display:inline-block;color:#4357d8;font-size:12px;font-weight:750;letter-spacing:.13em;text-transform:uppercase}
  h1,h2,h3,p{margin-top:0}h1{max-width:780px;margin:18px 0 20px;font-size:clamp(38px,4.5vw,64px);line-height:1.05;letter-spacing:-.045em;font-weight:650} .hero-copy{max-width:650px;color:#626b78;font-size:17px;line-height:1.7}
  .primary-button,.plan-button{display:inline-flex;align-items:center;justify-content:center;gap:24px;border-radius:9px;background:#202a3b;color:white;text-decoration:none;padding:15px 20px;font-size:14px;font-weight:650;transition:transform .2s,background .2s}.primary-button:hover,.plan-button:hover{transform:translateY(-2px);background:#3546c8}.hero-note{margin:14px 0 0;font-size:12px;color:#737b86}
  .hero-decoration{height:350px;position:relative;display:grid;place-items:center}.orbit{position:absolute;border:1px solid #d7def8;border-radius:50%;transform:rotate(-25deg)}.orbit-one{width:320px;height:250px}.orbit-two{width:260px;height:350px;transform:rotate(48deg)}.orbit-core{width:150px;height:150px;border-radius:36px;background:#27365c;color:white;display:flex;flex-direction:column;align-items:center;justify-content:center;box-shadow:0 24px 70px #27365c2c;transform:rotate(-5deg)}.orbit-core span{font-size:34px;font-weight:700}.orbit-core small{margin-top:7px;color:#c9d4ff}.floating-chip{position:absolute;background:#fff;border:1px solid #e7eaf2;border-radius:10px;padding:12px 15px;box-shadow:0 12px 30px #26324c10;font-size:12px;font-weight:650}.chip-one{top:28px;left:9%}.chip-two{right:0;top:48%}.chip-three{bottom:20px;left:14%}
  .section-wrap{width:min(1200px,88%);margin:0 auto}.plans{padding:90px 0 70px}.section-heading{text-align:center;max-width:760px;margin:0 auto 42px}.section-heading h2,.included-intro h2,.closing-inner h2{font-size:clamp(30px,3.2vw,44px);line-height:1.13;letter-spacing:-.035em;font-weight:650;margin:13px 0}.section-heading p,.included-intro>p,.closing-inner>p{color:#68717d;line-height:1.7}
  .plan-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:18px;align-items:stretch}.plan-card{position:relative;border:1px solid #e2e6ee;border-radius:16px;padding:29px 25px;background:#fff;box-shadow:0 12px 34px #1c294008}.plan-card.featured{border:1.5px solid #6675e8;box-shadow:0 16px 45px #4b5dd016}.popular-tag{position:absolute;top:-13px;right:20px;background:#e9ecff;color:#3546c8;border-radius:100px;padding:6px 10px;font-size:10px;font-weight:750}.plan-eyebrow{color:#667085;font-size:11px;font-weight:750;letter-spacing:.08em;text-transform:uppercase}.plan-card h3{font-size:28px;margin:12px 0}.plan-description{min-height:52px;color:#68717d;font-size:14px;line-height:1.55}.plan-button{width:calc(100% - 40px);padding:13px 20px;margin:13px 0 22px;background:#f0f2f7;color:#202a3b}.featured .plan-button{background:#394acb;color:white}.plan-divider{height:1px;background:#e9ecf2;margin-bottom:20px}.features-label{font-size:12px;font-weight:750;margin-bottom:16px}.plan-card ul{display:grid;gap:14px;padding:0;margin:0;list-style:none}.plan-card li{display:grid;grid-template-columns:18px 1fr;gap:9px;color:#515b68;font-size:13px;line-height:1.5}.check{color:#4054d4;font-weight:800}.pricing-footnote{text-align:center;color:#7a828e;font-size:11px;line-height:1.6;margin:22px auto 0;max-width:760px}
  .included-section{background:#f6f8fc;padding:78px 0}.included-layout{display:grid;grid-template-columns:.8fr 1.2fr;gap:70px;align-items:center}.included-intro h2{margin-top:14px}.text-link{display:inline-flex;gap:10px;margin-top:12px;color:#3448c6;font-size:14px;font-weight:700;text-decoration:none}.included-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.included-card{padding:22px;background:white;border:1px solid #e8ebf2;border-radius:13px}.included-number{color:#6474dc;font-size:11px;font-weight:800}.included-card h3{font-size:16px;margin:14px 0 8px}.included-card p{margin:0;color:#6b7481;font-size:13px;line-height:1.6}
  .compare-section{padding:85px 0}.comparison-table-wrap{overflow-x:auto;border:1px solid #e3e7ef;border-radius:14px}table{width:100%;border-collapse:collapse;min-width:700px;text-align:left;font-size:13px}th,td{padding:17px 20px;border-bottom:1px solid #e9ecf2}thead{background:#f6f8fc}th{font-size:12px;color:#303a4a}td{color:#5c6572}td:first-child{font-weight:650;color:#242a35;width:40%}tbody tr:last-child td{border-bottom:0}
  .closing-cta{background:#222d47;color:white;padding:78px 24px;text-align:center}.closing-inner{max-width:720px;margin:0 auto}.closing-inner .eyebrow{color:#b7c2ff}.closing-inner h2{margin-top:15px}.closing-inner>p{color:#c6ccda;max-width:610px;margin:0 auto 25px}.light-button{background:white;color:#202a3b}.light-button:hover{background:#e9ecff;color:#202a3b}
  @media(max-width:950px){.hero{grid-template-columns:1fr;padding-top:70px;padding-bottom:55px}.hero-decoration{height:280px}.plan-grid{grid-template-columns:1fr;max-width:620px;margin:auto}.plan-description{min-height:0}.included-layout{grid-template-columns:1fr;gap:30px}}
  @media(max-width:560px){.hero{padding:58px 22px 42px}.hero-decoration{height:230px}.orbit-one{width:260px;height:200px}.orbit-two{width:210px;height:280px}.orbit-core{width:120px;height:120px}.floating-chip{padding:9px 10px}.section-wrap{width:calc(100% - 36px)}.plans,.compare-section{padding:60px 0}.plan-card{padding:24px 20px}.included-section{padding:58px 0}.included-grid{grid-template-columns:1fr}.closing-cta{padding:60px 20px}}
</style>
