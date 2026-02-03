<script>
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>How Entropy is Calculated from Word Count in BIP-39</title>
  <meta name="description" content="Understand exactly how BIP-39 converts 12 to 24 words into 128 to 256 bits of entropy and why this number determines your wallet's long-term security." />
  <meta property="og:title" content="How Entropy is Calculated from Word Count in BIP-39" />
  <meta property="og:description" content="Understand exactly how BIP-39 converts 12 to 24 words into 128 to 256 bits of entropy and why this number determines your wallet's long-term security." />
  <meta property="og:url" content="{base}/blog/posts/post2" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>How Entropy is Calculated</p>
  </div>

  <article class="prose">
    <h1>How Entropy is Calculated from Word Count in BIP-39</h1>
    
    <p class="post-meta">Published: February 12, 2026</p>

    <p>Entropy is the measure of randomness or unpredictability in a cryptographic key. In the BIP-39 standard every mnemonic phrase starts with a specific amount of random entropy bits that are then converted into words from a fixed list of two thousand forty-eight English terms. The number of bits directly controls how many possible seed phrases exist for a given length. More bits mean exponentially more combinations and therefore much greater resistance to guessing attacks.</p>

    <h2>The Formula Behind Word Count and Entropy</h2>
    <p>Each word in a BIP-39 phrase carries eleven bits of information because the word list contains exactly two thousand forty-eight unique entries and two raised to the power of eleven equals two thousand forty-eight. However not all of those eleven bits are pure entropy. The final few bits form a checksum derived from hashing the entropy. For every three words you gain thirty-two true entropy bits after accounting for the checksum overhead.</p>

    <p>This creates a simple and predictable relationship:</p>

    <ul>
      <li>Twelve words provide one hundred twenty-eight entropy bits</li>
      <li>Fifteen words provide one hundred sixty entropy bits</li>
      <li>Eighteen words provide one hundred ninety-two entropy bits</li>
      <li>Twenty-one words provide two hundred twenty-four entropy bits</li>
      <li>Twenty-four words provide two hundred fifty-six entropy bits</li>
    </ul>

    <h2>Why Two Hundred Fifty-six Bits Is Considered Gold Standard</h2>
    <p>Two hundred fifty-six bits of entropy is widely regarded as sufficient for long-term security even against adversaries with nation-state resources. It represents roughly the same strength as a well-generated AES-256 key. One hundred twenty-eight bits is still considered secure today against most realistic threats but the margin narrows as computing power grows. Anything below one hundred twenty-eight bits rapidly becomes unsafe for high-value wallets.</p>

    <h2>How the Estimator Displays This Information</h2>
    <p>When you enter a phrase the tool first counts the words then computes the raw entropy using the thirty-two bits per three words rule. It shows this number prominently so you immediately see whether you are working with minimal, adequate, or excellent randomness. The displayed entropy value is always the usable cryptographic strength after subtracting the checksum portion.</p>

    <p>Understanding this number lets you make informed decisions. If your current backup uses only twelve words consider moving to eighteen or twenty-four for significantly higher protection especially for larger holdings or long-term cold storage.</p>

    <p class="italic-note">Higher entropy is always better but only if the phrase remains truly random and free of human-introduced patterns.</p>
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

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-main);
  }
  .prose ul li::marker {
    color: var(--accent-red);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>