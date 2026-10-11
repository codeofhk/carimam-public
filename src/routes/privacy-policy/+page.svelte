<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const sections = [
    {
      title: 'Introduction',
      paragraphs: [
        'This Privacy Policy explains how Carimam (“we”, “us”, or “our”) collects, uses, safeguards, and discloses information when you visit our website or use our services.',
        'This page is a working template for Carimam. Review it with qualified legal counsel and replace any details that do not accurately describe your practices before publishing.'
      ]
    },
    {
      title: 'Definitions',
      paragraphs: [
        '“Website” means the Carimam website and its pages. “Visitor” means an individual visiting the Website. “Platform” means Carimam’s software and related services made available to customers.'
      ]
    },
    {
      title: 'Types of Data Collected',
      subsections: [
        { title: 'Personal Data', paragraphs: ['We may ask you to provide information that can identify or contact you, such as your name, business email address, company name, and information you submit through forms or when contacting us. We use this information to respond to enquiries and provide requested services.'] },
        { title: 'Usage Data', paragraphs: ['When you visit the Website or use the Platform, we may collect technical information such as your IP address, browser type and version, pages visited, time and date of visits, time spent on pages, device identifiers, and diagnostic information.'] },
        { title: 'Cookies and Similar Technologies', paragraphs: ['We may use cookies and similar technologies to support site functionality, understand usage, and improve our services. You can manage cookies through your browser settings. Disabling certain cookies may affect how parts of the Website function.'] }
      ]
    },
    {
      title: 'Use of Data',
      paragraphs: [
        'We may use collected information to provide and maintain the Website and Platform; respond to requests and provide customer support; communicate service updates; understand and improve performance; monitor, prevent, and address technical or security issues; and meet legal obligations or enforce applicable agreements.'
      ]
    },
    {
      title: 'Retention of Data',
      paragraphs: [
        'We retain personal information only for as long as reasonably necessary for the purposes described in this policy, including to provide services, meet legal obligations, resolve disputes, and enforce agreements. Retention periods may vary depending on the type of information and the reason it was collected.'
      ]
    },
    {
      title: 'Transfer and Disclosure of Data',
      paragraphs: [
        'Information may be processed or stored in locations where we or our service providers operate, which may have data-protection laws different from those in your location.',
        'We may disclose information to service providers who help us operate the Website or Platform, where required by law, to protect rights and security, or in connection with a business transaction. We do not describe any specific processor or transfer arrangement here unless it has been verified for Carimam.'
      ]
    },
    {
      title: 'Data Security',
      paragraphs: [
        'We use reasonable technical and organisational measures designed to protect information. However, no method of transmission or electronic storage is completely secure, and we cannot guarantee absolute security.'
      ]
    },
    {
      title: 'Your Data Protection Rights',
      paragraphs: [
        'Depending on your location and applicable law, you may have rights to request access to, correction of, deletion of, or a copy of your personal information, to object to or restrict certain processing, or to withdraw consent where processing relies on consent.',
        'To make a privacy request, contact us using the contact details published on the Website. We may need to verify your identity before responding.'
      ]
    },
    {
      title: 'Cookies',
      paragraphs: [
        'Cookies may be set by the Website or by third-party services used on the Website. Browser settings generally allow you to view, block, or delete cookies. If Carimam introduces a consent-management tool, this section should be updated to explain how to use it.'
      ]
    },
    {
      title: 'Links to Other Sites',
      paragraphs: [
        'The Website may contain links to third-party sites that are not operated by us. We are not responsible for the privacy practices or content of those sites. Review the privacy policy of each third-party site you visit.'
      ]
    },
    {
      title: 'Children’s Privacy',
      paragraphs: [
        'The Website and Platform are not intended for children, and we do not knowingly collect personal information from children. If you believe a child has provided personal information to us, contact us so we can review and take appropriate action.'
      ]
    },
    {
      title: 'Changes to This Privacy Policy',
      paragraphs: [
        'We may update this policy from time to time. Any changes will be posted on this page with an updated effective date. Please review this page periodically for changes.'
      ]
    },
    {
      title: 'Contact Us',
      paragraphs: [
        'For questions or requests relating to this Privacy Policy, contact Carimam through the contact details provided on our Website.'
      ]
    }
  ];
</script>

<svelte:head>
  <title>Privacy Policy | Carimam</title>
  <meta name="description" content="Read Carimam’s privacy policy and learn how information may be collected, used, and protected." />
</svelte:head>

<div class="privacy-page">
  <section class="privacy-hero">
    <div class="hero-inner">
      <p class="eyebrow">LEGAL</p>
      <h1>Privacy Policy</h1>
      <p class="hero-description">How Carimam handles information when you visit our website or use our services.</p>
      <p class="updated">Effective date: To be confirmed</p>
    </div>
  </section>

  <div class="privacy-layout">
    <aside class="contents">
      <p class="contents-title">ON THIS PAGE</p>
      {#each sections as section}
        <a href={'#' + section.title.toLowerCase().replace(/[^a-z0-9]+/g, '-')}>{section.title}</a>
      {/each}
    </aside>

    <main class="policy-content">
      <div class="review-notice">
        <strong>Publication note</strong>
        <p>This is a draft template for the Carimam website, not legal advice. Confirm your actual data practices, contact details, service providers, retention periods, and applicable legal requirements before publishing.</p>
      </div>

      {#each sections as section}
        <section class="policy-section" id={section.title.toLowerCase().replace(/[^a-z0-9]+/g, '-')}>
          <h2>{section.title}</h2>
          {#if section.paragraphs}
            {#each section.paragraphs as paragraph}
              <p>{paragraph}</p>
            {/each}
          {/if}
          {#if section.subsections}
            {#each section.subsections as subsection}
              <h3>{subsection.title}</h3>
              {#each subsection.paragraphs as paragraph}
                <p>{paragraph}</p>
              {/each}
            {/each}
          {/if}
        </section>
      {/each}
    </main>
  </div>
</div>

<Footer />

<style>
  :global(body) { margin: 0; }
  .privacy-page { color: #171717; background: #fff; }
  .privacy-hero { background: #f5f7f8; border-bottom: 1px solid #e7e9eb; padding: 84px 24px 72px; }
  .hero-inner { max-width: 1120px; margin: 0 auto; }
  .eyebrow, .contents-title { font-size: 11px; font-weight: 700; letter-spacing: .13em; color: #53616a; }
  h1 { font-size: clamp(42px, 6vw, 68px); line-height: 1.04; letter-spacing: -.055em; margin: 18px 0; font-weight: 600; }
  .hero-description { font-size: 18px; line-height: 1.6; max-width: 620px; color: #4e565c; }
  .updated { margin-top: 26px; font-size: 13px; color: #6c7479; }
  .privacy-layout { max-width: 1120px; margin: 0 auto; padding: 64px 24px 100px; display: grid; grid-template-columns: 220px minmax(0, 1fr); gap: 76px; align-items: start; }
  .contents { position: sticky; top: 32px; display: flex; flex-direction: column; gap: 12px; }
  .contents-title { margin: 0 0 8px; }
  .contents a { color: #5d666b; text-decoration: none; font-size: 13px; line-height: 1.45; }
  .contents a:hover { color: #111; }
  .policy-content { min-width: 0; max-width: 760px; }
  .review-notice { background: #f7f8f8; border: 1px solid #e3e6e7; border-radius: 12px; padding: 18px 20px; margin-bottom: 42px; font-size: 13px; line-height: 1.65; color: #555f64; }
  .review-notice strong { color: #202629; }
  .review-notice p { margin: 6px 0 0; }
  .policy-section { padding: 0 0 30px; margin: 0 0 30px; border-bottom: 1px solid #eceeef; scroll-margin-top: 30px; }
  h2 { font-size: 25px; letter-spacing: -.025em; font-weight: 600; margin: 0 0 18px; }
  h3 { font-size: 17px; font-weight: 600; margin: 24px 0 8px; }
  .policy-section p { color: #4d565b; font-size: 15px; line-height: 1.85; margin: 0 0 14px; }
  @media (max-width: 760px) {
    .privacy-hero { padding: 58px 22px 48px; }
    .privacy-layout { grid-template-columns: 1fr; gap: 32px; padding: 38px 22px 70px; }
    .contents { position: static; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px 16px; }
    .contents-title { grid-column: 1 / -1; }
    h2 { font-size: 22px; }
  }
</style>
