<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  // No active job vacancies are currently listed. Keep the open application available.
</script>

<svelte:head>
  <title>Careers | Carimam</title>
  <meta
    name="description"
    content="Explore opportunities to work with Carimam on decarbonizing the fashion industry."
  />
</svelte:head>

<main class="careers-page">
  <section class="careers-hero">
    <div class="hero-inner">
      <p class="eyebrow">CAREERS AT CARIMAM</p>
      <h1>Careers</h1>
      <p class="intro">
        Are you excited about climate tech and want to join us on our mission to
        decarbonize the fashion industry?
      </p>
    </div>
  </section>

  <section class="openings-section">
    <div class="section-heading">
      <p class="eyebrow">OPPORTUNITIES</p>
      <h2>Find your place with us</h2>
      <p>
        We don’t have any specific roles open right now, but we’re always interested
        in hearing from people who share our mission.
      </p>
    </div>

    <!--
    Keep these role categories commented out until Carimam has confirmed vacancies.

    <section class="opening-category">
      <h3>Science openings</h3>
      <p>Remote, based in Europe | Full Time</p>
      <article class="job-card">
        <h4>Head of Science</h4>
        <a href="/coming-soon?feature=Careers">Apply now <span aria-hidden="true">→</span></a>
      </article>
    </section>

    <section class="opening-category">
      <h3>Data openings</h3>
      <p>Remote / Paris | Full Time</p>
      <article class="job-card">
        <h4>Data Scientist</h4>
        <a href="/coming-soon?feature=Careers">Apply now <span aria-hidden="true">→</span></a>
      </article>
    </section>

    <section class="opening-category">
      <h3>Sales openings</h3>
      <article class="job-card">
        <p>Business</p>
        <h4>Senior Account Executive</h4>
        <p>Partly-remote with office in Paris · Full Time</p>
        <a href="/coming-soon?feature=Careers">Apply now <span aria-hidden="true">→</span></a>
      </article>
      <article class="job-card">
        <p>Business</p>
        <h4>Account Executive Italy</h4>
        <p>Paris / Amsterdam / London · Full Time</p>
        <a href="/coming-soon?feature=Careers">Apply now <span aria-hidden="true">→</span></a>
      </article>
      <article class="job-card">
        <p>Business</p>
        <h4>Account Executive International</h4>
        <p>Paris / Amsterdam / London · Full Time</p>
        <a href="/coming-soon?feature=Careers">Apply now <span aria-hidden="true">→</span></a>
      </article>
    </section>

    <section class="opening-category">
      <h3>Engineering openings</h3>
      <p>Remote / Paris | Full Time</p>
      <article class="job-card">
        <h4>Fullstack Software Engineer</h4>
        <a href="/coming-soon?feature=Careers">Apply now <span aria-hidden="true">→</span></a>
      </article>
    </section>
    -->

    <section class="opening-category other-openings">
      <div class="category-heading">
        <div>
          <h3>Other openings</h3>
          <p>Open application · Remote</p>
        </div>
        <span class="status">Open application</span>
      </div>
      <article class="job-card open-application">
        <div>
          <h4>Open application</h4>
          <p>
            Don’t see a role that fits? Tell us about your experience, what you
            could bring to Carimam, and why our mission interests you.
          </p>
        </div>
        <a href="mailto:info@carimam.com?subject=Open%20application%20-%20Carimam">
          Get in touch <span aria-hidden="true">→</span>
        </a>
      </article>
      <p class="contact-note">
        The careers email above is a placeholder. Replace it with your confirmed
        hiring contact before publishing.
      </p>
    </section>
  </section>
</main>

<Footer />

<style>
  :global(body) { margin: 0; }
  .careers-page { color: #17191b; background: #fff; }
  .careers-hero { background: #f5f7f8; border-bottom: 1px solid #e8ebed; padding: 92px 24px 84px; }
  .hero-inner, .openings-section { max-width: 1120px; margin: 0 auto; }
  .eyebrow { margin: 0 0 16px; color: #5c676d; font-size: 11px; font-weight: 700; letter-spacing: .14em; }
  h1 { margin: 0; font-size: clamp(44px, 6vw, 72px); line-height: 1.04; letter-spacing: -.055em; font-weight: 600; }
  .intro { max-width: 650px; margin: 24px 0 0; color: #4d575c; font-size: 19px; line-height: 1.65; }
  .openings-section { padding: 76px 24px 100px; }
  .section-heading { max-width: 690px; margin-bottom: 48px; }
  .section-heading h2 { margin: 0 0 16px; font-size: clamp(30px, 4vw, 42px); line-height: 1.15; letter-spacing: -.04em; font-weight: 600; }
  .section-heading > p:last-child { margin: 0; color: #596267; font-size: 16px; line-height: 1.75; }
  .opening-category { border-top: 1px solid #e5e8e9; padding: 28px 0 32px; }
  .category-heading { display: flex; align-items: center; justify-content: space-between; gap: 20px; }
  .opening-category h3 { margin: 0; font-size: 22px; font-weight: 600; letter-spacing: -.025em; }
  .opening-category p { color: #687176; font-size: 14px; line-height: 1.6; }
  .category-heading p { margin: 8px 0 0; }
  .status { border: 1px solid #d9e7df; border-radius: 999px; padding: 7px 12px; color: #326548; background: #f4faf6; font-size: 12px; white-space: nowrap; }
  .job-card { margin-top: 20px; padding: 24px 26px; border: 1px solid #e4e7e8; border-radius: 14px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
  .job-card h4 { margin: 0; font-size: 18px; font-weight: 600; }
  .job-card p { max-width: 660px; margin: 10px 0 0; }
  .job-card a { flex-shrink: 0; color: #17191b; text-decoration: none; font-size: 14px; font-weight: 600; }
  .job-card a span { padding-left: 8px; }
  .job-card a:hover { text-decoration: underline; text-underline-offset: 4px; }
  .contact-note { font-size: 12px !important; color: #7a8286 !important; }
  @media (max-width: 640px) {
    .careers-hero { padding: 62px 22px 56px; }
    .openings-section { padding: 52px 22px 72px; }
    .intro { font-size: 17px; }
    .job-card, .category-heading { align-items: flex-start; flex-direction: column; }
    .job-card { padding: 21px; }
  }
</style>
