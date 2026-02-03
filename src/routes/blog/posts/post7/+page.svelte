<script>
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Limitations of Mnemonics and Additional Security Layers</title>
  <meta name="description" content="Even strong seed phrases have limits. Explore remaining risks and how passphrases, multisig wallets, and shamir secret sharing can provide meaningful extra protection." />
  <meta property="og:title" content="Limitations of Mnemonics and Additional Security Layers" />
  <meta property="og:description" content="Even strong seed phrases have limits. Explore remaining risks and how passphrases, multisig wallets, and shamir secret sharing can provide meaningful extra protection." />
  <meta property="og:url" content="{base}/blog/posts/post7" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>Limitations and Extra Layers</p>
  </div>

  <article class="prose">
    <h1>Limitations of Mnemonics and Additional Security Layers</h1>
    
    <p class="post-meta">Published: February 25, 2026</p>

    <p>High-entropy mnemonics with clean checksums and no detectable patterns offer excellent cryptographic strength. However they do not protect against every threat vector. Physical access, social engineering, and certain operational mistakes can still lead to loss even when the phrase itself is perfect.</p>

    <h2>Physical Theft and Coercion Risks</h2>
    <p>If someone steals your metal backup plate or forces you to reveal the phrase under duress, cryptographic strength becomes irrelevant. This is sometimes called the five-dollar wrench attack. No amount of entropy stops a determined physical threat. For high-value holdings consider distributing risk so no single location or person holds the complete key material.</p>

    <h2>Partial Exposure Dangers</h2>
    <p>Even revealing only part of the phrase can be dangerous if an attacker obtains enough words to narrow the search space dramatically. Never discuss specific words from your mnemonic, even vaguely, in any context. Treat the entire phrase as an indivisible secret.</p>

    <h2>Adding a Passphrase for Plausible Deniability</h2>
    <p>Using a BIP-39 passphrase creates a hidden wallet. If forced to disclose your twenty-four-word phrase you can reveal one that leads to a decoy wallet with minimal funds while keeping the real holdings protected behind the extra word. This provides a layer of defense against coercion scenarios.</p>

    <h2>Multisig Wallets for Shared Control</h2>
    <p>Multisignature setups require multiple keys to authorize a transaction. You can configure a wallet so that two of three or three of five signatures are needed. This way a single compromised seed does not give full access. Multisig is especially valuable for team-held funds or inheritance planning.</p>

    <h2>Shamir Secret Sharing for Backup Distribution</h2>
    <p>Shamir's method splits the seed into multiple shares where only a minimum number are required to reconstruct it. You can give shares to trusted friends or family members in different locations. Even if one or two shares are stolen the secret remains safe. This approach eliminates single points of failure in physical storage.</p>

    <p>Combining a strong mnemonic with one or more of these layers significantly raises the bar for any would-be attacker.</p>

    <p class="italic-note">Cryptography protects bits. Operational security protects people and processes. Both are essential for real-world safety.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-red);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-red);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--glass-border);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-main);
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>