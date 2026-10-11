<script lang="ts">
  import Footer from '#lib/components/homepage/Footer.svelte';
  import { resourceArticles } from '#lib/content/resources/articles.ts';

  let { slug }: { slug: string } = $props();

  const article = $derived(
    resourceArticles.find((item) => item.slug === slug)
  );

  const relatedArticles = $derived(
    article
      ? resourceArticles
          .filter(
            (item) =>
              item.slug !== article.slug &&
              item.primaryKeyword
                .split(' ')
                .some(
                  (word) =>
                    word.length > 4 &&
                    article.primaryKeyword.includes(word)
                )
          )
          .slice(0, 3)
      : []
  );
</script>

<svelte:head>
  <title>
    {article
      ? `${article.seoTitle} | Carimam`
      : 'Resource not found | Carimam'}
  </title>

  <meta
    name="description"
    content={article?.metaDescription ?? 'Resource not found.'}
  />

  {#if article}
    <link
      rel="canonical"
      href={`https://carimam.com${article.url}`}
    />
  {/if}
</svelte:head>

{#if article}
  <main class="article-page">
    <div class="article-top">
      <a href="/resources">← All resources</a>
      <span>Updated {article.lastReviewed}</span>
    </div>

    <article>
      <p class="eyebrow">FASHION & TEXTILE DPP GUIDE</p>

      <h1>{article.title}</h1>

      <p class="article-summary">{article.metaDescription}</p>

      <div class="article-body">
        {@html article.html}
      </div>

      <aside class="article-cta">
        <p class="eyebrow">NEXT STEP</p>
        <h2>Organising product and supplier data?</h2>
        <p>
          Talk to Carimam about your product-data, LCA, and
          sustainability workflow requirements.
        </p>
        <a href="/contact-us">
          Contact our team <span aria-hidden="true">→</span>
        </a>
      </aside>
    </article>

    {#if relatedArticles.length}
      <section class="related">
        <p class="eyebrow">KEEP READING</p>
        <h2>Related resources</h2>

        <div class="related-grid">
          {#each relatedArticles as related (related.url)}
            <a class="related-card" href={related.url}>
              <span>{related.primaryKeyword}</span>
              <strong>{related.title}</strong>
              <small>Read article →</small>
            </a>
          {/each}
        </div>
      </section>
    {/if}
  </main>
{:else}
  <main class="not-found">
    <p class="eyebrow">RESOURCE NOT FOUND</p>
    <h1>This guide may have moved.</h1>
    <a href="/resources">Browse all resources →</a>
  </main>
{/if}
<Footer />

<style>
  :global(body) { margin: 0; }
  .article-page { color: #171b1c; background: #fff; }
  .article-top { max-width: 860px; margin: 0 auto; padding: 28px 24px; display: flex; justify-content: space-between; gap: 16px; font-size: 12px; color: #778185; }
  .article-top a { color: #293236; text-decoration: none; }
  article { max-width: 800px; margin: 0 auto; padding: 44px 24px 80px; }
  .eyebrow { color: #687579; font-size: 11px; font-weight: 700; letter-spacing: .14em; margin: 0 0 18px; }
  h1 { margin: 0 0 22px; font-size: clamp(38px, 5.4vw, 62px); line-height: 1.08; letter-spacing: -.055em; font-weight: 600; }
  .article-summary { font-size: 18px; line-height: 1.7; color: #596367; margin: 0 0 44px; padding-bottom: 32px; border-bottom: 1px solid #e8ebec; }
  .article-body { color: #343c40; font-size: 16px; line-height: 1.82; overflow-wrap: anywhere; }
  .article-body :global(h1) { font-size: 32px; line-height: 1.2; margin: 44px 0 18px; }
  .article-body :global(h2) { font-size: 28px; line-height: 1.25; letter-spacing: -.035em; margin: 42px 0 16px; }
  .article-body :global(h3) { font-size: 21px; margin: 30px 0 12px; }
  .article-body :global(p) { margin: 0 0 20px; }
  .article-body :global(ul), .article-body :global(ol) { padding-left: 26px; margin: 0 0 24px; }
  .article-body :global(li) { padding-left: 4px; margin: 7px 0; }
  .article-body :global(a) { color: #2369c9; text-decoration: underline; text-underline-offset: 3px; }
  .article-body :global(blockquote) { border-left: 3px solid #cbd3d5; margin: 28px 0; padding: 4px 0 4px 20px; color: #596367; }
  .article-body :global(table) { display: block; width: 100%; overflow-x: auto; border-collapse: collapse; margin: 24px 0; }
  .article-body :global(th), .article-body :global(td) { text-align: left; vertical-align: top; border: 1px solid #e0e5e6; padding: 10px 12px; min-width: 110px; }
  .article-body :global(th) { background: #f5f7f7; }
  .article-body :global(hr) { border: 0; border-top: 1px solid #e7ebec; margin: 30px 0; }
  .article-cta { margin-top: 56px; padding: 28px; border-radius: 14px; background: #f5f7f7; }
  .article-cta h2 { font-size: 28px; letter-spacing: -.04em; margin: 0 0 10px; }
  .article-cta p:not(.eyebrow) { color: #5d676b; font-size: 14px; line-height: 1.7; }
  .article-cta a { display: inline-flex; gap: 20px; margin-top: 6px; color: #171b1c; text-decoration: none; font-size: 14px; font-weight: 650; }
  .related { max-width: 1120px; margin: 0 auto; padding: 48px 24px 88px; border-top: 1px solid #e7ebec; }
  .related h2 { font-size: 34px; letter-spacing: -.04em; margin: 0 0 24px; }
  .related-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px; }
  .related-card { display: flex; flex-direction: column; gap: 15px; padding: 22px; border: 1px solid #e2e7e8; border-radius: 12px; color: inherit; text-decoration: none; }
  .related-card span, .related-card small { color: #738084; font-size: 11px; }
  .related-card strong { font-size: 17px; line-height: 1.4; font-weight: 600; }
  .not-found { min-height: 55vh; max-width: 850px; margin: 0 auto; padding: 100px 24px; }
  .not-found h1 { font-size: 44px; }
  .not-found a { color: #286fdd; }
  @media (max-width: 720px) { article { padding-top: 22px; } .related-grid { grid-template-columns: 1fr; } .article-top { flex-direction: column; } .article-summary { font-size: 16px; } }
</style>
