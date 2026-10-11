<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  const sections = [
    { title: 'Acceptance of Terms', paragraphs: [
      'These Terms of Service (“Terms”) govern access to and use of the Carimam website and any services made available through it (the “Service”). By accessing or using the Service, you agree to these Terms and the applicable Privacy Policy.',
      'If you do not agree to these Terms, do not access or use the Service. These Terms apply to visitors, users, and others who access or use the Service.'
    ]},
    { title: 'Privacy Policy', paragraphs: [
      'Our Privacy Policy explains how information may be collected, used, safeguarded, and disclosed in connection with the Service. It should be read together with these Terms.'
    ]},
    { title: 'Accounts', paragraphs: [
      'If you create an account, you agree to provide information that is accurate, complete, and current, and to keep it updated. You are responsible for maintaining the confidentiality of your credentials and for activities that occur through your account.',
      'Notify Carimam promptly if you believe your account has been accessed without authorisation. We may suspend or terminate accounts that contain materially inaccurate information or that are used in breach of these Terms.'
    ]},
    { title: 'Use of the Service', paragraphs: [
      'You may use the Service only in compliance with applicable laws and these Terms. You must not misuse the Service or interfere with its operation or another person’s use of it.'
    ], bullets: [
      'Violate any applicable law or regulation or infringe another person’s rights.',
      'Attempt to exploit, harm, or endanger a minor.',
      'Transmit spam or other unauthorised promotional material.',
      'Impersonate Carimam, an employee, another user, or any other person or entity.',
      'Upload malicious code or use the Service to compromise systems, networks, or data.',
      'Attempt unauthorised access to any account, server, database, or part of the Service.',
      'Use robots, scrapers, or other automated means to copy or monitor the Service without permission.',
      'Interfere with, disrupt, damage, or place an unreasonable burden on the Service.'
    ]},
    { title: 'User Content', paragraphs: [
      'If the Service allows you to submit or share text, files, data, images, or other materials (“User Content”), you are responsible for that content and for ensuring that you have the rights and permissions needed to provide it.',
      'You retain ownership of your User Content. You grant Carimam only the rights reasonably necessary to host, process, display, and use that content to operate and provide the Service, subject to any separate written agreement between you and Carimam.',
      'Do not submit content that is unlawful, misleading, infringing, harmful, or that you are not authorised to share. We may remove content or restrict access where reasonably necessary to protect the Service, users, or comply with law.'
    ]},
    { title: 'Intellectual Property', paragraphs: [
      'Except for User Content and materials identified as belonging to third parties, the Service and its original content, features, and functionality are owned by Carimam or its licensors and are protected by applicable intellectual-property laws.',
      'You may not copy, modify, distribute, sell, lease, reverse engineer, or create derivative works from the Service except where applicable law permits or Carimam has given prior written permission. Use of Carimam names, logos, and branding does not grant you any ownership rights.'
    ]},
    { title: 'Feedback', paragraphs: [
      'If you provide suggestions, ideas, or feedback about the Service, you agree that Carimam may use them to improve its products and services without restriction or compensation, to the extent permitted by law. This does not transfer ownership of your confidential information or User Content.'
    ]},
    { title: 'Third-Party Services and Links', paragraphs: [
      'The Service may contain links to or integrations with third-party websites and services. Carimam does not control and is not responsible for third-party content, policies, or practices. Your use of third-party services may be governed by their own terms and privacy policies.'
    ]},
    { title: 'Analytics and Service Providers', paragraphs: [
      'Carimam may use service providers to host, maintain, secure, measure, and improve the Service. Any analytics, cookies, or similar technologies used should be described in the Privacy Policy and any applicable cookie notice.'
    ]},
    { title: 'Availability and Changes', paragraphs: [
      'We may modify, suspend, or discontinue any part of the Service, temporarily or permanently. We will make reasonable efforts to communicate material changes where appropriate, but we do not guarantee that the Service will always be available or uninterrupted.'
    ]},
    { title: 'Disclaimer of Warranties', paragraphs: [
      'To the maximum extent permitted by applicable law, the Service is provided on an “as is” and “as available” basis, without warranties of any kind, whether express, implied, or statutory. Carimam does not warrant that the Service will be uninterrupted, error-free, secure, or suitable for every purpose.',
      'Nothing in these Terms excludes or limits a warranty or right that cannot lawfully be excluded or limited.'
    ]},
    { title: 'Limitation of Liability', paragraphs: [
      'To the maximum extent permitted by applicable law, Carimam will not be liable for indirect, incidental, special, consequential, exemplary, or punitive damages, or for loss of profits, revenue, data, goodwill, or business opportunities arising from or related to use of or inability to use the Service.',
      'Any liability limits must be reviewed and completed to reflect the governing law, the nature of Carimam’s services, and any customer agreement. Nothing in these Terms limits liability where such limitation is prohibited by law.'
    ]},
    { title: 'Suspension and Termination', paragraphs: [
      'You may stop using the Service at any time. Carimam may suspend or terminate access where reasonably necessary, including where you materially breach these Terms, create a security risk, or where suspension is required by law.',
      'Terms that by their nature should survive termination will continue to apply, including intellectual-property provisions, disclaimers, limitations of liability, and dispute-related provisions.'
    ]},
    { title: 'Governing Law and Disputes', paragraphs: [
      'These Terms should identify the governing law and forum applicable to Carimam. Those details have not been assumed in this template and must be confirmed by Carimam with qualified legal counsel before publication.'
    ]},
    { title: 'Changes to These Terms', paragraphs: [
      'We may update these Terms from time to time by posting a revised version on this page and updating the effective date. Your continued use of the Service after revised Terms take effect means you accept the updated Terms, to the extent permitted by applicable law.'
    ]},
    { title: 'Contact', paragraphs: [
      'For questions about these Terms, contact Carimam using the contact information published on the official website.'
    ]}
  ];
</script>

<svelte:head>
  <title>Terms of Service | Carimam</title>
  <meta name="description" content="Review the terms that apply to use of the Carimam website and services." />
</svelte:head>

<div class="terms-page">
  <header class="terms-hero">
    <div class="hero-inner">
      <p class="eyebrow">LEGAL</p>
      <h1>Terms of Service</h1>
      <p class="intro">Please review the terms that apply when accessing or using Carimam’s website and services.</p>
      <p class="effective">Effective date: To be confirmed</p>
    </div>
  </header>

  <div class="terms-layout">
    <aside class="toc">
      <p class="toc-title">ON THIS PAGE</p>
      {#each sections as section}
        <a href={'#' + section.title.toLowerCase().replace(/[^a-z0-9]+/g, '-')}>{section.title}</a>
      {/each}
    </aside>

    <main class="terms-content">
      <div class="draft-notice">
        <strong>Draft for review</strong>
        <p>This page is a Carimam-oriented template based on the structure of the supplied reference. Confirm company details, service practices, governing law, liability terms, and any customer-specific agreements with qualified legal counsel before publishing.</p>
      </div>
      {#each sections as section}
        <section class="terms-section" id={section.title.toLowerCase().replace(/[^a-z0-9]+/g, '-')}>
          <h2>{section.title}</h2>
          {#each section.paragraphs as paragraph}
            <p>{paragraph}</p>
          {/each}
          {#if section.bullets}
            <ul>
              {#each section.bullets as bullet}
                <li>{bullet}</li>
              {/each}
            </ul>
          {/if}
        </section>
      {/each}
    </main>
  </div>
</div>

<Footer />

<style>
  :global(body) { margin: 0; }
  .terms-page { background: #fff; color: #171717; }
  .terms-hero { padding: 82px 24px 70px; background: #f5f7f8; border-bottom: 1px solid #e6e9eb; }
  .hero-inner { max-width: 1120px; margin: 0 auto; }
  .eyebrow, .toc-title { color: #58646a; font-size: 11px; font-weight: 700; letter-spacing: .14em; }
  h1 { margin: 18px 0; font-size: clamp(42px, 6vw, 68px); line-height: 1.04; letter-spacing: -.055em; font-weight: 600; }
  .intro { max-width: 650px; color: #4d575c; font-size: 18px; line-height: 1.65; }
  .effective { color: #727b80; font-size: 13px; margin-top: 24px; }
  .terms-layout { max-width: 1120px; margin: 0 auto; padding: 62px 24px 100px; display: grid; grid-template-columns: 225px minmax(0, 1fr); gap: 74px; align-items: start; }
  .toc { position: sticky; top: 28px; display: flex; flex-direction: column; gap: 12px; }
  .toc-title { margin: 0 0 8px; }
  .toc a { text-decoration: none; color: #596368; font-size: 13px; line-height: 1.45; }
  .toc a:hover { color: #111; }
  .terms-content { min-width: 0; max-width: 760px; }
  .draft-notice { padding: 18px 20px; border: 1px solid #e0e5e7; background: #f7f8f8; border-radius: 12px; margin-bottom: 40px; color: #566167; font-size: 13px; line-height: 1.7; }
  .draft-notice strong { color: #22292d; }
  .draft-notice p { margin: 6px 0 0; }
  .terms-section { scroll-margin-top: 28px; padding-bottom: 28px; margin-bottom: 30px; border-bottom: 1px solid #eceeef; }
  h2 { margin: 0 0 16px; font-size: 25px; font-weight: 600; letter-spacing: -.025em; }
  .terms-section p, .terms-section li { color: #4e585d; font-size: 15px; line-height: 1.85; }
  .terms-section p { margin: 0 0 14px; }
  .terms-section ul { padding-left: 22px; margin: 12px 0; }
  .terms-section li { padding-left: 4px; margin-bottom: 8px; }
  @media (max-width: 760px) {
    .terms-hero { padding: 58px 22px 48px; }
    .terms-layout { grid-template-columns: 1fr; gap: 32px; padding: 38px 22px 70px; }
    .toc { position: static; display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px 16px; }
    .toc-title { grid-column: 1 / -1; }
    h2 { font-size: 22px; }
  }
</style>
