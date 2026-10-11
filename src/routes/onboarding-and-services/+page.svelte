<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const journey = [
    {
      number: '01',
      title: 'Collect',
      timing: '1–2 weeks',
      description: 'Consolidate, clean and parse primary data, then build a customized connector to automate data ingestion.'
    },
    {
      number: '02',
      title: 'Measure',
      timing: '4–8 weeks',
      description: 'Use the platform to understand product-level LCA data and improve the accuracy of product footprints.'
    },
    {
      number: '03',
      title: 'Reduce',
      timing: 'Ongoing',
      description: 'Identify the strongest opportunities to reduce impact and develop a decarbonization strategy to reach your targets.'
    }
  ];

  const pillars = [
    {
      number: '01',
      title: 'Dedicated onboarding',
      description: 'Our data scientists and engineers work closely with your technology, data, production and sustainability teams to consolidate and collect available primary data.',
      points: [
        'Clean and parse your data',
        'Work directly with technology, data and production teams',
        'Build custom connectors to your systems'
      ]
    },
    {
      number: '02',
      title: 'Customer success',
      description: 'Our in-house science team provides ongoing expert advice based on your data, helping improve footprint accuracy and develop effective decarbonization strategies.',
      points: [
        'Build custom emission factors',
        'Set half-yearly and yearly objectives',
        'Shape a customer-inspired product roadmap',
        'Get ongoing customer support'
      ]
    },
    {
      number: '03',
      title: 'Technical and product support',
      description: 'Our technical and product experts provide timely, effective support for your questions and feedback.',
      points: [
        'Direct communication through Slack or email',
        'Support in English, German, French and Chinese',
        'Easy online access to product feedback'
      ]
    }
  ];

  const services = [
    {
      title: 'Reporting',
      description: 'Get data, templates and best practices to support sustainability reports, including ESG, SBTi, CDP, TCFD and SASB.'
    },
    {
      title: 'Compliance advisory',
      description: 'Get advice on sustainability communications to help prevent greenwashing and navigate existing and upcoming regulations.'
    },
    {
      title: 'Customized connectors',
      description: 'Turn data from different systems into a clean, consolidated and normalized format that the platform can use.'
    },
    {
      title: 'Integration support',
      description: 'Connect systems to enable automatic, continuous data collection across products, the organization and the supply chain.'
    },
    {
      title: 'Decarbonization',
      description: 'Develop company- and product-level strategies and scenarios across materials, manufacturing processes and transportation.'
    },
    {
      title: 'Data quality checks',
      description: 'Review data regularly and flag inconsistencies that could affect the quality of footprint results.'
    },
    {
      title: 'Premium support',
      description: 'Use biweekly or monthly meetings to align on priorities, review progress and agree on next steps.'
    },
    {
      title: 'Carbon accounting',
      description: 'Support company-level Scope 1, 2 and 3 carbon accounting following the GHG Protocol.'
    }
  ];

  const faqs = [
    {
      question: 'How does Carimam communicate with customers?',
      answer: 'We work through a main point of contact and identify key stakeholders across teams. A shared communication channel can be used for meeting notes, action items and questions.'
    },
    {
      question: 'How do you help prevent greenwashing?',
      answer: 'Compliance advisory supports sustainability communications and helps teams consider applicable existing and upcoming regulations and policies.'
    },
    {
      question: 'What are the main stages of the customer journey?',
      answer: 'The journey is organized around Collect, Measure and Reduce: connecting systems and preparing data, measuring product footprints, and identifying ways to reduce environmental impact.'
    }
  ];
</script>

<svelte:head>
  <title>Onboarding & Services | Carimam</title>
  <meta name="description" content="Discover Carimam's onboarding, customer success, technical support and sustainability services." />
</svelte:head>

<main class="onboarding-page">
  <section class="hero section-wrap">
    <div class="eyebrow"><span class="eyebrow-dot"></span> ONBOARDING & SERVICES</div>
    <h1>Expert support at every step of your <span>decarbonization journey.</span></h1>
    <p class="hero-copy">Software does the heavy lifting. Our team of LCA experts, engineers and data specialists helps you turn product data into decisions and measurable progress.</p>
    <a class="primary-button" href="/demo">Get a demo <span aria-hidden="true">↗</span></a>
    <div class="hero-note">
      <div class="note-mark">✳</div>
      <p><strong>A team alongside your team.</strong><br />From connecting your data to setting reduction priorities, get practical support throughout the process.</p>
    </div>
  </section>

  <section class="journey-section">
    <div class="section-wrap">
      <div class="section-heading">
        <p class="eyebrow">THE CUSTOMER JOURNEY</p>
        <h2>From data chaos to <span>actionable progress.</span></h2>
        <p>Our work is organized into three stages, each building on the last.</p>
      </div>
      <div class="journey-grid">
        {#each journey as phase}
          <article class="journey-card">
            <div class="card-top"><span>{phase.number}</span><span class="timing">{phase.timing}</span></div>
            <h3>{phase.title}</h3>
            <p>{phase.description}</p>
            <div class="card-line"></div>
          </article>
        {/each}
      </div>
      <div class="journey-caption"><span>COLLECT</span><div></div><span>MEASURE</span><div></div><span>REDUCE</span></div>
    </div>
  </section>

  <section class="pillars-section section-wrap">
    <div class="section-heading">
      <p class="eyebrow">THREE PILLARS TO SUCCESS</p>
      <h2>People, expertise and support <span>built around your needs.</span></h2>
      <p>You have a dedicated team of LCA experts, engineers and data scientists with you at every step.</p>
    </div>
    <div class="pillars-grid">
      {#each pillars as pillar}
        <article class="pillar-card">
          <span class="pillar-number">{pillar.number}</span>
          <h3>{pillar.title}</h3>
          <p>{pillar.description}</p>
          <ul>
            {#each pillar.points as point}
              <li><span class="check">✓</span>{point}</li>
            {/each}
          </ul>
        </article>
      {/each}
    </div>
  </section>

  <section class="services-section">
    <div class="section-wrap">
      <div class="section-heading">
        <p class="eyebrow">PROFESSIONAL SERVICES</p>
        <h2>Specialist help when <span>you need it.</span></h2>
        <p>Extend your team's capacity with focused support for data, reporting, compliance and decarbonization.</p>
      </div>
      <div class="services-grid">
        {#each services as service, i}
          <article class="service-card">
            <span class="service-index">{String(i + 1).padStart(2, '0')}</span>
            <h3>{service.title}</h3>
            <p>{service.description}</p>
          </article>
        {/each}
      </div>
    </div>
  </section>

  <section class="faq-section section-wrap">
    <div class="faq-intro">
      <p class="eyebrow">FAQ</p>
      <h2>Questions, <span>answered.</span></h2>
      <p>Want to know more about working with Carimam? Start here or contact our team.</p>
      <a class="text-link" href="/demo">Talk to our team <span aria-hidden="true">→</span></a>
    </div>
    <div class="faq-list">
      {#each faqs as faq}
        <details>
          <summary>{faq.question}<span class="plus">+</span></summary>
          <p>{faq.answer}</p>
        </details>
      {/each}
    </div>
  </section>

  <section class="closing-cta">
    <div class="section-wrap closing-inner">
      <p class="eyebrow">LET'S GET STARTED</p>
      <h2>Together, turn your data into <span>meaningful climate action.</span></h2>
      <a class="primary-button light-button" href="/demo">Book your personalized demo <span aria-hidden="true">↗</span></a>
    </div>
  </section>
</main>

<Footer />

<style>
  :global(body) { margin: 0; }
  .onboarding-page { color: #17191d; background: #fff; font-family: inherit; overflow: hidden; }
  .section-wrap { width: min(1160px, calc(100% - 48px)); margin: 0 auto; }
  .hero { padding-top: 100px; padding-bottom: 90px; max-width: 1160px; }
  .eyebrow { display: flex; align-items: center; gap: 9px; margin: 0 0 22px; color: #4b6bfa; font-size: 11px; font-weight: 750; letter-spacing: .14em; text-transform: uppercase; }
  .eyebrow-dot { width: 7px; height: 7px; border-radius: 50%; background: #4b6bfa; }
  h1, h2, h3, p { margin-top: 0; }
  h1 { max-width: 880px; margin-bottom: 24px; font-size: clamp(42px, 6.2vw, 76px); line-height: 1.04; letter-spacing: -.055em; font-weight: 650; }
  h1 span, h2 span { color: #4b6bfa; }
  .hero-copy { max-width: 650px; margin-bottom: 30px; color: #666d78; font-size: 18px; line-height: 1.7; }
  .primary-button { display: inline-flex; align-items: center; gap: 30px; padding: 15px 20px; border-radius: 8px; color: white; background: #4b6bfa; text-decoration: none; font-weight: 650; font-size: 14px; transition: transform .2s, background .2s; }
  .primary-button:hover { transform: translateY(-2px); background: #3554e9; }
  .hero-note { display: flex; align-items: center; gap: 17px; max-width: 580px; margin-top: 68px; padding-top: 24px; border-top: 1px solid #e8eaf0; }
  .note-mark { display: grid; place-items: center; flex: 0 0 44px; height: 44px; border-radius: 12px; color: #4b6bfa; background: #eff2ff; font-size: 22px; }
  .hero-note p { margin: 0; color: #727783; font-size: 13px; line-height: 1.7; }
  .hero-note strong { color: #242832; }
  .journey-section, .services-section { padding: 94px 0; background: #f7f8fb; }
  .section-heading { max-width: 740px; margin-bottom: 42px; }
  .section-heading .eyebrow { margin-bottom: 17px; }
  h2 { margin-bottom: 17px; font-size: clamp(32px, 4.3vw, 52px); line-height: 1.1; letter-spacing: -.045em; font-weight: 640; }
  .section-heading > p:last-child, .faq-intro > p:not(.eyebrow) { max-width: 620px; color: #737985; font-size: 16px; line-height: 1.7; }
  .journey-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; }
  .journey-card { display: flex; flex-direction: column; min-height: 255px; padding: 25px; border: 1px solid #e7e9ef; border-radius: 14px; background: #fff; }
  .card-top { display: flex; justify-content: space-between; align-items: center; color: #4b6bfa; font-size: 12px; font-weight: 750; }
  .timing { padding: 7px 10px; border-radius: 20px; color: #5f6572; background: #f1f2f6; font-size: 11px; font-weight: 600; }
  .journey-card h3 { margin: 35px 0 12px; font-size: 27px; letter-spacing: -.03em; }
  .journey-card p, .pillar-card > p, .service-card p { color: #737985; font-size: 14px; line-height: 1.7; }
  .card-line { height: 3px; width: 100%; margin-top: auto; border-radius: 4px; background: linear-gradient(90deg, #4b6bfa 0%, #dce2ff 100%); }
  .journey-caption { display: flex; align-items: center; gap: 12px; margin-top: 26px; color: #737985; font-size: 10px; font-weight: 750; letter-spacing: .1em; }
  .journey-caption div { height: 1px; flex: 1; background: #d9dce5; }
  .pillars-section { padding-top: 100px; padding-bottom: 100px; }
  .pillars-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 18px; }
  .pillar-card { padding: 27px; border: 1px solid #e7e9ef; border-radius: 14px; }
  .pillar-number, .service-index { color: #4b6bfa; font-size: 11px; font-weight: 750; letter-spacing: .1em; }
  .pillar-card h3 { margin: 25px 0 12px; font-size: 23px; letter-spacing: -.03em; }
  .pillar-card ul { display: grid; gap: 12px; margin: 23px 0 0; padding: 0; list-style: none; }
  .pillar-card li { display: flex; gap: 9px; color: #414651; font-size: 12px; line-height: 1.5; }
  .check { color: #4b6bfa; font-weight: 800; }
  .services-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; }
  .service-card { min-height: 190px; padding: 22px; border: 1px solid #e5e7ee; border-radius: 12px; background: #fff; }
  .service-card h3 { margin: 23px 0 10px; font-size: 17px; letter-spacing: -.02em; }
  .service-card p { margin-bottom: 0; font-size: 12px; }
  .faq-section { display: grid; grid-template-columns: .8fr 1.2fr; gap: 80px; padding-top: 100px; padding-bottom: 105px; }
  .faq-intro h2 { font-size: clamp(32px, 4vw, 46px); }
  .text-link { display: inline-flex; gap: 16px; color: #4b6bfa; text-decoration: none; font-size: 14px; font-weight: 650; }
  .faq-list details { border-bottom: 1px solid #e7e9ef; }
  .faq-list details:first-child { border-top: 1px solid #e7e9ef; }
  .faq-list summary { display: flex; align-items: center; justify-content: space-between; gap: 20px; padding: 22px 0; cursor: pointer; list-style: none; font-size: 15px; font-weight: 600; }
  .faq-list summary::-webkit-details-marker { display: none; }
  .plus { color: #4b6bfa; font-size: 23px; font-weight: 400; }
  .faq-list details[open] .plus { transform: rotate(45deg); }
  .faq-list details p { max-width: 650px; margin: -4px 0 22px; color: #737985; font-size: 14px; line-height: 1.7; }
  .closing-cta { padding: 78px 0 85px; color: #fff; background: #17191f; }
  .closing-inner { text-align: center; }
  .closing-inner .eyebrow { justify-content: center; color: #a9b7ff; }
  .closing-inner h2 { max-width: 760px; margin: 0 auto 30px; }
  .closing-inner h2 span { color: #a9b7ff; }
  .light-button { color: #17191f; background: #fff; }
  .light-button:hover { color: #17191f; background: #e9edff; }
  @media (max-width: 900px) { .services-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } .faq-section { gap: 40px; } }
  @media (max-width: 680px) { .section-wrap { width: min(100% - 36px, 1160px); } .hero { padding-top: 65px; padding-bottom: 65px; } .hero-copy { font-size: 16px; } .journey-section, .services-section { padding: 65px 0; } .journey-grid, .pillars-grid, .faq-section { grid-template-columns: 1fr; } .journey-card { min-height: 220px; } .pillars-section { padding-top: 65px; padding-bottom: 65px; } .services-grid { grid-template-columns: 1fr; } .faq-section { gap: 30px; padding-top: 65px; padding-bottom: 65px; } .closing-cta { padding: 60px 0; } .journey-caption { gap: 7px; font-size: 8px; } }
</style>
