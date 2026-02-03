<script lang="ts">
  import '../app.css';
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  let isDropdownOpen = false;
  const currentYear = new Date().getFullYear();

  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function toggleTheme() {
    const body = document.body;
    body.dataset.bsTheme = body.dataset.bsTheme === 'dark' ? 'light' : 'dark';
  }

  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return { destroy() { document.removeEventListener('click', handleClick, true); } };
  }
</script>

<header class="fixed-top p-3 w-100" style="z-index: 1040;">
  <nav class="container glass-card rounded-pill px-4 py-2 d-flex justify-content-between align-items-center">
    
    <div class="d-flex align-items-center gap-2">
      <a href="{base}/" class="d-flex align-items-center gap-2 text-decoration-none hover-scale me-2">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" style="height: 35px;" />
        <span class="fw-bold fs-5 d-none d-sm-inline" style="color: var(--brand-red)">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-3 py-2 rounded-pill shadow-sm"
          on:click={toggleDropdown}
          aria-label="Support options"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
          </svg>
          <span class="d-none d-md-inline fw-semibold">Buy me a Coffee</span>
          <span class="d-md-none fw-semibold">Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 250 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$3</span> One Coffee
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$5</span> Two Coffees
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown}>
              <span class="amount">$10</span> Three Coffees
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" on:click={closeDropdown} class="custom-amount">
              Custom Amount
            </a>
            <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase" on:click={closeDropdown} class="custom-amount">
              Buy via Crypto (BTC)
            </a>
          </div>
        {/if}
      </div>
    </div>

    <div class="d-flex align-items-center gap-3">
      <ul class="nav d-none d-lg-flex align-items-center gap-3">
        <li><a class="nav-link-custom" href="{base}/">Home</a></li>
        <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
        <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
        <li><a class="btn-red text-sm" href="{base}/blog">Blog</a></li>
      </ul>

      <button class="theme-toggle shadow-sm" on:click={toggleTheme} aria-label="Toggle Theme">
        <i class="bi bi-moon-stars-fill"></i>
      </button>
    </div>
  </nav>
</header>

<main class="container" style="padding-top: 100px;">
  <slot />
</main>

<footer class="fixed-bottom py-2 glass-card rounded-0 border-0 border-top">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center small">
    <span class="text-muted">© {currentYear} AxelBase Mnemonic Strength Estimator</span>
    <div class="d-flex gap-3">
      <a href="{base}/privacy" class="footer-link">Privacy Policy</a>
      <a href="{base}/terms" class="footer-link">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  /* Navigation */
  .nav-link-custom { font-weight: 600; text-decoration: none; color: var(--text-main); font-size: 0.9rem; transition: 0.3s; }
  .nav-link-custom:hover { color: var(--brand-red); opacity: 0.8; }
  
  .footer-link { text-decoration: none; color: var(--text-main); opacity: 0.7; transition: 0.3s; }
  .footer-link:hover { color: var(--brand-red); opacity: 1; }

  /* Buy Me A Coffee Styles (Integrated from Sample) */
  .bmac-button {
    background: #FFDD00;
    color: #000 !important;
    font-size: 0.85rem;
    transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }
  .bmac-button:hover {
    background: #ffea61;
    transform: translateY(-2px) scale(1.02);
    box-shadow: 0 5px 15px rgba(255, 221, 0, 0.3);
  }

  .bmac-dropdown {
    position: absolute;
    top: 110%;
    left: 0;
    width: 240px;
    background: var(--glass-bg);
    backdrop-filter: blur(15px);
    border-radius: 16px;
    box-shadow: 0 12px 32px rgba(0, 0, 0, 0.2);
    overflow: hidden;
    border: 1px solid var(--glass-border);
    z-index: 1000;
  }

  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--text-main);
    text-decoration: none;
    font-size: 0.9rem;
    transition: all 0.2s ease;
  }

  .bmac-dropdown a:hover {
    background: rgba(255, 221, 0, 0.1);
    color: var(--brand-red);
    padding-left: 28px;
  }

  .bmac-dropdown .amount {
    font-weight: 700;
    color: var(--brand-red);
    font-size: 1.1rem;
  }

  .bmac-dropdown .custom-amount {
    font-weight: 600;
    border-top: 1px solid var(--glass-border);
    justify-content: center !important;
  }

  /* Theme Toggle */
  .theme-toggle { 
    background: var(--brand-red); 
    color: white; 
    border: none; 
    width: 38px; 
    height: 38px; 
    border-radius: 50%; 
    display: flex; 
    align-items: center; 
    justify-content: center; 
    transition: 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); 
  }
  .theme-toggle:hover { transform: rotate(360deg) scale(1.1); }

  .hover-scale { transition: transform 0.3s ease; }
  .hover-scale:hover { transform: scale(1.05); }
</style>