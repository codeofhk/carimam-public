<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';

  let name = '';
  let email = '';
  let company = '';
  let subject = 'General enquiry';
  let message = '';

  const subjects = [
    'General enquiry',
    'Product demonstration',
    'Product LCA',
    'Carbon accounting',
    'Sustainability reporting',
    'Partnership',
    'Other'
  ];

  function submitEnquiry() {
    const body = [
      `Name: ${name}`,
      `Work email: ${email}`,
      `Company: ${company || 'Not provided'}`,
      `Topic: ${subject}`,
      '',
      'Message:',
      message
    ].join('\n');

    const mailto = `mailto:info@carimam.com?subject=${encodeURIComponent(`[Carimam website] ${subject}`)}&body=${encodeURIComponent(body)}`;
    window.location.href = mailto;
  }
</script>

<svelte:head>
  <title>Contact Us | Carimam</title>
  <meta name="description" content="Get in touch with Carimam to discuss product sustainability, life-cycle assessment, carbon accounting, and reporting for fashion and textiles." />
</svelte:head>

<main class="contact-page">
  <section class="contact-hero">
    <div class="hero-copy">
      <p class="eyebrow">CONTACT CARIMAM</p>
      <h1>Get in touch</h1>
      <p class="intro">If you’re working to make fashion and textiles more sustainable, we’d like to hear from you. Send us a question, discuss your requirements, or ask for a product demo.</p>
      <a class="email-link" href="mailto:info@carimam.com">info@carimam.com <span aria-hidden="true">↗</span></a>
    </div>

    <div class="contact-card">
      <div class="card-heading">
        <p class="eyebrow">LET’S TALK</p>
        <h2>How can we help?</h2>
        <p>Share a few details and your email application will open with your enquiry ready to send.</p>
      </div>

      <form on:submit|preventDefault={submitEnquiry}>
        <div class="field-row">
          <label>
            Name <span>*</span>
            <input bind:value={name} autocomplete="name" required placeholder="Your name" />
          </label>
          <label>
            Work email <span>*</span>
            <input bind:value={email} type="email" autocomplete="email" required placeholder="you@company.com" />
          </label>
        </div>

        <label>
          Company
          <input bind:value={company} autocomplete="organization" placeholder="Company name" />
        </label>

        <label>
          What would you like to discuss?
          <select bind:value={subject}>
            {#each subjects as item}
              <option value={item}>{item}</option>
            {/each}
          </select>
        </label>

        <label>
          Message <span>*</span>
          <textarea bind:value={message} required rows="5" placeholder="Tell us a little about what you need…"></textarea>
        </label>

        <button type="submit">Send enquiry <span aria-hidden="true">→</span></button>
        <p class="form-note">Submitting opens your default email app. No information is sent from this page automatically.</p>
      </form>
    </div>
  </section>

  <section class="contact-bottom">
    <div>
      <p class="eyebrow">PREFER EMAIL?</p>
      <h2>Start a conversation.</h2>
    </div>
    <a href="mailto:info@carimam.com">Email our team <span aria-hidden="true">↗</span></a>
  </section>
</main>

<Footer />

<style>
  :global(body) { margin: 0; }
  .contact-page { color: #151819; background: #fff; }
  .contact-hero { max-width: 1240px; margin: 0 auto; padding: 76px 32px 96px; display: grid; grid-template-columns: minmax(0, .9fr) minmax(440px, 1.1fr); gap: clamp(48px, 8vw, 120px); align-items: start; }
  .hero-copy { padding-top: 34px; max-width: 520px; }
  .eyebrow { margin: 0 0 20px; color: #58676d; font-size: 11px; font-weight: 700; letter-spacing: .14em; }
  h1 { margin: 0 0 24px; font-size: clamp(48px, 6vw, 76px); line-height: 1.02; letter-spacing: -.06em; font-weight: 600; }
  .intro { margin: 0; max-width: 480px; font-size: 18px; line-height: 1.7; color: #555f63; }
  .email-link { display: inline-flex; align-items: center; gap: 12px; margin-top: 34px; color: #161b1d; font-size: 16px; font-weight: 600; text-decoration: none; border-bottom: 1px solid #aab2b5; padding-bottom: 8px; }
  .email-link:hover, .contact-bottom a:hover { color: #2673e8; }
  .contact-card { background: #f6f8f8; border: 1px solid #e8ebeb; border-radius: 18px; padding: clamp(26px, 4vw, 44px); }
  .card-heading h2 { margin: 0 0 12px; font-size: 31px; line-height: 1.15; letter-spacing: -.04em; font-weight: 600; }
  .card-heading > p:last-child { margin: 0 0 30px; color: #626b6f; font-size: 14px; line-height: 1.65; }
  form { display: flex; flex-direction: column; gap: 18px; }
  .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  label { display: flex; flex-direction: column; gap: 8px; color: #252b2e; font-size: 13px; font-weight: 600; }
  label span { color: #2673e8; }
  input, select, textarea { box-sizing: border-box; width: 100%; border: 1px solid #d9dfe0; border-radius: 8px; background: #fff; padding: 13px 14px; font: inherit; font-size: 14px; color: #171b1d; outline: none; }
  input:focus, select:focus, textarea:focus { border-color: #377be3; box-shadow: 0 0 0 3px rgba(55,123,227,.12); }
  textarea { resize: vertical; min-height: 120px; }
  input::placeholder, textarea::placeholder { color: #9aa2a5; font-weight: 400; }
  button { display: inline-flex; justify-content: center; align-items: center; gap: 24px; align-self: flex-start; border: 0; border-radius: 999px; padding: 15px 24px; background: #151819; color: #fff; font: inherit; font-size: 14px; font-weight: 600; cursor: pointer; transition: background .2s ease, transform .2s ease; }
  button:hover { background: #2d71df; transform: translateY(-1px); }
  .form-note { margin: -4px 0 0; color: #737d81; font-size: 11px; line-height: 1.5; }
  .contact-bottom { max-width: 1176px; margin: 0 auto; padding: 34px 32px 76px; border-top: 1px solid #e8ebec; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
  .contact-bottom .eyebrow { margin-bottom: 12px; }
  .contact-bottom h2 { margin: 0; font-size: clamp(24px, 3vw, 34px); letter-spacing: -.04em; font-weight: 600; }
  .contact-bottom a { display: inline-flex; align-items: center; gap: 20px; color: #161b1d; text-decoration: none; font-weight: 600; font-size: 14px; }
  @media (max-width: 850px) { .contact-hero { grid-template-columns: 1fr; gap: 42px; padding: 54px 22px 64px; } .hero-copy { padding-top: 0; } .contact-card { padding: 28px 22px; } .contact-bottom { padding: 30px 22px 56px; } }
  @media (max-width: 540px) { .field-row { grid-template-columns: 1fr; } .contact-bottom { align-items: flex-start; flex-direction: column; } h1 { font-size: 50px; } }
</style>
