<script lang="ts">
  import { page } from '$app/state';
  import Footer from '#lib/components/homepage/Footer.svelte';
  const feature = $derived(page.url.searchParams.get('feature')?.trim() || 'This page');
</script>

<svelte:head>
  <title>{feature} | Coming Soon | carimam</title>
  <meta name="description" content="This part of carimam is currently being built. Check back soon for updates." />
</svelte:head>

<section class="coming-soon" aria-labelledby="coming-soon-title">
  <div class="content">
    <div class="status"><span class="status-dot"></span> IN THE WORKS</div>
    <div class="illustration" aria-hidden="true">
      <div class="orbit orbit-one"></div>
      <div class="orbit orbit-two"></div>
      <div class="core"><img src="/images/logos/carimam.svg" alt="" /></div>
      <span class="spark spark-one">✳</span>
      <span class="spark spark-two">✦</span>
      <span class="spark spark-three">✳</span>
    </div>
    <p class="eyebrow">SOMETHING NEW IS TAKING SHAPE</p>
    <h1 id="coming-soon-title">{feature} is <span>coming soon.</span></h1>
    <p class="description">We’re building this part of carimam to help make sustainability data clearer and more useful. It isn’t ready just yet, but we’re working on it.</p>
    <div class="actions">
      <a class="primary-button" href="/">Back to home <span aria-hidden="true">↗</span></a>
      <a class="secondary-button" href="/demo">Talk to our team</a>
    </div>
    <p class="footnote">Thanks for your patience while we build what’s next.</p>
  </div>
</section>

<!-- <footer class="coming-footer">
  <div class="footer-inner">
    <a class="brand" href="/" aria-label="carimam home"><img src="/images/logos/carimam.svg" alt="carimam" /></a>
    <p>Making product sustainability data clearer, connected, and actionable.</p>
    <nav aria-label="Footer navigation">
      <a href="/platform">Platform</a>
      <a href="/lca-engine">LCA Engine</a>
      <a href="/carbon-management">Carbon Management</a>
      <a href="/data-engine">Data Engine</a>
      <a href="/demo">Contact</a>
    </nav>
    <span class="copyright">© {new Date().getFullYear()} carimam</span>
  </div>
</footer> -->
<Footer/>

<style>
  .coming-soon{position:relative;isolation:isolate;display:grid;place-items:center;min-height:calc(100vh - 76px);padding:72px 24px 88px;overflow:hidden;background:radial-gradient(ellipse at 50% 40%,rgba(205,226,255,.48),transparent 44%),#fafaf9;color:#111827}
  .coming-soon:before,.coming-soon:after{position:absolute;z-index:-1;content:"";width:380px;height:380px;border:1px solid rgba(17,24,39,.06);border-radius:50%;pointer-events:none}
  .coming-soon:before{top:-210px;left:-170px}.coming-soon:after{right:-190px;bottom:-220px;width:480px;height:480px}
  .content{width:min(100%,720px);text-align:center;display:flex;align-items:center;flex-direction:column}
  .status{display:inline-flex;align-items:center;gap:8px;padding:8px 12px;border:1px solid #e5e7eb;border-radius:999px;background:rgba(255,255,255,.8);font-size:11px;font-weight:700;letter-spacing:.12em;color:#4b5563}
  .status-dot{width:7px;height:7px;background:#3b82f6;border-radius:50%;box-shadow:0 0 0 4px rgba(59,130,246,.12)}
  .illustration{position:relative;width:200px;height:180px;margin:22px 0 10px;display:grid;place-items:center}
  .orbit{position:absolute;border:1px solid rgba(59,130,246,.23);border-radius:50%;transform:rotate(-24deg)}.orbit-one{width:185px;height:74px}.orbit-two{width:145px;height:145px;border-color:rgba(17,24,39,.1)}
  .core{position:relative;width:82px;height:82px;border:1px solid rgba(59,130,246,.2);border-radius:24px;background:linear-gradient(145deg,#fff,#edf4ff);box-shadow:0 18px 45px rgba(37,99,235,.12);display:grid;place-items:center;transform:rotate(-7deg)}
  .core img{width:42px;height:42px;object-fit:contain;transform:rotate(7deg)}
  .spark{position:absolute;color:#3478e5;font-size:20px}.spark-one{top:23px;right:20px}.spark-two{left:15px;bottom:30px;font-size:25px}.spark-three{right:27px;bottom:18px;font-size:13px;color:#94a3b8}
  .eyebrow{margin-top:8px;font-size:11px;font-weight:700;letter-spacing:.17em;color:#64748b}
  h1{max-width:680px;margin:16px 0 0;font-size:clamp(38px,6vw,64px);line-height:1.04;letter-spacing:-.055em;font-weight:650}h1 span{color:#3478e5}
  .description{max-width:530px;margin:22px auto 0;color:#626b78;font-size:16px;line-height:1.75}
  .actions{display:flex;align-items:center;justify-content:center;gap:12px;flex-wrap:wrap;margin-top:30px}
  .primary-button,.secondary-button{min-height:46px;padding:0 18px;display:inline-flex;align-items:center;justify-content:center;gap:12px;border-radius:8px;text-decoration:none;font-size:14px;font-weight:600;transition:transform .18s ease,background .18s ease}
  .primary-button{background:#111827;color:white}.primary-button:hover{background:#263244;transform:translateY(-1px)}.secondary-button{border:1px solid #d9dde4;background:rgba(255,255,255,.7);color:#1f2937}.secondary-button:hover{background:white;transform:translateY(-1px)}
  .footnote{margin-top:26px;color:#89919d;font-size:12px}
  @media(max-width:600px){.coming-soon{min-height:calc(100vh - 64px);padding:52px 20px 64px}.illustration{transform:scale(.9);margin:14px 0 4px}.description{font-size:15px}.actions{width:100%;flex-direction:column}.primary-button,.secondary-button{width:100%;max-width:280px}}
  .coming-footer{background:#fff;border-top:1px solid #e8ebef;color:#5e6673;padding:30px 24px}
  .footer-inner{width:min(100%,1180px);margin:0 auto;display:grid;grid-template-columns:auto 1fr;align-items:center;column-gap:24px;row-gap:16px}
  .brand{display:inline-flex;align-items:center}.brand img{display:block;width:112px;height:auto;max-height:34px;object-fit:contain;object-position:left center}
  .footer-inner p{margin:0;font-size:12px;line-height:1.6}
  .footer-inner nav{grid-column:1 / -1;display:flex;flex-wrap:wrap;gap:18px;padding-top:14px;border-top:1px solid #eef0f3}
  .footer-inner nav a{color:#4b5563;text-decoration:none;font-size:12px}.footer-inner nav a:hover{color:#3478e5}
  .copyright{grid-column:1 / -1;font-size:11px;color:#89919d}
  @media(max-width:600px){.coming-footer{padding:26px 20px}.footer-inner{grid-template-columns:1fr;gap:12px}.footer-inner nav{gap:14px 18px}.copyright{grid-column:auto}}
  @media(prefers-reduced-motion:reduce){.primary-button,.secondary-button{transition:none}}
</style>
