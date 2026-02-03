<script>
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Mnemonic Strength Estimator</title>
  <meta name="description" content="Read how the Mnemonic Strength Estimator protects your privacy by processing all mnemonic phrases entirely in your browser with zero data collection." />
  <meta property="og:title" content="Privacy Policy | Mnemonic Strength Estimator" />
  <meta property="og:description" content="Read how the Mnemonic Strength Estimator protects your privacy by processing all mnemonic phrases entirely in your browser with zero data collection." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: February 3, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Mnemonic Strength Estimator</strong>, a completely client-side web utility. This Privacy Policy explains our practices regarding any information related to your use of the tool. We are strongly committed to <strong>privacy by design</strong>. Because the application runs <strong>entirely in your browser</strong>, we do not — and cannot — collect, store, transmit, or process any personal data or mnemonic phrases you enter.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Due to the purely client-side architecture, the following categories of data are never collected:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — names, email addresses, wallet addresses, phone numbers, or any other identifying details</li>
      <li><strong>Mnemonic Phrases or Seeds</strong> — the words you type or paste are processed locally and never leave your device</li>
      <li><strong>Usage or Technical Data</strong> — IP addresses, browser fingerprints, device type, location, timestamps, or session information</li>
      <li><strong>Analytics or Tracking Data</strong> — we do not use Google Analytics, Matomo, Plausible, cookies, pixels, or any third-party tracking scripts</li>
    </ul>
    <p>Your input remains <strong>exclusively on your device</strong> for the duration of your session. No data is ever sent to our servers or any external service.</p>

    <h2>3. How the Tool Operates</h2>
    <p>All functionality — word validation, checksum verification, entropy calculation, pattern detection, and strength scoring — is performed using JavaScript running in your browser. No server-side processing occurs. Temporary data (such as the text in the input field) may be held in browser memory or local form state during your visit, but it is <strong>not persisted</strong> after you close or refresh the page.</p>

    <h2>4. Third-Party Services & Dependencies</h2>
    <p>The tool uses only open-source, client-side libraries (e.g., for SHA-256 hashing) that are either bundled or loaded from trusted CDNs. None of these libraries send data to external endpoints. We do not embed advertising, social media widgets, or any services that could track behavior.</p>

    <h2>5. Cookies & Similar Technologies</h2>
    <p>We do not use cookies, localStorage (beyond temporary UI state), sessionStorage for tracking, or any other persistent client-side storage mechanism that could identify you across visits.</p>

    <h2>6. Security Recommendations for Users</h2>
    <p>Although we collect nothing, we strongly advise:</p>
    <ul>
      <li>Never enter real, active wallet seed phrases into <strong>any</strong> online tool — even ours</li>
      <li>Use the estimator only for educational or test purposes</li>
      <li>Run the site from a trusted, up-to-date browser</li>
      <li>Avoid public or shared computers</li>
    </ul>

    <h2>7. Children’s Privacy</h2>
    <p>The tool is not directed to children under the age of 13. We do not knowingly process data from children.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. The updated version will be posted here with a revised effective date. Continued use of the tool after changes constitutes acceptance of the revised policy.</p>

    <p class="italic-note">Our <strong>zero-data-collection</strong> model is the strongest possible privacy guarantee. Your mnemonic phrases remain your responsibility — and stay only on your device.</p>
  </article>
</div>

<style>
  /* Paste the same prose + layout style block used in your blog posts here */
  .post-layout { max-width: 800px; padding-top: 2rem; padding-bottom: 4rem; }
  .breadcrumbs { display: flex; align-items: center; gap: 0.5rem; margin-bottom: 1.5rem; font-size: 0.9rem; color: var(--text-secondary); }
  .breadcrumbs a { color: var(--accent-red); }
  .breadcrumbs a:hover { text-decoration: underline; }
  .breadcrumbs p { margin: 0; }
  .prose { line-height: 1.8; }
  .prose .post-meta { color: var(--text-secondary); font-size: 0.9rem; margin-bottom: 2rem; border-bottom: 1px solid var(--glass-border); padding-bottom: 1rem; }
  .prose h1, .prose h2 { color: var(--accent-red); }
  .prose h1 { font-size: 2.5rem; margin-bottom: 0.5rem; }
  .prose h2 { margin-top: 2.5rem; border-bottom: 1px solid var(--glass-border); padding-bottom: 0.5rem; }
  .prose p { color: var(--text-main); }
  .prose ul { list-style-type: '→ '; padding-left: 1.5rem; color: var(--text-main); }
  .prose ul li::marker { color: var(--accent-red); }
  .prose ul li { padding-left: 0.5rem; margin-bottom: 0.5rem; }
  .prose .italic-note { font-style: italic; color: var(--text-secondary); text-align: center; margin-top: 3rem; }
</style>