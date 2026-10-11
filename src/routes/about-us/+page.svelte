<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const differentiators = [
    { number: '01', title: 'Built for fashion', text: 'Our focus is entirely on apparel and footwear. Granular supply-chain intelligence helps teams understand product impacts and identify where action matters most.' },
    { number: '02', title: 'Connected data', text: 'Bring environmental emissions data together from PLM, ERP, and traceability systems to support better everyday decisions.' },
    { number: '03', title: 'Science into software', text: 'Measure the environmental footprint of your product catalog using primary and industry data, with a practical alternative to consultant-heavy processes.' }
  ];
  const principles = [
    { title: 'Idealist pragmatists', text: 'We empower fashion and textile companies with actionable data to reduce emissions. Everything starts with our customers and the impact they can make.' },
    { title: 'Carbon above money', text: 'Our main goal is decarbonization. Capitalism, regulation, and software are tools; meaningful climate impact comes first.' },
    { title: 'Own it', text: 'We value accountability, shared ownership, and continuously improving the customer experience. We rely on one another and follow through.' },
    { title: 'Simplify', text: 'The carbon problem is complex, so we make our solutions and communication clear and useful, even for people who are not specialists.' },
    { title: 'Low ego', text: 'We welcome feedback and personal growth, and work to build a culture where people learn from one another.' }
  ];
  const values = [
    { title: 'Optimism with action', text: 'We approach challenges with a positive mindset and believe in action over theory.' },
    { title: 'One team', text: 'High-performing teams achieve more. We make time to support colleagues and value thoughtful, concise collaboration.' },
    { title: 'Evidence first', text: 'We value facts and science in the fight against climate change, and let evidence change our minds.' }
  ];
  const footerRoutes: Record<string, string> = {
    'Platform overview': '/platform',
    'LCA Engine': '/lca-engine',
    'Interactive platform': '/coming-soon?feature=Interactive%20Platform',
    'Data ingestion': '/coming-soon?feature=Data%20Ingestion',
    'New features': '/coming-soon?feature=New%20Features',
    'Customer Journey': '/customer-journey',
    'Onboarding and Services': '/onboarding-and-services',
    'Pricing': '/pricing',
    'About us': '/about-us',
    'Product LCA': '/product-lca',
    'Carbon Accounting': '/carbon-accounting-fashion',
    'Sustainability reporting': '/sustainable-reporting-textile'
  };
  const footerLinks = {
    Platform: ['Platform overview', 'LCA Engine', 'Interactive platform', 'Data ingestion', 'New features', 'Customer Journey', 'Onboarding and Services'],
    Resources: ['Policy & Regulations hub', 'CSRD for fashion brands', 'carimam blog', 'Carbon footprint of a dress', 'Carbon footprint of a t-shirt', 'Guide: LCA in fashion and textile', 'Guide: Carbon Accounting for fashion'],
    Company: ['Pricing', 'About us', 'Customers', 'Legal notice', 'Privacy Policy', 'Terms', 'Careers', 'Contact us'],
    Solutions: ['Product LCA', 'Carbon Accounting', 'Sustainability reporting']
  };
</script>

<svelte:head>
  <title>About Us | carimam</title>
  <meta name="description" content="Meet the mission and principles behind carimam's work to decarbonize fashion." />
</svelte:head>

<main class="about-page">
  <section class="hero">
    <div class="hero-copy">
      <p class="eyebrow">ABOUT CARIMAM</p>
      <h1>Let’s decarbonize fashion. <span>Together.</span></h1>
      <p class="hero-text">Our mission is to help fashion brands understand where their carbon emissions come from and how they can reduce them with practical, data-led decisions.</p>
      <a class="primary-button" href="/demo">Talk to our team <span aria-hidden="true">↗</span></a>
    </div>
    <div class="hero-art" aria-label="Abstract illustration of connected data and climate impact" role="img">
      <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
      <div class="core"><span>CARBON</span><strong>↓</strong><small>IMPACT</small></div>
      <span class="node node-a">PRODUCT</span><span class="node node-b">DATA</span><span class="node node-c">ACTION</span>
    </div>
  </section>

  <section class="mission-strip">
    <div><span class="metric">Fashion</span><p>Our focus is apparel and footwear, from materials to finished products.</p></div>
    <div><span class="metric">Science</span><p>We translate life-cycle thinking and emissions data into useful insight.</p></div>
    <div><span class="metric">Action</span><p>We help teams identify meaningful opportunities to reduce impact.</p></div>
  </section>

  <section class="section differentiators">
    <div class="section-heading"><p class="eyebrow">WHY CARIMAM</p><h2>What sets us apart</h2><p>Fashion has a complex supply chain. Better decisions start with information that is specific, connected, and actionable.</p></div>
    <div class="differentiator-list">
      {#each differentiators as item}
        <article class="differentiator"><span class="item-number">{item.number}</span><div><h3>{item.title}</h3><p>{item.text}</p></div><span class="arrow" aria-hidden="true">↗</span></article>
      {/each}
    </div>
  </section>

  <section class="principles-section">
    <div class="section-heading"><p class="eyebrow">HOW WE WORK</p><h2>Our principles</h2><p>The principles that guide how we build, collaborate, and serve our customers.</p></div>
    <div class="principle-grid">
      {#each principles as item, i}
        <article class="principle-card"><span class="principle-index">0{i + 1}</span><h3>{item.title}</h3><p>{item.text}</p></article>
      {/each}
    </div>
  </section>

  <section class="section values-section">
    <div class="section-heading"><p class="eyebrow">WHAT WE VALUE</p><h2>Values that keep us moving</h2><p>We aim to pair ambition with humility, teamwork, and evidence.</p></div>
    <div class="values-grid">
      {#each values as item}
        <article class="value-card"><span class="value-dot"></span><h3>{item.title}</h3><p>{item.text}</p></article>
      {/each}
    </div>
  </section>

  <section class="team-section">
    <div class="team-copy"><p class="eyebrow">A SHARED MISSION</p><h2>Different disciplines.<br />One direction.</h2><p>Decarbonizing fashion takes more than one perspective. It takes people who bring together sustainability, data, product thinking, and software to turn complex environmental information into practical progress.</p><a href="/coming-soon?feature=Careers" class="text-link">Explore opportunities <span aria-hidden="true">→</span></a></div>
    <div class="team-visual"><div class="team-orb orb-1"></div><div class="team-orb orb-2"></div><div class="team-orb orb-3"></div><div class="team-center">ONE<br />MISSION</div></div>
  </section>

  <section class="investor-section"><p class="eyebrow">BUILT FOR IMPACT</p><h2>Progress is a team effort.</h2><p>We work with brands and partners who want to make environmental data useful and turn insight into measurable action.</p><a class="primary-button" href="/demo">Get in touch <span aria-hidden="true">↗</span></a></section>
</main>

<!-- <div class="bottom-content">
  <section class="demo-section"><div class="demo-content"><p class="eyebrow">START A CONVERSATION</p><h2>Let’s build a lower-carbon<br />fashion industry.</h2><a href="/demo" class="demo-button">Get a demo <span>→</span></a></div></section>
  <footer class="footer">
    <div class="footer-inner"><div class="footer-brand"><div class="brand"><img src="/images/logos/carimam.svg" class="logo-mark" alt="carimam" /><span>carimam</span></div><p>Decarbonizing the fashion industry.</p></div>
      <div class="footer-navigation">{#each Object.entries(footerLinks) as [category, links]}<div class="footer-column"><h3>{category}</h3>{#each links as link}<a href={footerRoutes[link] ?? `/coming-soon?feature=${encodeURIComponent(link)}`}>{link}</a>{/each}</div>{/each}</div>
    </div><div class="footer-bottom"><span>© 2026 carimam, Inc. All rights reserved.</span><div class="social-links"><a href="https://www.linkedin.com/" aria-label="LinkedIn">in</a><a href="https://www.youtube.com/" aria-label="YouTube">▶</a></div></div>
  </footer>
</div> -->
<Footer/>

<style>
  :global(body){margin:0;color:#17191d;font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif} :global(*){box-sizing:border-box}
  .about-page{overflow:hidden;background:#fff}.hero{max-width:1240px;margin:auto;padding:100px 7% 86px;display:grid;grid-template-columns:1.05fr .95fr;align-items:center;gap:52px;min-height:590px}.eyebrow{font-size:11px;letter-spacing:.16em;font-weight:750;color:#5a6cde;margin:0 0 20px}.hero h1{font-size:clamp(44px,5.4vw,72px);line-height:1.04;letter-spacing:-.055em;font-weight:600;margin:0;max-width:650px}.hero h1 span{color:#6878e9}.hero-text{font-size:17px;line-height:1.75;color:#656b75;max-width:540px;margin:27px 0 30px}.primary-button,.demo-button{display:inline-flex;align-items:center;gap:28px;text-decoration:none;background:#17191d;color:white;border-radius:7px;padding:15px 19px;font-size:14px;font-weight:650}.hero-art{height:390px;position:relative;display:grid;place-items:center;background:radial-gradient(ellipse at center,#edf0ff 0%,#f8f8ff 48%,#fff 75%);border-radius:28px}.orbit{position:absolute;border:1px solid #cdd3ff;border-radius:50%;transform:rotate(-25deg)}.orbit-one{width:330px;height:220px}.orbit-two{width:260px;height:340px;transform:rotate(43deg)}.core{width:145px;height:145px;border-radius:50%;background:#6878e9;color:#fff;display:flex;flex-direction:column;align-items:center;justify-content:center;box-shadow:0 20px 55px #6878e94a;z-index:1}.core span,.core small{font-size:9px;letter-spacing:.15em}.core strong{font-size:44px;line-height:1.05;font-weight:400}.node{position:absolute;background:white;border:1px solid #e8e9f2;border-radius:8px;padding:10px 13px;font-size:9px;letter-spacing:.12em;font-weight:700;box-shadow:0 8px 24px #18204b0c}.node-a{top:50px;left:12%}.node-b{right:7%;top:45%}.node-c{bottom:44px;left:23%}.mission-strip{background:#f7f8fc;padding:40px max(7%,calc((100% - 1060px)/2));display:grid;grid-template-columns:repeat(3,1fr);gap:42px}.mission-strip>div+div{border-left:1px solid #e1e4ee;padding-left:35px}.metric{font-size:22px;font-weight:650;letter-spacing:-.04em}.mission-strip p,.section-heading>p:last-child{font-size:14px;line-height:1.7;color:#707580;margin:10px 0 0}.section{max-width:1120px;margin:auto;padding:105px 6%}.section-heading{max-width:570px;margin-bottom:42px}.section-heading h2,.team-copy h2,.investor-section h2{font-size:clamp(34px,4vw,48px);line-height:1.1;letter-spacing:-.045em;font-weight:600;margin:0}.differentiator-list{border-top:1px solid #e8e9ee}.differentiator{display:grid;grid-template-columns:55px 1fr 30px;gap:22px;padding:29px 0;border-bottom:1px solid #e8e9ee;align-items:start}.item-number{font-size:12px;color:#6878e9;padding-top:5px}.differentiator h3,.principle-card h3,.value-card h3{font-size:20px;letter-spacing:-.025em;font-weight:600;margin:0 0 9px}.differentiator p,.principle-card p,.value-card p,.team-copy>p:not(.eyebrow),.investor-section>p:not(.eyebrow){font-size:14px;line-height:1.75;color:#707580;margin:0;max-width:700px}.arrow{font-size:22px;color:#6878e9}.principles-section{background:#f7f8fc;padding:100px max(6%,calc((100% - 1120px)/2))}.principles-section .section-heading{margin-bottom:38px}.principle-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}.principle-card{background:#fff;border:1px solid #eceef4;border-radius:12px;padding:27px;min-height:205px}.principle-index{display:block;color:#6878e9;font-size:11px;margin-bottom:25px}.principle-card h3{font-size:18px}.principle-card p{font-size:13px}.values-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:35px}.value-card{padding-top:20px;border-top:1px solid #e2e4ec}.value-dot{display:block;width:10px;height:10px;border-radius:50%;background:#6878e9;margin-bottom:24px}.value-card h3{font-size:18px}.value-card p{font-size:13px}.team-section{display:grid;grid-template-columns:1fr 1fr;gap:60px;align-items:center;background:#17191d;color:white;padding:95px max(7%,calc((100% - 1120px)/2))}.team-copy .eyebrow{color:#a9b1ff}.team-copy h2{margin-bottom:22px}.team-copy>p:not(.eyebrow){color:#b8bbc5;max-width:520px}.text-link{display:inline-block;color:#c4caff;text-decoration:none;font-size:14px;font-weight:600;margin-top:26px}.team-visual{height:300px;position:relative;display:grid;place-items:center}.team-orb{position:absolute;border-radius:50%;border:1px solid #666ee8a0}.orb-1{width:260px;height:260px}.orb-2{width:200px;height:200px;background:#6878e925}.orb-3{width:135px;height:135px;background:#6878e9;box-shadow:0 0 70px #6878e950}.team-center{z-index:1;text-align:center;font-size:11px;line-height:1.6;letter-spacing:.2em;font-weight:750}.investor-section{text-align:center;max-width:760px;margin:auto;padding:100px 7%}.investor-section h2{margin-bottom:18px}.investor-section>p:not(.eyebrow){margin:0 auto 27px;max-width:570px}.demo-section{background:#6878e9;color:#fff;padding:62px 7%;text-align:center}.demo-content h2{font-size:clamp(30px,4vw,45px);line-height:1.15;letter-spacing:-.04em;font-weight:600;margin:0 0 26px}.demo-content .eyebrow{color:#e0e4ff}.demo-button{background:#fff;color:#17191d}.footer{background:#17191d;color:white;padding:55px 7% 22px}.footer-inner{max-width:1240px;margin:auto;display:grid;grid-template-columns:1fr 2fr;gap:50px;padding-bottom:45px}.brand{display:flex;align-items:center;gap:9px;font-size:21px;font-weight:700}.logo-mark{width:30px;height:30px;object-fit:contain}.footer-brand p{font-size:13px;color:#a9acb5;margin-top:17px}.footer-navigation{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:22px}.footer-column h3{font-size:12px;margin:0 0 18px}.footer-column a{display:block;color:#a9acb5;text-decoration:none;font-size:11px;line-height:1.6;margin:0 0 11px}.footer-column a:hover,.text-link:hover{color:#fff}.footer-bottom{max-width:1240px;margin:auto;border-top:1px solid #36383e;padding-top:20px;display:flex;justify-content:space-between;align-items:center;color:#9296a0;font-size:11px}.social-links{display:flex;gap:15px}.social-links a{color:white;text-decoration:none;font-weight:700}
  @media(max-width:800px){.hero{grid-template-columns:1fr;padding-top:65px;gap:25px}.hero-art{height:320px}.mission-strip{grid-template-columns:1fr;gap:20px}.mission-strip>div+div{border-left:0;border-top:1px solid #e1e4ee;padding:20px 0 0}.section{padding-top:75px;padding-bottom:75px}.principles-section{padding-top:75px;padding-bottom:75px}.principle-grid{grid-template-columns:repeat(2,1fr)}.values-grid{grid-template-columns:1fr;gap:25px}.team-section{grid-template-columns:1fr;gap:25px;padding-top:70px;padding-bottom:70px}.team-visual{height:240px}.footer-inner{grid-template-columns:1fr;gap:35px}.footer-navigation{grid-template-columns:repeat(2,minmax(0,1fr));row-gap:28px}}
  @media(max-width:480px){.hero{padding-left:6%;padding-right:6%}.hero-art{height:275px}.orbit-one{width:260px}.orbit-two{height:270px}.principle-grid{grid-template-columns:1fr}.differentiator{grid-template-columns:30px 1fr 20px;gap:12px}.footer{padding-left:6%;padding-right:6%}.footer-navigation{gap:20px}.footer-bottom{align-items:flex-start;gap:20px;flex-direction:column}}
</style>
