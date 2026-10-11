
<script lang="ts">
  import { page } from '$app/state';
  import ResourceArticle from '#lib/components/resources/ResourceArticle.svelte';

  const slug = $derived(page.params.slug);
</script>

<svelte:head>
  <meta name="robots" content="index,follow" />
</svelte:head>

{#if slug}
  <ResourceArticle {slug} />
{/if}
