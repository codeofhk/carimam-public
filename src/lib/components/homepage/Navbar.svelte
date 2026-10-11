<script lang="ts">
  let openDropdown = $state('');

  const featureLinks = [
    { label: 'LCA Engine', href: '/lca-engine' },
    { label: 'Data Engine', href: '/data-engine' },
    { label: 'Carbon Management', href: '/carbon-management' },
  ];

  const solutionLinks = [
    { label: 'Product LCA', href: '/product-lca' },
    { label: 'Carbon Accounting', href: '/carbon-accounting-fashion' },
    { label: 'Sustainability Reporting', href: '/sustainable-reporting-textile' }
  ];

  const resourceLinks = [
    { label: 'Resources hub', href: '/resources' },
    { label: 'Policy & Regulations hub', href: '/resources/textile-dpp-requirements/' },
    { label: 'CSRD for fashion brands', href: '/coming-soon?feature=CSRD%20for%20Fashion%20Brands' },
    { label: 'Carimam blog', href: '/resources' },
    { label: 'Carbon footprint of a dress', href: '/coming-soon?feature=Carbon%20Footprint%20of%20a%20Dress' },
    { label: 'Carbon footprint of a t-shirt', href: '/coming-soon?feature=Carbon%20Footprint%20of%20a%20T-shirt' },
    { label: 'Guide: LCA in fashion and textile', href: '/resources/digital-product-passport-fashion/' },
    { label: 'Guide: Carbon Accounting for fashion', href: '/resources/prepare-fashion-brand-textile-dpp/' }
  ];

  function toggleDropdown(name: string) {
    openDropdown = openDropdown === name ? '' : name;
  }

  function closeDropdown() {
    openDropdown = '';
  }

  function handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Escape') closeDropdown();
  }

</script>

<svelte:window onkeydown={handleKeydown} />

<svelte:document
  onclick={(event) => {
    if (!(event.target instanceof Element)?.closest('.nav-item')) {
      closeDropdown();
    }
  }}
/>

<header class="navbar">
  <div class="nav-left">
    <a href="/" class="brand-logo" onclick={closeDropdown}>
      <img
        src="/images/logos/carimam.svg"
        class="logo-mark"
        alt="carimam"
      />
      <span class="brand-name">carimam</span>
    </a>
  </div>

  <nav class="nav-center" aria-label="Main navigation">
    <div class="nav-item">
      <button
        type="button"
        class="nav-dropdown"
        aria-expanded={openDropdown === 'features'}
        onclick={() => toggleDropdown('features')}
      >
        <span>Features</span>
        <svg class="chevron" viewBox="0 0 16 16" fill="none" stroke="currentColor">
          <path d="M4 6l4 4 4-4" stroke-width="1.8" stroke-linecap="round" />
        </svg>
      </button>

      {#if openDropdown === 'features'}
        <div class="dropdown-menu">
          {#each featureLinks as link}
            <a href={link.href} onclick={closeDropdown}>{link.label}</a>
          {/each}
        </div>
      {/if}
    </div>

    <div class="nav-item">
      <button
        type="button"
        class="nav-dropdown"
        aria-expanded={openDropdown === 'solutions'}
        onclick={() => toggleDropdown('solutions')}
      >
        <span>Solutions</span>
        <svg class="chevron" viewBox="0 0 16 16" fill="none" stroke="currentColor">
          <path d="M4 6l4 4 4-4" stroke-width="1.8" stroke-linecap="round" />
        </svg>
      </button>

      {#if openDropdown === 'solutions'}
        <div class="dropdown-menu">
          {#each solutionLinks as link}
            <a href={link.href} onclick={closeDropdown}>{link.label}</a>
          {/each}
        </div>
      {/if}
    </div>

    <a href="/pricing" class="nav-link" onclick={closeDropdown}>
      Pricing
    </a>

    <a href="/about-us" class="nav-link" onclick={closeDropdown}>
      About us
    </a>

    <div class="nav-item">
      <button
        type="button"
        class="nav-dropdown"
        aria-expanded={openDropdown === 'resources'}
        onclick={() => toggleDropdown('resources')}
      >
        <span>Resources</span>
        <svg class="chevron" viewBox="0 0 16 16" fill="none" stroke="currentColor">
          <path d="M4 6l4 4 4-4" stroke-width="1.8" stroke-linecap="round" />
        </svg>
      </button>

      {#if openDropdown === 'resources'}
        <div class="dropdown-menu resources-menu">
          {#each resourceLinks as link}
            <a href={link.href} onclick={closeDropdown}>{link.label}</a>
          {/each}
        </div>
      {/if}
    </div>
  </nav>

  <div class="nav-right">
    <button
      class="search-btn"
      aria-label="Search resources"
      onclick={() => (window.location.href = '/resources')}
    >
      <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="11" cy="11" r="8"></circle>
        <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
      </svg>
    </button>

    <a href="/contact-us" class="btn-demo">Get a demo</a>
  </div>
</header>


<style>
  .navbar {
    position: relative;
    z-index: 20;
    width: 100%;
    max-width: 1320px;
    height: 76px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 32px;
  }
  
  .nav-item {
  position: relative;
}

  .nav-dropdown {
    background: transparent;
    border: none;
    padding: 0;
    font-family: inherit;
  }

  .dropdown-menu {
    position: absolute;
    top: calc(100% + 18px);
    left: -16px;
    z-index: 100;
    min-width: 230px;
    max-height: 70vh;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    padding: 8px;
    border: 1px solid #e5e7e8;
    border-radius: 8px;
    background: #fff;
    box-shadow: 0 12px 30px rgb(0 0 0 / 10%);
  }

  .dropdown-menu a {
    padding: 11px 12px;
    border-radius: 5px;
    color: #222;
    font-size: 13px;
    text-decoration: none;
    line-height: 1.4;
  }

  .dropdown-menu a:hover {
    background: #f5f6f6;
  }

  .resources-menu {
    min-width: 280px;
  }

  .brand-logo {
    display: flex;
    align-items: center;
    gap: 8px;
    text-decoration: none;
    color: #000;
  }

  .logo-mark {
    width: 24px;
    height: 24px;
    color: #000;
  }

  .brand-name {
    font-size: 20px;
    font-weight: 700;
    letter-spacing: -0.5px;
  }

  .nav-center {
    display: flex;
    align-items: center;
    gap: 28px;
  }

  .nav-dropdown, .nav-link {
    font-size: 14px;
    font-weight: 500;
    color: #222;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 4px;
    text-decoration: none;
    transition: color 0.15s ease;
  }

  .nav-dropdown:hover, .nav-link:hover {
    color: #666;
  }

  .chevron {
    width: 12px;
    height: 12px;
  }

  .nav-right {
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .search-btn {
    background: transparent;
    border: 1px solid #e0e0e0;
    width: 36px;
    height: 36px;
    border-radius: 6px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    color: #333;
    transition: border-color 0.15s ease;
  }

  .search-btn:hover {
    border-color: #999;
  }

  .btn-demo {
    background-color: #000;
    color: #fff;
    border: none;
    padding: 9px 18px;
    font-size: 13.5px;
    font-weight: 600;
    border-radius: 6px;
    cursor: pointer;
    transition: background-color 0.15s ease;
  }

  .btn-demo:hover {
    background-color: #222;
  }

  @media (max-width: 900px) {
    .nav-center {
      display: none;
    }
  }
</style>