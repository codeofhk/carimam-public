
<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';
  import { resourceArticles } from '#lib/content/resources/articles.ts';

  const categories = [
    { label: 'All articles', value: 'all' },
    { label: 'DPP basics', value: 'basics' },
    { label: 'Regulation & readiness', value: 'readiness' },
    { label: 'Data & traceability', value: 'data' },
    { label: 'Software & cost', value: 'software' }
  ];

  const categoryFor = (slug: string): string => {
    if (
      ['digital-product-passport-fashion', 'dpp-vs-qr-code'].includes(slug)
    ) return 'basics';

    if (
      ['textile-dpp-requirements', 'prepare-fashion-brand-textile-dpp'].includes(slug)
    ) return 'readiness';

    if (
      [
        'textile-dpp-data-requirements',
        'textile-dpp-example',
        'supplier-data-multi-tier-traceability'
      ].includes(slug)
    ) return 'data';

    return 'software';
  };

  let activeCategory = $state('all');
  let searchQuery = $state('');

  const filteredArticles = $derived(
    resourceArticles.filter((article) => {
      const matchesCategory =
        activeCategory === 'all' ||
        categoryFor(article.slug) === activeCategory;

      const query = searchQuery.trim().toLowerCase();

      const matchesQuery =
        !query ||
        `${article.title} ${article.primaryKeyword} ${article.metaDescription}`
          .toLowerCase()
          .includes(query);

      return matchesCategory && matchesQuery;
    })
  );
</script>


<svelte:head>
  <title>Fashion & Textile DPP Resources | Carimam</title>
  <meta name="description" content="Practical guides to Digital Product Passports for fashion and textiles, including EU requirements, data checklists, supplier traceability, software selection and costs." />
</svelte:head>

<main class="resources-page">
  <section class="hero">
    <div class="hero-inner">
      <p class="eyebrow">CARIMAM RESOURCES</p>
      <h1>Digital Product Passports,<br />made clearer.</h1>
      <p class="hero-copy">Guides and practical resources to help fashion and textile businesses understand DPPs, organise product data, and prepare for evolving requirements.</p>
      <a class="hero-link" href="/contact-us">Talk to our team <span aria-hidden="true">→</span></a>
    </div>
  </section>

  <section class="library">
    <div class="library-heading">
      <div>
        <p class="eyebrow">THE RESOURCE LIBRARY</p>
        <h2>Explore the guides</h2>
      </div>
      <label class="search">
        <span class="sr-only">Search resources</span>
        <input bind:value={searchQuery} placeholder="Search guides…" />
      </label>
    </div>

    <div class="filters" aria-label="Filter articles">
      {#each categories as category}
        <button class:active={activeCategory === category.value} type="button" on:click={() => activeCategory = category.value}>{category.label}</button>
      {/each}
    </div>

    <div class="article-grid">
      {#each filteredArticles as article, index}
        <article class="article-card">
          <div class="card-meta"><span>GUIDE {String(index + 1).padStart(2, '0')}</span><span>{article.searchIntent}</span></div>
          <h3><a href={article.url}>{article.title}</a></h3>
          <p>{article.metaDescription}</p>
          <a class="read-link" href={article.url}>Read article <span aria-hidden="true">→</span></a>
        </article>
      {/each}
      {#if filteredArticles.length === 0}
        <p class="empty-state">No guides match your search. Try another term.</p>
      {/if}
    </div>
  </section>
</main>

<Footer />

<style>
  :global(body) { margin: 0; }
  .resources-page { color: #15191a; background: #fff; }
  .hero { background: #f5f7f7; border-bottom: 1px solid #e8ebeb; padding: 84px 24px 80px; }
  .hero-inner { max-width: 1120px; margin: 0 auto; }
  .eyebrow { color: #5b686c; font-size: 11px; font-weight: 700; letter-spacing: .14em; margin: 0 0 18px; }
  h1 { font-size: clamp(42px, 6vw, 72px); line-height: 1.03; letter-spacing: -.06em; font-weight: 600; margin: 0 0 22px; }
  .hero-copy { color: #566064; font-size: 18px; line-height: 1.7; max-width: 670px; margin: 0; }
  .hero-link, .read-link { color: #161b1d; text-decoration: none; font-size: 14px; font-weight: 650; display: inline-flex; gap: 18px; align-items: center; }
  .hero-link { margin-top: 28px; border-bottom: 1px solid #9da7aa; padding-bottom: 8px; }
  .library { max-width: 1120px; margin: 0 auto; padding: 68px 24px 100px; }
  .library-heading { display: flex; align-items: end; justify-content: space-between; gap: 28px; }
  h2 { font-size: clamp(30px, 4vw, 42px); letter-spacing: -.045em; font-weight: 600; margin: 0; }
  .search input { width: min(300px, 32vw); padding: 13px 15px; border: 1px solid #dfe4e5; border-radius: 9px; font: inherit; font-size: 14px; outline: none; }
  .search input:focus { border-color: #3979df; }
  .filters { display: flex; flex-wrap: wrap; gap: 8px; margin: 30px 0; }
  .filters button { border: 1px solid #e0e4e5; background: #fff; border-radius: 999px; padding: 10px 14px; color: #555f63; font: inherit; font-size: 12px; cursor: pointer; }
  .filters button.active { background: #171b1c; border-color: #171b1c; color: #fff; }
  .article-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
  .article-card { border: 1px solid #e6e9ea; border-radius: 14px; padding: 26px; display: flex; flex-direction: column; min-height: 255px; }
  .card-meta { display: flex; justify-content: space-between; gap: 12px; color: #7a8589; font-size: 10px; letter-spacing: .08em; text-transform: uppercase; }
  h3 { margin: 24px 0 12px; font-size: 22px; line-height: 1.25; letter-spacing: -.025em; font-weight: 600; }
  h3 a { color: inherit; text-decoration: none; }
  h3 a:hover, .hero-link:hover, .read-link:hover { color: #286fdd; }
  .article-card p { margin: 0 0 24px; color: #606a6e; font-size: 14px; line-height: 1.7; }
  .read-link { margin-top: auto; align-self: flex-start; }
  .empty-state { color: #5c666a; }
  .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0; }
  @media (max-width: 720px) { .hero { padding: 58px 22px; } .library { padding: 48px 22px 70px; } .library-heading { align-items: stretch; flex-direction: column; } .search input { width: 100%; box-sizing: border-box; } .article-grid { grid-template-columns: 1fr; } .article-card { padding: 22px; } }
</style>
