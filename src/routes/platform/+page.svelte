<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const platformSections = [
    { id: 'lca-engine', label: 'Product-level LCA' },
    { id: 'interactive-platform', label: 'Interactive platform' },
    { id: 'data-consolidation', label: 'Data consolidation' }
  ];

  const integrations = [
    { name: 'SAP', logo: '/images/logos/sap.png' },
    { name: 'Centric', logo: '/images/logos/centric.png' },
    { name: 'FlexPLM', logo: '/images/logos/ptc-flexplm.png' },
    { name: 'TrusTrace', logo: '/images/logos/trustrace.png' },
    { name: 'Snowflake', logo: '/images/logos/snowflake.png' },
    { name: 'BigQuery', logo: '/images/logos/bigquery.png' }
  ];
</script>

<svelte:head>
  <title>Platform overview | carimam</title>
  <meta
    name="description"
    content="Explore carimam's fashion-focused platform for product life cycle assessment, carbon management insights, and seamless product data consolidation."
  />
</svelte:head>

<main class="platform-page">
  <section class="platform-hero" aria-labelledby="platform-title">
    <div class="hero-copy">
      <p class="eyebrow"><span class="eyebrow-dot"></span> THE CARBON PLATFORM FOR FASHION</p>
      <h1 id="platform-title">Carbon management software built for <span>fashion.</span></h1>
      <p class="hero-description">
        Measure your products' environmental impact, find the biggest opportunities to reduce emissions,
        and turn better product data into better decisions.
      </p>
      <div class="hero-actions">
        <a class="button button-dark" href="/demo">Get a demo <span aria-hidden="true">↗</span></a>
        <a class="button button-light" href="#platform-features">Explore the platform <span aria-hidden="true">↓</span></a>
      </div>
    </div>

    <div class="hero-preview" aria-label="Preview of the carimam platform dashboard">
      <div class="preview-window-bar">
        <div class="window-dots" aria-hidden="true"><i></i><i></i><i></i></div>
        <div class="preview-address"><span class="tiny-lock" aria-hidden="true">⌑</span> app.carimam.com <span class="preview-status">Platform preview</span></div>
        <span class="preview-menu" aria-hidden="true">•••</span>
      </div>
      <div class="preview-body">
        <aside class="preview-sidebar">
          <div class="preview-brand"><img src="/images/logos/carimam.svg" alt="" /><span>carimam</span></div>
          <p class="sidebar-label">WORKSPACE</p>
          <div class="sidebar-link"><span class="sidebar-icon overview-icon" aria-hidden="true">◫</span> Overview</div>
          <div class="sidebar-link active"><span class="sidebar-icon" aria-hidden="true">▤</span> Products</div>
          <div class="sidebar-link"><span class="sidebar-icon" aria-hidden="true">◌</span> Materials</div>
          <div class="sidebar-link"><span class="sidebar-icon" aria-hidden="true">⌁</span> Insights</div>
          <div class="sidebar-link"><span class="sidebar-icon" aria-hidden="true">◎</span> Reduction plans</div>
          <div class="sidebar-sidebar-bottom"><span class="profile-avatar">C</span><span>Carbon team</span><span class="profile-dots">···</span></div>
        </aside>
        <div class="preview-main">
          <div class="preview-heading-row">
            <div>
              <p class="preview-breadcrumb">Workspace / Products</p>
              <h2>Product impact overview</h2>
            </div>
            <span class="preview-date">All collections⌄</span>
          </div>
          <div class="preview-metrics">
            <div class="metric-card">
              <span class="metric-label">Products assessed</span>
              <strong>All your SKUs</strong>
              <span class="metric-foot"><b class="metric-green">●</b> Product-level visibility</span>
            </div>
            <div class="metric-card">
              <span class="metric-label">Impact hotspots</span>
              <strong>By life-cycle stage</strong>
              <span class="metric-foot">Materials · Manufacturing · Use</span>
            </div>
            <div class="metric-card metric-card-blue">
              <span class="metric-label">Next step</span>
              <strong>Find opportunities</strong>
              <span class="metric-foot">Explore product scenarios ↗</span>
            </div>
          </div>
          <div class="preview-table-head"><strong>Product portfolio</strong><span>View all products ↗</span></div>
          <img
            class="preview-dashboard-image"
            src="/images/platform/impact-dashboard.svg"
            alt="Product portfolio dashboard showing collection-level data completeness and product footprints"
          />
        </div>
      </div>
      <div class="floating-note note-left"><span class="note-icon note-icon-blue" aria-hidden="true">↗</span><span><b>See the full picture</b><small>From materials to end of life</small></span></div>
      <div class="floating-note note-right"><span class="note-icon note-icon-green" aria-hidden="true">✓</span><span><b>Ready for action</b><small>Turn insights into next steps</small></span></div>
    </div>

    <nav class="feature-jump-links" aria-label="Platform features">
      <span class="jump-label">EXPLORE THE PLATFORM</span>
      {#each platformSections as item (item.id)}
        <a href={`#${item.id}`}>{item.label}<span aria-hidden="true">↗</span></a>
      {/each}
    </nav>
  </section>

  <section class="features-intro" id="platform-features">
    <p class="eyebrow">ONE CONNECTED WORKFLOW</p>
    <h2>Discover the carimam platform</h2>
    <p>From primary product data to actionable insights, bring every part of your carbon management workflow together.</p>
  </section>

  <section class="feature-section feature-lca" id="lca-engine" aria-labelledby="lca-title">
    <div class="feature-copy">
      <p class="eyebrow"><span class="section-index">01</span> PRODUCT-LEVEL LCA ENGINE</p>
      <h2 id="lca-title">Run life cycle assessments for all your products—in weeks, not months.</h2>
      <p>
        Understand each stage of a product's life cycle, from material extraction through manufacturing,
        distribution, use, and end of life. Use primary data where available and clear assumptions where
        gaps remain, so teams can focus on the opportunities that matter most.
      </p>
      <a class="text-link" href="/demo">Explore product LCA <span aria-hidden="true">↗</span></a>
      <div class="feature-points">
        <div><span aria-hidden="true">✓</span> Product-level environmental impact</div>
        <div><span aria-hidden="true">✓</span> Visibility across the full life cycle</div>
        <div><span aria-hidden="true">✓</span> More informed material decisions</div>
      </div>
    </div>
    <div class="feature-visual lca-visual">
      <div class="visual-label"><span class="visual-label-dot"></span> LIFE CYCLE IMPACT</div>
      <img src="/images/platform/product-lca-engine.svg" alt="Life cycle impact breakdown across materials, manufacturing, distribution, use and end of life" loading="lazy" />
      <div class="visual-caption"><span>Product impact, stage by stage</span><span class="caption-mark">↗</span></div>
    </div>
  </section>

  <section class="feature-section feature-reverse" id="interactive-platform" aria-labelledby="interactive-title">
    <div class="feature-copy">
      <p class="eyebrow"><span class="section-index">02</span> INTERACTIVE CARBON MANAGEMENT PLATFORM</p>
      <h2 id="interactive-title">Get a clearer view of your environmental impact.</h2>
      <p>
        Bring dashboards, product analytics, and scenario analysis into one place. Track progress against
        your goals, compare product choices, and understand the factors that influence your footprint—with
        a connected view of Scope 1, 2, and 3 emissions.
      </p>
      <a class="text-link" href="/demo">Explore carbon management <span aria-hidden="true">↗</span></a>
      <div class="feature-points">
        <div><span aria-hidden="true">✓</span> Explore product and portfolio patterns</div>
        <div><span aria-hidden="true">✓</span> Model changes before committing</div>
        <div><span aria-hidden="true">✓</span> Keep teams aligned on priorities</div>
      </div>
    </div>
    <div class="feature-visual interactive-visual">
      <div class="visual-topline"><span class="visual-label"><span class="visual-label-dot"></span> PRODUCT ANALYTICS</span><span class="visual-period">Illustrative view</span></div>
      <img src="/images/platform/product-details.svg" alt="Product detail view with nested material inputs and impact data" loading="lazy" />
      <div class="visual-footer-pills"><span>Materials</span><span>Product data</span><span>Impact drivers</span></div>
    </div>
  </section>

  <section class="feature-section feature-data" id="data-consolidation" aria-labelledby="data-title">
    <div class="feature-copy">
      <p class="eyebrow"><span class="section-index">03</span> SEAMLESS DATA CONSOLIDATION</p>
      <h2>Bring your product data together automatically.</h2>
      <p>
        Replace scattered spreadsheets with a more connected workflow. Bring information from the systems
        your teams already use into one consistent foundation for product impact measurement and reporting.
      </p>
      <a class="text-link" href="/demo">Explore data consolidation <span aria-hidden="true">↗</span></a>
      <div class="feature-points">
        <div><span aria-hidden="true">✓</span> Reduce manual data handling</div>
        <div><span aria-hidden="true">✓</span> Connect product and supplier information</div>
        <div><span aria-hidden="true">✓</span> Build on your existing tech stack</div>
      </div>
    </div>
    <div class="data-visual" aria-label="Connected business systems feeding the carimam platform">
      <div class="data-visual-heading"><span class="visual-label"><span class="visual-label-dot"></span> CONNECTED DATA</span><span class="sync-chip"><span></span> One source of truth</span></div>
      <div class="integration-map">
        <div class="integration-orbit orbit-one"></div>
        <div class="integration-orbit orbit-two"></div>
        {#each integrations as integration, i (integration.name)}
          <div class={`integration-tile tile-${i + 1}`}>
            <img src={integration.logo} alt={integration.name} loading="lazy" />
            <span>{integration.name}</span>
          </div>
        {/each}
        <div class="data-hub">
          <img src="/images/logos/carimam.svg" alt="" />
          <strong>carimam</strong>
          <span>Product data hub</span>
        </div>
        <span class="connector connector-one"></span><span class="connector connector-two"></span>
        <span class="connector connector-three"></span><span class="connector connector-four"></span>
        <span class="connector connector-five"></span><span class="connector connector-six"></span>
      </div>
      <div class="data-visual-foot"><span>Product data</span><span>Supplier inputs</span><span>Business systems</span></div>
    </div>
  </section>

  <section class="workflow-band" aria-label="Platform workflow">
    <div class="workflow-band-copy">
      <p class="eyebrow">MEASURE. UNDERSTAND. REDUCE.</p>
      <h2>Turn better product data into meaningful progress.</h2>
    </div>
    <a class="button button-dark" href="/demo">Book your demo <span aria-hidden="true">↗</span></a>
  </section>
</main>

<Footer />

<style>
  :global(html) {
    scroll-behavior: smooth;
    scroll-padding-top: 28px;
  }

  .platform-page {
    position: relative;
    z-index: 1;
    width: 100%;
    color: #111214;
    overflow: hidden;
  }

  .platform-hero {
    width: min(100%, 1320px);
    margin: 0 auto;
    padding: 74px 36px 76px;
  }

  .hero-copy {
    max-width: 920px;
    margin: 0 auto 48px;
    text-align: center;
  }

  .eyebrow {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    margin: 0 0 20px;
    color: #55585b;
    font-size: 10px;
    font-weight: 750;
    letter-spacing: 0.15em;
    line-height: 1.4;
  }

  .eyebrow-dot,
  .visual-label-dot {
    display: inline-block;
    width: 7px;
    height: 7px;
    flex: 0 0 7px;
    border-radius: 50%;
    background: #8db6c8;
  }

  h1,
  h2,
  p {
    margin-top: 0;
  }

  .hero-copy h1 {
    max-width: 900px;
    margin: 0 auto 22px;
    font-size: clamp(42px, 5.4vw, 68px);
    font-weight: 790;
    line-height: 1.04;
    letter-spacing: -0.065em;
  }

  .hero-copy h1 span {
    color: #7898a7;
  }

  .hero-description {
    max-width: 650px;
    margin: 0 auto 28px;
    color: #555b60;
    font-size: 16px;
    line-height: 1.75;
  }

  .hero-actions {
    display: flex;
    justify-content: center;
    gap: 10px;
    flex-wrap: wrap;
  }

  .button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    min-height: 44px;
    padding: 0 18px;
    border: 1px solid transparent;
    border-radius: 6px;
    text-decoration: none;
    font-size: 12px;
    font-weight: 650;
    transition: transform 180ms ease, background-color 180ms ease, border-color 180ms ease;
  }

  .button:hover {
    transform: translateY(-2px);
  }

  .button-dark {
    color: #fff;
    background: #050505;
  }

  .button-dark:hover {
    background: #262626;
  }

  .button-light {
    border-color: #d7d9da;
    color: #191a1b;
    background: rgba(255, 255, 255, 0.7);
  }

  .button-light:hover {
    border-color: #9ca4a8;
    background: #fff;
  }

  .hero-preview {
    position: relative;
    max-width: 1120px;
    margin: 0 auto;
    border: 1px solid rgba(24, 31, 35, 0.12);
    border-radius: 16px;
    background: #fff;
    box-shadow: 0 26px 70px rgba(25, 34, 39, 0.12), 0 3px 9px rgba(25, 34, 39, 0.04);
  }

  .preview-window-bar {
    display: flex;
    align-items: center;
    gap: 24px;
    height: 43px;
    padding: 0 18px;
    border-bottom: 1px solid #e9ebec;
    border-radius: 16px 16px 0 0;
    background: #fcfcfc;
  }

  .window-dots {
    display: flex;
    gap: 5px;
  }

  .window-dots i {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #d1d4d6;
  }

  .window-dots i:first-child { background: #c4c9cb; }
  .window-dots i:nth-child(2) { background: #d9dcde; }
  .window-dots i:nth-child(3) { background: #e7e9ea; }

  .preview-address {
    display: flex;
    align-items: center;
    gap: 7px;
    width: min(440px, 65%);
    margin: 0 auto;
    padding: 6px 12px;
    border: 1px solid #eaeced;
    border-radius: 5px;
    color: #8c9296;
    background: #fff;
    font-size: 9px;
  }

  .tiny-lock { font-size: 12px; color: #6f787c; }
  .preview-status { margin-left: auto; color: #a5aaad; }
  .preview-menu { color: #a0a5a8; font-size: 14px; letter-spacing: 1px; }

  .preview-body {
    display: grid;
    grid-template-columns: 174px minmax(0, 1fr);
    min-height: 340px;
    overflow: hidden;
    border-radius: 0 0 16px 16px;
  }

  .preview-sidebar {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 5px;
    padding: 21px 12px 60px;
    border-right: 1px solid #eceeef;
    background: #fbfbfb;
    color: #565d61;
    font-size: 10px;
  }

  .preview-brand {
    display: flex;
    align-items: center;
    gap: 7px;
    margin: 0 0 23px 5px;
    color: #17191a;
    font-size: 13px;
    font-weight: 760;
    letter-spacing: -0.03em;
  }

  .preview-brand img { width: 20px; height: 20px; object-fit: contain; }
  .sidebar-label { margin: 0 0 5px 7px; color: #9b9fa2; font-size: 8px; font-weight: 700; letter-spacing: 0.11em; }

  .sidebar-link {
    display: flex;
    align-items: center;
    gap: 9px;
    padding: 9px 8px;
    border-radius: 5px;
    white-space: nowrap;
  }

  .sidebar-link.active { color: #151718; background: #e9eff1; font-weight: 700; }
  .sidebar-icon { width: 13px; text-align: center; font-size: 13px; color: #899196; }
  .sidebar-sidebar-bottom { position: absolute; inset: auto 12px 15px; display: flex; align-items: center; gap: 7px; padding-top: 12px; border-top: 1px solid #eceeef; font-size: 9px; }
  .profile-avatar { display: grid; place-items: center; width: 22px; height: 22px; border-radius: 50%; color: #fff; background: #7f9eac; font-size: 10px; font-weight: 700; }
  .profile-dots { margin-left: auto; font-size: 15px; }

  .preview-main { min-width: 0; padding: 23px 24px 20px; }
  .preview-heading-row { display: flex; align-items: flex-end; justify-content: space-between; gap: 10px; margin-bottom: 19px; }
  .preview-breadcrumb { margin: 0 0 7px; color: #9da2a5; font-size: 9px; }
  .preview-heading-row h2 { margin: 0; font-size: 17px; letter-spacing: -0.04em; }
  .preview-date { padding: 7px 8px; border: 1px solid #e7e9ea; border-radius: 5px; color: #5d6367; font-size: 9px; white-space: nowrap; }
  .preview-metrics { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 9px; margin-bottom: 20px; }
  .metric-card { min-width: 0; padding: 12px; border: 1px solid #e6e8e9; border-radius: 7px; background: #fff; }
  .metric-label { display: block; margin-bottom: 10px; color: #7e8589; font-size: 9px; }
  .metric-card strong { display: block; margin-bottom: 9px; font-size: clamp(10px, 1.15vw, 13px); letter-spacing: -0.03em; }
  .metric-foot { display: block; color: #8b9296; font-size: 8px; line-height: 1.4; }
  .metric-green { color: #68a28b; }
  .metric-card-blue { border-color: #d4e1e7; background: #f2f7f9; }
  .preview-table-head { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 7px; font-size: 10px; }
  .preview-table-head span { color: #7d8e96; font-size: 9px; }
  .preview-dashboard-image { display: block; width: 100%; max-height: 188px; object-fit: cover; object-position: top; border: 1px solid #eef0f0; border-radius: 5px; }

  .floating-note {
    position: absolute;
    display: flex;
    align-items: center;
    gap: 10px;
    min-width: 196px;
    padding: 12px 14px;
    border: 1px solid rgba(28, 38, 43, 0.09);
    border-radius: 9px;
    background: rgba(255, 255, 255, 0.96);
    box-shadow: 0 9px 28px rgba(15, 25, 31, 0.1);
  }

  .note-left { left: -28px; bottom: 88px; }
  .note-right { right: -22px; top: 102px; }
  .note-icon { display: grid; place-items: center; width: 28px; height: 28px; flex: 0 0 28px; border-radius: 7px; font-size: 14px; font-weight: 700; }
  .note-icon-blue { color: #527a8b; background: #e7f0f4; }
  .note-icon-green { color: #47876d; background: #e7f3ed; }
  .floating-note b, .floating-note small { display: block; }
  .floating-note b { margin-bottom: 4px; font-size: 10px; }
  .floating-note small { color: #7c8488; font-size: 9px; }

  .feature-jump-links {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
    margin: 30px auto 0;
  }

  .jump-label { margin-right: 7px; color: #777d80; font-size: 9px; font-weight: 750; letter-spacing: 0.12em; }
  .feature-jump-links a { display: inline-flex; align-items: center; gap: 13px; padding: 10px 13px; border: 1px solid rgba(27, 34, 37, 0.1); border-radius: 6px; color: #24282a; background: rgba(255, 255, 255, 0.57); text-decoration: none; font-size: 11px; transition: border-color 180ms ease, background-color 180ms ease; }
  .feature-jump-links a:hover { border-color: #99b3bf; background: #fff; }
  .feature-jump-links a span { color: #7d99a5; }

  .features-intro {
    padding: 82px 24px 28px;
    text-align: center;
    background: #fff;
  }

  .features-intro .eyebrow { margin-bottom: 13px; }
  .features-intro h2 { margin-bottom: 13px; font-size: clamp(32px, 4vw, 47px); line-height: 1.1; font-weight: 760; letter-spacing: -0.06em; }
  .features-intro > p:last-child { max-width: 650px; margin: 0 auto; color: #656b6f; font-size: 15px; line-height: 1.7; }

  .feature-section {
    display: grid;
    grid-template-columns: minmax(0, 0.87fr) minmax(0, 1.13fr);
    align-items: center;
    gap: clamp(36px, 7vw, 98px);
    padding: 74px max(36px, calc((100% - 1190px) / 2));
    background: #fff;
    scroll-margin-top: 20px;
  }

  .feature-section + .feature-section { padding-top: 70px; }
  .feature-reverse { grid-template-columns: minmax(0, 1.13fr) minmax(0, 0.87fr); background: #f8f9f9; }
  .feature-reverse .feature-copy { order: 2; }
  .feature-reverse .feature-visual { order: 1; }
  .feature-copy { max-width: 465px; }
  .feature-copy .eyebrow { justify-content: flex-start; margin-bottom: 21px; font-size: 9px; }
  .section-index { display: inline-grid; place-items: center; width: 24px; height: 24px; margin-right: 2px; border: 1px solid #d5dadd; border-radius: 50%; color: #526f7c; font-size: 9px; letter-spacing: 0; }
  .feature-copy h2 { margin: 0 0 19px; font-size: clamp(30px, 3.4vw, 43px); line-height: 1.13; letter-spacing: -0.06em; font-weight: 750; }
  .feature-copy > p:not(.eyebrow) { margin-bottom: 20px; color: #5c6266; font-size: 14px; line-height: 1.8; }
  .text-link { display: inline-flex; align-items: center; gap: 12px; color: #111; text-decoration: none; font-size: 12px; font-weight: 700; }
  .text-link span { color: #648997; transition: transform 180ms ease; }
  .text-link:hover span { transform: translate(3px, -3px); }
  .feature-points { display: grid; gap: 11px; margin-top: 29px; padding-top: 21px; border-top: 1px solid #e6e8e8; }
  .feature-points > div { display: flex; align-items: center; gap: 10px; color: #4f565a; font-size: 11px; }
  .feature-points > div span { display: grid; place-items: center; width: 17px; height: 17px; flex: 0 0 17px; border-radius: 50%; color: #4d7c8e; background: #e4eef2; font-size: 10px; font-weight: 800; }

  .feature-visual,
  .data-visual { position: relative; min-width: 0; padding: 24px; border: 1px solid #e8eaeb; border-radius: 13px; background: #f7f8f8; box-shadow: 0 17px 36px rgba(18, 24, 27, 0.06); }

  .visual-label { display: inline-flex; align-items: center; gap: 8px; color: #858c90; font-size: 8px; font-weight: 750; letter-spacing: 0.13em; }
  .visual-label-dot { width: 6px; height: 6px; flex-basis: 6px; background: #719baa; }
  .feature-visual > img { display: block; width: 100%; margin: 14px 0 0; border-radius: 6px; }
  .lca-visual { padding: 24px 24px 17px; }
  .lca-visual > img { border: 1px solid rgba(20, 26, 29, 0.035); }
  .visual-caption { display: flex; justify-content: space-between; align-items: center; padding: 12px 2px 0; color: #72797d; font-size: 10px; }
  .caption-mark { display: grid; place-items: center; width: 23px; height: 23px; border: 1px solid #d9e0e3; border-radius: 50%; color: #557b8a; font-size: 12px; }
  .interactive-visual { padding: 23px; background: #f4f6f6; }
  .visual-topline { display: flex; justify-content: space-between; align-items: center; gap: 12px; }
  .visual-period { color: #9ba1a4; font-size: 9px; }
  .interactive-visual > img { margin-top: 18px; box-shadow: 0 4px 16px rgba(15, 20, 23, 0.04); }
  .visual-footer-pills { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 12px; }
  .visual-footer-pills span { padding: 6px 9px; border: 1px solid #e1e5e6; border-radius: 4px; color: #7a8286; background: #fff; font-size: 8px; }

  .feature-data { background: #fff; }
  .data-visual { padding: 25px; overflow: hidden; background: #f7f9f9; }
  .data-visual-heading { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
  .sync-chip { display: inline-flex; align-items: center; gap: 6px; padding: 7px 9px; border: 1px solid #dce8e3; border-radius: 4px; color: #5d8b75; background: #f1f7f3; font-size: 8px; white-space: nowrap; }
  .sync-chip span { width: 5px; height: 5px; border-radius: 50%; background: #70a68c; }

  .integration-map { position: relative; height: 382px; margin: 3px 0 0; }
  .integration-orbit { position: absolute; top: 50%; left: 50%; border: 1px dashed #d5dfe2; border-radius: 50%; transform: translate(-50%, -50%); }
  .orbit-one { width: 226px; height: 226px; }
  .orbit-two { width: 340px; height: 340px; border-color: #e2e7e8; }
  .integration-tile { position: absolute; z-index: 2; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 7px; width: 100px; height: 72px; border: 1px solid #e4e8e9; border-radius: 8px; background: #fff; box-shadow: 0 7px 15px rgba(24, 32, 37, 0.04); }
  .integration-tile img { display: block; width: 65px; height: 28px; object-fit: contain; }
  .integration-tile span { color: #858c8f; font-size: 8px; }
  .tile-1 { top: 16px; left: calc(50% - 50px); }
  .tile-2 { top: 78px; left: 4%; }
  .tile-3 { top: 78px; right: 4%; }
  .tile-4 { bottom: 40px; left: 4%; }
  .tile-5 { bottom: 40px; right: 4%; }
  .tile-6 { bottom: 0; left: calc(50% - 50px); }
  .data-hub { position: absolute; z-index: 3; top: 50%; left: 50%; display: flex; flex-direction: column; align-items: center; justify-content: center; width: 132px; height: 132px; border: 1px solid #d1e0e5; border-radius: 50%; background: #fff; box-shadow: 0 8px 28px rgba(61, 91, 104, 0.11); transform: translate(-50%, -50%); }
  .data-hub img { width: 29px; height: 29px; margin-bottom: 6px; object-fit: contain; }
  .data-hub strong { margin-bottom: 5px; font-size: 12px; letter-spacing: -0.03em; }
  .data-hub span { color: #838b8f; font-size: 8px; }
  .connector { position: absolute; z-index: 1; display: block; width: 1px; height: 33px; background: #cad7dc; transform-origin: center; }
  .connector-one { top: 88px; left: calc(50% - 1px); }
  .connector-two { top: 127px; left: 27%; transform: rotate(-48deg); }
  .connector-three { top: 127px; right: 27%; transform: rotate(48deg); }
  .connector-four { bottom: 108px; left: 27%; transform: rotate(48deg); }
  .connector-five { bottom: 108px; right: 27%; transform: rotate(-48deg); }
  .connector-six { bottom: 70px; left: calc(50% - 1px); }
  .data-visual-foot { display: flex; justify-content: space-between; gap: 8px; padding-top: 13px; border-top: 1px solid #e6e9ea; color: #8b9296; font-size: 8px; }

  .workflow-band { display: flex; align-items: center; justify-content: space-between; gap: 35px; padding: 57px max(36px, calc((100% - 1190px) / 2)); background: #c8d8df; }
  .workflow-band .eyebrow { justify-content: flex-start; margin-bottom: 11px; color: #46616c; }
  .workflow-band h2 { max-width: 700px; margin: 0; font-size: clamp(26px, 3.4vw, 39px); line-height: 1.13; letter-spacing: -0.055em; }
  .workflow-band .button { flex: 0 0 auto; }

  @media (max-width: 920px) {
    .platform-hero { padding: 56px 24px 60px; }
    .feature-section,
    .feature-reverse { grid-template-columns: minmax(0, 1fr); gap: 34px; padding: 62px 28px; }
    .feature-copy { max-width: 680px; }
    .feature-reverse .feature-copy,
    .feature-reverse .feature-visual { order: initial; }
    .feature-visual, .data-visual { width: 100%; max-width: 720px; margin: 0 auto; }
    .note-left { left: -10px; bottom: 72px; }
    .note-right { right: -10px; top: 80px; }
  }

  @media (max-width: 620px) {
    .platform-hero { padding: 44px 16px 45px; }
    .hero-copy { margin-bottom: 32px; }
    .eyebrow { font-size: 8px; }
    .hero-copy h1 { font-size: clamp(38px, 10vw, 51px); }
    .hero-description { font-size: 14px; line-height: 1.7; }
    .hero-actions { gap: 8px; }
    .button { min-height: 42px; gap: 12px; padding: 0 14px; }
    .hero-preview { border-radius: 10px; }
    .preview-window-bar { height: 37px; gap: 12px; padding: 0 10px; }
    .preview-address { width: 72%; padding: 5px 8px; }
    .preview-status, .preview-menu { display: none; }
    .preview-body { grid-template-columns: 1fr; min-height: 0; }
    .preview-sidebar { display: none; }
    .preview-main { padding: 15px 12px 12px; }
    .preview-heading-row h2 { font-size: 14px; }
    .preview-date { font-size: 8px; }
    .preview-metrics { gap: 5px; margin-bottom: 13px; }
    .metric-card { padding: 8px 7px; }
    .metric-label { margin-bottom: 7px; font-size: 7px; }
    .metric-card strong { font-size: 9px; }
    .metric-foot { font-size: 7px; }
    .preview-dashboard-image { max-height: 136px; }
    .floating-note { min-width: 0; gap: 7px; padding: 8px; }
    .note-left { left: -7px; bottom: 47px; }
    .note-right { right: -7px; top: 50px; }
    .note-icon { width: 22px; height: 22px; flex-basis: 22px; font-size: 11px; }
    .floating-note b { font-size: 8px; }
    .floating-note small { font-size: 7px; }
    .feature-jump-links { justify-content: flex-start; gap: 7px; margin-top: 22px; }
    .jump-label { width: 100%; margin-bottom: 3px; }
    .feature-jump-links a { gap: 7px; padding: 9px; font-size: 9px; }
    .features-intro { padding: 55px 20px 12px; }
    .features-intro > p:last-child { font-size: 13px; }
    .feature-section,
    .feature-reverse { padding: 49px 20px; }
    .feature-copy h2 { font-size: 34px; }
    .feature-copy > p:not(.eyebrow) { font-size: 13px; }
    .feature-visual, .data-visual { padding: 14px; border-radius: 9px; }
    .integration-map { height: 310px; }
    .orbit-one { width: 174px; height: 174px; }
    .orbit-two { width: 260px; height: 260px; }
    .integration-tile { width: 78px; height: 60px; gap: 4px; }
    .integration-tile img { width: 50px; height: 22px; }
    .integration-tile span { font-size: 7px; }
    .tile-2, .tile-4 { left: 0; }
    .tile-3, .tile-5 { right: 0; }
    .tile-1 { left: calc(50% - 39px); top: 5px; }
    .tile-6 { left: calc(50% - 39px); bottom: 0; }
    .data-hub { width: 104px; height: 104px; }
    .data-hub strong { font-size: 11px; }
    .connector-one { top: 64px; }
    .connector-six { bottom: 58px; }
    .workflow-band { align-items: flex-start; flex-direction: column; gap: 20px; padding: 44px 20px; }
    .workflow-band h2 { font-size: 31px; }
  }

  @media (prefers-reduced-motion: reduce) {
    :global(html) { scroll-behavior: auto; }
    .button, .feature-jump-links a, .text-link span { transition: none; }
  }
</style>
