<script>
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Mnemonic Strength Estimator</title>
  <meta name="description" content="Understand the terms governing your use of the Mnemonic Strength Estimator — a free, client-side tool provided as-is with no warranties." />
  <meta property="og:title" content="Terms and Conditions | Mnemonic Strength Estimator" />
  <meta property="og:description" content="Understand the terms governing your use of the Mnemonic Strength Estimator — a free, client-side tool provided as-is with no warranties." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: February 3, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Mnemonic Strength Estimator</strong> (the “Tool”), you agree to be bound by these Terms and Conditions (“Terms”). If you do not agree, you must not use the Tool. These Terms constitute a legally binding agreement between you and the operator of the Tool.</p>

    <h2>2. Description of the Tool</h2>
    <p>The Tool is a free, open, client-side web utility that allows users to input BIP-39 mnemonic phrases and receive an instant strength estimation based on entropy, checksum validation, and pattern analysis. <strong>All processing occurs locally in your web browser</strong>. No data is transmitted to us or any third party.</p>

    <h2>3. No Warranty – Use at Your Own Risk</h2>
    <p>The Tool is provided “as is” and “as available” without any warranties of any kind, express or implied, including but not limited to warranties of accuracy, reliability, fitness for a particular purpose, or non-infringement. We do not guarantee that the Tool will be error-free, uninterrupted, or suitable for any specific use case.</p>

    <h2>4. Important Security Warning</h2>
    <p><strong>Never enter real, active cryptocurrency wallet seed phrases into this or any online tool</strong>. The Tool is intended for <strong>educational, testing, and evaluation purposes only</strong>. Entering live seeds exposes them to potential risks including keyloggers, clipboard hijacking, malicious browser extensions, or compromised devices. We accept no responsibility for any loss resulting from misuse of the Tool.</p>

    <h2>5. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, consequential, or punitive damages, including loss of profits, data, funds, or cryptocurrency, arising from your use of or inability to use the Tool, even if advised of the possibility of such damages.</p>

    <h2>6. Prohibited Uses</h2>
    <p>You agree not to use the Tool:</p>
    <ul>
      <li>to attempt to reverse-engineer, decompile, or extract private keys</li>
      <li>to input real wallet seeds with the intent of testing live funds</li>
      <li>in any way that violates applicable laws or regulations</li>
      <li>to overburden or interfere with the Tool’s availability (although it is static-hosted)</li>
    </ul>

    <h2>7. Intellectual Property</h2>
    <p>The design, text, and concept of the Tool are protected by copyright and other intellectual property laws. You may not reproduce, distribute, or create derivative works without express permission, except for personal, non-commercial educational use.</p>

    <h2>8. Changes to Terms</h2>
    <p>We may update these Terms at any time. The revised version will be posted here with an updated effective date. Your continued use after changes constitutes acceptance of the new Terms.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of Norway, without regard to conflict of law principles.</p>

    <p class="italic-note">Use this tool responsibly and only with test or dummy phrases. Your financial security is ultimately your own responsibility.</p>
  </article>
</div>

<style>
  /* Identical style block as Privacy Policy – copy from above or create a shared layout */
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